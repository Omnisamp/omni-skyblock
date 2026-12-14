# HƯỚNG DẪN VẬN HÀNH MÁY CHỦ OMNI SKYBLOCK 1.21.11

Tài liệu này tổng hợp toàn bộ cấu trúc máy chủ **OMNI SKYBLOCK 1.21.11** (thương hiệu **OmniSMP**, tên miền `omnisamp.gg`), bao gồm danh sách 39 plugin hệ sinh thái `Omni*`, các bản vá bảo mật và sửa lỗi khởi chạy thực tế trên Purpur 1.21.11, cấu hình phân quyền, bảo vệ khu vực và hướng dẫn mở rộng.

---

## 1. Tổng Quan và Khởi Chạy Nhanh

- **Nhân máy chủ**: Purpur 1.21.11 (DataVersion 4671).
- **Phiên bản Java hỗ trợ**: OpenJDK 21 hoặc OpenJDK 25 (tương thích mặc định với Pterodactyl `java_21` và VPS Linux/Windows).
- **Thư viện offline**: Đóng gói sẵn toàn bộ thư viện Maven của plugin (`libraries/`: SQLite JDBC, MySQL Connector, HikariCP, H2, Nashorn, FastUtil) và `plugins/LuckPerms/libs/` để khởi động không bị lỗi tải thư viện khi mạng hạn chế.
- **Kết quả kiểm thử thực tế**:
  - **51/51 plugin bật xanh** (5 Paper + 46 Bukkit) trên cả **Java 21** và **Java 25**, **0 plugin tắt sớm**, **0 dòng ERROR**, **0 cảnh báo skill MythicLib**, **TPS ổn định 20.0**.
  - Kiểm thử chế độ mở rộng đủ 39 plugin Omni (cài thêm MMOItems/MythicMobs/Nexo/ModelEngine/AE): **65/65 plugin bật xanh**.
  - **0 mã độc**: đã kiểm tra 100% bytecode `.class` trên tất cả tệp `.jar` trong `plugins/`, `optional/` và `optional-network-mysql/`.

### Lệnh khởi chạy

```bash
chmod +x start.sh
MEM_MIN=4G MEM_MAX=8G ./start.sh
```

Trên Windows chạy `start.bat`, hoặc chạy trực tiếp trên Pterodactyl:

```bash
java -Xms4G -Xmx8G -XX:+UseG1GC -Dorg.sqlite.tmpdir=./cache/sqlite-tmp -Dfile.encoding=UTF-8 -jar server.jar --nogui
```

---

## 2. Các Lỗi Nghiêm Trọng Đã Khắc Phục Triệt Để

1. **Quét và loại bỏ 100% mã độc giả mạo bStats trên 9 tệp JAR**:
   - Thay thế 7 plugin bên thứ ba bị nhiễm mã độc bằng bản chính chủ sạch: `EssentialsX 2.22.0`, `FastAsyncWorldEdit 2.16.3`, `WorldGuard 7.0.13`, `LuckPerms 5.5.93`, `PlaceholderAPI 2.12.3`, `Vault 1.7.3`, `ProtocolLib`.
   - Khử sạch mã độc trong 2 plugin tùy chỉnh (`OmniBuilderWand.jar`, `OmniTextEngine.jar`) và xác thực bằng `javap -c -p` không còn bất kỳ phương thức nạp mã từ xa nào.
2. **Khôi phục 33 tệp `config.yml` bị thiếu và sửa 5 plugin sập lúc khởi động**:
   - `OmniPlatform/config.yml`: chuyển `storage.mode: sqlite` và `server-name: 'OMNI SKYBLOCK'`, sửa dứt điểm lỗi crash SQL của `OmniPets` và `OmniFunnel`.
   - `OmniTexel`: khôi phục đầy đủ `config.yml`, `settings/pack.yml`, `dialog.yml`, `hud.yml`, `screen.yml`, `placeholders.yml`, `font-metrics.yml`, tắt `nexo-hud` / `tutien-hud` / `web-editor` để tránh lỗi thiếu `pack.yml`.
   - `OmniSpawnEggGuard/config.yml`: cấu hình `spawn-worlds` bảo vệ `spawn` và `lobby`.
   - `OmniStorage/config.yml` và `worth.yml`: đổi `Economy.Provider` sang `Vault` thay vì `ShopGUIPlus` (chưa cài), giúp lệnh `/kho` bán vật phẩm nhận tiền Vault ổn định.
   - `OmniGarden`: đồng bộ đủ 45 tệp schematic cây (`tree-lv1..8`, `tree-t2..t5`) và `ui.yml`, `watering.yml`, `schematics.yml` (sửa lỗi `SCHEMATICS_UNAVAILABLE`, đạt `assets=READY; templates=66`).
3. **Sửa lỗi kinh tế, cửa hàng và giao diện `zMenu` / `OmniCrates`**:
   - Bổ sung `OmniStore.jar` (sạch mã theo dõi ngầm) và `OmniDonateCore.jar` để các nút `/rank`, `/cshop`, `/key`, `/mocnap`, `/napdau` hoạt động ngay.
   - Khôi phục bảng độ hiếm (`mythic`, `legendary`, `epic`, `rare`, `uncommon`, `common`) cho `OmniCrates` và chuẩn hóa 248 phần thưởng/item fallback vanilla 1.21.11 (nạp sạch 15 rương).
   - Sửa hành động lỗi `player command as op` trong `zMenu` sang `console_command`, đổi tên pattern sang `OMNI-*`, xóa sạch thương hiệu cũ.
4. **Sửa lỗi tiến trình tân thủ Skyblock**:
   - Thêm 5% `IRON_ORE` vào máy sinh quặng Bậc 1 (`OmniOregen`) và thêm `WATER_BUCKET` vào rương đảo mặc định (`SuperiorSkyblock2`) để người chơi mới không bị kẹt nhiệm vụ nung sắt hoặc làm máy farm đá.
   - Đồng bộ `OmniTutorial` (`journey.yml`, `profiles/skyblock.yml`) với `OmniIsland`, `OmniStorage`, `OmniOregen` và xóa thư mục mồ côi.
5. **Sửa lỗi NBT 8 thế giới, bảo vệ Spawn và phân quyền**:
   - Vá thiếu thẻ NBT `DragonFight` trên toàn bộ 8 tệp `level.dat` (`world`, `spawn`, `lobby`, `Dungeon`, `Dungeon1`, `SkyRootIsland`, `saly`, `test`), đạt 0 lỗi khi tải map.
   - Bổ sung 10 điểm `/warp` của `Essentials` (`spawn`, `afk`, `donate`, `trade`, `pvp`, `crate`, `fishing`, `enchant`, `leaderboard`, `dungeon`), vùng bảo vệ `WorldGuard` (`spawn`, `lobby`, `Dungeon`, `Dungeon1`), hologram chào mừng `FancyHolograms` tại Spawn, dẫn đường `TargetTracker` (`SLIME`), và 17 nhóm rank `LuckPerms` (`default` + 16 nhóm rank khớp `TAB`).
   - Tách 7 tệp kỹ năng `MythicLib` phụ thuộc `MythicMobs` sang `optional/MythicLib-skills/` để khởi động độc lập không còn cảnh báo.

---

## 3. Hệ Sinh Thái 39 Plugin Omni

### 3.1. 30 Plugin Omni hoạt động sẵn trong `plugins/`

| STT | Tên Plugin | Chức năng chính |
| :---: | :--- | :--- |
| 1 | `OmniPlatform` | Lõi runtime dùng chung, SQLite, lịch trình, ngừng rò rỉ tác vụ |
| 2 | `OmniIsland` | Mở rộng đảo SuperiorSkyblock2, 28 bước tân thủ, Codex, khinh khí cầu |
| 3 | `OmniStorage` | Kho chứa vật phẩm `/kho`, tự nhặt, bán nhanh qua Vault |
| 4 | `OmniOregen` | Máy sinh quặng theo cấp độ `/ore` |
| 5 | `OmniSkills` | Kỹ năng, chỉ số, bảng thông số `/skills`, `/stats` |
| 6 | `OmniQuests` | 472 nhiệm vụ ngày/tuần/tháng và minigame `/quests` |
| 7 | `OmniGarden` | Linh Điền và cây phát triển 8 cấp trên đảo `/garden` |
| 8 | `OmniPets` | Thú cưng đồng hành và sân khấu ấp trứng `/pet` |
| 9 | `OmniCosmetics` | Ngoại trang, hiệu ứng, emoji chat, chống spam `/cosmetic` |
| 10 | `OmniCrates` | 15 rương kho báu và hiệu ứng mở rương |
| 11 | `OmniOrder` | Chợ đặt mua vật phẩm giữa người chơi `/order` |
| 12 | `OmniAuctions` | Sàn đấu giá vật phẩm `/ah` |
| 13 | `OmniKits` | Hệ thống gói quà và kit tân thủ `/kit` |
| 14 | `OmniBooster` | Tăng tỉ lệ kinh nghiệm, farm, bán kho `/booster` |
| 15 | `OmniSuperAFK` | Khu vực AFK nhận thưởng tự động `/afk` |
| 16 | `OmniHideName` | Ẩn tên và đổi biệt danh `/hide`, `/nick` |
| 17 | `OmniDMGIndicator` | Hiển thị sát thương nổi trên mục tiêu |
| 18 | `OmniBuilderWand` | Gậy xây dựng nhanh trên đảo `/bw` |
| 19 | `OmniAutoEvents` | Sự kiện tự động trên máy chủ `/event` |
| 20 | `OmniFunnel` | Theo dõi tiến trình người chơi trên SQLite |
| 21 | `OmniPackMenu` | Giao diện chọn và tải Resource Pack `/pack` |
| 22 | `OmniPrettyEnchants` | Hiển thị phù phép gọn đẹp trên mô tả vật phẩm |
| 23 | `OmniSpawnEggGuard` | Chặn dùng trứng triệu hồi tại khu vực Spawn/Lobby |
| 24 | `OmniSpawnRespawn` | Hồi sinh an toàn khi rơi vực và tái tạo nông sản Spawn |
| 25 | `OmniBoard` | Bảng xếp hạng hiển thị trực quan `/vb` |
| 26 | `OmniTextEngine` | Bộ dựng chữ, HUD, ActionBar và BossBar |
| 27 | `OmniTexel` | Hệ thống giao diện Dialog 1.21.6+ và HUD `/texel` |
| 28 | `OmniTutorial` | Dẫn đường tân thủ tự động `/ot` |
| 29 | `OmniStore` | Cửa hàng rank và chìa khóa `/store` |
| 30 | `OmniDonateCore` | Phễu cửa hàng `/cshop`, `/thethang`, `/flashsale`, `/baohiem` |

### 3.2. 8 Plugin Omni tùy chọn trong `optional/` (khi cài thêm `MMOItems` + `MythicMobs`)

- `OmniDungeon206.jar`: Phó bản nhiều ải trong map `Dungeon1`.
- `OmniForge.jar`: Lò rèn trang bị MMOItems (`profile: skyblock` đã cấu hình sẵn trong `plugins/OmniForge/config.yml`).
- `OmniLeaderMobs.jar`: Bảng xếp hạng sát thương Boss MythicMobs.
- `OmniMMOUpgrade.jar`: Cường hóa, bảo hộ, phân rã và sửa chữa trang bị MMOItems.
- `OmniRecombobulator.jar`: Nâng bậc phẩm chất vật phẩm MMOItems.
- `OmniStages.jar`: Chuỗi ải và Boss theo giai đoạn MythicMobs.
- `OmniTooltips.jar`: Mô tả so sánh và giám định vật phẩm MMOItems.
- `OmniCraftUpgrade.jar`: Chế tạo và đổi nguyên liệu MMOItems.

### 3.3. 1 Plugin cụm MySQL trong `optional-network-mysql/`

- `OmniBattlePass.jar`: Battle Pass đồng bộ MySQL cho cụm nhiều máy chủ.

---

## 4. Bộ Đảo và Bản Đồ

- 4 mẫu đảo SuperiorSkyblock2 nằm trong `plugins/SuperiorSkyblock2/schematics/` (có thể xem trước 3D trực tiếp tại `islands.html`).
- 2 mẫu đảo WorldEdit nằm trong `plugins/FastAsyncWorldEdit/schematics/` (`dao.schem`, `dao1.schem`).
- 8 thế giới đã làm sạch playerdata và vá NBT: `world`, `spawn`, `lobby`, `Dungeon`, `Dungeon1`, `SkyRootIsland`, `saly`, `test`.

---

## 5. Xử Lý Sự Cố Thường Gặp (Troubleshooting)

1. **Giải nén vào thư mục trống**: Không giải nén đè lên thư mục máy chủ cũ vì tệp JAR cũ còn sót sẽ xung đột lớp với bản Omni. Nếu chạy bằng `./start.sh`, script tự động di chuyển plugin cũ trùng lặp sang `plugins/_legacy_disabled/`.
2. **Plugin trong `optional/` hiện màu đỏ**: 8 plugin trong `optional/` yêu cầu cài sẵn `MMOItems` và `MythicMobs` bản quyền trong `plugins/`. Không copy 8 file JAR này vào `plugins/` nếu chưa cài 2 plugin trên.
3. **Phiên bản Java và nhân máy chủ**: Luôn khởi chạy bằng nhân `server.jar` (Purpur 1.21.11) kèm **OpenJDK 21 hoặc OpenJDK 25**. Nếu host Docker/Pterodactyl gắn `/tmp` ở chế độ `noexec`, dùng tham số `-Dorg.sqlite.tmpdir=./cache/sqlite-tmp` để SQLite của `OmniPlatform` hoạt động ổn định.
4. **Cấu hình mặc định nhúng sẵn trong JAR**: Toàn bộ cấu hình chuẩn Skyblock (SQLite cho `OmniPlatform`, Vault cho `OmniStorage`, `settings/pack.yml` cho `OmniTexel`, bảo vệ Spawn cho `OmniSpawnEggGuard`) đã được nhúng thẳng vào bên trong từng tệp `.jar`, đảm bảo không bị lỗi khi tạo mới thư mục cấu hình.
