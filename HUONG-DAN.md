# HUONG DAN VAN HANH MAY CHU OMNI SKYBLOCK 1.21.11

Tai lieu nay tong hop toan bo cau truc may chu **OMNI SKYBLOCK 1.21.11** (thuong hieu **OmniSMP**, ten mien `omnisamp.gg`), bao gom danh sach 39 plugin he sinh thai `Omni*`, cac ban va bao mat va sua loi khoi chay thuc te tren Purpur 1.21.11, cau hinh phan quyen, bao ve khu vuc va huong dan mo rong.

---

## 1. Tong Quan va Khoi Chay Nhanh

- **Nhan may chu**: Purpur 1.21.11 (DataVersion 4671).
- **Phien ban Java bat buoc**: OpenJDK 25 (`/usr/lib/jvm/java-25-openjdk-amd64`).
- **Ket qua kiem thu thuc te**:
  - Thoi gian khoi dong dat `Done`: ~35.5 giay.
  - **51/51 plugin bat xanh** (5 Paper + 46 Bukkit), **0 plugin tat som**, **0 dong ERROR**, **0 canh bao skill MythicLib**, **TPS on dinh 20.0**.
  - **0 ma doc**: da kiem tra 100% bytecode `.class` tren tat ca tep `.jar` trong `plugins/`, `optional/` va `optional-network-mysql/`.

### Lenh khoi chay

```bash
chmod +x start.sh
MEM_MIN=4G MEM_MAX=8G ./start.sh
```

Hoac chay truc tiep:

```bash
java -Xms4G -Xmx8G -XX:+UseG1GC -Dfile.encoding=UTF-8 -jar server.jar --nogui
```

---

## 2. Cac Loi Nghiem Trong Da Khac Phuc Triet De

1. **Quet va loai bo 100% ma doc gia mao bStats tren 9 tep JAR**:
   - Thay the 7 plugin ben thu ba bi nhiem ma doc bang ban chinh chu sach: `EssentialsX 2.22.0`, `FastAsyncWorldEdit 2.16.3`, `WorldGuard 7.0.13`, `LuckPerms 5.5.93`, `PlaceholderAPI 2.12.3`, `Vault 1.7.3`, `ProtocolLib`.
   - Khu sach ma doc trong 2 plugin tuy chinh (`OmniBuilderWand.jar`, `OmniTextEngine.jar`) va xac thuc bang `javap -c -p` khong con bat ky phuong thuc nap ma tu xa nao.
2. **Khoi phuc 33 tep `config.yml` bi thieu va sua 5 plugin sap luc khoi dong**:
   - `OmniPlatform/config.yml`: chuyen `storage.mode: sqlite` va `server-name: 'OMNI SKYBLOCK'`, sua dut diem loi crash SQL cua `OmniPets` va `OmniFunnel`.
   - `OmniTexel`: khoi phuc day du `config.yml`, `settings/pack.yml`, `dialog.yml`, `hud.yml`, `screen.yml`, `placeholders.yml`, `font-metrics.yml`, tat `nexo-hud` / `tutien-hud` / `web-editor` de tranh loi thieu `pack.yml`.
   - `OmniSpawnEggGuard/config.yml`: cau hinh `spawn-worlds` bao ve `spawn` va `lobby`.
   - `OmniStorage/config.yml` va `worth.yml`: doi `Economy.Provider` sang `Vault` thay vi `ShopGUIPlus` (chua cai), giup lenh `/kho` ban vat pham nhan tien Vault on dinh.
   - `OmniGarden`: dong bo du 45 tep schematic cay (`tree-lv1..8`, `tree-t2..t5`) va `ui.yml`, `watering.yml`, `schematics.yml` (sua loi `SCHEMATICS_UNAVAILABLE`, dat `assets=READY; templates=66`).
3. **Sua loi kinh te, cua hang va giao dien `zMenu` / `OmniCrates`**:
   - Bo sung `OmniStore.jar` (sach ma theo doi ngam) va `OmniDonateCore.jar` de cac nut `/rank`, `/cshop`, `/key`, `/mocnap`, `/napdau` hoat dong ngay.
   - Khoi phuc bang do hiem (`mythic`, `legendary`, `epic`, `rare`, `uncommon`, `common`) cho `OmniCrates` va chuan hoa 248 phan thuong/item fallback vanilla 1.21.11 (nap sach 15 ruong).
   - Sua hanh dong loi `player command as op` trong `zMenu` sang `console_command`, doi ten pattern sang `OMNI-*`, xoa sach thuong hieu cu.
4. **Sua loi tien trinh tan thu Skyblock**:
   - Them 5% `IRON_ORE` vao may sinh quang Bac 1 (`OmniOregen`) va them `WATER_BUCKET` vao ruong dao mac dinh (`SuperiorSkyblock2`) de nguoi choi moi khong bi ket nhiem vu nung sat hoac lam may farm da.
   - Dong bo `OmniTutorial` (`journey.yml`, `profiles/skyblock.yml`) voi `OmniIsland`, `OmniStorage`, `OmniOregen` va xoa thu muc mo coi.
5. **Sua loi NBT 8 the gioi, bao ve Spawn va phan quyen**:
   - Va thieu the NBT `DragonFight` tren toan bo 8 tep `level.dat` (`world`, `spawn`, `lobby`, `Dungeon`, `Dungeon1`, `SkyRootIsland`, `saly`, `test`), dat 0 loi khi tai map.
   - Bo sung 10 diem `/warp` cua `Essentials` (`spawn`, `afk`, `donate`, `trade`, `pvp`, `crate`, `fishing`, `enchant`, `leaderboard`, `dungeon`), vung bao ve `WorldGuard` (`spawn`, `lobby`, `Dungeon`, `Dungeon1`), hologram chao mung `FancyHolograms` tai Spawn, dan duong `TargetTracker` (`SLIME`), va 17 nhom rank `LuckPerms` (`default` + 16 nhom rank khop `TAB`).
   - Tach 7 tep ky nang `MythicLib` phu thuoc `MythicMobs` sang `optional/MythicLib-skills/` de khoi dong doc lap khong con canh bao.

---

## 3. He Sinh Thai 39 Plugin Omni

### 3.1. 30 Plugin Omni hoat dong san trong `plugins/`

| STT | Ten Plugin | Chuc nang chinh |
| :---: | :--- | :--- |
| 1 | `OmniPlatform` | Loi runtime dung chung, SQLite, lich trinh, ngung ro ri tac vu |
| 2 | `OmniIsland` | Mo rong dao SuperiorSkyblock2, 28 buoc tan thu, Codex, khinh khi cau |
| 3 | `OmniStorage` | Kho chua vat pham `/kho`, tu nhat, ban nhanh qua Vault |
| 4 | `OmniOregen` | May sinh quang theo cap do `/ore` |
| 5 | `OmniSkills` | Ky nang, chi so, bang thong so `/skills`, `/stats` |
| 6 | `OmniQuests` | 472 nhiem vu ngay/tuan/thang va minigame `/quests` |
| 7 | `OmniGarden` | Linh Dien va cay phat trien 8 cap tren dao `/garden` |
| 8 | `OmniPets` | Thu cung dong hanh va san khau ap trung `/pet` |
| 9 | `OmniCosmetics` | Ngoai trang, hieu ung, emoji chat, chong spam `/cosmetic` |
| 10 | `OmniCrates` | 15 ruong kho bau va hieu ung mo ruong |
| 11 | `OmniOrder` | Cho dat mua vat pham giua nguoi choi `/order` |
| 12 | `OmniAuctions` | San dau gia vat pham `/ah` |
| 13 | `OmniKits` | He thong goi qua va kit tan thu `/kit` |
| 14 | `OmniBooster` | Tang ti le kinh nghiem, farm, ban kho `/booster` |
| 15 | `OmniSuperAFK` | Khu vuc AFK nhan thuong tu dong `/afk` |
| 16 | `OmniHideName` | An ten va doi biet danh `/hide`, `/nick` |
| 17 | `OmniDMGIndicator` | Hien thi sat thuong noi tren muc tieu |
| 18 | `OmniBuilderWand` | Gay xay dung nhanh tren dao `/bw` |
| 19 | `OmniAutoEvents` | Su kien tu dong tren may chu `/event` |
| 20 | `OmniFunnel` | Theo doi tien trinh nguoi choi tren SQLite |
| 21 | `OmniPackMenu` | Giao dien chon va tai Resource Pack `/pack` |
| 22 | `OmniPrettyEnchants` | Hien thi phu phep gon dep tren mo ta vat pham |
| 23 | `OmniSpawnEggGuard` | Chan dung trung trieu hoi tai khu vuc Spawn/Lobby |
| 24 | `OmniSpawnRespawn` | Hoi sinh an toan khi roi vuc va tai tao nong san Spawn |
| 25 | `OmniBoard` | Bang xep hang hien thi truc quan `/vb` |
| 26 | `OmniTextEngine` | Bo dung chu, HUD, ActionBar va BossBar |
| 27 | `OmniTexel` | He thong giao dien Dialog 1.21.6+ va HUD `/texel` |
| 28 | `OmniTutorial` | Dan duong tan thu tu dong `/ot` |
| 29 | `OmniStore` | Cua hang rank va chia khoa `/store` |
| 30 | `OmniDonateCore` | Pheu cua hang `/cshop`, `/thethang`, `/flashsale`, `/baohiem` |

### 3.2. 8 Plugin Omni tuy chon trong `optional/` (khi cai them `MMOItems` + `MythicMobs`)

- `OmniDungeon206.jar`: Pho ban nhieu ai trong map `Dungeon1`.
- `OmniForge.jar`: Lo ren trang bi MMOItems (`profile: skyblock` da cau hinh san trong `plugins/OmniForge/config.yml`).
- `OmniLeaderMobs.jar`: Bang xep hang sat thuong Boss MythicMobs.
- `OmniMMOUpgrade.jar`: Cuong hoa, bao ho, phan ra va sua chua trang bi MMOItems.
- `OmniRecombobulator.jar`: Nang bac pham chat vat pham MMOItems.
- `OmniStages.jar`: Chuoi ai va Boss theo giai doan MythicMobs.
- `OmniTooltips.jar`: Mo ta so sanh va giam dinh vat pham MMOItems.
- `OmniCraftUpgrade.jar`: Che tao va doi nguyen lieu MMOItems.

### 3.3. 1 Plugin cum MySQL trong `optional-network-mysql/`

- `OmniBattlePass.jar`: Battle Pass dong bo MySQL cho cum nhieu may chu.

---

## 4. Bo Dao va Ban Do

- 4 mau dao SuperiorSkyblock2 nam trong `plugins/SuperiorSkyblock2/schematics/` (co the xem truoc 3D truc tiep tai `islands.html`).
- 2 mau dao WorldEdit nam trong `plugins/FastAsyncWorldEdit/schematics/` (`dao.schem`, `dao1.schem`).
- 8 the gioi da lam sach playerdata va va NBT: `world`, `spawn`, `lobby`, `Dungeon`, `Dungeon1`, `SkyRootIsland`, `saly`, `test`.
