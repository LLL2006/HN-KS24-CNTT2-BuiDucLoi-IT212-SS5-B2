Prompt thô:

"Tôi muốn viết hàm gửi email bất đồng bộ trong Spring Boot, viết code cho tôi."

có vấn đề ở chỗ nó nhảy thẳng vào mức triển khai (implementation) thay vì phân tích kiến trúc. Với tải 1 triệu người dùng, AI rất dễ mặc định dùng:

@Async
public void sendEmail(...)

Cách này có thể chạy được ở quy mô nhỏ nhưng dễ gặp:

nghẽn thread pool
timeout
mất message khi service restart
khó retry
khó mở rộng ngang (horizontal scaling)

Dưới đây là phiên bản tối ưu đã tích hợp Multiple Options + Trade-offs + What-if Scenario.

Bạn hãy đóng vai trò System Architect và Senior Backend Engineer cho hệ thống Notification Service quy mô lớn.

Nhiệm vụ:

Thiết kế kiến trúc gửi thông báo Email + SMS bất đồng bộ cho hệ thống khuyến mãi có thể phục vụ:

1,000,000 người dùng

Ngữ cảnh:

Hiện tại nếu gửi đồng bộ khi người dùng thao tác:

Client
   ↓
API
   ↓
Send Email/SMS trực tiếp

thì API bị timeout và nghẽn hệ thống.

Yêu cầu:

1. Multiple Options

Đề xuất ít nhất 3 phương án kiến trúc khác nhau:

Phương án ví dụ:

Spring Boot @Async + ThreadPool
Message Queue (RabbitMQ)
Apache Kafka + Consumer Group
Event-driven Microservice
Batch Processing

Không giới hạn ở các phương án trên nếu có giải pháp tốt hơn.

2. Trade-offs

Lập bảng so sánh giữa các phương án theo tiêu chí:

Độ phức tạp triển khai
Khả năng mở rộng
Độ trễ
Khả năng retry
Chịu tải lớn
Độ tin cậy khi service lỗi
Chi phí vận hành
Trường hợp phù hợp
3. What-if Scenario

Phân tích các tình huống giả định:

Trường hợp A:

1 triệu email được gửi trong 30 giây

Trường hợp B:

SMTP server phản hồi chậm

Trường hợp C:

Notification Service bị restart giữa chừng

Trường hợp D:

Lưu lượng tăng gấp 10 lần

Giải thích rủi ro của từng kiến trúc trong các tình huống trên.

4. Ràng buộc kỹ thuật
Sử dụng Java + Spring Boot
Hệ thống phải hỗ trợ retry
Tránh mất dữ liệu
Hỗ trợ scale ngang
Không gửi trùng notification
Ưu tiên khả năng vận hành thực tế hơn code ngắn
Định dạng đầu ra

Phần 1:
Đề xuất các phương án

Phần 2:
Bảng Trade-offs

Phần 3:
Phân tích What-if

Phần 4:
Đưa ra kiến trúc đề xuất cuối cùng

Phần 5:
Sinh sơ đồ kiến trúc và mã nguồn Java minh họa

Ví dụ về kết quả mà AI có thể sinh ra:

+----------------------+------------+-------------+-----------+-------------+--------------+----------------+
| Giải pháp            | Complexity | Scalability | Latency   | Retry       | Reliability  | Suitable       |
+----------------------+------------+-------------+-----------+-------------+--------------+----------------+
| @Async + ThreadPool  | Thấp       | Thấp        | Thấp      | Hạn chế      | Trung bình   | App nhỏ        |
| RabbitMQ             | Trung bình | Cao         | Thấp      | Tốt          | Cao          | Hệ thống vừa   |
| Kafka + Consumers    | Cao        | Rất cao     | Trung bình| Rất tốt      | Rất cao      | Hệ thống lớn   |
+----------------------+------------+-------------+-----------+-------------+--------------+----------------+

Ví dụ mã nguồn Java minh họa cho kiến trúc được chọn (Kafka + Event-driven):

@Service
public class NotificationProducer {

    @Autowired
    private KafkaTemplate<String, NotificationEvent> kafkaTemplate;

    public void sendPromotion(NotificationEvent event) {

        kafkaTemplate.send(
                "promotion-topic",
                event.getUserId(),
                event
        );
    }
}
@Service
public class NotificationConsumer {

    @KafkaListener(
            topics = "promotion-topic",
            groupId = "notification-group"
    )
    public void processNotification(
            NotificationEvent event) {

        // Email service
        sendEmail(event);

        // SMS service
        sendSMS(event);
    }

    private void sendEmail(
            NotificationEvent event){

        System.out.println(
            "Send email to "
            + event.getUserId()
        );
    }

    private void sendSMS(
            NotificationEvent event){

        System.out.println(
            "Send SMS to "
            + event.getUserId()
        );
    }
}

Prompt này tốt hơn vì nó buộc AI đi từ kiến trúc → so sánh → đánh đổi → phân tích tải → triển khai, thay vì nhảy thẳng vào một đoạn code có thể không phù hợp với bài toán thực tế.