# Địa điểm của Đi Qua Mùa Hạ

Các mục dưới đây là kế hoạch nội dung để dựng scene trong Unity. Project hiện có art nhà ở và nhân vật; các địa điểm chưa phải bản đồ chơi được.

## Nhà ở

Scene đề xuất: `Assets/_Game/Scenes/World/Home/Home_GroundFloor.unity`.

Các khu vực tầng một lấy từ ghi chú thiết kế trước đây:

- Phòng khách và khu sinh hoạt.
- Phòng bếp, bàn ăn và đồ dùng gia đình.
- Sân sau.
- Hành lang và cầu thang dẫn lên tầng trên.
- Nhà vệ sinh phía sau nhà.

Dùng tileset trong `Art/Environment/Tilesets/Home` và `Shared`. Khi dựng lại, kiểm tra lối đi qua cầu thang, điểm chuyển khu vực, thứ tự hiển thị tường/nhân vật và collider đồ đạc. Đồ dùng có tương tác nên là prefab riêng.

## Trường học

Scene đặt tại `Scenes/World/School`. Có thể chia lớp học, hành lang và sân trường khi triển khai nội dung. Sprite trang phục đi học của Hà/Thư đã có; tileset trường học cần được bổ sung.

## Khu phố

Scene đặt tại `Scenes/World/Neighborhood`. Dành cho đường đi giữa nhà và trường, cửa hàng và không gian sinh hoạt ngoài giờ học. Tài nguyên khu phố cần được bổ sung.
