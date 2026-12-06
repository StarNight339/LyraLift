# LyraLift — แผนงาน

> Paper plugin (26.3, Java 25) **อุ้ม / แบก / ขี่หลัง ผู้เล่น** พร้อมท่าทางจริงด้วย skin ของผู้เล่น ผ่านระบบ emote ของ **OrionRP**
> ใช้ได้โดยไม่มี OrionRP (ท่า vanilla) แต่ถ้ามี OrionRP จะได้อนิเมชั่นเต็มรูปแบบ
> สถานะ: **วางแผน** (2026-12-06) — ยังไม่เริ่มเขียนโค้ด

---

## 1. เป้าหมาย

1. อุ้มผู้เล่นได้หลายท่า: **อุ้มแบบเจ้าสาว**, **แบกบ่า**, **ขี่หลัง** (และ **ลาก** สำหรับคนล้ม — phase หลัง)
2. ท่าทางเห็นจริงทั้งคนอุ้มและคนถูกอุ้ม: ใช้ rig skin ผู้เล่นของ OrionRP (`emote/`) ที่ **เดินตามได้** + ท่าเดิน/ยืนสลับตามความเร็ว
3. **ต้องยินยอม** และ **หนีได้เสมอ** — ห้ามกลายเป็นเครื่องมือลักพาตัว/ก่อกวน
4. ปลอดภัยกับ server: ไม่ค้างล่องหน, ไม่ทิ้ง entity, ไม่ใช้เป็นช่องโหว่ (ข้ามกำแพง, หนี combat, เข้าเขตห้าม)
5. API + event ให้ plugin อื่น (ระบบล้ม/หมอ/RP) สั่งอุ้มได้

## 2. สถาปัตยกรรม

```
┌───────────────┐  playEmote(..., follow)  ┌───────────────────────────────┐
│ LyraLift      │ ───────────────────────▶ │ OrionRP                       │
│  LiftManager  │  registerZip(lyralift)   │  EmoteManager (rig skin)      │
│  Requests     │ ───────────────────────▶ │  ModelEngine (interpolation)  │
│  Guards       │  hud(), furnitureId()    │  Hud / Furniture / Pack       │
└───────────────┘                          └───────────────────────────────┘
```

- **repo แยก** `StarNight339/LyraLift` → jar `LyraLift-<version>.jar`
  - ได้ `orionrp-api` จาก GitHub Packages (OrionRP publish ไว้แล้วใน `orionrp-api/build.gradle.kts`) หรือ `mavenLocal()` ตอนพัฒนา
    (`./gradlew :orionrp-api:publishToMavenLocal` ใน OrionRP)
  - CI: checkout OrionRP แล้ว `publishToMavenLocal` ก่อน build (ไม่ต้องใช้ token อ่าน package ข้าม repo)
  - `compileOnly("dev.orionrp:orionrp-api:<version>")`, `plugin.yml`: `softdepend: [OrionRP, WorldGuard, PlaceholderAPI]`
  - class ที่ import OrionRP แยกไว้ใน `hook/OrionHook` เรียกเฉพาะเมื่อ `OrionRP.available()` (แบบเดียวกับ CelestiRift)
  - Phase L0 (§3) ทำใน repo OrionRP; LyraLift ต้องใช้ OrionRP เวอร์ชันที่มี `EmoteOptions` ขึ้นไป
- **ตำแหน่งจริง (server-side)**: คนถูกอุ้มนั่งบน *seat* (ItemDisplay ว่าง, `persistent=false`) ที่ teleport ทุก tick
  ไปที่ `carrier + offset(ท่า)` ด้วย `TeleportFlag.EntityState.RETAIN_PASSENGERS`, `teleportDuration=1`
  → hitbox, chunk loading, เสียง ตามคนอุ้มจริง
- **ภาพ (client-side)**:
  - มี OrionRP: คนอุ้มและคนถูกอุ้มล่องหน, rig skin 2 ชุดเล่นท่า `<style>_holder` / `<style>_held` (+ `_walk`)
  - ไม่มี OrionRP (fallback): คนถูกอุ้มนั่งบน seat (ท่านั่ง vanilla), คนอุ้มเห็นถือ *หน้าไม้ขึ้นสาย* แบบ fake
    (`sendEquipmentChange` ให้คนอื่นเท่านั้น → แขนยื่นสองข้าง, ไม่แตะ inventory จริง)

## 3. สิ่งที่ต้องเพิ่มใน OrionRP ก่อน (Phase L0)

ตอนนี้ emote หยุดเมื่อขยับ (`EmoteManager.onMove`, `MOVE_LIMIT 0.1`) และ rig แบบ transient ไม่ตามใคร → เพิ่ม:

| สิ่งที่เพิ่ม | รายละเอียด |
|---|---|
| `EmoteOptions` (api) | `follow` (rig ขี่/ตาม entity แทนยืนนิ่ง), `anchor` (entity ที่ตาม — ปกติตัวเอง, คนถูกอุ้ม = คนอุ้ม), `offset` (forward/up/side ตามทิศลำตัว anchor), `yawOffset`, `stopOnMove/Sneak/Damage/Teleport` (ปิดได้ทีละอัน), `hideFromSelf` (หัว/ทั้งตัว) |
| `playEmote(Player, String, EmoteOptions)` | overload ใหม่, ของเดิมใช้ค่า default = พฤติกรรมเดิม |
| `setEmoteAnimation(Player, String)` | สลับท่าแบบไม่สร้าง rig ใหม่ (ยืน ↔ เดิน) พร้อม blend สั้นๆ (`apply(..., ticks)` ที่มีอยู่) |
| `EmoteStopEvent(player, emote, reason)` | reason: `MOVE, SNEAK, DAMAGE, TELEPORT, WORLD, DEATH, QUIT, REPLACED, API, ENDED` — LyraLift ใช้รู้ว่าโดนขัด |
| follow ทุก 1 tick สำหรับ rig ที่ follow | `ModelEngine.follow` ตอนนี้ทุก `PERIOD=2` tick; rig ที่ตามคนเดินต้องลื่นกว่า → per-instance period |
| ซ่อนชุด/ของในมือ ตอน follow | ใช้ `hideEquipment` + `PlayerTrackEntityEvent` เดิม, re-send หลัง `PlayerItemHeldEvent`/`EntityEquipmentChangedEvent` |
| `/emote` ปกติห้ามเล่นตอนถูกอุ้ม | `isEmoting` + flag `locked` กันผู้เล่นสั่ง emote ทับท่าอุ้ม |

## 4. ระบบหลัก

### 4.1 ท่าอุ้ม (`styles.yml`)
| ท่า | offset (forward, up, side) | คนอุ้มช้าลง | กระโดด | ใช้มือ |
|---|---|---|---|---|
| `bridal` อุ้มเจ้าสาว | 0.45, 0.85, 0 | -25% | ได้ | ไม่ได้ (2 มือ) |
| `shoulder` แบกบ่า | 0.05, 1.35, 0.25 | -35% | ไม่ได้ | มือซ้ายไม่ได้ |
| `piggyback` ขี่หลัง | -0.35, 0.9, 0 | -15% | ได้ | ได้ |
| `drag` ลาก (L4) | -0.9, 0.0, 0 | -50% | ไม่ได้ | ได้ |

- แต่ละท่า = animation ใน `emotes/lyralift.bbmodel` ที่ LyraLift ส่งเข้า OrionRP ด้วย `registerZip("lyralift", ..., 100)`:
  `bridal_holder`, `bridal_holder_walk`, `bridal_held`, `shoulder_*`, `piggyback_*`
- admin ใส่ไฟล์ทับ (priority 1000 ของ `assets/`) หรือเพิ่มท่าใหม่ใน `styles.yml` ได้
- ตั้ง permission รายท่า `lyralift.style.<name>`

### 4.2 ขออุ้ม / ยินยอม
- **ย่อ + คลิกขวาผู้เล่น (มือว่าง)** หรือ `/lift <player> [style]` → อีกฝ่ายได้ข้อความกด `[ยอมรับ] [ปฏิเสธ]` (หมดเวลา 20 วิ)
- คนถูกขอก็ขอให้ถูกอุ้มได้: `/lift ask <player> [style]` (เช่น "อุ้มหน่อย")
- `/lift toggle` ไม่รับคำขอทั้งหมด, `/lift auto <player>` ยอมรับคนนี้อัตโนมัติ (คู่รัก/เพื่อน, ล้างตอน logout หรือเก็บใน PDC ตาม config)
- ระหว่างอุ้ม: คนอุ้ม **ย่อ + คลิกขวา** หรือ `/lift drop` = วางลง, `/lift style <style>` = เปลี่ยนท่า (ถ้าคนถูกอุ้มยอมรับ-ไว้แล้ว)

### 4.3 หนี (struggle)
- คนถูกอุ้ม **กด shift รัวๆ**: ทุกครั้งเพิ่มแถบหนี (config `struggle.presses: 6` ภายใน `struggle.window: 3s`) → หลุด
- แถบแสดงบน HUD ของ OrionRP (`hud(player, "lyralift", ..., x)` + glyph `lyralift:struggle_full/empty`)
- ตั้ง `struggle.instant: true` = shift ครั้งเดียวหลุด (server ที่ไม่ใช่ RP จริงจัง)
- ข้าม struggle ได้เฉพาะ API (`force=true`, เช่น ผู้เล่นสลบจาก plugin หมอ) — ไม่มีคำสั่งผู้เล่นที่ทำได้

### 4.4 วางลงอย่างปลอดภัย
- หา block ว่าง 2 ช่องหน้าคนอุ้ม → ข้างๆ → ที่ยืนคนอุ้ม; ห้ามวางใน lava/ไฟ/void/กำแพง
- ตั้ง `fallDistance=0` ตอนวาง, กันโดน fall damage ช่วง 1 วิ
- **วางบนเฟอร์นิเจอร์ OrionRP**: คลิกขวา furniture ที่นั่งได้ (`furnitureId` + seat) ระหว่างอุ้ม → วางคนนั้นนั่งบนเก้าอี้/เตียง

## 5. ระบบป้องกัน

### 5.1 ยินยอม & ก่อกวน
- ยินยอมเป็นค่าเริ่มต้นเสมอ; bypass ได้แค่ `lyralift.bypass.consent` (default **false** แม้แต่ op) หรือ API `force`
- คำขอค้างได้ทีละ 1 ต่อคู่, cooldown ขอซ้ำคนเดิม 10 วิ, ปฏิเสธ 3 ครั้ง = เงียบ 5 นาที (กัน spam)
- คนถูกอุ้มหนีได้เสมอ (§4.3), เวลาอุ้มสูงสุด `max-duration: 10m` (0 = ไม่จำกัด)
- admin: `/lift release <player>`, `/lift releaseall`

### 5.2 สถานะที่อุ้ม/ถูกอุ้มไม่ได้
- ทั้งสองฝ่าย: spectator, นอน, ขี่พาหนะอื่น, ร่อน elytra, ว่ายน้ำ/อยู่ในน้ำลึก (config), กำลังอุ้มหรือถูกอุ้มอยู่ (**ห้ามซ้อนเป็นหอคอย**)
- ระยะ ≤ 3 บล็อก + มองเห็นกัน (`hasLineOfSight`) — กันอุ้มทะลุกำแพง
- **combat tag**: โดน/ตี PvP ภายใน 10 วิ → อุ้มไม่ได้ และถ้าถูกตีระหว่างอุ้ม: `on-damage: drop | keep` (default drop)
- โลก: `worlds.whitelist` / `blacklist`, gamemode ที่อนุญาต

### 5.3 พื้นที่ป้องกัน
- **WorldGuard**: flag `lyralift-carry` (allow/deny) ลงทะเบียนตอน `onLoad`
  - deny = เริ่มอุ้มไม่ได้, เดินเข้าเขต deny ขณะอุ้ม → วางลงที่ขอบเขต (ก่อนข้าม)
  - กันพาคนเข้าบ้าน/คุกคนอื่น: flag `lyralift-carry-entry` สำหรับห้ามพาคนที่ไม่ใช่สมาชิก region เข้า
- plugin ป้องกันอื่น: ยิง `LiftStartEvent` (cancellable) ให้ hook เองได้

### 5.4 ช่องโหว่
- **teleport ทุกแบบของคนอุ้ม** (ender pearl, `/tp`, `/home`, portal, chorus) → วางลงก่อน teleport — กันลักพาตัวข้ามโลก/เข้าบ้าน
- คนถูกอุ้ม: ห้าม interact block / เปิดกล่อง / วาง-ทุบ / ตีคนอุ้ม (ตำแหน่งลอยอยู่ใกล้กำแพง → กันเปิดกล่องทะลุ)
- **คำสั่งระหว่างอุ้ม**: `blocked-commands` (ค่าเริ่มต้น `/home /spawn /tpa /warp /back`) → ปฏิเสธ หรือ `on-command: drop`
- seat ติด block (`isInsideBlock` ที่หัวคนถูกอุ้ม) → ขยับ offset เข้าหาคนอุ้ม; ยังติด → วางลง (กัน suffocation / มองทะลุกำแพง)
- `EntityDismountEvent` ของคนถูกอุ้ม: cancel ทุกครั้ง ยกเว้น LyraLift สั่งเอง (กัน dismount packet แล้วค้างในกำแพง)
- คนอุ้มบิน/creative fly → วางลง (config)

### 5.5 ไม่ค้าง / ไม่รั่ว
- seat, rig = `persistent=false`, ไม่ save ลงโลก
- attribute speed/jump ใช้ `addTransientModifier` (หายเมื่อ restart)
- marker ใน PDC ของผู้เล่น `lyralift:state` → ตอน join ถ้ามี marker: ลบ invisibility ที่ LyraLift ใส่, ลบ modifier, ส่ง equipment จริงกลับ (กัน server crash แล้วค้างล่องหน)
- logout ฝ่ายไหนก็ได้ → วางลงอย่างปลอดภัยก่อน, ตาย → ปล่อย, `onDisable` → ปล่อยทั้งหมด
- OrionRP rebuild / disable → LyraLift ฟัง `PluginDisableEvent` → ปล่อยทุกคู่ แล้วใช้ fallback

### 5.6 ประสิทธิภาพ
- task เดียวทุก tick ทำงานเฉพาะเมื่อมีคู่อุ้ม, ไม่มีคนเห็นใน 64 บล็อก → rig ไม่อัปเดต (ModelEngine ทำอยู่แล้ว)
- จำกัด `max-active: 50` คู่ต่อ server

## 6. ฟีเจอร์เพิ่มเติม

| ฟีเจอร์ | Phase |
|---|---|
| HUD: "กำลังอุ้ม **X**" / "ถูก **X** อุ้ม" + แถบหนี (glyph ใน pack ของ LyraLift) | L2 |
| เสียง/particle ตอนยก/วาง (ตั้งใน `styles.yml`) | L2 |
| ท่าเดิน/ยืนสลับตามความเร็ว (`_walk`), ท่าวิ่งถ้าอนุญาต sprint | L2 |
| วางบนเฟอร์นิเจอร์ OrionRP (เก้าอี้/เตียง) | L4 |
| **โยน** `/lift throw` (velocity ตามทิศมอง, default ปิด, มี cooldown, ไม่ทำ fall damage ตาม config) | L4 |
| อุ้ม mob/สัตว์เลี้ยง (`lyralift.carry.entity`, whitelist ชนิด, ใช้ `attachModel` ไม่ได้ → seat + ท่า holder อย่างเดียว) | L4 |
| ลาก (`drag`) สำหรับคนล้ม — integration ระบบ downed ผ่าน API | L4 |
| PlaceholderAPI: `%lyralift_carrying%`, `%lyralift_carried_by%`, `%lyralift_style%` | L3 |
| ภาษา `messages.yml` (ไทย/อังกฤษ, MiniMessage + `<glyph:x>`) | L1 |
| สถิติ (อุ้มรวมกี่ครั้ง/ระยะทาง) เก็บใน PDC | L4 |

## 7. API (`dev.lyralift.api` ใน jar เดียวกัน)

```java
LyraLift api = LyraLift.get();
api.carry(carrier, target, "bridal", /*force*/ true);   // ข้ามการยินยอม (ใช้กับคนสลบ)
api.drop(carrier, DropReason.API);
api.carrierOf(target); api.carriedBy(carrier); api.isCarrying(p); api.styles();
```
| Event | cancel ได้ |
|---|---|
| `LiftRequestEvent` (ก่อนส่งคำขอ) | ✓ |
| `LiftStartEvent` (ก่อนเริ่มอุ้ม — hook ป้องกันพื้นที่) | ✓ |
| `LiftStyleChangeEvent` | ✓ |
| `LiftEndEvent(reason)` — DROP, STRUGGLE, DAMAGE, TELEPORT, REGION, COMMAND, QUIT, DEATH, TIMEOUT, ADMIN, API, DISABLE | |

## 8. คำสั่ง & permission

| คำสั่ง | permission (default) |
|---|---|
| `/lift <player> [style]`, `/lift ask <player> [style]` | `lyralift.use` (ทุกคน) |
| `/lift accept\|deny [player]`, `/lift drop`, `/lift style <style>` | `lyralift.use` |
| `/lift toggle`, `/lift auto <player>` | `lyralift.use` |
| `/lift throw` | `lyralift.throw` (op) |
| `/lift release <player>`, `/lift releaseall`, `/lift reload` | `lyralift.admin` (op) |
| ท่า | `lyralift.style.<name>` (ทุกคน) |
| ข้ามยินยอม | `lyralift.bypass.consent` (**false**) |
| ไม่ถูกอุ้มเลย (staff) | `lyralift.immune` (false) |

## 9. config.yml (ร่าง)

```yaml
request: { timeout: 20s, cooldown: 10s, deny-mute-after: 3, deny-mute: 5m }
struggle: { instant: false, presses: 6, window: 3s }
max-duration: 10m
max-distance: 3.0
require-line-of-sight: true
combat-tag: 10s
on-damage: drop            # drop | keep
on-command: deny           # deny | drop
blocked-commands: [home, spawn, tpa, tpaccept, warp, back]
drop-on-flight: true
allow-in-water: false
worlds: { mode: blacklist, list: [] }
max-active: 50
fallback-animation: true   # หน้าไม้ fake เมื่อไม่มี OrionRP
orionrp: { animations: true, hud: true, furniture-place: true }
```

## 10. Phase การทำงาน

| Phase | งาน | ทดสอบ |
|---|---|---|
| **L0** (OrionRP) | `EmoteOptions` follow/anchor/offset, `setEmoteAnimation`, `EmoteStopEvent`, follow ทุก tick, lock emote | unit test offset math, rig ตามการหมุนลำตัว |
| **L1** | โครง Gradle + CI ของ repo นี้, LiftManager (seat + teleport), คำขอ/ยินยอม, drop/struggle, safe drop, messages, fallback หน้าไม้ | unit test safe-drop search, request state machine |
| **L2** | hook OrionRP: `lyralift.bbmodel` 3 ท่า (+walk), registerZip, rig 2 ชุด, HUD + glyph, เสียง | ทดสอบใน client จริง: ทิศ rig, ความลื่นตอนเดิน, มุมกล้องคนถูกอุ้ม |
| **L3** | ระบบป้องกัน §5 ทั้งหมด, WorldGuard flags, PAPI, API + events, README | test matrix ช่องโหว่ §5.4 ทีละข้อ |
| **L4** | วางบนเฟอร์นิเจอร์, โยน, ลาก, อุ้ม mob, สถิติ | |

## 11. ความเสี่ยง / ต้องเช็คก่อน

- rig ตามคนเดินลื่นไหม: teleport + interpolation 1 tick อาจกระตุกเมื่อ ping สูง → ลองทั้ง follow 1 tick และให้ rig **ขี่** seat (client ทำ interpolation ของ passenger เอง)
- rig ของ OrionRP ยังไม่เคยทดสอบกับ client จริง (ทิศหน้า, rotation หลายแกน) — L2 ขึ้นกับผลนี้
- มุมกล้องคนอุ้ม (first person): เห็นแขน rig ลอยหน้ากล้องหรือไม่ → อาจต้องซ่อน rig ทั้งชุดจากเจ้าของ (`hideFromSelf: all`)
- คนถูกอุ้มนั่ง seat → กล้องสูง/ต่ำตาม offset; ท่า bridal (นอน) แต่กล้องยังตั้งตรง — ยอมรับได้
- ผู้เล่น Bedrock (Geyser) ไม่มี skin texture แบบ Java → ใช้ fallback skin ของ OrionRP
- `setPose`/ท่า vanilla ของคนถูกอุ้มเมื่อไม่มี OrionRP จำกัดอยู่ที่ท่านั่ง
- build: sandbox ที่ใช้พัฒนายังโหลด Paper API ไม่ได้ → compile/test ผ่าน GitHub Actions ของ repo นี้ (upload jar เป็น artifact)
