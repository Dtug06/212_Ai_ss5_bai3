# BÀI 3: ĐỌC HIỂU & DÒ LỖI QUA PROMPT

## (Robustness & Maintainability)

---

# 1. Phân tích các lỗ hổng của mã nguồn ban đầu

## Mã nguồn ban đầu

```java
public class AccountService {

    private AccountRepository accountRepository;

    public void transfer(Long fromAccountId,
                         Long toAccountId,
                         double amount) {

        Account from =
            accountRepository.findById(fromAccountId)
                             .orElse(null);

        Account to =
            accountRepository.findById(toAccountId)
                             .orElse(null);

        from.setBalance(from.getBalance() - amount);

        to.setBalance(to.getBalance() + amount);

        accountRepository.save(from);
        accountRepository.save(to);
    }
}
```

---

## 1.1. Không kiểm tra null

```java
from.getBalance()
```

Nếu tài khoản không tồn tại:

```text
NullPointerException
```

Hệ thống có thể:

* Dừng đột ngột.
* Trả lỗi 500.
* Gây gián đoạn giao dịch.

---

## 1.2. Không kiểm tra số tiền âm

Ví dụ:

```text
amount = -1000000
```

Kết quả:

* Tài khoản gửi được cộng tiền.
* Tài khoản nhận bị trừ tiền.

Đây là lỗ hổng nghiệp vụ nghiêm trọng.

---

## 1.3. Không kiểm tra số dư

Ví dụ:

```text
Số dư: 500.000
Chuyển: 2.000.000
```

Kết quả:

```text
Số dư = -1.500.000
```

Ngân hàng thực tế không cho phép.

---

## 1.4. Không có Transaction

Giả sử:

```text
save(from) thành công.
save(to) bị lỗi.
```

Kết quả:

* Tiền đã bị trừ.
* Tiền chưa được cộng.

Dữ liệu mất tính nhất quán.

---

## 1.5. Không xử lý Exception

Nếu lỗi:

* Database.
* Kết nối.
* Deadlock.

Hệ thống sẽ:

```text
Internal Server Error
```

không có thông tin rõ ràng.

---

## 1.6. Không có Logging

Không thể biết:

* Ai chuyển tiền.
* Chuyển bao nhiêu.
* Thời gian nào.
* Lý do thất bại.

Khó audit và điều tra sự cố.

---

# 2. Vòng 1: Prompt cải tiến Robustness

```text
Bạn là Senior Java Developer.

Hãy cải tiến hàm transfer().

Yêu cầu:

1. Kiểm tra tài khoản gửi và nhận tồn tại.
2. Kiểm tra amount > 0.
3. Kiểm tra số dư đủ.
4. Tạo các Custom Exception:
   - AccountNotFoundException
   - InvalidAmountException
   - InsufficientBalanceException
5. Ném Exception phù hợp.
6. Chưa sử dụng Transaction.
```

---

# 3. Vòng 2: Prompt cải tiến Maintainability

```text
Tiếp tục cải tiến đoạn code trước.

Yêu cầu:

1. Sử dụng @Transactional của Spring Boot.
2. Đảm bảo tính Atomicity.
3. Tích hợp Lombok.
4. Sử dụng @Slf4j.
5. Ghi log:
   - Bắt đầu giao dịch.
   - Thành công.
   - Thất bại.
6. Tuân thủ Clean Code.
```

---

# 4. Vòng 3: Prompt Context-specific Tuning

```text
Tiếp tục cải tiến hệ thống.

Yêu cầu:

1. Trả về TransactionResult.
2. Bao gồm:
   - success
   - message
   - amount
   - fromAccount
   - toAccount
3. Viết JUnit Test.
4. Kiểm thử trường hợp:
   - Không đủ số dư.
5. Sử dụng Mockito.
```

---

# 5. Mã nguồn tối ưu

```java
@Service
@RequiredArgsConstructor
@Slf4j
public class AccountService {

    private final AccountRepository accountRepository;

    @Transactional
    public TransactionResult transfer(
            Long fromId,
            Long toId,
            double amount) {

        log.info("Transfer started: {} -> {} : {}",
                fromId, toId, amount);

        if (amount <= 0) {
            throw new InvalidAmountException(
                    "Amount must be positive");
        }

        Account from =
                accountRepository.findById(fromId)
                        .orElseThrow(() ->
                                new AccountNotFoundException(
                                        "Sender not found"));

        Account to =
                accountRepository.findById(toId)
                        .orElseThrow(() ->
                                new AccountNotFoundException(
                                        "Receiver not found"));

        if (from.getBalance() < amount) {
            throw new InsufficientBalanceException(
                    "Insufficient balance");
        }

        from.setBalance(
                from.getBalance() - amount);

        to.setBalance(
                to.getBalance() + amount);

        accountRepository.save(from);
        accountRepository.save(to);

        log.info("Transfer success");

        return new TransactionResult(
                true,
                "Transfer success",
                amount,
                fromId,
                toId);
    }
}
```

---

# 6. DTO kết quả

```java
@Data
@AllArgsConstructor
public class TransactionResult {

    private boolean success;
    private String message;
    private double amount;
    private Long fromAccount;
    private Long toAccount;
}
```

---

# 7. Custom Exception

```java
public class AccountNotFoundException
        extends RuntimeException {

    public AccountNotFoundException(
            String message) {
        super(message);
    }
}
```

```java
public class InvalidAmountException
        extends RuntimeException {

    public InvalidAmountException(
            String message) {
        super(message);
    }
}
```

```java
public class InsufficientBalanceException
        extends RuntimeException {

    public InsufficientBalanceException(
            String message) {
        super(message);
    }
}
```

---

# 8. JUnit Test

```java
@ExtendWith(MockitoExtension.class)
class AccountServiceTest {

    @Mock
    private AccountRepository accountRepository;

    @InjectMocks
    private AccountService accountService;

    @Test
    void transferFailBecauseInsufficientBalance() {

        Account from = new Account();
        from.setId(1L);
        from.setBalance(500);

        Account to = new Account();
        to.setId(2L);
        to.setBalance(1000);

        when(accountRepository.findById(1L))
                .thenReturn(Optional.of(from));

        when(accountRepository.findById(2L))
                .thenReturn(Optional.of(to));

        assertThrows(
                InsufficientBalanceException.class,
                () -> accountService.transfer(
                        1L,
                        2L,
                        1000));
    }
}
```



