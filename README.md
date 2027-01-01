# Dữ liệu Việt Nam cho app Dẫn Đường

Gói dữ liệu để app Dẫn Đường trên Android chạy không cần mạng: nền bản đồ, mạng đường, giới hạn tốc độ, cảnh báo và địa điểm của cả nước.

**Trong app:** ☰ → Dữ liệu Việt Nam trong máy. App tự hỏi kho này xem có gói mới không rồi tải về.

**Tải bằng tay:** vào nhánh [`du-lieu`](../../tree/du-lieu), mở thư mục có ngày mới nhất, tải đủ cả 10 tệp về máy. Giữ nguyên tên, đừng ghép hay giải nén, rồi trong app bấm **Nạp từ tệp trong máy** và chọn cả 10 tệp.

Dữ liệu do cộng đồng đóng góp nên có chỗ thiếu hoặc cũ. Luôn lái xe theo biển báo thực tế.

## Nguồn dữ liệu và giấy phép

- Bản đồ, đường, địa điểm: © [những người đóng góp OpenStreetMap](https://www.openstreetmap.org/copyright). Gói này là cơ sở dữ liệu làm từ OpenStreetMap, phát hành theo cùng giấy phép [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).
- Cấu trúc nền bản đồ: © [OpenMapTiles](https://openmaptiles.org/). Kiểu bản đồ, phông chữ, biểu tượng: [OpenFreeMap](https://openfreemap.org/).
- Tốc độ trung bình theo loại đường: [OpenStreetMapSpeeds](https://github.com/OpenStreetMapSpeeds/schema).
- Làm bằng [Planetiler](https://github.com/onthegomap/planetiler) và [Valhalla](https://github.com/valhalla/valhalla).
