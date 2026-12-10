# Quy trình art 2D

## File nguồn và bản xuất

Chỉnh sửa Aseprite trong `SourceArt`, xuất PNG vào `Assets/_Game/Art`. Khi xuất lại, giữ nguyên đường dẫn PNG và file `.meta` để Unity tiếp tục giữ liên kết scene/prefab.

| File nguồn | PNG dùng trong Unity |
| --- | --- |
| `SourceArt/Environment/Tilesets/Shared/AllFloor.aseprite` | `Assets/_Game/Art/Environment/Tilesets/Shared/AllFloor.png` |
| `SourceArt/Environment/Tilesets/Shared/AllWall.aseprite` | `Assets/_Game/Art/Environment/Tilesets/Shared/AllWall.png` |
| `SourceArt/Environment/Tilesets/Home/KitchenProps.aseprite` | `Assets/_Game/Art/Environment/Tilesets/Home/KitchenProps.png` |

`SourceArt/Archive/HomeGroundFloor` giữ ba file nguồn khác nhau của nội thất/tường tầng một. Chúng là các phiên bản vẽ riêng, không phải bản sao byte giống nhau; đối chiếu trước khi xuất đè lên PNG đang dùng.

`SourceArt/Characters` dành cho file nguồn nhân vật khi bổ sung. Hiện nhân vật chỉ có PNG. Không cần cài importer Aseprite để mở project: Unity đang sử dụng các bản PNG xuất sẵn.

## Nhân vật

Các PNG nằm trực tiếp trong `Art/Characters/Ha` và `Art/Characters/Thu`. Bản tên ngắn và bản có hậu tố `_Walk` có dữ liệu hình ảnh khác nhau, nên được giữ để lựa chọn. Bản `Ha_Base_Walk` trùng hoàn toàn với `Ha_School_Walk` đã được bỏ.

| Sheet | Kích thước ảnh | Slice theo ô | Số frame |
| --- | --- | --- | --- |
| `Ha_Home`, `Ha_School`, `Thu_School` | 384 × 384 | 48 × 96 | 8 cột × 4 hàng |
| `Ha_Home_Walk`, `Ha_School_Walk`, `Thu_School_Walk` | 384 × 384 | 48 × 96 | 8 cột × 4 hàng |
| `Ha_WashDishes` | 144 × 384 | 48 × 96 | 3 cột × 4 hàng |

Các hàng từ trên xuống là hướng nhìn xuống, trái, phải, lên. Kiểm tra từng chuỗi frame trước khi tạo AnimationClip; tên file thể hiện bối cảnh/hành động, chưa có animation gameplay được tạo sẵn.

1. Chọn PNG trong Unity, đặt `Texture Type: Sprite (2D and UI)`, `Sprite Mode: Multiple`, bấm Apply.
2. Mở **Sprite Editor → Slice → Grid By Cell Size**, đặt **48 × 96**, Offset/Padding bằng 0.
3. Chọn pivot **Bottom Center** để thuận tiện đặt chân nhân vật trên nền. Bấm Slice, sau đó Apply.
4. Đặt tên frame theo `Character_Outfit_Direction_Index`. Lưu clip/controller vào `Animations/Characters` và prefab vào `Prefabs/Characters`.

Các file hiện được giữ ở `Sprite Mode: Single` cho đến khi bạn chọn cách slice. Chưa có scene/prefab nào tham chiếu đến frame nhân vật nên có thể thực hiện bước này trước khi dựng gameplay.

## Môi trường

`Art/Environment/Tilesets/Home` chứa nội thất, cầu thang và tường nhà. `KitchenProps_Layout.png` là một bản bố trí nội thất khác được giữ lại, khác hình ảnh với `KitchenProps.png`. `Shared` chứa sheet sàn/tường dùng chung; `Backgrounds/Sky.png` là nền trời.

Đơn vị thiết kế là **48 px = 1 Unity unit**. Với sàn/tường dạng grid, kiểm tra cách chia ô 48 × 48; với đồ vật lớn, dùng vùng cắt thủ công phù hợp để giữ nguyên cả vật thể. Các sheet chưa được slice và không chứa thiết lập va chạm, autotile hoặc Tile Palette sẵn.

- PNG gốc: `Art/Environment`.
- Tile asset: `Tilemaps/Tiles`.
- Tile Palette: `Tilemaps/Palettes`.
- Quy tắc nối ô: `Tilemaps/Rules`.
- Đồ vật tương tác đã tách riêng: sprite trong `Art/Props`, prefab trong `Prefabs/Interactables`.

Các PNG hiện có đã dùng **Point**, không mipmap, không nén và **48 pixels/unit**. Áp dụng cùng thiết lập khi thêm PNG mới; có thể lưu một importer Preset vào `Settings/Presets` trong Unity.

Giữ tỉ lệ nhân vật và mật độ pixel nhất quán giữa nhà, trường và khu phố. `Art/UI/Portraits` dành cho chân dung hội thoại, `Art/UI/Icons` dành cho icon vật phẩm. Các thư mục audio và UI hiện để trống cho nội dung được bổ sung sau.

Xem [danh mục asset](AssetCatalog.csv) để tra kích thước và đường dẫn. Tham khảo [Unity — cắt sprite bằng Sprite Editor](https://docs.unity.com/en-us/engine/6000.0/manual/unity2d/sprite/use-editor).
