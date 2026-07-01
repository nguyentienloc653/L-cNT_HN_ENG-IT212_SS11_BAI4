# Bài 4: Chiến Lược Sinh Dữ Liệu Giả Lập & Test Case

## 1. Mega-Prompt

```text
Đóng vai Senior Java Developer và QA Automation Engineer có nhiều kinh nghiệm phát triển hệ thống Enterprise.

Nhiệm vụ:
Tự giả định logic của phương thức login(String username, String password) dựa trên tên hàm và các kịch bản kiểm thử. Sau đó thực hiện toàn bộ các công việc dưới đây bằng MỘT lần trả lời.

Ngữ cảnh:
Hệ thống hiện chưa có Database test nên cần tạo dữ liệu giả lập để phục vụ Unit Test.

Yêu cầu:

1. Sinh bộ Mock Data định dạng JSON gồm đúng 5 user đại diện cho các trường hợp:
- Đăng nhập thành công.
- Sai mật khẩu.
- Tài khoản bị khóa.
- Username chứa chuỗi SQL Injection.
- Mật khẩu rỗng.

2. Mỗi user phải có các trường:
- username
- password
- accountLocked
- expectedResult
- description

3. Tự giả định logic của hàm login():
- Trả về true nếu username và password đúng, tài khoản không bị khóa.
- Trả về false nếu sai mật khẩu.
- Trả về false nếu tài khoản bị khóa.
- Trả về false nếu username chứa SQL Injection.
- Trả về false nếu mật khẩu rỗng.

4. Sinh mã nguồn Unit Test sử dụng:
- Java 17
- JUnit 5
- Jackson ObjectMapper để đọc file JSON
- ParameterizedTest
- MethodSource
- AssertTrue và AssertFalse

5. Không cần triển khai class UserAuthentication, chỉ giả định phương thức login() tồn tại.

Định dạng đầu ra:
1. Code block JSON chứa Mock Data.
2. Code block Java chứa toàn bộ mã nguồn JUnit 5.
Không giải thích thêm.
```

---

# 2. Mock Data (JSON)

```json
[
  {
    "username": "john",
    "password": "Password123",
    "accountLocked": false,
    "expectedResult": true,
    "description": "Thông tin đăng nhập hợp lệ"
  },
  {
    "username": "john",
    "password": "WrongPassword",
    "accountLocked": false,
    "expectedResult": false,
    "description": "Sai mật khẩu"
  },
  {
    "username": "locked_user",
    "password": "Password123",
    "accountLocked": true,
    "expectedResult": false,
    "description": "Tài khoản bị khóa"
  },
  {
    "username": "' OR '1'='1",
    "password": "Password123",
    "accountLocked": false,
    "expectedResult": false,
    "description": "Username chứa chuỗi SQL Injection"
  },
  {
    "username": "john",
    "password": "",
    "accountLocked": false,
    "expectedResult": false,
    "description": "Mật khẩu rỗng"
  }
]
```

---

# 3. Mã nguồn JUnit 5

```java
import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.MethodSource;

import java.io.File;
import java.util.List;
import java.util.stream.Stream;

import static org.junit.jupiter.api.Assertions.*;

public class UserAuthenticationTest {

    private final UserAuthentication authentication = new UserAuthentication();

    public static class UserData {
        public String username;
        public String password;
        public boolean accountLocked;
        public boolean expectedResult;
        public String description;
    }

    static Stream<UserData> loginDataProvider() throws Exception {

        ObjectMapper mapper = new ObjectMapper();

        List<UserData> users = mapper.readValue(
                new File("src/test/resources/users.json"),
                new TypeReference<List<UserData>>() {}
        );

        return users.stream();
    }

    @ParameterizedTest(name = "{0}")
    @MethodSource("loginDataProvider")
    void testLogin(UserData user) {

        boolean actualResult = authentication.login(
                user.username,
                user.password
        );

        if (user.expectedResult) {
            assertTrue(actualResult, user.description);
        } else {
            assertFalse(actualResult, user.description);
        }
    }
}
```

---

# 4. Kết luận

Mega-Prompt trên đã thực hiện đầy đủ chuỗi tác vụ chỉ bằng một lần yêu cầu AI, bao gồm:

- Áp dụng **Role**: Senior Java Developer và QA Automation Engineer.
- Xác định rõ **Task**: Sinh Mock Data và Unit Test.
- Cung cấp **Context**: Hệ thống chưa có Database test.
- Đưa ra **Constraint**: Java 17, JUnit 5, Jackson, ParameterizedTest, MethodSource và logic giả định của hàm `login()`.
- Quy định **Output Format**: Trả về đúng hai khối mã gồm JSON và Java.

Nhờ đó, AI có thể tự động tạo dữ liệu kiểm thử và mã nguồn Unit Test đầy đủ, hỗ trợ quá trình kiểm thử trước khi hợp nhất mã nguồn vào nhánh chính.