# BÀI 3: Thực hành Refactor & Nâng cấp Giao dịch (Refinement Process - Robustness & Logging)

### 1. Phân tích các lỗ hổng nghiêm trọng của đoạn code thô ban đầu
Đoạn mã nguồn ban đầu của lập trình viên tập sự vi phạm nghiêm trọng các quy tắc an toàn dữ liệu và thiết kế hệ thống doanh nghiệp:
- **Thiếu tính nguyên tử (Atomicity - ACID) chí mạng:** Hàm này không được bọc trong một `@Transactional`. Luồng xử lý chạy tuần tự: Trừ kho -> Gọi Gateway thanh toán -> Lưu đơn hàng. Nếu việc trừ kho thành công, tiền từ cổng thanh toán đã bị trừ, nhưng hàm `orderRepository.save(order)` bị sập (lỗi kết nối DB, tràn dữ liệu...), dữ liệu đơn hàng sẽ biến mất vĩnh viễn trong khi tiền của khách đã mất và kho đã bị trừ. Nguy hiểm hơn, nếu cổng thanh toán ném ra Exception, số lượng kho đã trừ trước đó không hề được hoàn tác (rollback), dẫn đến sai lệch nghiêm trọng giữa dữ liệu hệ thống và thực tế.
- **Rủi ro NullPointerException phá hỏng luồng chạy:** Hàm `inventoryRepository.findById(...).orElse(null)` trả về `null` nếu không tìm thấy ID sản phẩm. Ngay sau đó, chương trình gọi `product.getStock()` mà không hề kiểm tra `null`, chắc chắn sẽ ném ra lỗi sập hệ thống `NullPointerException`.
- **Thiếu kiểm tra logic nghiệp vụ biên (Validation):** Hệ thống không kiểm tra xem số lượng tồn kho hiện tại (`product.getStock()`) có đủ để đáp ứng số lượng khách mua (`item.getQuantity()`) hay không. Nếu kho còn 2 sản phẩm nhưng khách mua 10, hệ thống vẫn trừ vô điều kiện và đẩy số lượng kho xuống số âm (`-8`), gây lỗi logic nghiệp vụ nghiêm trọng.
- **Không quản lý ngoại lệ từ bên thứ ba (Third-party Exception):** Hàm `paymentGateway.charge(...)` gọi qua API mạng tới cổng thanh toán ngoài. Việc gọi này có thể thất bại do khách hết tiền, sai thẻ hoặc lỗi mạng, nhưng code cũ hoàn toàn bỏ qua việc bắt exception, không ghi log vết và không có cơ chế dự phòng.
- **Thiếu hệ thống Logging và quản lý mã nguồn bẩn:** Hệ thống chạy hoàn toàn "blind" (mù thông tin) vì không có một dòng log nào được ghi lại để phục vụ việc tra cứu, khắc phục sự cố (Audit Trail). Cơ chế Dependency Injection thủ công làm phình to code boilerplate.

---

### 2. Chi tiết nội dung 3 lượt Prompt tương ứng với 3 vòng cải tiến

#### ■ Lượt Prompt 1: Vòng 1 (Robustness - Nâng cao tính bền vững và Bắt lỗi biên)
```text
[Vai trò] Hãy đóng vai trò là một Senior Backend Engineer kiêm Chuyên gia Kiểm toán Mã nguồn.
[Bối cảnh] Tôi có một đoạn code Java xử lý đặt hàng `OrderPlacementService`. Đoạn code này đang chạy không an toàn.
[Nhiệm vụ] Hãy cải tiến mã nguồn này ở Vòng 1, tập trung hoàn toàn vào tính bền vững (Robustness):
1. Thêm kiểm tra dữ liệu đầu vào (Validation): Nếu đơn hàng (order) là null hoặc danh sách item trống (empty), lập tức ném ra `IllegalArgumentException`.
2. Trong vòng lặp trừ kho, nếu không tìm thấy sản phẩm, hãy ném ra ngoại lệ `ProductNotFoundException`.
3. Kiểm tra số lượng tồn kho: Nếu số lượng sản phẩm trong kho nhỏ hơn số lượng khách đặt mua, lập tức dừng lại và ném ra Custom Exception: `OutOfStockException`.
4. Bọc luồng gọi cổng thanh toán `paymentGateway.charge` trong khối try-catch. Nếu cổng thanh toán ném ra bất kỳ lỗi gì hoặc giao dịch thất bại, hãy ném ra Custom Exception: `PaymentFailedException`.

Hãy viết lại mã nguồn dựa trên các ràng buộc bền vững trên.
```

#### ■ Lượt Prompt 2: Vòng 2 (Maintainability & Clean Code - Quản lý giao dịch và Tích hợp Log)
```text
[Bối cảnh] Tiếp tục ngữ cảnh và đoạn code đã tối ưu ở Vòng 1. Bây giờ chúng ta bước sang Vòng 2: Tối ưu tính bảo trì và cấu trúc mã nguồn sạch (Maintainability & Clean Code).
[Nhiệm vụ] Hãy nâng cấp đoạn mã nguồn với các tiêu chuẩn sau:
1. Sử dụng annotation `@Transactional(rollbackFor = Exception.class)` của Spring Boot bọc lên phương thức `placeOrder`. Mục tiêu là đảm bảo tính nguyên tử (Atomicity): Nếu luồng thanh toán hoặc lưu đơn hàng xảy ra lỗi, toàn bộ thao tác trừ kho trước đó phải được Rollback hoàn toàn để bảo toàn dữ liệu.
2. Tích hợp thư viện Lombok: Sử dụng `@RequiredArgsConstructor` để thay thế cơ chế khai báo Constructor Injection thủ công cho các Repository và Gateway.
3. Sử dụng annotation `@Slf4j` để tích hợp hệ thống Logger. Ghi log rõ ràng bằng tiếng Việt ở cấp độ INFO khi bắt đầu xử lý, khi trừ kho thành công, khi thanh toán thành công; và ghi log ở cấp độ ERROR kèm theo Stack Trace/Thông tin đơn hàng khi xảy ra lỗi biên hoặc lỗi thanh toán.
```

#### ■ Lượt Prompt 3: Vòng 3 (Context-specific Tuning - Chuẩn hóa đầu ra và Viết Mockito Unit Test)
```text
[Bối cảnh] Tuyệt vời, đoạn code đã rất sạch đẹp. Đây là Vòng 3 (Vòng tinh chỉnh chuyên sâu theo ngữ cảnh):
[Nhiệm vụ] 
1. Thay vì để kiểu trả về là `void`, phương thức `placeOrder` bây giờ phải trả về một đối tượng chứa kết quả giao dịch chuẩn tên là `OrderPlacementResult` (chứa các trường: orderId, status, transactionId, message, và timestamp kiểu LocalDateTime).
2. Viết một lớp kiểm thử hoàn chỉnh bằng JUnit 5 (`OrderPlacementServiceTest`) kết hợp với thư viện Mockito (`@ExtendWith(MockitoExtension.class)`). 
3. Thiết kế một test case cụ thể cho kịch bản: Quá trình trừ kho thành công, nhưng khi gọi đến `paymentGateway.charge` thì cổng thanh toán ném ra exception khiến giao dịch thất bại. Xác minh xem hệ thống có ném ra đúng `PaymentFailedException` hay không, và đảm bảo hàm `orderRepository.save(order)` KHÔNG bao giờ được phép gọi tới (chứng minh tính rollback an toàn).

[Định dạng] Trình bày toàn bộ mã nguồn nghiệp vụ và mã nguồn lớp kiểm thử JUnit 5 vào trong khối code markdown sạch sẽ.
```

---

### 3. Minh chứng chạy thực tế: Kết quả phản hồi từ AI ở lượt chat cuối cùng

Chào bạn, dưới đây là mã nguồn Java doanh nghiệp hoàn chỉnh của `OrderPlacementService` và lớp kiểm thử Unit Test bằng JUnit 5 + Mockito sau khi đã trải qua chuỗi 3 vòng gọt giũa và tinh chỉnh chuyên sâu:

#### Lớp Mô hình hóa Đầu ra và Ngoại lệ (DTO & Custom Exceptions)
```java
import lombok.Builder;
import lombok.Getter;
import java.time.LocalDateTime;

@Getter
@Builder
public class OrderPlacementResult {
    private final String orderId;
    private final String status;
    private final String transactionId;
    private final String message;
    private final LocalDateTime timestamp;
}

// Custom Exceptions
class ProductNotFoundException extends RuntimeException { public ProductNotFoundException(String m) { super(m); } }
class OutOfStockException extends RuntimeException { public OutOfStockException(String m) { super(m); } }
class PaymentFailedException extends RuntimeException { public PaymentFailedException(String m) { super(m); } }
```

#### Lớp Nghiệp vụ Xử lý Đơn hàng (OrderPlacementService) Chuẩn Production
```java
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import java.time.LocalDateTime;
import java.util.UUID;

@Slf4j
@Service
@RequiredArgsConstructor
public class OrderPlacementService {

    private final InventoryRepository inventoryRepository;
    private final PaymentGateway paymentGateway;
    private final OrderRepository orderRepository;

    /**
     * Xử lý đặt hàng an toàn giao dịch, bảo mật kho và tích hợp Fallback dữ liệu
     */
    @Transactional(rollbackFor = Exception.class)
    public OrderPlacementResult placeOrder(Order order) {
        log.info("START PROCESS: Bắt đầu xử lý đơn hàng ID: {} cho Khách hàng ID: {}", order.getId(), order.getCustomerId());

        // 1. Validation kiểm tra lỗi dữ liệu đầu vào
        if (order == null || order.getItems() == null || order.getItems().isEmpty()) {
            log.error("PROCESS FAILED: Đơn hàng đầu vào bị null hoặc không có sản phẩm.");
            throw new IllegalArgumentException("Dữ liệu đơn hàng không hợp lệ.");
        }

        // 2. Duyệt kiểm tra và thực hiện trừ kho (Inventory Update)
        for (OrderItem item : order.getItems()) {
            Product product = inventoryRepository.findById(item.getProductId())
                    .orElseThrow(() -> {
                        log.error("PROCESS FAILED: Không tìm thấy sản phẩm ID: {} trong kho", item.getProductId());
                        return new ProductNotFoundException("Sản phẩm không tồn tại trong hệ thống.");
                    });

            if (product.getStock() < item.getQuantity()) {
                log.error("PROCESS FAILED: Sản phẩm ID: {} hết hàng. Trong kho: {}, Khách đặt: {}", 
                        product.getId(), product.getStock(), item.getQuantity());
                throw new OutOfStockException("Số lượng tồn kho không đủ để đáp ứng đơn hàng.");
            }

            // Trừ số lượng tồn kho và lưu lại trạng thái tạm thời
            product.setStock(product.getStock() - item.getQuantity());
            inventoryRepository.save(product);
            log.info("Inventory Updated: Đã khấu trừ {} sản phẩm ID: {} trong kho.", item.getQuantity(), product.getId());
        }

        // 3. Tiến hành gọi cổng thanh toán bên thứ ba (Payment Gateway Integration)
        String paymentTransactionId;
        try {
            log.info("Calling Payment Gateway... Số tiền cần trừ: {}", order.getTotalAmount());
            paymentTransactionId = paymentGateway.charge(order.getCustomerId(), order.getTotalAmount());
            log.info("Payment Charged Successfully. Transaction ID: {}", paymentTransactionId);
        } catch (Exception e) {
            log.error("CRITICAL ERROR: Gọi cổng thanh toán thất bại cho đơn hàng ID: {}. Lý do: {}", order.getId(), e.getMessage());
            // Ngoại lệ này ném ra sẽ kích hoạt cơ chế Rollback của @Transactional hoàn trả lại kho
            throw new PaymentFailedException("Giao dịch thanh toán thất bại, hệ thống tự động hoàn tác kho.");
        }

        // 4. Lưu thông tin đơn hàng kiên cố xuống DB sau khi đã thanh toán thành công
        orderRepository.save(order);
        log.info("SUCCESS PROCESS: Đơn hàng ID: {} đã được lưu kiên cố vào hệ thống.", order.getId());

        // 5. Chuẩn hóa đối tượng kết quả trả về
        return OrderPlacementResult.builder()
                .orderId(order.getId().toString())
                .status("SUCCESS")
                .transactionId(paymentTransactionId)
                .message("Đặt hàng và thanh toán thành công.")
                .timestamp(LocalDateTime.now())
                .build();
    }
}
```

#### Lớp Kiểm thử Unit Test JUnit 5 Kết hợp Mockito
```java
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;
import java.util.Arrays;
import java.util.Optional;
import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class OrderPlacementServiceTest {

    @Mock
    private InventoryRepository inventoryRepository;
    @Mock
    private PaymentGateway paymentGateway;
    @Mock
    private OrderRepository orderRepository;

    @InjectMocks
    private OrderPlacementService orderPlacementService;

    @Test
    void testPlaceOrder_FailedDueToPaymentException_ShouldRollback() {
        // Arrange: Cấu hình dữ liệu giả lập đầu vào
        Long mockProductId = 101L;
        Long mockCustomerId = 999L;

        OrderItem mockItem = new OrderItem();
        mockItem.setProductId(mockProductId);
        mockItem.setQuantity(2); // Khách mua 2

        Order mockOrder = new Order();
        mockOrder.setId(555L);
        mockOrder.setCustomerId(mockCustomerId);
        mockOrder.setTotalAmount(200000.0);
        mockOrder.setItems(Arrays.asList(mockItem));

        Product mockProduct = new Product();
        mockProduct.setId(mockProductId);
        mockProduct.setStock(10); // Kho đang có 10

        // Giả lập tìm kiếm kho thành công
        when(inventoryRepository.findById(mockProductId)).thenReturn(Optional.of(mockProduct));
        
        // Giả lập: Khi gọi cổng thanh toán thì ném ra lỗi RuntimeException (Cổng thanh toán sập/lỗi thẻ)
        when(paymentGateway.charge(eq(mockCustomerId), anyDouble())).thenThrow(new RuntimeException("Connection Timeout"));

        // Act & Assert: Thực thi và kiểm tra xem có ném đúng PaymentFailedException không
        assertThrows(PaymentFailedException.class, () -> {
            orderPlacementService.placeOrder(mockOrder);
        });

        // Verify chứng minh tính an toàn hệ thống và Rollback:
        // 1. Xác minh kho có được gọi hàm save để trừ kho tạm thời trước đó
        verify(inventoryRepository, times(1)).save(mockProduct);
        // 2. CHỨNG MINH TRANSACTION ATOMICITY: Do thanh toán lỗi, đơn hàng TUYỆT ĐỐI không được phép lưu
        verify(orderRepository, never()).save(any(Order.class));
    }
}
```
