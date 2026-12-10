# Đi Qua Mùa Hạ

Project **Unity 2D** cho game học đường, đời thường, sử dụng pixel art mang cảm hứng RPG/indie.

## Mở project

1. Trong Unity Hub, dùng **Unity 6000.5.4f1** và kích hoạt license nếu Hub yêu cầu.
2. Chọn **Add → Add project from disk**, trỏ tới thư mục `Thu` chứa README này. Không chọn riêng thư mục `Assets`.
3. Mở project, chờ Package Manager và quá trình import hoàn tất.
4. Mở scene `Assets/_Game/Scenes/Bootstrap/Bootstrap.unity`.

Project đã có cấu hình **Universal Render Pipeline / 2D Renderer**, camera orthographic, Input Actions và các package Sprite Editor, Tilemap, RuleTile, Pixel Perfect, Input System, Unity UI. Phiên bản package được ghim trong `Packages/manifest.json`.

`Bootstrap` là scene nền để bắt đầu phát triển. Project chưa có hệ thống di chuyển, hội thoại hoặc bản đồ chơi được. Các thư mục gameplay bên dưới là nơi triển khai từng hệ thống.

## Cấu trúc

```text
Thu/
├── Assets/
│   ├── _Game/
│   │   ├── Animations/  # AnimationClip, AnimatorController
│   │   ├── Art/         # Characters, Environment, Props, UI, VFX
│   │   ├── Audio/       # Music, Ambience, SFX, UI
│   │   ├── Data/        # Nhân vật, hội thoại, vật phẩm, nhiệm vụ, lịch sinh hoạt
│   │   ├── Editor/      # Công cụ dành riêng cho Unity Editor
│   │   ├── Prefabs/     # Characters, Environment, Interactables, UI
│   │   ├── Scenes/      # Bootstrap, Menus, World, Sandbox
│   │   ├── Scripts/     # C# theo chức năng gameplay
│   │   ├── Settings/    # Rendering, Input, Presets
│   │   └── Tilemaps/    # Tiles, Palettes, Rules
│   └── ThirdParty/      # Asset/plugin ngoài khi bổ sung
├── Packages/
├── ProjectSettings/
├── SourceArt/            # File Aseprite và các bản nguồn khác nhau
└── Docs/                 # Kiến trúc, quy trình art, danh mục asset, địa điểm
```

## Tài nguyên hiện có

- **15 PNG riêng biệt**: bảy sprite sheet Hà/Thư, tám ảnh môi trường gồm nội thất, sàn, tường, cầu thang và nền trời.
- **Sáu file Aseprite**: nguồn tileset và các bản vẽ tầng một trước đó.
- PNG đã có `.meta` với thiết lập Sprite, Point, không mipmap, không nén, 48 pixels/unit. Sheet chưa slice thành frame hoặc tile; xem hướng dẫn art trước khi tạo animation và Tile Palette.

Engine, JavaScript/plugin, map/database, save, âm thanh, font và bộ tài nguyên mặc định của bản thử RPG Maker đã được loại khỏi project. Các hình vẽ riêng phù hợp với bối cảnh game được giữ lại; không còn phụ thuộc vào engine thử nghiệm.

## Làm việc tiếp

1. Mở một sprite sheet trong Sprite Editor và slice theo thông số trong danh mục asset.
2. Tạo animation nhân vật trong `Animations/Characters`, prefab trong `Prefabs/Characters`.
3. Dựng map đầu tiên tại `Scenes/World/Home`, tạo tile/palette trong `Tilemaps`.
4. Viết code di chuyển và tương tác tại `Scripts/Characters`, `Scripts/Interaction`.

- [Kiến trúc và quy tắc thư mục](Docs/Architecture.md)
- [Quy trình Aseprite, Sprite Editor và Tilemap](Docs/ArtWorkflow.md)
- [Danh mục asset](Docs/AssetCatalog.csv)
- [Các địa điểm của game](Docs/Locations.md)

Di chuyển asset trong cửa sổ Project của Unity và commit `.meta` cùng asset. Theo dõi cả `Packages/manifest.json`, `Packages/packages-lock.json` và `ProjectSettings` để các máy sử dụng cùng phiên bản package và cấu hình project.

`Library`, `Temp`, `Logs`, `UserSettings`, dữ liệu profiler, bản build/debug và file IDE tự sinh được Git bỏ qua. Khi Unity nâng cấp định dạng asset hoặc bổ sung cấu hình project trong lần import đầu, lưu các thay đổi đó cùng source; cache import trong `Library` sẽ được tạo lại trên máy khác.
