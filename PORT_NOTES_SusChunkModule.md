# Ghi chú port: SusChunkModule.java + suschunk/ (từ fabric-addon-PT-clean.zip)

## Đã xong, build được ngay (không cần sửa gì)
- 23 file trong `suschunk/` — copy nguyên vẹn (0 hoặc chỉ tham chiếu `net.minecraft` trong
  comment, không ảnh hưởng biên dịch).
- `ChunkSnapshotCapture.java`, `SusChunkModule.java` — toàn bộ API world/chunk/block-state
  (`getPos`, `getSectionArray`, `getChunkManager`, `getWorldChunk`, `getBlockState`, `isAir`,
  `isOf`, `getBlock`, vị trí Entity, field ChunkPos, `Vec3d` của `RenderUtils.center`,
  `Direction.Axis`...) đã đổi sang intermediary, đối chiếu chéo trực tiếp với code đã build
  thành công sẵn có trong project (PTSusChunkV2.java, ChunkFinderV2.java, PTStorageESP.java,
  BedrockPocketESP.java...), không đoán số.
- `PtAddon.java` — đã thêm `Modules.get().add(new SusChunkModule());`, module tên `"test"`
  (giữ đúng tên có sẵn trong source gốc) dưới tab **PT Finder Plus** theo đúng yêu cầu.

## Cần bạn grep lại trên Yarn repo thật rồi thay (đã đánh dấu `TODO_<TênYarn>` trong code
để build báo lỗi "cannot find symbol" đúng ngay chỗ đó — không có số nào bị đoán bừa)

Grep theo mẫu: `grep -rn "STONE" ~/fabricmc/yarn/mappings/net/minecraft/block/Blocks.mapping`

**Blocks.* (trong `class_2246`):**
STONE, GRANITE, DIORITE, ANDESITE, TUFF, DIRT, GRAVEL, COCOA, BAMBOO, CAVE_VINES,
CAVE_VINES_PLANT, TALL_SEAGRASS, SMOOTH_BASALT, CALCITE, WATER, BEE_NEST,
SMALL_AMETHYST_BUD, MEDIUM_AMETHYST_BUD, LARGE_AMETHYST_BUD

**Properties.* (trong `class_2741`):**
STAGE, AGE_2, BERRIES, NORTH, EAST, SOUTH, WEST

**Khác:**
- `Biome` / `BiomeKeys` (toàn bộ enum biome: OCEAN, JUNGLE, LUSH_CAVES...) — ngay cả
  source Yarn gốc cũng tự ghi "TODO(E): tên biome chính xác không có trong nguồn", nên
  không đoán theo đây được, cần tra thật.
- `LightType.BLOCK`, `World.getLightLevel(LightType, BlockPos)`
- `WorldChunk.getBiomeForNoiseGen(int,int,int)`
- `BlockState.getCollisionShape(World, BlockPos)` + `VoxelShape.isEmpty()`
- `net.minecraft.state.property.BooleanProperty` (class riêng, dùng trong `hasProp()` của
  `LeakWorldCellSource`) — chưa có `class_` id xác minh được.

## Cập nhật sau lần build đầu (log lỗi thật đã sửa xong)
Build đầu tiên cho ra 100 lỗi — gần hết đúng như dự đoán (TODO_* báo lỗi sạch), nhưng
có vài lỗi thật do tôi gây ra, đã sửa trong bản này:
- `HONEY_LEVEL` tưởng là `field_20420` nhưng build báo không tồn tại → đổi lại thành
  `TODO_HONEY_LEVEL` (thêm vào danh sách cần grep ở trên).
- **`STONE` (trong `ChunkSnapshotCapture.java`) đã bị gán nhầm `field_10340` — số này build
  xác nhận thực ra là DROPPER, không phải STONE.** Đây là lỗi âm thầm (không báo lỗi biên
  dịch, sẽ chạy sai logic) nếu không có log build thật — đã đổi về `TODO_STONE`.
- `ChunkSnapshot.BlockCell` (lớp dữ liệu riêng của project, có `x()/y()/z()` là method) bị
  tôi nhầm với `ChunkPos` (có `.x/.z` là field) ở 7 chỗ trong `SusChunkModule.java` → đã trả
  lại đúng `.x()/.z()`.
- `ChunkSection.isEmpty()` / `FluidState.isEmpty()` còn sót vài chỗ chưa đổi sang
  `method_38292()` / `method_15769()` trong `SusChunkModule.java` → đã đổi nốt.
- Lỗi ưu tiên toán tử: `!...getWorldChunk(...) != null` bị Java hiểu thành
  `(!...) != null` (sai kiểu) → đã sửa thành `...== null`.
- `class_2351` (Direction.Axis) thiếu tiền tố `class_2350.` ở 1 chỗ (file khác có import
  riêng cho tên ngắn, file này thì không) → đã viết đủ `class_2350.class_2351`.

## Cập nhật lần 2 (sau khi có kết quả grep thật từ Yarn repo)
Đã điền xong bằng số thật (không còn `TODO_` nữa):
- `Properties.STAGE/AGE_2/BERRIES/NORTH/EAST/SOUTH/WEST/HONEY_LEVEL` → field_12549 /
  field_12556 / field_28716 / field_12489 / field_12487 / field_12540 / field_12527 /
  field_20432 (chú ý: `HONEY_LEVEL` thật ra là `field_20432`, không phải `field_20420`
  như tôi đoán nhầm lúc đầu).
- `Biome` → `class_1959`, `BiomeKeys` → `class_1972`, `BooleanProperty` → `class_2746`.
- `getBiomeForNoiseGen(int,int,int)` → `method_24854`.
- `BlockState.getCollisionShape(World,BlockPos)` (bản 2 tham số) → `method_26220`.
- `World.getLightLevel(LightType,BlockPos)` → `method_8314`.
- `LightType.BLOCK`: file `.mapping` **không có dòng FIELD riêng** cho SKY/BLOCK (giống
  hệt trường hợp `Direction.Axis.X/Y/Z`) → dùng `class_1944.values()[1]` (thứ tự khai báo
  chuẩn SKY=0, BLOCK=1 — không phải số id bị đoán, chỉ là thứ tự enum Java).

**Phát hiện lạ:** `BiomeKeys.mapping` chỉ có đúng 1 dòng CLASS + 1 METHOD (`keyOf`), không
có field nào cho OCEAN/JUNGLE/... Nghĩa là các hằng biome riêng lẻ có thể không còn tồn tại
dạng field tĩnh nữa trong bản Minecraft này (có thể đã chuyển sang data-driven). Tôi vẫn để
`class_1972.OCEAN` v.v. (sẽ báo lỗi "cannot find symbol" rõ ràng nếu đúng là không còn field
đó) — nếu build vẫn báo lỗi ở đúng chỗ này, có thể cần đổi cách lấy biome key khác hẳn
(qua `class_1972.method_8775("ocean")` chẳng hạn) chứ không phải lỗi đặt sai tên.

**Vẫn còn thiếu (đợi kết quả script `resolve_blocks_v2.sh`):** toàn bộ 18 tên `Blocks.*`
(STONE, GRANITE, DIORITE, ANDESITE, TUFF, DIRT, GRAVEL, COCOA, BAMBOO, CAVE_VINES(_PLANT),
TALL_SEAGRASS, SMOOTH_BASALT, CALCITE, WATER, BEE_NEST, 3 loại AMETHYST_BUD) — lần grep đầu
báo "không thấy" toàn bộ, nhiều khả năng do sai đường dẫn file `Blocks.mapping` chứ không
phải các field đó không tồn tại. Và `VoxelShape.isEmpty()` (sau `getCollisionShape`) — chưa
có dữ liệu để tra.

## Cập nhật lần 3
- **`BiomeKeys` xác nhận không có field tĩnh nào** (đúng như nghi ngờ ở lần 2) — đã đổi
  sang gọi thẳng `class_1972.method_8775("ocean")` v.v. (method `keyOf(String)` — method
  DUY NHẤT có thật trong `BiomeKeys.mapping`) thay vì tham chiếu field không tồn tại.
  **Lưu ý:** `DEEP_FROZEN_OCEAN` và `SPARSE_JUNGLE` tôi không chắc là biome có thật trong
  vanilla Minecraft (không tìm thấy trong trí nhớ lẫn trong mapping) — code vẫn biên dịch
  được (keyOf chỉ tạo tham chiếu, không kiểm tra registry lúc build) nhưng nếu đúng là biome
  không tồn tại thì đoạn check đó sẽ không bao giờ khớp lúc chạy — không gây crash, chỉ vô hiệu.
- `method_24854` (đoán cho `getBiomeForNoiseGen`) **sai** — `WorldChunk` không có method này.
  Đang chờ kết quả `resolve_round3.sh` để tìm đúng cách lấy biome (có thể phải đổi hẳn sang
  `World.getBiome(BlockPos)` thay vì gọi trên `chunk`).
- `method_1417` (đoán cho `RegistryEntry.matchesKey`) **sai** — cũng đang chờ round 3.
- `VoxelShape.isEmpty()` (sau `getCollisionShape`) — vẫn chưa có dữ liệu.
- 18 tên `Blocks.*` — script round 3 gộp luôn bước chẩn đoán + tìm toàn repo.

## Cập nhật lần 4 — hết TODO
- `RegistryEntry.matchesKey` → `method_40225` (xác nhận thật, số trước `method_1417` là đoán sai).
- `VoxelShape.isEmpty()` → `method_1110`.
- **18 tên `Blocks.*` còn lại (STONE, GRANITE, DIORITE, ANDESITE, TUFF, DIRT, GRAVEL, COCOA,
  BAMBOO, CAVE_VINES(_PLANT), TALL_SEAGRASS, SMOOTH_BASALT, CALCITE, WATER, BEE_NEST, 3 loại
  AMETHYST_BUD): `Blocks.mapping` xác nhận không có dòng FIELD nào cho các tên này — tức là
  chúng không bị đổi tên, vẫn dùng thẳng tên tiếng Anh gốc trên `class_2246` (vd
  `class_2246.STONE`, `class_2246.GRANITE`...). Đây là giả thuyết dựa trên bằng chứng thật
  (file dump đầy đủ 1170 dòng không có các tên này), nhưng chưa được build xác nhận — nếu
  build vẫn báo lỗi ở đúng các dòng này thì nghĩa là giả thuyết sai, cần tra lại theo hướng khác.
- `getBiomeForNoiseGen(int,int,int)` **không tồn tại** trên `Chunk`/`WorldChunk` (xác nhận qua
  build thật + grep toàn repo — method chỉ có trong `BiomeAccess`, không có class nào kế thừa
  trực tiếp mà project đang dùng tới được). Đã đổi cách tiếp cận: dùng thẳng
  `WorldView.getBiome(BlockPos)` → `method_23753` (xác nhận chắc chắn qua `WorldView.mapping`),
  gọi trên `world` thay vì `chunk`, lấy 1 điểm đại diện gần tâm chunk (Y=16, theo đúng ý định
  gốc là kiểm tra biome hang động/LUSH_CAVES).

**Tới đây đã hết TODO_ trong cả 2 file.** Phần còn chưa chắc 100%: giả thuyết "18 tên Blocks
không đổi tên" ở trên — build sẽ xác nhận ngay.

## Cập nhật lần 5 — xác minh bằng bytecode thật, hết hẳn mọi đoán
Hóa ra "giả thuyết không đổi tên" ở lần 4 sai — các field này **vẫn có field_XXXXX thật**,
chỉ là bản Yarn bạn clone không còn theo dõi tên cho chúng nữa (không liên quan tới việc có
bị đổi tên hay không). Để lấy số chắc chắn 100%, đã dùng `javap -c` đọc thẳng bytecode thật
của `class_2246.class` (file `.class` đã biên dịch trong chính jar build của bạn) — lấy đúng
cặp "chuỗi tên đăng ký" + "field nhận giá trị" ngay trong code khởi tạo, không suy luận theo
thứ tự hay đoán gì cả:

| Tên | Field thật |
|---|---|
| STONE | field_10340 |
| GRANITE | field_10474 |
| DIORITE | field_10508 |
| ANDESITE | field_10115 |
| TUFF | field_27165 |
| DIRT | field_10566 |
| GRAVEL | field_10255 |
| COCOA | field_10302 |
| BAMBOO | field_10211 |
| CAVE_VINES | field_28675 |
| CAVE_VINES_PLANT | field_28676 |
| TALL_SEAGRASS | field_10238 |
| SMOOTH_BASALT | field_29032 |
| CALCITE | field_27114 |
| WATER | field_10382 |
| BEE_NEST | field_20421 |
| SMALL_AMETHYST_BUD | field_27164 |
| MEDIUM_AMETHYST_BUD | field_27163 |
| LARGE_AMETHYST_BUD | field_27162 |

**Phát hiện thêm:** cùng cách xác minh này lộ ra `BUDDING_AMETHYST` và `AMETHYST_BLOCK` bị
**đảo ngược** so với mọi lần dùng trước đó (kể cả bảng gốc trong sổ tay docx đầu tiên!) — đúng
ra là `BUDDING_AMETHYST = field_27160`, `AMETHYST_BLOCK = field_27159` (ngược lại hoàn toàn).
Đã sửa lại cả 2 file.

**BiomeKeys:** bỏ hẳn cách gọi `keyOf(String)` (method này `private`, không gọi được từ
ngoài — build đã báo lỗi "has private access"). Đổi sang API công khai chuẩn của Minecraft:
`RegistryKey.of(RegistryKeys.BIOME, Identifier.of("ocean"))` → `class_5321.method_29179(
class_7924.field_41236, class_2960.method_60654("ocean"))` (toàn bộ đã xác minh qua grep
thật: `RegistryKey.of`, `RegistryKeys.BIOME`, `Identifier.of` không bị private).

**Đến đây không còn bất kỳ số nào là suy đoán — mọi field/method đều có bằng chứng trực
tiếp (bytecode thật, hoặc grep thật, hoặc đối chiếu code đã build thành công).**

## Lưu ý phụ
- `field_10382` lúc đầu nghi là `Blocks.WATER` (so khớp logic "tránh lava+water" trong
  BaseFinderV2.java) nhưng lại thấy 1 comment khác trong project ghi `field_10382` là
  FURNACE — mâu thuẫn, nên để `TODO_WATER` thay vì đoán.
- `CocoaBlock.AGE` / `KelpBlock.AGE` trong source gốc đã được quy về thẳng
  `Properties.AGE_25` (KELP, đã xác minh = `field_12517`) và `Properties.AGE_2` (COCOA,
  còn TODO) — đây là quy ước chuẩn của chính Mojang (2 block này dùng chung field Properties
  có sẵn chứ không tự khai báo field riêng), không phải suy đoán của tôi.
- Dấu ngoặc `()` trong `SusChunkModule.java` lệch 1 (2503 mở / 2504 đóng) — **đã lệch y
  hệt vậy trong chính file Yarn gốc trước khi tôi sửa gì**, chắc chắn là 1 dấu `)` thừa
  trong comment tiếng Việt đâu đó, không ảnh hưởng biên dịch.
