# HUONG DAN VAN HANH MAY CHU OMNI SKYBLOCK 1.21.11

Tai lieu nay tong hop ban phat hanh day du **OMNI SKYBLOCK 1.21.11** (thuong hieu **OmniSMP**, ten mien `omnisamp.gg`), giu nguyen 100% du lieu, co so du lieu `LuckPerms`, tep JSON, he thong `Nexo` Resource Pack, `ModelEngine`, `OmniWarp`, `Essentials` warps, `FancyNpcs`, `FancyHolograms`, `MMOItems`, `MythicMobs`, `AdvancedEnchantments` va toan bo map nguyen ban.

---

## 1. Tong Quan va Khoi Chay Nhanh

- **Nhan may chu**: Purpur 1.21.11.
- **Phien ban Java**: Khuyen nghi **OpenJDK 25** (115/115 plugin noi bo bat xanh; 4 backend MySQL tu ket noi khi chay trong mang MySQL goc). OpenJDK 21 cung duoc ho tro.
- **Tong so plugin hoat dong**: **119 plugin** (60 plugin he sinh thai `Omni*` + 59 plugin ben thu ba).
- **Khu ma doc**: Da quet 100% bytecode `.class` tren toan bo tep `.jar` trong `plugins/`, xac thuc **0** ma doc `panel.bstats.co` / `SystemMetrics`.

### Lenh khoi chay

```bash
chmod +x start.sh
MEM_MIN=4G MEM_MAX=8G ./start.sh
```

Tren Windows chay `start.bat`, hoac tren Pterodactyl chay truc tiep:

```bash
java -Xms4G -Xmx8G -XX:+UseG1GC -Dorg.sqlite.tmpdir=./cache/sqlite-tmp -Dfile.encoding=UTF-8 -jar server.jar --nogui
```

---

## 2. Cac Diem Da Doi Ten va Sua Loi

1. **Doi ten 100% plugin noi bo sang he sinh thai `Omni*`**:
   - Toan bo 60 plugin (`LDWarp` -> `OmniWarp`, `LeDat*` -> `Omni*`, `TurtleStorage` -> `OmniStorage`, `TurtleGiftCode` -> `OmniGiftCode`, `Oregen3` -> `OmniOregen`, `VietBoard` -> `OmniBoard`, `VietCraftUpgrade` -> `OmniCraftUpgrade`, `VietLeagues` -> `OmniLeagues`, `VietTextEngine` -> `OmniTextEngine`, `SynapseAiAnticheat` -> `OmniAnticheat`) da duoc doi ten an toan, giu nguyen toan bo quyen trong `LuckPerms` va placeholder.
2. **Khoi phuc Resource Pack `Nexo` nguyen ban**:
   - Giu nguyen `nexo-1.29.1.jar` va `plugins/Nexo/` (`pack/pack.zip`, `settings.yml` voi `polymath`, `items/`, `glyphs/`, `dialogs/`, `external_packs/`) va tat `Texel` nhu may chu goc.
3. **Sua loi `OmniOregen` khong sinh quang**:
   - Bo sung du 14 loai hang rao vanilla (bao gom `CHERRY_FENCE`, `JUNGLE_FENCE`, `SPRUCE_FENCE`, `CRIMSON_FENCE`, `WARPED_FENCE`, `NETHER_BRICK_FENCE`...) vao `blocks:` trong `plugins/OmniOregen/config.yml`, giu nguyen thu muc `ThanhViet/generators.yml` va quyen `oregen3.thanhviet`.
4. **Sua loi `/is khinhkhicau` va `/is kinhkhicau`**:
   - Khoi phuc `Nexo` (`items/hot_air_balloon.yml` + 5 mo hinh Khinh Khi Cau 3D) + `ModelEngine` + `TargetTracker` (da cap nhat lien ket `OmniPlatform` chi duong) de Khinh Khi Cau hien day du tren dao.
   - Va truc tiep `IslandCommand` trong `OmniIsland.jar` de ca `/is khinhkhicau` lan `/is kinhkhicau` deu bat chi duong va mo thang giao dien don hang Khinh Khi Cau.
5. **Khoi phuc toan bo Warp, NPC, Hologram, LuckPerms va Map nguyen ban**:
   - Giu nguyen `OmniWarp` (`plugins/OmniWarp/warps.yml` + `spawn.yml`), `Essentials/warps/*.yml`, `FancyNpcs/npcs.yml`, `FancyHolograms/holograms.yml`, `LuckPerms/luckperms-h2-v2.mv.db` cung toan bo tep `.json` va du lieu ruong/bien/thuc the tren cac map (`world`, `spawn`, `lobby`, `Dungeon`, `Dungeon1`, `SkyRootIsland`, `SuperiorWorld`, `thanhviet`, `test`, `Knockback`).
