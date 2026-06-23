# BÀI 3: Thực hành Refactor & Nâng cấp Giao dịch (Refinement Process - Robustness & Logging)

### 1. Phân tích các lỗ hổng nghiêm trọng của mã nguồn ban đầu
Đoạn mã `placeOrder` hiện tại là một "thảm họa" nếu đưa lên môi trường Production vì các nguyên nhân sau:
* **Mất đồng bộ dữ liệu (Thiếu `@Transactional`):** Hệ thống thực hiện trừ kho *trước* khi gọi thanh toán. Nếu thanh toán thất bại (thẻ hết tiền, lỗi mạng), luồng thực thi bị ngắt nhưng kho đã bị trừ và không được hoàn trả (Rollback). Điều này gây thất thoát hàng hóa ảo.
* **Lỗi Runtime Exception tiềm ẩn:** Việc dùng `inventoryRepository.findById().orElse(null)` cực kỳ rủi ro. Dòng tiếp theo gọi `product.getStock()` sẽ lập tức ném ra `NullPointerException` làm sập chương trình nếu sản phẩm không tồn tại.
* **Không kiểm tra điều kiện nghiệp vụ:** Không kiểm tra xem `product.getStock() >= item.getQuantity()` hay không, dẫn đến việc kho có thể bị trừ xuống số âm.
* **Thiếu khả năng truy vết (Logging):** Hoàn toàn không có log. Nếu đơn hàng bị kẹt hoặc trừ tiền nhưng không có đơn trên hệ thống, đội ngũ vận hành không có manh mối để gỡ lỗi.

---

### 2. Thiết kế chuỗi Prompt Cải tiến đầu ra (3 Vòng)

**Vòng 1 (Robustness - Tính mạnh mẽ):**
> "Hãy đóng vai là một Senior Java Developer. Đoạn code `placeOrder` trong `OrderPlacementService` đang thiếu các cơ chế bảo vệ an toàn. Hãy cập nhật mã nguồn để:
> 1. Kiểm tra đầu vào: Nếu `order` là null hoặc danh sách `items` trống, ném ngoại lệ `IllegalArgumentException`.
> 2. Trừ kho an toàn: Kiểm tra nếu không tìm thấy `product` hoặc số lượng tồn kho (`stock`) nhỏ hơn `quantity` khách mua, ném ra `OutOfStockException`.
> 3. Bắt lỗi thanh toán: Bọc lệnh gọi `paymentGateway.charge()` trong try-catch, nếu có bất kỳ lỗi gì xảy ra, ném ra `PaymentFailedException`."

**Vòng 2 (Maintainability & Clean Code - Dễ bảo trì):**
> "Rất tốt. Bây giờ hãy nâng cấp đoạn code vừa rồi để tích hợp chuẩn Spring Boot:
> 1. Thêm annotation `@Transactional` vào phương thức để đảm bảo tính ACID (nếu có lỗi thanh toán, toàn bộ thao tác trừ kho trước đó phải được tự động rollback).
> 2. Tích hợp thư viện Lombok bằng annotation `@Slf4j`. Hãy log (mức INFO) thông tin bắt đầu xử lý, thông tin trừ kho và lúc hoàn tất. Log (mức ERROR) chi tiết lỗi trước khi ném ra các ngoại lệ."

**Vòng 3 (Context-specific Tuning - Tinh chỉnh bối cảnh):**
> "Hoàn hảo. Ở bước cuối cùng:
> 1. Hãy đổi kiểu trả về của hàm từ `void` sang một đối tượng `OrderPlacementResult` (bao gồm `boolean success`, `String message`, `String orderId`).
> 2. Hãy viết một class JUnit 5 Test có tên `OrderPlacementServiceTest` sử dụng Mockito để mock các repository/gateway. Chỉ cần viết một Test Case kiểm thử kịch bản: Giao dịch thất bại do Cổng thanh toán bị lỗi. Phải assert (đảm bảo) rằng `PaymentFailedException` được ném ra và verify (xác minh) rằng hàm `orderRepository.save()` KHÔNG BAO GIỜ được gọi."

---

### 3. Minh chứng chạy thực tế (Kết quả AI sinh ra ở Vòng 3)

#### 3.1. Mã nguồn Java `OrderPlacementService` đã tối ưu
```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import java.util.UUID;

@Slf4j
@Service
public class OrderPlacementService {

    private final InventoryRepository inventoryRepository;
    private final PaymentGateway paymentGateway;
    private final OrderRepository orderRepository;

    public OrderPlacementService(InventoryRepository inventoryRepository, 
                                 PaymentGateway paymentGateway, 
                                 OrderRepository orderRepository) {
        this.inventoryRepository = inventoryRepository;
        this.paymentGateway = paymentGateway;
        this.orderRepository = orderRepository;
    }

    @Transactional
    public OrderPlacementResult placeOrder(Order order) {
        log.info("Bắt đầu xử lý đặt hàng cho khách hàng ID: {}", order != null ? order.getCustomerId() : "Unknown");

        // 1. Kiểm tra đầu vào
        if (order == null || order.getItems() == null || order.getItems().isEmpty()) {
            log.error("Lỗi đặt hàng: Đơn hàng rỗng hoặc không hợp lệ.");
            throw new IllegalArgumentException("Đơn hàng không được để trống");
        }

        // 2. Kiểm tra và trừ kho an toàn
        for (OrderItem item : order.getItems()) {
            Product product = inventoryRepository.findById(item.getProductId())
                    .orElseThrow(() -> {
                        log.error("Lỗi trừ kho: Không tìm thấy sản phẩm ID {}", item.getProductId());
                        return new OutOfStockException("Sản phẩm không tồn tại");
                    });

            if (product.getStock() < item.getQuantity()) {
                log.error("Lỗi trừ kho: Sản phẩm ID {} không đủ số lượng. Yêu cầu: {}, Tồn kho: {}", 
                          product.getId(), item.getQuantity(), product.getStock());
                throw new OutOfStockException("Sản phẩm " + product.getId() + " đã hết hàng hoặc không đủ số lượng");
            }

            product.setStock(product.getStock() - item.getQuantity());
            inventoryRepository.save(product);
            log.info("Đã trừ kho thành công {} sản phẩm ID {}", item.getQuantity(), product.getId());
        }

        // 3. Xử lý thanh toán
        try {
            log.info("Đang gọi cổng thanh toán số tiền: {}", order.getTotalAmount());
            paymentGateway.charge(order.getCustomerId(), order.getTotalAmount());
        } catch (Exception e) {
            log.error("Lỗi thanh toán cho khách hàng {}: {}", order.getCustomerId(), e.getMessage());
            // Ngoại lệ này sẽ kích hoạt Spring @Transactional Rollback lại toàn bộ số lượng kho đã trừ
            throw new PaymentFailedException("Thanh toán thất bại, giao dịch đã bị hủy bỏ");
        }

        // 4. Lưu đơn hàng
        order.setId(UUID.randomUUID().toString()); // Gán ID tạm
        orderRepository.save(order);
        
        log.info("Hoàn tất đặt hàng thành công. Mã đơn hàng: {}", order.getId());
        return new OrderPlacementResult(true, "Đặt hàng thành công", order.getId());
    }
}

import lombok.AllArgsConstructor;
import lombok.Data;

@Data
@AllArgsConstructor
public class OrderPlacementResult {
    private boolean success;
    private String message;
    private String orderId;
}

import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;
import java.util.Arrays;
import java.util.Optional;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.ArgumentMatchers.anyDouble;
import static org.mockito.ArgumentMatchers.anyString;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
public class OrderPlacementServiceTest {

    @Mock
    private InventoryRepository inventoryRepository;

    @Mock
    private PaymentGateway paymentGateway;

    @Mock
    private OrderRepository orderRepository;

    @InjectMocks
    private OrderPlacementService orderPlacementService;

    @Test
    public void testPlaceOrder_PaymentFails_ThrowsExceptionAndRollbacks() {
        // Arrange
        OrderItem item = new OrderItem("PROD1", 2);
        Order order = new Order();
        order.setCustomerId("CUST1");
        order.setTotalAmount(500000.0);
        order.setItems(Arrays.asList(item));

        Product mockProduct = new Product("PROD1", 10); // Tồn kho đủ

        // Giả lập tìm thấy sản phẩm trong kho
        when(inventoryRepository.findById("PROD1")).thenReturn(Optional.of(mockProduct));
        
        // Giả lập cổng thanh toán ném ra lỗi (mô phỏng trừ tiền thất bại)
        doThrow(new RuntimeException("Insufficient Funds"))
            .when(paymentGateway).charge(anyString(), anyDouble());

        // Act & Assert
        PaymentFailedException exception = assertThrows(
                PaymentFailedException.class,
                () -> orderPlacementService.placeOrder(order)
        );

        assertEquals("Thanh toán thất bại, giao dịch đã bị hủy bỏ", exception.getMessage());

        // Verify: Kho có được gọi để trừ tạm thời trước khi lỗi xảy ra không? (Có)
        verify(inventoryRepository, times(1)).save(mockProduct);
        
        // Verify CỰC KỲ QUAN TRỌNG: Đơn hàng KHÔNG BAO GIỜ được lưu xuống DB do lỗi thanh toán
        verify(orderRepository, never()).save(any(Order.class));
    }
}