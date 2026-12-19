# Aura Schem

Fabric client mod for Minecraft Java **1.21.11**. Press **B** to toggle automatic block placement.

## Tự tạo file mod `.jar` trên Windows bằng GitHub Actions

1. Giải nén `AuraSchem-source.zip`.
2. Đăng nhập hoặc tạo tài khoản GitHub, sau đó tạo repository mới (để Public hoặc Private đều được).
3. Trong repository, chọn **Add file → Upload files**.
4. Mở thư mục `AuraSchem` đã giải nén trên máy và tải **toàn bộ nội dung bên trong** lên repository (phải thấy `build.gradle`, `settings.gradle`, `gradle.properties`, `src` và thư mục `.github`).
5. Nhấn **Commit changes**.
6. Mở tab **Actions** → workflow **Build Aura Schem** → **Run workflow** nếu workflow chưa tự chạy.
7. Chờ workflow hoàn tất màu xanh. Mở lần chạy đó, kéo xuống **Artifacts**, tải `AuraSchem-1.0.0` và giải nén.
8. Lấy `AuraSchem-1.0.0.jar` trong đó, chép vào thư mục `.minecraft/mods`.

## Yêu cầu để chạy

- Minecraft Java **1.21.11**
- Fabric Loader **0.17.2 trở lên**
- Fabric API cho Minecraft 1.21.11
- Java 21

## Cấu hình

Chạy game một lần. Mod tạo `config/aura_schem.json` trong thư mục game.

Ví dụ:
```json
[
  {"x": 0, "y": 64, "z": 0, "block": "minecraft:stone"},
  {"x": 1, "y": 64, "z": 0, "block": "minecraft:oak_planks"}
]
```

Tọa độ là **tọa độ thế giới**, không phải tọa độ tương đối với người chơi. Mod chỉ thử đặt block trong phạm vi 5 block, vị trí đích phải đang trống, và block tương ứng phải có trong hotbar. Mod thử tối đa một lần đặt block mỗi tick. Phiên bản hiện tại **chưa đọc trực tiếp** file `.schem` hoặc `.litematic`.

## Build thủ công (tuỳ chọn)

Cài JDK 21 và Gradle tương thích, mở PowerShell tại thư mục project rồi chạy:
```powershell
gradle build
```
File JAR được tạo trong `build/libs/`.
