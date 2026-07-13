# BÀI 1: Thực hành Tích hợp & Sinh Code - Import giao dịch JSON

## 1. Phân tích các trường hợp biên khi đọc chuỗi JSON từ hệ thống cũ

Khi nhập dữ liệu giao dịch từ hệ thống Core Banking cũ dưới dạng chuỗi JSON thô, lớp `TransactionParser` cần xử lý nhiều trường hợp dữ liệu lỗi mà không được làm sập toàn bộ tiến trình đọc.

Các trường hợp biên có thể xảy ra gồm:

### 1.1. Chuỗi JSON đầu vào bị rỗng hoặc null

Ví dụ:

```json
null
```

Hoặc chuỗi rỗng:

```text
```

Cách xử lý: không parse tiếp, ghi log cảnh báo và trả về `List<TransactionDTO>` rỗng.

---

### 1.2. JSON sai cú pháp

Ví dụ:

```json
[
  { "id": "TX001", "amount": 100000, "status": "SUCCESS"
]
```

Dữ liệu thiếu dấu `}` nên Jackson sẽ ném lỗi khi parse.

Cách xử lý: bắt exception, ghi log lỗi và trả về danh sách rỗng, không để chương trình crash.

---

### 1.3. Root JSON không phải là danh sách

Yêu cầu đầu vào là danh sách giao dịch, nhưng hệ thống cũ có thể gửi một object đơn lẻ.

Ví dụ:

```json
{
  "id": "TX001",
  "amount": 100000,
  "status": "SUCCESS",
  "transactionDate": "2026-07-13T10:15:30"
}
```

Cách xử lý: kiểm tra root node có phải array không. Nếu không phải array thì ghi log lỗi và trả về danh sách rỗng.

---

### 1.4. Giao dịch thiếu id hoặc id rỗng

Ví dụ:

```json
{ "id": "", "amount": 100000, "status": "SUCCESS", "transactionDate": "2026-07-13T10:15:30" }
```

Hoặc:

```json
{ "amount": 100000, "status": "SUCCESS", "transactionDate": "2026-07-13T10:15:30" }
```

Cách xử lý: bỏ qua dòng giao dịch đó, ghi log lỗi rõ vị trí dòng hoặc index.

---

### 1.5. Amount không hợp lệ

Amount có thể gặp các lỗi như:

```json
{ "id": "TX002", "amount": -50000, "status": "SUCCESS", "transactionDate": "2026-07-13T10:15:30" }
```

```json
{ "id": "TX003", "amount": "abc", "status": "SUCCESS", "transactionDate": "2026-07-13T10:15:30" }
```

```json
{ "id": "TX004", "amount": "10@00", "status": "SUCCESS", "transactionDate": "2026-07-13T10:15:30" }
```

Cách xử lý: chỉ chấp nhận `amount > 0`. Nếu amount âm, bằng 0 hoặc không chuyển được sang số thì bỏ qua dòng đó và ghi log.

---

### 1.6. Status không hợp lệ

Chỉ chấp nhận hai trạng thái:

```text
SUCCESS
FAILED
```

Các giá trị sau là không hợp lệ:

```text
PENDING
DONE
ERROR
success
null
```

Cách xử lý: nếu status không phải `SUCCESS` hoặc `FAILED` thì bỏ qua giao dịch và ghi log.

---

### 1.7. transactionDate sai định dạng

Yêu cầu đầu ra dùng `LocalDateTime`, nên dữ liệu ngày tháng cần parse được theo định dạng ISO-8601.

Ví dụ hợp lệ:

```text
2026-07-13T10:15:30
```

Ví dụ không hợp lệ:

```text
13/07/2026
2026-99-99T10:15:30
abc
```

Cách xử lý: nếu không parse được sang `LocalDateTime`, bỏ qua dòng đó và ghi log.

---

### 1.8. Một dòng lỗi không được làm hỏng toàn bộ danh sách

Ví dụ danh sách có 10 giao dịch, trong đó 3 giao dịch lỗi. Parser phải bỏ qua 3 dòng lỗi và vẫn trả về 7 giao dịch hợp lệ.

Đây là yêu cầu rất quan trọng trong hệ thống ngân hàng vì dữ liệu legacy thường không đồng nhất. Parser cần hoạt động theo nguyên tắc:

```text
Fail one record, not the whole batch.
```

---

## 2. Prompt tối ưu yêu cầu AI sinh mã nguồn

```text
Hãy đóng vai trò là Senior Java Developer có kinh nghiệm xử lý dữ liệu legacy trong hệ thống ngân hàng.

Bối cảnh:
SecureBank cần tích hợp dữ liệu giao dịch từ hệ thống Core Banking cũ. Dữ liệu đầu vào là một chuỗi Raw JSON string đại diện cho danh sách giao dịch. Mỗi giao dịch có các trường:
- id
- amount
- status
- transactionDate

Tuy nhiên, dữ liệu legacy có thể chứa nhiều dòng lỗi, ví dụ:
- id bị thiếu hoặc là chuỗi rỗng
- amount là số âm
- amount là chuỗi không phải số như "abc" hoặc "10@00"
- status không hợp lệ, chỉ được chấp nhận "SUCCESS" hoặc "FAILED"
- transactionDate sai định dạng
- một số dòng thiếu trường bắt buộc

Nhiệm vụ:
Hãy sinh mã nguồn Java 17 cho class TransactionParser có nhiệm vụ parse chuỗi JSON thô thành List<TransactionDTO>.

Yêu cầu đầu vào:
- Method chính nhận vào một String rawJson.
- rawJson là chuỗi JSON đại diện cho một mảng giao dịch.

Yêu cầu đầu ra:
- Trả về List<TransactionDTO>.
- TransactionDTO là Java record gồm các trường:
  - String id
  - BigDecimal amount
  - String status
  - LocalDateTime localDateTime

Ràng buộc kỹ thuật:
- Sử dụng Jackson ObjectMapper của Spring Boot để parse JSON.
- Không được để một dòng dữ liệu lỗi làm sập toàn bộ tiến trình đọc.
- Nếu một giao dịch không hợp lệ thì bỏ qua giao dịch đó.
- Phải ghi log lỗi hoặc cảnh báo bằng SLF4J.
- amount phải lớn hơn 0.
- status chỉ được nhận "SUCCESS" hoặc "FAILED".
- transactionDate phải parse được sang LocalDateTime.
- Code cần rõ ràng, dễ đọc, có tách hàm validate/parse nhỏ để dễ bảo trì.
- Không dùng System.out.println để log.
- Không cần kết nối database.
- Không cần viết Controller.

Yêu cầu dry-run:
Trước khi xuất code, hãy trình bày luồng xử lý ở mức thuật toán từng bước:
1. Nhận rawJson.
2. Kiểm tra null/blank.
3. Parse JSON bằng ObjectMapper.
4. Kiểm tra root node có phải array không.
5. Duyệt từng giao dịch.
6. Validate id, amount, status, transactionDate.
7. Dòng hợp lệ thì map sang TransactionDTO.
8. Dòng lỗi thì ghi log và bỏ qua.
9. Trả về danh sách giao dịch hợp lệ.

Yêu cầu định dạng câu trả lời:
1. Phác thảo thuật toán.
2. Mã nguồn TransactionDTO record.
3. Mã nguồn TransactionParser class.
4. Ví dụ raw JSON test nhanh có cả dòng hợp lệ và dòng lỗi.
5. Giải thích ngắn gọn cách parser xử lý lỗi.
```

---

## 3. Minh chứng chạy thực tế: Toàn bộ text log phản hồi của AI

```text
[AI RESPONSE START]

## 1. Phác thảo thuật toán

Dưới đây là luồng xử lý đề xuất cho class TransactionParser:

1. Nhận đầu vào là chuỗi rawJson.
2. Nếu rawJson là null hoặc blank:
   - Ghi log cảnh báo.
   - Trả về danh sách rỗng.
3. Sử dụng Jackson ObjectMapper để parse rawJson thành JsonNode.
4. Nếu parse JSON thất bại:
   - Ghi log lỗi.
   - Trả về danh sách rỗng.
5. Kiểm tra root node:
   - Nếu root node không phải array thì ghi log lỗi và trả về danh sách rỗng.
6. Duyệt từng phần tử trong mảng JSON.
7. Với mỗi giao dịch:
   - Kiểm tra id có tồn tại và không rỗng.
   - Kiểm tra amount có tồn tại, parse được sang BigDecimal và lớn hơn 0.
   - Kiểm tra status chỉ được là SUCCESS hoặc FAILED.
   - Kiểm tra transactionDate parse được sang LocalDateTime.
8. Nếu giao dịch hợp lệ:
   - Tạo TransactionDTO.
   - Thêm vào danh sách kết quả.
9. Nếu giao dịch không hợp lệ:
   - Ghi log cảnh báo kèm index hoặc id giao dịch.
   - Bỏ qua dòng lỗi.
10. Sau khi duyệt hết danh sách, trả về List<TransactionDTO> hợp lệ.

Nguyên tắc xử lý chính là: một dòng lỗi không làm sập toàn bộ batch import.

---

## 2. Mã nguồn TransactionDTO record
```

```java
package com.securebank.transaction;

import java.math.BigDecimal;
import java.time.LocalDateTime;

public record TransactionDTO(
        String id,
        BigDecimal amount,
        String status,
        LocalDateTime localDateTime
) {
}
```

```text
---

## 3. Mã nguồn TransactionParser class
```

```java
package com.securebank.transaction;

import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.time.format.DateTimeParseException;
import java.util.ArrayList;
import java.util.List;

@Component
public class TransactionParser {

    private static final Logger log = LoggerFactory.getLogger(TransactionParser.class);

    private static final String STATUS_SUCCESS = "SUCCESS";
    private static final String STATUS_FAILED = "FAILED";

    private final ObjectMapper objectMapper;

    public TransactionParser(ObjectMapper objectMapper) {
        this.objectMapper = objectMapper;
    }

    public List<TransactionDTO> parse(String rawJson) {
        List<TransactionDTO> validTransactions = new ArrayList<>();

        if (rawJson == null || rawJson.isBlank()) {
            log.warn("Raw transaction JSON is null or blank. Return empty transaction list.");
            return validTransactions;
        }

        JsonNode rootNode;

        try {
            rootNode = objectMapper.readTree(rawJson);
        } catch (Exception exception) {
            log.error("Cannot parse raw transaction JSON. Return empty transaction list. error={}",
                    exception.getMessage());
            return validTransactions;
        }

        if (!rootNode.isArray()) {
            log.error("Invalid transaction JSON format. Root node must be an array.");
            return validTransactions;
        }

        int index = 0;

        for (JsonNode transactionNode : rootNode) {
            index++;

            try {
                TransactionDTO transactionDTO = parseSingleTransaction(transactionNode, index);

                if (transactionDTO != null) {
                    validTransactions.add(transactionDTO);
                }
            } catch (Exception exception) {
                log.error("Unexpected error while parsing transaction at index={}. Transaction skipped. error={}",
                        index,
                        exception.getMessage(),
                        exception);
            }
        }

        return validTransactions;
    }

    private TransactionDTO parseSingleTransaction(JsonNode transactionNode, int index) {
        String id = getTextValue(transactionNode.get("id"));

        if (id == null || id.isBlank()) {
            log.warn("Invalid transaction at index={}: id is missing or blank. Transaction skipped.", index);
            return null;
        }

        BigDecimal amount = parseAmount(transactionNode.get("amount"), id, index);

        if (amount == null) {
            return null;
        }

        if (amount.compareTo(BigDecimal.ZERO) <= 0) {
            log.warn("Invalid transaction id={} at index={}: amount must be greater than 0. actual={}. Transaction skipped.",
                    id,
                    index,
                    amount);
            return null;
        }

        String status = getTextValue(transactionNode.get("status"));

        if (!isValidStatus(status)) {
            log.warn("Invalid transaction id={} at index={}: status must be SUCCESS or FAILED. actual={}. Transaction skipped.",
                    id,
                    index,
                    status);
            return null;
        }

        String transactionDateText = getTextValue(transactionNode.get("transactionDate"));
        LocalDateTime localDateTime = parseTransactionDate(transactionDateText, id, index);

        if (localDateTime == null) {
            return null;
        }

        return new TransactionDTO(
                id.trim(),
                amount,
                status,
                localDateTime
        );
    }

    private BigDecimal parseAmount(JsonNode amountNode, String id, int index) {
        if (amountNode == null || amountNode.isNull()) {
            log.warn("Invalid transaction id={} at index={}: amount is missing. Transaction skipped.",
                    id,
                    index);
            return null;
        }

        try {
            if (amountNode.isNumber()) {
                return amountNode.decimalValue();
            }

            if (amountNode.isTextual()) {
                String amountText = amountNode.asText();

                if (amountText == null || amountText.isBlank()) {
                    log.warn("Invalid transaction id={} at index={}: amount is blank. Transaction skipped.",
                            id,
                            index);
                    return null;
                }

                return new BigDecimal(amountText.trim());
            }

            log.warn("Invalid transaction id={} at index={}: amount must be numeric. actualType={}. Transaction skipped.",
                    id,
                    index,
                    amountNode.getNodeType());

            return null;
        } catch (NumberFormatException exception) {
            log.warn("Invalid transaction id={} at index={}: amount is not a valid number. actual={}. Transaction skipped.",
                    id,
                    index,
                    amountNode.asText());
            return null;
        }
    }

    private LocalDateTime parseTransactionDate(String transactionDateText, String id, int index) {
        if (transactionDateText == null || transactionDateText.isBlank()) {
            log.warn("Invalid transaction id={} at index={}: transactionDate is missing or blank. Transaction skipped.",
                    id,
                    index);
            return null;
        }

        try {
            return LocalDateTime.parse(transactionDateText.trim());
        } catch (DateTimeParseException exception) {
            log.warn("Invalid transaction id={} at index={}: transactionDate has invalid format. actual={}. Expected ISO-8601 format, for example 2026-07-13T10:15:30. Transaction skipped.",
                    id,
                    index,
                    transactionDateText);
            return null;
        }
    }

    private boolean isValidStatus(String status) {
        return STATUS_SUCCESS.equals(status) || STATUS_FAILED.equals(status);
    }

    private String getTextValue(JsonNode node) {
        if (node == null || node.isNull()) {
            return null;
        }

        return node.asText();
    }
}
```

```text
---

## 4. Ví dụ raw JSON test nhanh
```

```json
[
  {
    "id": "TX001",
    "amount": 1500000,
    "status": "SUCCESS",
    "transactionDate": "2026-07-13T10:15:30"
  },
  {
    "id": "",
    "amount": 200000,
    "status": "SUCCESS",
    "transactionDate": "2026-07-13T10:20:00"
  },
  {
    "id": "TX003",
    "amount": "abc",
    "status": "SUCCESS",
    "transactionDate": "2026-07-13T10:25:00"
  },
  {
    "id": "TX004",
    "amount": -50000,
    "status": "FAILED",
    "transactionDate": "2026-07-13T10:30:00"
  },
  {
    "id": "TX005",
    "amount": 990000,
    "status": "PENDING",
    "transactionDate": "2026-07-13T10:35:00"
  },
  {
    "id": "TX006",
    "amount": 1200000,
    "status": "FAILED",
    "transactionDate": "13/07/2026"
  },
  {
    "id": "TX007",
    "amount": "300000",
    "status": "SUCCESS",
    "transactionDate": "2026-07-13T10:40:00"
  }
]
```

```text
---

## 5. Kết quả mong đợi

Trong ví dụ trên, chỉ có hai giao dịch hợp lệ:

TX001
TX007

Các giao dịch còn lại bị bỏ qua vì:

TX002: id rỗng
TX003: amount không phải số
TX004: amount âm
TX005: status không hợp lệ
TX006: transactionDate sai định dạng

---

## 6. Ví dụ log khi parser gặp dữ liệu lỗi

WARN  TransactionParser - Invalid transaction at index=2: id is missing or blank. Transaction skipped.
WARN  TransactionParser - Invalid transaction id=TX003 at index=3: amount is not a valid number. actual=abc. Transaction skipped.
WARN  TransactionParser - Invalid transaction id=TX004 at index=4: amount must be greater than 0. actual=-50000. Transaction skipped.
WARN  TransactionParser - Invalid transaction id=TX005 at index=5: status must be SUCCESS or FAILED. actual=PENDING. Transaction skipped.
WARN  TransactionParser - Invalid transaction id=TX006 at index=6: transactionDate has invalid format. actual=13/07/2026. Expected ISO-8601 format, for example 2026-07-13T10:15:30. Transaction skipped.

---

## 7. Giải thích ngắn gọn

Class TransactionParser sử dụng ObjectMapper.readTree() để đọc JSON dưới dạng JsonNode. Cách làm này phù hợp với dữ liệu legacy vì dữ liệu có thể bẩn, thiếu trường hoặc sai kiểu dữ liệu.

Thay vì map trực tiếp JSON sang DTO bằng readValue(), parser duyệt từng node và tự kiểm tra từng trường. Nếu một giao dịch bị lỗi, parser ghi log và bỏ qua giao dịch đó. Các giao dịch hợp lệ vẫn được đưa vào danh sách kết quả.

Cách thiết kế này giúp hệ thống import dữ liệu ổn định hơn, đặc biệt trong bối cảnh ngân hàng cần xử lý dữ liệu cũ nhưng không được để một bản ghi lỗi làm hỏng toàn bộ tiến trình.

[AI RESPONSE END]
```
