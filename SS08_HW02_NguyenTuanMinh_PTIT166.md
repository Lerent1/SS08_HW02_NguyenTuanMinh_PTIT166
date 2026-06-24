# BÀI 2: Gỡ lỗi từ Stack Trace

---

## 1. Prompt gỡ lỗi đã tối ưu

Hãy đóng vai trò là một Java Debugger chuyên nghiệp.

[Ngữ cảnh]
Tôi đang gặp lỗi khi lưu giao dịch vào cơ sở dữ liệu. Dưới đây là mã nguồn và Stack Trace thực tế:

[Mã nguồn]
```java
import java.sql.Connection;
import java.sql.PreparedStatement;

public class TransactionRepository {

    private Connection connection;

    public void saveTransaction(String transactionId, Long userId, double amount) throws Exception {

        String sql = "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";

        PreparedStatement ps = connection.prepareStatement(sql);
        ps.setString(1, transactionId);
        ps.setLong(2, userId);
        ps.setDouble(3, amount);

        ps.executeUpdate();
    }
}
```

[Stack Trace]
```
org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException: Referential integrity constraint violation: 
"CONSTRAINT_FOREIGN_KEY_USER: PUBLIC.TRANSACTIONS FOREIGN KEY(USER_ID) REFERENCES PUBLIC.USERS(ID) (99)"; 
SQL statement:
INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?) [23506-214]

at org.h2.message.DbException.getJdbcSQLException(DbException.java:502)
at TransactionRepository.saveTransaction(TransactionRepository.java:13)
at Main.main(Main.java:10)
```

[Yêu cầu]
1. Giải thích chi tiết ý nghĩa Stack Trace.
2. Xác định nguyên nhân gốc rễ (Root Cause).
3. Đề xuất cách sửa an toàn:
    - Kiểm tra userId có tồn tại trong bảng Users trước khi insert
    - Nếu không tồn tại → throw UserNotFoundException
4. Không để hệ thống crash do lỗi từ database.
5. Viết lại code Java hoàn chỉnh theo hướng clean code.

---

## 2. Minh chứng phản hồi AI

### 2.1 Giải nghĩa lỗi

- Lỗi:
  JdbcSQLIntegrityConstraintViolationException

- Ý nghĩa:
    - Vi phạm ràng buộc khóa ngoại (Foreign Key)
    - user_id trong bảng transactions không tồn tại trong bảng users

- Dòng lỗi:
  TransactionRepository.java:13
  → chính là dòng `ps.executeUpdate()`

---

### 2.2 Root Cause

- Không kiểm tra userId trước khi insert
- DB có constraint:
  transactions.user_id → users.id
- Khi userId = 99 không tồn tại → DB từ chối insert

---

### 2.3 Mã nguồn Java đã sửa

```java
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;

public class TransactionRepository {

    private Connection connection;

    public void saveTransaction(String transactionId, Long userId, double amount)
            throws Exception {

        if (!isUserExists(userId)) {
            throw new UserNotFoundException("User not found with id: " + userId);
        }

        String sql = "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";

        try (PreparedStatement ps = connection.prepareStatement(sql)) {
            ps.setString(1, transactionId);
            ps.setLong(2, userId);
            ps.setDouble(3, amount);

            ps.executeUpdate();
        }
    }

    private boolean isUserExists(Long userId) throws Exception {
        String sql = "SELECT 1 FROM users WHERE id = ?";

        try (PreparedStatement ps = connection.prepareStatement(sql)) {
            ps.setLong(1, userId);

            try (ResultSet rs = ps.executeQuery()) {
                return rs.next();
            }
        }
    }
}
```

---

### 2.4 Custom Exception

```java
public class UserNotFoundException extends Exception {
    public UserNotFoundException(String message) {
        super(message);
    }
}
```