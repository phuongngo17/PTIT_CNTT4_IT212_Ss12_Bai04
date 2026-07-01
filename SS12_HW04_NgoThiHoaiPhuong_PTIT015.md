# Prompt 

**Task**:  Generate comprehensive test artifacts for the Basic Account Registration API.

1. **Test Case Specification**
   - Analyze the fields: `fullName`, `email`, `phone`, `citizenId`.
   - Produce a table (Markdown) covering:
     - **Positive Test Cases** – valid inputs.
     - **Negative Test Cases** – invalid inputs (empty, wrong format, duplicate, etc.).
     - **Boundary Test Cases** – edge cases (min/max length, extreme numeric values).
   - Include columns: `TestCaseID`, `Description`, `Input (fullName, email, phone, citizenId)`, `ExpectedResult`, `Type`.

2. **Mock Data Generation**
   - Create **50** rows of realistic Vietnamese customer data in CSV format.
   - Columns: `fullName,email,phone,citizenId`.
   - Requirements:
     - Names should be typical Vietnamese full names.
     - Emails must follow standard email pattern.
     - Phone numbers start with Vietnamese prefixes (e.g., 09, 03, 07, 08) and have 10 digits.
     - `citizenId` should be a 12‑digit numeric string.

3. **JUnit Test Code**
   - Write a JUnit‑5 test class using Spring Boot Test utilities (e.g., `@WebMvcTest`, `MockMvc`).
   - Include tests that cover the above test cases.
   - Use Mockito to mock the service layer when needed.
   - Ensure each test asserts the correct HTTP status and response body.

**Deliverables**
- `test_cases.md` – the test case table.
- `mock_customers.csv` – 50 rows of mock data.
- `AccountRegistrationControllerTest.java` – JUnit test class.

---

## Test Cases (Markdown Table)

| TestCaseID | Description | Input (fullName, email, phone, citizenId) | ExpectedResult | Type |
|------------|-------------|-------------------------------------------|----------------|------|
| TC001 | Valid registration with typical Vietnamese data | "Nguyen Van A", "nguyenvana@example.com", "0912345678", "123456789012" | 201 Created, account created | Positive |
| TC002 | Valid registration with maximum length fields (fullName 100 chars) | "{100_char_name}", "longemailaddress@example.com", "0987654321", "999999999999" | 201 Created | Positive |
| TC003 | Empty fullName | "", "test@example.com", "0911223344", "111111111111" | 400 Bad Request – fullName must not be empty | Negative |
| TC004 | Invalid email format | "Tran Thi B", "invalid-email", "0912345678", "222222222222" | 400 Bad Request – email format invalid | Negative |
| TC005 | Phone number with wrong prefix | "Le Van C", "levanc@example.com", "0512345678", "333333333333" | 400 Bad Request – phone format invalid | Negative |
| TC006 | Citizen ID not 12 digits | "Pham Thi D", "phamt@example.com", "0912345678", "12345" | 400 Bad Request – citizenId length invalid | Negative |
| TC007 | Duplicate email (already registered) | "Hoang Van E", "nguyenvana@example.com", "0912345678", "444444444444" | 409 Conflict – email already exists | Negative |
| TC008 | FullName too short (1 character) | "A", "shortname@example.com", "0912345678", "555555555555" | 400 Bad Request – fullName length invalid | Boundary |
| TC009 | Phone number too long (12 digits) | "Nguyen Van F", "longphone@example.com", "091234567890", "666666666666" | 400 Bad Request – phone length invalid | Boundary |
| TC010 | Citizen ID contains letters | "Tran Van G", "lettercid@example.com", "0912345678", "12AB56789012" | 400 Bad Request – citizenId format invalid | Boundary |

> **Note**: Replace `{100_char_name}` with a string of 100 alphabetic characters for the boundary test.

---

## Mock Customer Data (CSV)

```csv
fullName,email,phone,citizenId
Nguyen Van An,nguyenvanan@example.com,0912345678,123456789012
Tran Thi Binh,binhtran@example.com,0912345679,123456789013
Le Van Cuong,cuongle@example.com,0912345680,123456789014
Pham Thi Dung,dungpham@example.com,0912345681,123456789015
Hoang Van Giang,gianghoang@example.com,0912345682,123456789016
Vu Thi Ha,ha.vu@example.com,0912345683,123456789017
Dang Van Hieu,hieudang@example.com,0912345684,123456789018
Bui Thi Huyen,huynhbui@example.com,0912345685,123456789019
Do Van Khoa,khoado@example.com,0912345686,123456789020
Nguyen Thi Lan,lannguyen@example.com,0912345687,123456789021
Pham Van Long,longpham@example.com,0912345688,123456789022
Tran Thi Mai,maitrand@example.com,0912345689,123456789023
Le Van Nam,namle@example.com,0912345690,123456789024
Hoang Thi Oanh,oanhhoang@example.com,0912345691,123456789025
Vu Van Phuc,phucvu@example.com,0912345692,123456789026
Bui Thi Quynh,quynhbui@example.com,0912345693,123456789027
Do Van Son,sondo@example.com,0912345694,123456789028
Nguyen Thi Thuy,thuynguyen@example.com,0912345695,123456789029
Pham Van Uyen,uyenpham@example.com,0912345696,123456789030
Tran Thi Vinh,vinhtran@example.com,0912345697,123456789031
Le Van Xuan,xuanle@example.com,0912345698,123456789032
Hoang Thi Yen,yenhoang@example.com,0912345699,123456789033
Vu Van Zuc,zucvu@example.com,0912345600,123456789034
Bui Thi Anh,anhbui@example.com,0912345601,123456789035
Do Van Binh,binhdo@example.com,0912345602,123456789036
Nguyen Van Chau,chaunguyen@example.com,0912345603,123456789037
Pham Thi Dung2,dung2pham@example.com,0912345604,123456789038
Tran Van Dung,dungtran@example.com,0912345605,123456789039
Le Thi Ha Duong,duongleh@example.com,0912345606,123456789040
Hoang Van Em,emhoang@example.com,0912345607,123456789041
Vu Thi Giang,giangvu@example.com,0912345608,123456789042
Bui Van Hiep,hiepbui@example.com,0912345609,123456789043
Do Thi Hien,hien.do@example.com,0912345610,123456789044
Nguyen Van Hung,hungnguyen@example.com,0912345611,123456789045
Pham Thi Huyen,huyenvpham@example.com,0912345612,123456789046
Tran Van Khang,khangtran@example.com,0912345613,123456789047
Le Thanh Lam,lamle@example.com,0912345614,123456789048
Hoang Van Minh,minhhoang@example.com,0912345615,123456789049
Vu Thi Nga,ngavue@example.com,0912345616,123456789050
Bui Van Oanh,oanhbui@example.com,0912345617,123456789051
Do Van Phong,phongdo@example.com,0912345618,123456789052
Nguyen Thi Quynh,quynhnguyen@example.com,0912345619,123456789053
Pham Van Son,sonpham@example.com,0912345620,123456789054
Tran Thi Thao,thaotran@example.com,0912345621,123456789055
Le Van Tien,tientran@example.com,0912345622,123456789056
Hoang Thi Uyen,uyenhoang@example.com,0912345623,123456789057
Vu Van Vi,vi.vu@example.com,0912345624,123456789058
Bui Thi Xuan,xuanbui@example.com,0912345625,123456789059
Do Van Yen,yen.do@example.com,0912345626,123456789060
Nguyen Van Zuc,zucnguyen@example.com,0912345627,123456789061
Pham Thi Anh,anhpham@example.com,0912345628,123456789062
Tran Van Binh,binhtran@example.com,0912345629,123456789063
Le Thi Chi,chi.le@example.com,0912345630,123456789064
Hoang Van Dung,dunghoang@example.com,0912345631,123456789065
Vu Thi Em,emvu@example.com,0912345632,123456789066
Bui Van Giang,giangbui@example.com,0912345633,123456789067
Do Van Ha,ha.do@example.com,0912345634,123456789068
Nguyen Thi Hien,hiennguyen@example.com,0912345635,123456789069
Pham Van Hung2,hung2pham@example.com,0912345636,123456789070
Tran Thi Lam,lamtran@example.com,0912345637,123456789071
Le Van Minh2,minh2le@example.com,0912345638,123456789072
Hoang Thi Ngan,nganhoang@example.com,0912345639,123456789073
Vu Van Phuc3,phuc3vu@example.com,0912345640,123456789074
Bui Thi Quyen,quyenbui@example.com,0912345641,123456789075
Do Van Tuan,tuan.do@example.com,0912345642,123456789076
Nguyen Van Uyen2,uyen2nguyen@example.com,0912345643,123456789077
Pham Thi Vinh,vinhpham@example.com,0912345644,123456789078
Tran Van Xuan,xuantran@example.com,0912345645,123456789079
```

---

## JUnit Test Class (`AccountRegistrationControllerTest.java`)

```java
package com.example.demo.controller;

import com.example.demo.dto.AccountRegistrationRequest;
import com.example.demo.service.AccountRegistrationService;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Nested;
import org.junit.jupiter.api.Test;
import org.mockito.Mockito;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
import org.springframework.boot.test.mock.mockito.MockBean;
import org.springframework.http.MediaType;
import org.springframework.test.web.servlet.MockMvc;
import org.springframework.test.web.servlet.ResultActions;

import static org.hamcrest.Matchers.*;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.post;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

/**
 * JUnit‑5 test class cho API đăng ký tài khoản.
 * Sử dụng @WebMvcTest để tập trung vào lớp Controller, MockMvc để gửi request,
 * và Mockito để mock Service layer.
 */
@WebMvcTest(AccountRegistrationController.class)
public class AccountRegistrationControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @Autowired
    private ObjectMapper objectMapper;

    @MockBean
    private AccountRegistrationService registrationService;

    /**
     * Helper để tạo JSON payload từ DTO.
     */
    private String asJson(Object obj) throws Exception {
        return objectMapper.writeValueAsString(obj);
    }

    @Nested
    @DisplayName("Positive Test Cases")
    class PositiveTests {
        @Test
        @DisplayName("TC001 – Đăng ký hợp lệ")
        void whenValidRequest_thenCreated() throws Exception {
            // Arrange
            AccountRegistrationRequest request = new AccountRegistrationRequest(
                    "Nguyen Van A",
                    "nguyenvana@example.com",
                    "0912345678",
                    "123456789012"
            );
            // Mock service không ném ngoại lệ
            Mockito.doNothing().when(registrationService).register(request);

            // Act
            ResultActions result = mockMvc.perform(post("/api/register")
                    .contentType(MediaType.APPLICATION_JSON)
                    .content(asJson(request)));

            // Assert
            result.andExpect(status().isCreated())
                  .andExpect(jsonPath("$[?(@.message=='Account created')]").exists());
        }
    }

    @Nested
    @DisplayName("Negative Test Cases")
    class NegativeTests {
        @Test
        @DisplayName("TC003 – fullName rỗng")
        void whenEmptyFullName_thenBadRequest() throws Exception {
            AccountRegistrationRequest request = new AccountRegistrationRequest(
                    "",
                    "test@example.com",
                    "0912345678",
                    "111111111111"
            );
            ResultActions result = mockMvc.perform(post("/api/register")
                    .contentType(MediaType.APPLICATION_JSON)
                    .content(asJson(request)));
            result.andExpect(status().isBadRequest())
                  .andExpect(jsonPath("$[?(@.field=='fullName')]").exists());
        }

        @Test
        @DisplayName("TC004 – email không hợp lệ")
        void whenInvalidEmail_thenBadRequest() throws Exception {
            AccountRegistrationRequest request = new AccountRegistrationRequest(
                    "Tran Thi B",
                    "invalid-email",
                    "0912345678",
                    "222222222222"
            );
            ResultActions result = mockMvc.perform(post("/api/register")
                    .contentType(MediaType.APPLICATION_JSON)
                    .content(asJson(request)));
            result.andExpect(status().isBadRequest())
                  .andExpect(jsonPath("$[?(@.field=='email')]").exists());
        }

        @Test
        @DisplayName("TC005 – Số điện thoại không đúng đầu số")
        void whenWrongPhonePrefix_thenBadRequest() throws Exception {
            AccountRegistrationRequest request = new AccountRegistrationRequest(
                    "Le Van C",
                    "levanc@example.com",
                    "0512345678",
                    "333333333333"
            );
            ResultActions result = mockMvc.perform(post("/api/register")
                    .contentType(MediaType.APPLICATION_JSON)
                    .content(asJson(request)));
            result.andExpect(status().isBadRequest())
                  .andExpect(jsonPath("$[?(@.field=='phone')]").exists());
        }
    }

    @Nested
    @DisplayName("Boundary Test Cases")
    class BoundaryTests {
        @Test
        @DisplayName("TC008 – fullName quá ngắn (1 ký tự)")
        void whenShortFullName_thenBadRequest() throws Exception {
            AccountRegistrationRequest request = new AccountRegistrationRequest(
                    "A",
                    "shortname@example.com",
                    "0912345678",
                    "555555555555"
            );
            ResultActions result = mockMvc.perform(post("/api/register")
                    .contentType(MediaType.APPLICATION_JSON)
                    .content(asJson(request)));
            result.andExpect(status().isBadRequest())
                  .andExpect(jsonPath("$[?(@.field=='fullName')]").exists());
        }

        @Test
        @DisplayName("TC009 – phone quá dài (12 chữ số)")
        void whenPhoneTooLong_thenBadRequest() throws Exception {
            AccountRegistrationRequest request = new AccountRegistrationRequest(
                    "Nguyen Van F",
                    "longphone@example.com",
                    "091234567890",
                    "666666666666"
            );
            ResultActions result = mockMvc.perform(post("/api/register")
                    .contentType(MediaType.APPLICATION_JSON)
                    .content(asJson(request)));
            result.andExpect(status().isBadRequest())
                  .andExpect(jsonPath("$[?(@.field=='phone')]").exists());
        }
    }
}
```
