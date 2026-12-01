MongoDB triển khai cụm chủ yếu theo 2 mô hình cluster chính là Replica Set và Sharded Cluster (Thường đi kèm Standalone cho môi trường phát triển)

1. Replica Set (Bộ giao tiếp)

Dùng để tăng tính dự phòng và tính sẵn sàng cao (High Availablitity)
- Cấu trúc: Nhiều tiến tình mongod cùng giữ một bản sao dữ liệu; thường dùng số lượng node lẻ để bầu chọn tự động
- Vai trò node: Primary (w), Secondary sao chép dữ liệu và có thể phục vụ đọc, arbiter chỉ tham gia bỏ phiếu bầu chọn mà không lưu trữ dữ liệu
- Khi nào dùng: Hầu hết các hệ thống production có quy mô dữ liệu và lưu lượng vừa phải

2. Sharded Cluster (Cụm phân mảnh)

Dùng để mở rộng theo chiều ngang (Horizontal Scaling) khi dữ liệu hoặc thông lượng vượt qua giới hạn của một máy chủ.
- Cấu trúc: Chia nhỏ dữ liệu thành từng phần (Shared) dựa trên Shard Key. Trong thực tế, mỗi Shad thường là một Replica Set để đảmm bảo sẵn sàng cao.
- Thành phần chính: Shard (lưu dữ liệu), Config Server (Lưu metadata và thông tin phân mảnh), và mongos (query router định tuyến truy vấn từ ứng dụng).
- Khi nào dùng: Hệ thống dữ liệu lớn, tải ghi/đọc cao liên tục

3. Điểm khác biệt cốt lõi giữa hai mô hình

|Tiêu chí|Mô hình Shared Cluster|Mô hình Replica Set|
|---|---|---|
|Kiến trúc MongoDB|Sharded Cluster gồm 3 lớp: mongos (router), configsvr (Replica Set), và nhiều shared (mỗi shared là 1 Replica Set). Ví dụ cấu hình trong hệ thống: 3 shards * 3 replicas + 3 configsvr + 2 monos = 14 pods. | Thường là 1 Replica Set (3 pods)|
|Mục tiêu chính| Scale-out (mở rộng ngang): chia nhỏ dữ liệu và tải ghi ra nhiều shard khi 1 máy không còn gánh nổi| High Availability (HA): chịu lỗi khi chết 1 worker node ở cả tầng pod lẫn tầng storage|
|Tầng Storage (PVC)| Dùng StorageClass có sẵn của K8S (EBS trên cloud, hoặc NFS/Longhorn ở On-Prem). Với 3 shards * 3 replicas + 3 configsvr -> cần 12 VPC|Dùng longhorn (replica = 2 ) -> mỗi PVC|
|Tài nguyên tiêu thụ|Rất nặng (nhiều pod mongod, configsvr, mongos, tốn nhiều RAM/CPU/Network cho đồng bộ nội bộ giữa các thành phần|Nhẹ hơn nếu chạy 1 Replica Set (3 PVC = 6 bản Longhorn replica)|
|Độ phức tạp vận hành|Cao: phải chọn đúng Shard Key (chọn sai dễ bị lệch tải về 1 shard), backup/restore phải đồng bộ toàn cụm, khó debug hơn.|Trung bình/Thấp: vận hành đơn giản hơn nếu chỉ dùng Replica Set; nhưng cần giám sát I/O và quá trình rebuild của Longhorn|

4. Khuyến nghị

- MongoDB Replica Set sẽ nhanh hơn, ổn định hơn, dễ backup và ít tiêu tốn tài nguyên hơn. Nếu muốn giảm áp lực cho Longhorn bằng cách ưu tiên Local PV (SSD/NVMe) hoặc bật dataLocality: best-effort trên Longhorn.
- Shared Cluster khi dữ liệu vượt khả dụng lưu trữ của 1 node hoặc tải ghi (write throughput) vượt ngưỡng chịu đựng của 1 Primary dù đã nâng cấp phần cứng tối đa.
- 
