# BÀI 5: Sáng tạo

## Thiết kế workflow prompt cho module AI Product Recommendation

### 1. Phân tích & thiết kế nghiệp vụ

Yêu cầu thô của khách hàng:

```text
Tôi muốn hệ thống tự động gợi ý các sản phẩm liên quan khi người dùng đang xem một món đồ, dựa trên lịch sử mua hàng của họ.
```

Từ yêu cầu này, có thể định nghĩa module **AI Product Recommendation** như sau: khi người dùng đang xem chi tiết một sản phẩm, hệ thống sẽ lấy thông tin sản phẩm hiện tại, lịch sử mua hàng của người dùng và các dữ liệu liên quan để sinh danh sách sản phẩm gợi ý. Danh sách này cần loại bỏ sản phẩm hiện tại, sản phẩm không còn bán hoặc hết hàng, sau đó sắp xếp theo độ liên quan.

### Input

- `userId`: định danh người dùng đang xem sản phẩm. Có thể null nếu người dùng chưa đăng nhập.
- `currentProductId`: định danh sản phẩm người dùng đang xem.
- `purchaseHistory`: danh sách sản phẩm người dùng đã từng mua.
- `productCatalog`: danh sách sản phẩm đang bán.
- `maxItems`: số lượng sản phẩm gợi ý tối đa cần trả về.

### Output

Danh sách sản phẩm gợi ý, mỗi phần tử gồm:

- `productId`
- `productName`
- `price`
- `imageUrl`
- `category`
- `recommendationScore`
- `reason`: lý do gợi ý, ví dụ "Cùng danh mục", "Thường được mua cùng", "Phù hợp lịch sử mua hàng".

### Luồng xử lý nghiệp vụ

```text
User xem chi tiết sản phẩm
        |
        v
Frontend gọi API recommendation với currentProductId + user token
        |
        v
Backend xác định userId từ JWT nếu có
        |
        v
Kiểm tra sản phẩm hiện tại có tồn tại và đang active không
        |
        v
Lấy lịch sử mua hàng của user
        |
        v
Tìm sản phẩm liên quan:
    - Cùng danh mục/thương hiệu
    - Thường được mua cùng
    - Phù hợp lịch sử mua hàng
    - Sản phẩm phổ biến làm fallback
        |
        v
Lọc sản phẩm không hợp lệ:
    - Chính sản phẩm hiện tại
    - Hết hàng
    - Inactive/Deleted
        |
        v
Tính điểm liên quan và sắp xếp giảm dần
        |
        v
Trả về Top N sản phẩm gợi ý
```

### 2. Thiết kế workflow prompt đưa vào Antigravity

#### Prompt 1 - Phân tích yêu cầu thô và xác định nghiệp vụ

```text
Bạn là một Senior System Analyst trong dự án Shop AI.
Workspace hiện tại đã được Antigravity index toàn bộ mã nguồn Guai-api.

Khách hàng đưa ra yêu cầu thô:
"Tôi muốn hệ thống tự động gợi ý các sản phẩm liên quan khi người dùng đang xem một món đồ, dựa trên lịch sử mua hàng của họ."

Hãy phân tích yêu cầu này thành nghiệp vụ rõ ràng cho module AI Product Recommendation.

Yêu cầu đầu ra:
1. Mô tả ngắn mục tiêu module.
2. Xác định Input/Output.
3. Mô tả main flow bằng văn bản và sơ đồ ASCII.
4. Liệt kê các edge cases cần xử lý.
5. Liệt kê các file/class/entity/repository trong Guai-api mà Antigravity nên kiểm tra để suy ra dữ liệu liên quan.

Không viết code. Không suy đoán quá mức. Nếu chưa thấy dữ liệu trong mã nguồn, hãy ghi rõ "cần xác nhận".
```

#### Prompt 2 - Sinh module SRS hoàn chỉnh

```text
Tiếp tục đóng vai Senior System Analyst.
Dựa trên phân tích ở bước trước và ngữ cảnh mã nguồn Guai-api đã được index, hãy tạo tài liệu SRS cho module AI Product Recommendation.

Tài liệu bắt buộc gồm:
1. Use Case Description.
2. Functional Requirements.
3. Data Dictionary sơ bộ.
4. Business Rules.
5. Exception Handling.
6. Open Questions/Gaps.

Ràng buộc:
- Mỗi Functional Requirement phải có ID dạng REC-FR-xx.
- Mỗi Business Rule phải có ID dạng REC-BR-xx.
- Phải đặc tả rõ trường hợp người dùng chưa đăng nhập, không có lịch sử mua hàng, sản phẩm hiện tại không tồn tại, sản phẩm hết hàng, hoặc không đủ sản phẩm để gợi ý.
- Không được bịa tên class/API nếu không tìm thấy trong code. Nếu là đề xuất module mới, hãy đánh dấu "Proposed".
- Viết bằng tiếng Việt, theo format Markdown, đủ rõ để đưa vào tài liệu SRS.
```

#### Prompt 3 - Kiểm chứng và hoàn thiện tài liệu

```text
Bạn là QA Analyst độc lập.
Hãy rà soát tài liệu SRS module AI Product Recommendation vừa sinh.

Kiểm tra:
- Có đủ Use Case Description, Functional Requirements và Data Dictionary chưa?
- Có bỏ sót edge cases nào không?
- Các input/output đã đủ rõ để Dev thiết kế API chưa?
- Có requirement nào mơ hồ, không đo được hoặc khó test không?
- Có điểm nào cần bổ sung để Tester viết test case không?

Sau khi review, hãy đưa ra phiên bản SRS đã chỉnh sửa cuối cùng.
```

### 3. Minh chứng thực tế - Text log cuộc hội thoại

Minh chứng dưới đây là text log chạy thực nghiệm với **LLM tương đương** dựa trên workflow prompt đã thiết kế.

````markdown
## User - Prompt 1

Bạn là một Senior System Analyst trong dự án Shop AI.
Workspace hiện tại đã được Antigravity index toàn bộ mã nguồn Guai-api.

Khách hàng đưa ra yêu cầu thô:
"Tôi muốn hệ thống tự động gợi ý các sản phẩm liên quan khi người dùng đang xem một món đồ, dựa trên lịch sử mua hàng của họ."

Hãy phân tích yêu cầu này thành nghiệp vụ rõ ràng cho module AI Product Recommendation.

Yêu cầu đầu ra:
1. Mô tả ngắn mục tiêu module.
2. Xác định Input/Output.
3. Mô tả main flow bằng văn bản và sơ đồ ASCII.
4. Liệt kê các edge cases cần xử lý.
5. Liệt kê các file/class/entity/repository trong Guai-api mà Antigravity nên kiểm tra để suy ra dữ liệu liên quan.

Không viết code. Không suy đoán quá mức. Nếu chưa thấy dữ liệu trong mã nguồn, hãy ghi rõ "cần xác nhận".

## Assistant - Response 1

### 1. Mục tiêu module

Module AI Product Recommendation có nhiệm vụ trả về danh sách sản phẩm liên quan khi người dùng đang xem chi tiết một sản phẩm. Kết quả gợi ý nên dựa trên sản phẩm hiện tại, lịch sử mua hàng của người dùng và dữ liệu sản phẩm trong catalog.

### 2. Input

- userId: lấy từ JWT nếu người dùng đã đăng nhập.
- currentProductId: sản phẩm đang được xem.
- maxItems: số lượng gợi ý tối đa.
- purchaseHistory: lịch sử mua hàng của người dùng.
- productCatalog: tập sản phẩm đang active và còn bán.

### 3. Output

Danh sách RecommendationItem:
- productId
- productName
- price
- imageUrl
- categoryName
- recommendationScore
- reason

### 4. Main Flow

1. Người dùng mở trang chi tiết sản phẩm.
2. Frontend gọi API gợi ý sản phẩm, truyền currentProductId.
3. Backend lấy userId từ JWT nếu có.
4. Backend kiểm tra sản phẩm hiện tại có tồn tại và active không.
5. Backend lấy lịch sử mua hàng của user nếu user đã đăng nhập.
6. Backend tìm sản phẩm liên quan theo các tín hiệu:
   - cùng category;
   - cùng brand;
   - thường được mua cùng;
   - phù hợp với category từng mua;
   - sản phẩm phổ biến làm fallback.
7. Backend lọc bỏ sản phẩm hiện tại, sản phẩm inactive, sản phẩm hết hàng.
8. Backend tính điểm, sắp xếp giảm dần và trả về top N.

### 5. Sơ đồ ASCII

User xem Product Detail
        |
        v
GET /recommendations?productId=...
        |
        v
Validate currentProductId
        |
        v
Get userId from JWT if available
        |
        v
Load purchase history
        |
        v
Find related candidates
        |
        v
Filter invalid products
        |
        v
Score + rank
        |
        v
Return recommendation list

### 6. Edge Cases

- Người dùng chưa đăng nhập: dùng fallback theo sản phẩm hiện tại và sản phẩm phổ biến.
- Người dùng đã đăng nhập nhưng chưa có lịch sử mua hàng: dùng cùng category/brand và phổ biến.
- currentProductId không tồn tại: trả lỗi 404 hoặc danh sách rỗng tùy quyết định nghiệp vụ.
- Sản phẩm hiện tại inactive/deleted: không trả gợi ý.
- Không đủ sản phẩm liên quan: trả ít hơn maxItems hoặc bổ sung sản phẩm phổ biến.
- Sản phẩm hết hàng: không đưa vào danh sách gợi ý.
- Lịch sử mua hàng quá lớn: cần giới hạn số bản ghi hoặc tối ưu truy vấn.

### 7. Thành phần mã nguồn nên kiểm tra trong Guai-api

- ProductController: endpoint chi tiết sản phẩm và danh sách sản phẩm.
- ProductService: logic lấy sản phẩm, lọc/sắp xếp.
- ProductRepository: query sản phẩm theo category, status, brand.
- OrderRepository hoặc OrderItemRepository: lịch sử mua hàng.
- User/UserRepository: xác định user hiện tại.
- JWT Security Filter: lấy userId từ token.
- Product entity: các field productId, category, price, stock, status.
- Order/OrderItem entity: dữ liệu sản phẩm đã mua.

## User - Prompt 2

Tiếp tục đóng vai Senior System Analyst.
Dựa trên phân tích ở bước trước và ngữ cảnh mã nguồn Guai-api đã được index, hãy tạo tài liệu SRS cho module AI Product Recommendation.

Tài liệu bắt buộc gồm:
1. Use Case Description.
2. Functional Requirements.
3. Data Dictionary sơ bộ.
4. Business Rules.
5. Exception Handling.
6. Open Questions/Gaps.

Ràng buộc:
- Mỗi Functional Requirement phải có ID dạng REC-FR-xx.
- Mỗi Business Rule phải có ID dạng REC-BR-xx.
- Phải đặc tả rõ trường hợp người dùng chưa đăng nhập, không có lịch sử mua hàng, sản phẩm hiện tại không tồn tại, sản phẩm hết hàng, hoặc không đủ sản phẩm để gợi ý.
- Không được bịa tên class/API nếu không tìm thấy trong code. Nếu là đề xuất module mới, hãy đánh dấu "Proposed".
- Viết bằng tiếng Việt, theo format Markdown, đủ rõ để đưa vào tài liệu SRS.

## Assistant - Response 2

# SRS Module - AI Product Recommendation

## 1. Use Case Description

### Use Case ID

UC-REC-01

### Use Case Name

Gợi ý sản phẩm liên quan khi người dùng xem chi tiết sản phẩm.

### Actor

- Primary Actor: Người dùng mua hàng.
- Supporting Actor: Recommendation Service, Product Service, Order Service.

### Goal

Hệ thống hiển thị danh sách sản phẩm liên quan với sản phẩm hiện tại, ưu tiên các sản phẩm phù hợp với lịch sử mua hàng của người dùng.

### Pre-conditions

- Sản phẩm hiện tại tồn tại trong catalog.
- Hệ thống có dữ liệu sản phẩm active.
- Nếu người dùng đã đăng nhập, JWT hợp lệ để xác định userId.

### Trigger

Người dùng mở trang chi tiết một sản phẩm.

### Main Flow

1. Frontend gửi request lấy gợi ý với currentProductId.
2. Backend kiểm tra currentProductId.
3. Backend xác định userId từ JWT nếu request có token hợp lệ.
4. Backend lấy thông tin sản phẩm hiện tại.
5. Backend lấy lịch sử mua hàng nếu user đã đăng nhập.
6. Backend xây dựng danh sách ứng viên từ sản phẩm cùng category, cùng brand, sản phẩm thường mua cùng và sản phẩm phổ biến.
7. Backend lọc bỏ sản phẩm không hợp lệ.
8. Backend tính điểm liên quan.
9. Backend trả về danh sách gợi ý tối đa theo maxItems.

### Alternative Flow

- Người dùng chưa đăng nhập: hệ thống bỏ qua lịch sử mua hàng và dùng sản phẩm cùng category/brand hoặc sản phẩm phổ biến.
- Người dùng chưa có lịch sử mua hàng: hệ thống dùng sản phẩm liên quan tới sản phẩm hiện tại và sản phẩm phổ biến.
- Không đủ sản phẩm liên quan: hệ thống trả về số lượng ít hơn maxItems hoặc bổ sung sản phẩm phổ biến.

### Post-conditions

- Người dùng nhận được danh sách sản phẩm gợi ý.
- Không có sản phẩm inactive, deleted hoặc out-of-stock trong kết quả.

## 2. Functional Requirements

| ID | Requirement | Priority | Notes |
|---|---|---|---|
| REC-FR-01 | Hệ thống phải cung cấp API lấy danh sách sản phẩm gợi ý theo currentProductId. | Must | Proposed endpoint: GET /api/v1/products/{productId}/recommendations |
| REC-FR-02 | Hệ thống phải kiểm tra sản phẩm hiện tại có tồn tại trước khi sinh gợi ý. | Must | Nếu không tồn tại, xử lý theo Exception EX-REC-01. |
| REC-FR-03 | Hệ thống phải xác định userId từ JWT nếu người dùng đã đăng nhập. | Must | Nếu không có JWT, xử lý theo guest mode. |
| REC-FR-04 | Hệ thống phải lấy lịch sử mua hàng của người dùng để cá nhân hóa gợi ý. | Should | Chỉ áp dụng với user đã đăng nhập. |
| REC-FR-05 | Hệ thống phải hỗ trợ fallback recommendation nếu người dùng không có lịch sử mua hàng. | Must | Dựa vào category, brand hoặc sản phẩm phổ biến. |
| REC-FR-06 | Hệ thống phải loại bỏ sản phẩm hiện tại khỏi danh sách gợi ý. | Must | Tránh gợi ý lại chính sản phẩm đang xem. |
| REC-FR-07 | Hệ thống phải loại bỏ sản phẩm inactive, deleted hoặc hết hàng. | Must | Đảm bảo người dùng chỉ thấy sản phẩm có thể mua. |
| REC-FR-08 | Hệ thống phải giới hạn số lượng sản phẩm trả về theo maxItems. | Must | Nếu maxItems không truyền, dùng giá trị mặc định. |
| REC-FR-09 | Hệ thống phải trả về lý do gợi ý ở mức ngắn gọn. | Should | Ví dụ: "Cùng danh mục", "Phù hợp lịch sử mua hàng". |
| REC-FR-10 | Hệ thống phải sắp xếp sản phẩm theo recommendationScore giảm dần. | Must | Điểm càng cao càng liên quan. |

## 3. Data Dictionary sơ bộ

| Field | Type | Description | Required |
|---|---|---|---|
| userId | Long | Định danh người dùng, lấy từ JWT nếu có. | No |
| currentProductId | Long | Định danh sản phẩm đang được xem. | Yes |
| maxItems | Integer | Số lượng gợi ý tối đa. | No |
| productId | Long | Định danh sản phẩm gợi ý. | Yes |
| productName | String | Tên sản phẩm gợi ý. | Yes |
| price | Decimal | Giá sản phẩm. | Yes |
| imageUrl | String | Ảnh đại diện sản phẩm. | No |
| categoryName | String | Tên danh mục sản phẩm. | No |
| recommendationScore | Decimal | Điểm liên quan của sản phẩm gợi ý. | Yes |
| reason | String | Lý do sản phẩm được gợi ý. | No |
| stockQuantity | Integer | Số lượng tồn kho. | Yes |
| status | String | Trạng thái sản phẩm: ACTIVE, INACTIVE, DELETED. | Yes |

## 4. Business Rules

| ID | Rule | Description |
|---|---|---|
| REC-BR-01 | Không gợi ý sản phẩm hiện tại | currentProductId phải bị loại khỏi danh sách kết quả. |
| REC-BR-02 | Chỉ gợi ý sản phẩm đang bán | Sản phẩm inactive, deleted hoặc out-of-stock không được xuất hiện. |
| REC-BR-03 | Ưu tiên cá nhân hóa | Nếu có lịch sử mua hàng, hệ thống ưu tiên sản phẩm cùng category/brand với lịch sử đó. |
| REC-BR-04 | Fallback khi thiếu dữ liệu | Nếu không có lịch sử mua hàng, hệ thống dùng sản phẩm liên quan tới sản phẩm hiện tại hoặc sản phẩm phổ biến. |
| REC-BR-05 | Giới hạn số lượng trả về | Tổng số sản phẩm trả về không vượt quá maxItems. |
| REC-BR-06 | Không yêu cầu đăng nhập bắt buộc | Guest vẫn có thể nhận gợi ý không cá nhân hóa. |

## 5. Exception Handling

| ID | Case | Expected Behavior |
|---|---|---|
| EX-REC-01 | currentProductId không tồn tại | Trả HTTP 404 hoặc response rỗng tùy chuẩn API hiện tại. Cần xác nhận với BA. |
| EX-REC-02 | Người dùng chưa đăng nhập | Trả gợi ý fallback, không trả lỗi 401. |
| EX-REC-03 | User không có lịch sử mua hàng | Dùng fallback theo category/brand/popular products. |
| EX-REC-04 | Không đủ sản phẩm gợi ý | Trả ít hơn maxItems, không coi là lỗi hệ thống. |
| EX-REC-05 | Sản phẩm hiện tại inactive/deleted | Không sinh gợi ý hoặc trả lỗi nghiệp vụ. Cần xác nhận. |

## 6. Open Questions / Gaps

- Dự án hiện có bảng lưu hành vi xem sản phẩm không, hay chỉ có lịch sử mua hàng?
- Có field stock/status trong Product entity không?
- Có cần loại bỏ sản phẩm người dùng đã mua trước đó không?
- Có cần recommendation theo thời gian thực hay có thể cache?
- Có cần dùng AI model thật hay chỉ rule-based recommendation ở giai đoạn đầu?

## User - Prompt 3

Bạn là QA Analyst độc lập.
Hãy rà soát tài liệu SRS module AI Product Recommendation vừa sinh.

Kiểm tra:
- Có đủ Use Case Description, Functional Requirements và Data Dictionary chưa?
- Có bỏ sót edge cases nào không?
- Các input/output đã đủ rõ để Dev thiết kế API chưa?
- Có requirement nào mơ hồ, không đo được hoặc khó test không?
- Có điểm nào cần bổ sung để Tester viết test case không?

Sau khi review, hãy đưa ra phiên bản SRS đã chỉnh sửa cuối cùng.

## Assistant - Response 3

### Kết quả review

Tài liệu đã có đủ Use Case Description, Functional Requirements và Data Dictionary. Tuy nhiên cần làm rõ thêm các điểm sau:

1. Cần tách rõ input của API request và output response.
2. Cần bổ sung validate maxItems để tránh client yêu cầu quá nhiều dữ liệu.
3. Cần làm rõ chiến lược fallback khi không đủ sản phẩm gợi ý.
4. Cần thêm tiêu chí test được cho recommendationScore.
5. Cần bổ sung rule không trả về sản phẩm hết hàng.

# SRS Module - AI Product Recommendation - Final

## 1. Use Case Description

### Use Case ID

UC-REC-01

### Use Case Name

Hiển thị sản phẩm gợi ý liên quan trên trang chi tiết sản phẩm.

### Actor

- Guest User
- Authenticated User
- Recommendation Service
- Product Service
- Order/Purchase History Service

### Goal

Khi người dùng xem một sản phẩm, hệ thống trả về danh sách sản phẩm liên quan nhằm tăng khả năng khám phá và mua thêm sản phẩm.

### Pre-conditions

- currentProductId được gửi từ frontend.
- Product catalog có dữ liệu sản phẩm.
- Nếu người dùng đăng nhập, JWT hợp lệ để xác định userId.

### Main Flow

1. Frontend gọi API gợi ý sản phẩm.
2. Backend validate currentProductId và maxItems.
3. Backend lấy thông tin sản phẩm hiện tại.
4. Backend xác định userId từ JWT nếu có.
5. Backend lấy lịch sử mua hàng của user nếu userId tồn tại.
6. Backend tạo danh sách ứng viên theo category, brand, lịch sử mua hàng và sản phẩm phổ biến.
7. Backend lọc bỏ sản phẩm hiện tại, sản phẩm inactive/deleted/out-of-stock.
8. Backend tính recommendationScore.
9. Backend sắp xếp giảm dần theo score.
10. Backend trả về tối đa maxItems sản phẩm.

## 2. API Input/Output

### Proposed API

GET /api/v1/products/{productId}/recommendations?maxItems=10

### Request Input

| Field | Source | Type | Required | Rule |
|---|---|---|---|---|
| productId | Path variable | Long | Yes | Phải tồn tại trong Product catalog. |
| maxItems | Query param | Integer | No | Mặc định 10, tối đa 20. |
| Authorization | Header | String | No | Nếu có JWT hợp lệ thì cá nhân hóa theo user. |

### Response Output

| Field | Type | Description |
|---|---|---|
| productId | Long | ID sản phẩm gợi ý. |
| productName | String | Tên sản phẩm. |
| price | Decimal | Giá bán hiện tại. |
| imageUrl | String | Ảnh đại diện. |
| categoryName | String | Danh mục sản phẩm. |
| recommendationScore | Decimal | Điểm liên quan, giá trị từ 0.0 đến 1.0. |
| reason | String | Lý do gợi ý. |

## 3. Functional Requirements

| ID | Requirement | Priority | Acceptance Criteria |
|---|---|---|---|
| REC-FR-01 | Hệ thống phải cung cấp API lấy sản phẩm gợi ý theo productId. | Must | Gọi API với productId hợp lệ trả về danh sách recommendation. |
| REC-FR-02 | Hệ thống phải validate productId trước khi xử lý. | Must | productId không tồn tại trả 404 hoặc error response chuẩn. |
| REC-FR-03 | Hệ thống phải hỗ trợ cả guest và user đã đăng nhập. | Must | Không có JWT vẫn nhận gợi ý fallback. |
| REC-FR-04 | Hệ thống phải dùng lịch sử mua hàng để cá nhân hóa nếu user đã đăng nhập. | Should | User có lịch sử mua hàng nhận kết quả ưu tiên theo lịch sử. |
| REC-FR-05 | Hệ thống phải có fallback khi không có lịch sử mua hàng. | Must | Kết quả dựa trên category/brand/popular products. |
| REC-FR-06 | Hệ thống phải loại bỏ sản phẩm hiện tại khỏi kết quả. | Must | Response không chứa productId đang xem. |
| REC-FR-07 | Hệ thống phải loại bỏ sản phẩm inactive, deleted hoặc out-of-stock. | Must | Response chỉ chứa sản phẩm có thể mua. |
| REC-FR-08 | Hệ thống phải giới hạn maxItems. | Must | maxItems mặc định 10, tối đa 20. |
| REC-FR-09 | Hệ thống phải trả recommendationScore trong khoảng 0.0 đến 1.0. | Should | Score ngoài khoảng này bị xem là lỗi. |
| REC-FR-10 | Hệ thống phải sắp xếp kết quả theo score giảm dần. | Must | Phần tử đầu có score cao nhất. |

## 4. Business Rules

| ID | Rule | Description |
|---|---|---|
| REC-BR-01 | Product hiện tại không được tự gợi ý chính nó. | Loại bỏ currentProductId khỏi response. |
| REC-BR-02 | Chỉ gợi ý sản phẩm có thể mua. | Không trả sản phẩm inactive, deleted hoặc hết hàng. |
| REC-BR-03 | Guest user được nhận recommendation fallback. | Không yêu cầu đăng nhập bắt buộc. |
| REC-BR-04 | User có lịch sử mua hàng được cá nhân hóa. | Ưu tiên category/brand/sản phẩm liên quan đến lịch sử mua. |
| REC-BR-05 | maxItems phải được giới hạn. | Nếu maxItems > 20, hệ thống chỉ trả tối đa 20 hoặc trả lỗi validation. |
| REC-BR-06 | Không đủ sản phẩm không phải lỗi hệ thống. | Có thể trả ít hơn maxItems. |

## 5. Data Dictionary

| Field | Type | Description | Required |
|---|---|---|---|
| productId | Long | Sản phẩm đang được xem hoặc sản phẩm gợi ý. | Yes |
| userId | Long | Người dùng đã đăng nhập, lấy từ JWT. | No |
| maxItems | Integer | Số lượng sản phẩm gợi ý tối đa. | No |
| recommendationScore | Decimal | Điểm liên quan từ 0.0 đến 1.0. | Yes |
| reason | String | Lý do gợi ý hiển thị cho frontend. | No |
| stockQuantity | Integer | Số lượng tồn kho dùng để lọc sản phẩm hết hàng. | Yes |
| productStatus | String | Trạng thái ACTIVE/INACTIVE/DELETED. | Yes |

## 6. Exception Handling

| ID | Exception | Expected Behavior |
|---|---|---|
| EX-REC-01 | productId không tồn tại | Trả 404 Product not found. |
| EX-REC-02 | maxItems không hợp lệ | Dùng default hoặc trả 400 tùy chuẩn API. |
| EX-REC-03 | Người dùng chưa đăng nhập | Trả fallback recommendation. |
| EX-REC-04 | Không có lịch sử mua hàng | Trả fallback recommendation. |
| EX-REC-05 | Không đủ sản phẩm gợi ý | Trả danh sách ít hơn maxItems. |
| EX-REC-06 | Product hiện tại inactive/deleted | Trả 404 hoặc business error, cần xác nhận. |

## 7. Open Questions

- Có cần lưu log impression/click của recommendation không?
- Có dùng AI model thật ở giai đoạn đầu hay rule-based trước?
- Có cần cache danh sách recommendation không?
- Có cần loại bỏ sản phẩm user đã mua rồi không?
- Chuẩn error response hiện tại của Guai-api là gì?
````

### 4. Kết luận

Workflow trên thể hiện cách biến một yêu cầu nói miệng rất thô thành tài liệu SRS có cấu trúc. Thay vì yêu cầu AI viết ngay tài liệu cuối cùng, quy trình chia thành các bước: phân tích nghiệp vụ, sinh SRS, rồi QA review để làm rõ input/output, business rules và edge cases. Cách làm này giúp giảm rủi ro tài liệu mơ hồ và tạo đầu ra đủ rõ cho Dev, Tester và BA sử dụng.
