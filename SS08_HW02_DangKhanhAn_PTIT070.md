# BÀI 2: Thực hành Gỡ lỗi từ Stack Trace

## 1. Nội dung Prompt gỡ lỗi do thiết kế

```text
Hãy đóng vai trò là một Java Debugger chuyên nghiệp.

[Bối cảnh]
Tôi đang chạy thử phương thức saveTransaction trong hệ thống SecureBank. Khi lưu giao dịch vào database H2, chương trình bị lỗi DataIntegrityViolationException / JdbcSQLIntegrityConstraintViolationException.

[Mã nguồn gây lỗi]
import java.sql.Connection;
import java.sql.PreparedStatement;

public class TransactionRepository {

    private Connection connection;

    public void saveTransaction(String transactionId, Long userId, double amount) throws Exception {
        // Lỗi logic: Không kiểm tra xem userId có tồn tại trong bảng Users hay không
        // Dẫn đến lỗi vi phạm khóa ngoại dưới CSDL
        String sql = "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";

        PreparedStatement ps = connection.prepareStatement(sql);
        ps.setString(1, transactionId);
        ps.setLong(2, userId);
        ps.setDouble(3, amount);
        ps.executeUpdate();
    }
}

[Stack Trace thực tế]
org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException:
Referential integrity constraint violation:
"CONSTRAINT_FOREIGN_KEY_USER: PUBLIC.TRANSACTIONS FOREIGN KEY(USER_ID) REFERENCES PUBLIC.USERS(ID) (99)";
SQL statement:
INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?) [23506-214]
at org.h2.message.DbException.getJdbcSQLException(DbException.java:502)
at TransactionRepository.saveTransaction(TransactionRepository.java:13)
at Main.main(Main.java:10)

[Yêu cầu phân tích]
1. Giải nghĩa Stack Trace bằng tiếng Việt.
2. Chỉ ra dòng code gây lỗi.
3. Chỉ ra nguyên nhân gốc rễ (Root Cause).
4. Giải thích vì sao lỗi này liên quan đến Foreign Key Constraint.

[Yêu cầu sửa code]
1. Tối ưu lại hàm saveTransaction.
2. Trước khi INSERT vào bảng transactions, kiểm tra userId có tồn tại trong bảng users hay không.
3. Nếu userId không tồn tại, ném UserNotFoundException.
4. Không để database ném lỗi constraint làm sập hệ thống.
5. Dùng try-with-resources cho PreparedStatement.
6. Kiểm tra transactionId không được null/rỗng.
7. Kiểm tra userId không được null.
8. Kiểm tra amount phải lớn hơn 0.
9. Sinh mã nguồn Java hoàn chỉnh gồm:
   - TransactionRepository đã sửa
   - UserNotFoundException
```

---

## 2. Minh chứng chạy thực tế: Log phản hồi của AI

### AI Response

```text
Phân tích Stack Trace:

Lỗi chính là JdbcSQLIntegrityConstraintViolationException. Đây là lỗi xảy ra khi câu lệnh SQL vi phạm ràng buộc toàn vẹn dữ liệu trong database.

Thông báo quan trọng là:

FOREIGN KEY(USER_ID) REFERENCES PUBLIC.USERS(ID) (99)

Điều này có nghĩa là chương trình đang cố insert một giao dịch có user_id = 99 vào bảng transactions, nhưng trong bảng users không tồn tại bản ghi nào có id = 99.

Dòng gây lỗi:

TransactionRepository.saveTransaction(TransactionRepository.java:13)

Trong mã nguồn, dòng này tương ứng với:

ps.executeUpdate();

Nguyên nhân gốc rễ:
Hàm saveTransaction nhận userId từ bên ngoài nhưng không kiểm tra userId đó có tồn tại trong bảng users hay không. Khi insert vào bảng transactions, database kiểm tra khóa ngoại user_id tham chiếu đến users.id. Vì user_id không tồn tại nên database ném lỗi Foreign Key Constraint Violation.

Cách sửa an toàn:
Trước khi insert giao dịch, cần query bảng users để kiểm tra userId có tồn tại. Nếu không tồn tại, ném UserNotFoundException với thông báo rõ ràng. Như vậy lỗi nghiệp vụ được xử lý ở tầng ứng dụng thay vì để database ném lỗi kỹ thuật.
```

---

## 3. Mã nguồn Java TransactionRepository đã sửa

```java
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

public class TransactionRepository {

    private final Connection connection;

    public TransactionRepository(Connection connection) {
        if (connection == null) {
            throw new IllegalArgumentException("Connection must not be null");
        }
        this.connection = connection;
    }

    public void saveTransaction(String transactionId, Long userId, double amount) {
        validateInput(transactionId, userId, amount);

        if (!userExists(userId)) {
            throw new UserNotFoundException("User not found with id: " + userId);
        }

        String sql = "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";

        try (PreparedStatement preparedStatement = connection.prepareStatement(sql)) {
            preparedStatement.setString(1, transactionId);
            preparedStatement.setLong(2, userId);
            preparedStatement.setDouble(3, amount);

            preparedStatement.executeUpdate();

        } catch (SQLException e) {
            throw new TransactionSaveException("Failed to save transaction", e);
        }
    }

    private void validateInput(String transactionId, Long userId, double amount) {
        if (transactionId == null || transactionId.isBlank()) {
            throw new IllegalArgumentException("Transaction id must not be null or blank");
        }

        if (userId == null) {
            throw new IllegalArgumentException("User id must not be null");
        }

        if (amount <= 0) {
            throw new IllegalArgumentException("Amount must be greater than 0");
        }
    }

    private boolean userExists(Long userId) {
        String sql = "SELECT 1 FROM users WHERE id = ?";

        try (PreparedStatement preparedStatement = connection.prepareStatement(sql)) {
            preparedStatement.setLong(1, userId);

            try (ResultSet resultSet = preparedStatement.executeQuery()) {
                return resultSet.next();
            }

        } catch (SQLException e) {
            throw new TransactionSaveException("Failed to check user existence", e);
        }
    }
}
```

---

## 4. Custom Exceptions

```java
public class UserNotFoundException extends RuntimeException {

    public UserNotFoundException(String message) {
        super(message);
    }
}
```

```java
public class TransactionSaveException extends RuntimeException {

    public TransactionSaveException(String message, Throwable cause) {
        super(message, cause);
    }
}
```

---

## 5. Kết luận

Prompt gỡ lỗi trên hiệu quả vì có đủ các thành phần quan trọng:

* Cung cấp mã nguồn gây lỗi.
* Cung cấp Stack Trace thực tế.
* Yêu cầu AI đóng vai Java Debugger.
* Yêu cầu phân tích Root Cause.
* Đưa ràng buộc sửa code rõ ràng.
* Chuyển lỗi kỹ thuật database thành lỗi nghiệp vụ `UserNotFoundException`.

Cách sửa giúp hệ thống an toàn hơn, dễ hiểu hơn và không để lỗi khóa ngoại làm sập chương trình.
