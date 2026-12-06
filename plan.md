# LyraLift — แผนงาน

> Paper plugin (26.3, Java 25) **อุ้ม / แบก / ขี่หลัง / ลาก** ผู้เล่น พร้อมท่าทางจริงด้วย skin ของผู้เล่น ผ่านระบบ emote ของ
> **[OrionRP](https://github.com/StarNight339/OrionRP)** — ไม่มี OrionRP ก็ใช้ได้ (ท่า vanilla), รองรับผู้เล่น Bedrock (Geyser/Floodgate) ในอนาคต
> สถานะ: **วางแผน** (2026-12-06) — ยังไม่เริ่ม phase ไหน

สารบัญ: §1 เป้าหมาย · §2 หลักการออกแบบ · §3 สถาปัตยกรรม · §4 สิ่งที่ OrionRP ต้องมี · §5 กลไกอุ้ม · §6 ฟีเจอร์ ·
§7 ระบบป้องกัน · §8 ไม่ให้ 2 plugin พังกัน · §9 Geyser/Bedrock · §10 Integration plugin อื่น · §11 API · §12 คำสั่ง/permission ·
§13 config · §14 Phase · §15 ทดสอบ · §16 ความเสี่ยง

---

## 1. เป้าหมาย

1. อุ้มผู้เล่นได้หลายท่า เห็นท่าจริงทั้งคนอุ้มและคนถูกอุ้ม (rig skin ของ OrionRP ที่ **เดินตามได้** + สลับท่ายืน/เดิน)
2. **ต้องยินยอม** และ **หนีได้เสมอ** — ห้ามกลายเป็นเครื่องมือลักพาตัว/ก่อกวน
3. **gameplay ไม่ขึ้นกับภาพ**: OrionRP พัง/ไม่มี/ผู้เล่นไม่โหลด pack/เป็น Bedrock → การอุ้มยังทำงานเหมือนเดิม แค่ภาพเป็นแบบ vanilla
4. ไม่ค้าง (ล่องหน, speed, entity), ไม่เป็นช่องโหว่ (ข้ามกำแพง, หนี combat, teleport ลักพาตัว)
5. API + event ให้ plugin อื่น (ระบบล้ม/หมอ/RP/NPC) ใช้

## 2. หลักการออกแบบ

| หลักการ | ความหมายในทางปฏิบัติ |
|---|---|
| **LyraLift เป็นเจ้าของ state, OrionRP เป็นแค่ภาพ** | สถานะอุ้ม, seat, การป้องกัน อยู่ใน LyraLift ทั้งหมด; rig ของ OrionRP ลบ/สร้างใหม่ได้ทุกเมื่อโดย gameplay ไม่สะดุด |
| **ภาพเลือกต่อผู้ชม (per-viewer)** | ผู้ชมแต่ละคนอยู่ในกลุ่ม `RIG` (Java + โหลด pack แล้ว) หรือ `VANILLA` (Java ไม่โหลด pack / Bedrock) แล้วเห็นภาพตามกลุ่ม |
| **ลดระดับได้ ไม่ล่ม (graceful degradation)** | ทุกจุดที่เรียก OrionRP/Geyser/WorldGuard อยู่หลัง interface + try/catch; error → fallback + log ครั้งเดียว |
| **ไม่มีอะไรถูกบันทึกลงโลก** | seat/rig `persistent=false`, attribute แบบ transient, marker ใน PDC เพื่อล้างหลัง crash |
| **main thread เท่านั้น, tick task เดียว** | ง่ายต่อการตรวจ race; เตรียมโครงให้ย้ายไป Folia ได้ภายหลัง (§16) |
| **ไม่แตะ inventory จริง** | ภาพทุกอย่างที่เกี่ยวกับของในมือใช้ `sendEquipmentChange` ต่อผู้ชม |

## 3. สถาปัตยกรรม

```
                         LyraLift
┌──────────────────────────────────────────────────────────────────────┐
│ command/   LiftCommand (brigadier)        listener/  Interact, Move,   │
│ request/   RequestBook (pending, cooldown)           Damage, Teleport, │
│ lift/      LiftManager ── Lift (state machine)       Quit, Command ... │
│            SeatDriver (teleport seat/tick)  guard/  Guards (chain)     │
│ visual/    VisualRouter ─┬─ RigVisual ──────────────▶ hook/OrionHook ──┼──▶ OrionRP API
│                          └─ VanillaVisual (seat pose, fake crossbow)   │
│ platform/  PlatformDetector ─ Java / Bedrock ──────▶ hook/FloodgateHook┼──▶ Floodgate API
│ ui/        Prompt ─┬─ ChatPrompt (Java)  └─ FormPrompt (Bedrock)        │
│ hook/      WorldGuardHook, PapiHook, CombatHook, VanishHook (optional) │
│ api/       LyraLift, events (public)                                   │
└──────────────────────────────────────────────────────────────────────┘
```

- repo แยก `StarNight339/LyraLift` → jar `LyraLift-<version>.jar`, package `dev.lyralift`
- โครง Gradle เหมือน OrionRP: Java 25 toolchain, `-Werror` deprecation, run-paper, JUnit 5
- ได้ `orionrp-api` จาก `mavenLocal()` ตอนพัฒนา (`./gradlew :orionrp-api:publishToMavenLocal` ใน OrionRP) หรือ GitHub Packages
  - CI: checkout OrionRP (ref ตาม matrix §8.5) → `publishToMavenLocal` → build LyraLift (ไม่ต้องใช้ token อ่าน package ข้าม repo)
  - `compileOnly` เท่านั้น — **ห้าม shade** orionrp-api เข้า jar (class ซ้ำ = ClassCastException ข้าม classloader)
- `plugin.yml`: `softdepend: [OrionRP, floodgate, Geyser-Spigot, WorldGuard, PlaceholderAPI, CombatLogX, PvPManager]`
- class ที่ import library ภายนอกอยู่ใน `hook/` เท่านั้น และถูกโหลดเมื่อ plugin นั้นเปิดอยู่ (กัน `NoClassDefFoundError`)

### 3.1 Lift state machine

```
REQUESTED ──accept──▶ STARTING ──rig ready / timeout 2s──▶ ACTIVE ──▶ ENDING ──▶ (ลบ)
    │ timeout/deny/cancel          │ guard fail                     │ drop/struggle/guard/quit/...
    ▼                              ▼                                ▼
  (ลบ)                         ENDING                        วางลงอย่างปลอดภัย → ล้างภาพ → ล้าง marker
```
- `STARTING`: seat + gameplay เริ่มทันที, ภาพ RIG รอ skin โหลด (ระหว่างนั้นผู้ชมทุกคนเห็น VANILLA)
- `ENDING` ทำครั้งเดียว (flag กัน re-entry) ไม่ว่าจะมาจาก event ไหน; event ที่เกิดระหว่าง ENDING ถูกละเลย

## 4. สิ่งที่ OrionRP ต้องมี (ทำใน repo OrionRP)

ตอนนี้ emote หยุดเมื่อขยับ (`EmoteManager.onMove`, `MOVE_LIMIT 0.1`), rig แบบ transient ไม่ตามใคร, ภาพเหมือนกันทุกผู้ชม

| Phase | สิ่งที่เพิ่มใน OrionRP | ใช้ทำอะไร |
|---|---|---|
| **O1** | `OrionRP.apiVersion()` (int) + `supports(Capability)` + `pluginVersion()` | LyraLift ตรวจความสามารถก่อนเรียก (§8.1) |
| **O1** | `packStatus(Player)` → `LOADED / PENDING / DECLINED / FAILED / BEDROCK / NOT_SENT` (จาก `PackSender.statuses` ที่มีอยู่) | แบ่งผู้ชม RIG/VANILLA |
| **O2** | `EmoteOptions` (builder): `follow`, `anchor`, `offset(forward, up, side)`, `yawOffset`, `stopOn(Set<StopReason>)`, `hideFromSelf(NONE/HEAD/ALL)`, `hideRealPlayer`, `viewers(Predicate<Player>)`, `lockCommand` | rig เดินตามคนอุ้ม, ตำแหน่งตามท่า, ภาพต่อผู้ชม |
| **O2** | `playEmote(Player, String, EmoteOptions)` → `EmoteHandle` (`isActive()`, `setAnimation(name, blendTicks)`, `setOffset(...)`, `refreshViewers()`, `stop()`) | สลับท่ายืน/เดิน, เปลี่ยนท่าอุ้มโดยไม่สร้าง rig ใหม่ |
| **O2** | `EmoteStartEvent` (cancellable), `EmoteStopEvent(player, emote, reason)`; reason: `MOVE, SNEAK, DAMAGE, TELEPORT, WORLD, DEATH, QUIT, REPLACED, API, ENDED, RELOAD, DISABLE, ERROR` | LyraLift รู้ว่า rig หายเพราะอะไร |
| **O2** | rig ที่ follow อัปเดตทุก 1 tick (per-instance period ใน `ModelEngine`), teleport ทั้ง bone ใน tick เดียวกัน | ไม่กระตุกตอนเดิน |
| **O2** | ซ่อนตัวจริงต่อผู้ชม: ผู้ชม RIG → ตัวจริงล่องหน, ผู้ชม VANILLA → เห็นตัวจริง + ไม่เห็น rig (`hideEntity`) | Bedrock/ไม่มี pack เห็นภาพ vanilla ไม่ใช่ความว่างเปล่า (§9.3) |
| **O2** | `/emote` ทับไม่ได้เมื่อ `lockCommand` | ผู้เล่นไม่ทำลายท่าอุ้มเอง |
| **O3** | ทำความสะอาด rig ค้าง: tag `orionrp_transient` บนทุก bone, ลบตอน `EntitiesLoadEvent` | กัน rig ค้างหลัง crash |
| **O4** (อนาคต) | Bedrock pack ผ่าน Geyser (§9.5) | glyph/HUD บน Bedrock |

> รายละเอียดฝั่ง OrionRP อยู่ใน `plan.md` ของ OrionRP §8 — ทั้งสองไฟล์ต้องอัปเดตพร้อมกันเมื่อ contract เปลี่ยน

## 5. กลไกอุ้ม

### 5.1 ตำแหน่ง (server-side, ไม่ขึ้นกับภาพ)
- คนถูกอุ้มนั่งบน **seat**: `ItemDisplay` ว่าง, `persistent=false`, tag `lyralift_seat`, PDC `lyralift:lift=<id>`
- `SeatDriver` ทุก tick: `seat.teleport(carrier + rotate(offset, bodyYaw), RETAIN_PASSENGERS)`, `teleportDuration=1`
  - ใช้ `bodyYaw` ไม่ใช่ head yaw (หันหัวมองรอบได้โดยคนในอ้อมแขนไม่หมุนตาม)
  - ปรับ offset เมื่อ carrier ย่อ (ต่ำลง 0.3) / ว่ายน้ำ (ปล่อย ถ้า `allow-in-water: false`)
  - ตรวจ `isInsideBlock` ที่ตำแหน่งหัวคนถูกอุ้ม → ดึง offset เข้าหาคนอุ้มทีละ 0.1 → ยังติด → วางลง (§7.4)
- เหตุที่ไม่ให้คนถูกอุ้มขี่คนอุ้มตรงๆ: passenger offset ของผู้เล่นแก้ไม่ได้ (จะไปอยู่บนหัว) และ dismount ควบคุมยากกว่า

### 5.2 ท่า (`styles.yml`)
| ท่า | offset (fwd, up, side) | ความเร็วคนอุ้ม | กระโดด | มือคนอุ้ม | sprint | ภาพ VANILLA |
|---|---|---|---|---|---|---|
| `bridal` อุ้มเจ้าสาว | 0.45, 0.85, 0 | -25% | ได้ | ใช้ไม่ได้ | ไม่ได้ | หน้าไม้ fake (แขนยื่น) |
| `shoulder` แบกบ่า | 0.05, 1.35, 0.25 | -35% | ไม่ได้ | ซ้ายไม่ได้ | ไม่ได้ | ไม่มี |
| `piggyback` ขี่หลัง | -0.35, 0.9, 0 | -15% | ได้ | ได้ | ได้ | ไม่มี |
| `drag` ลาก (L5) | -0.9, 0.0, 0 | -50% | ไม่ได้ | ซ้ายไม่ได้ | ไม่ได้ | ไม่มี |

```yaml
# styles.yml (ตัวอย่างหนึ่งท่า)
bridal:
  name: "<pink>อุ้มเจ้าสาว"
  offset: { forward: 0.45, up: 0.85, side: 0 }
  carrier: { speed: -0.25, jump: true, sprint: false, block-hands: [main, off] }
  emotes:                     # ใน emotes/lyralift.bbmodel (ส่งเข้า OrionRP)
    holder: lyralift:bridal_holder
    holder-walk: lyralift:bridal_holder_walk
    held: lyralift:bridal_held
  vanilla: { carrier-item: crossbow-charged }
  sounds: { lift: entity.item.pickup, drop: block.wool.place }
  permission: lyralift.style.bridal
```
- LyraLift ส่ง `emotes/lyralift.bbmodel` (ทุกท่า) เข้า OrionRP ด้วย `registerZip("lyralift", this, ..., 100)`; admin ทับได้ด้วย `assets/` ของ OrionRP (priority 1000)
- ท่าที่อ้าง emote ไม่มีใน pack → ใช้ภาพ VANILLA + warning ตอน `PackBuiltEvent` และใน `/lift doctor`

### 5.3 ภาพ (VisualRouter)
- ทุก 10 tick + ตอน `PlayerTrackEntityEvent` + ตอน `PlayerResourcePackStatusEvent`: จัดผู้ชมรอบคู่อุ้มเป็นกลุ่ม RIG / VANILLA
- **RIG**: OrionRP แสดง rig 2 ชุด (holder anchor = คนอุ้ม, held anchor = คนอุ้ม + offset), ตัวจริงล่องหนสำหรับผู้ชมกลุ่มนี้
- **VANILLA**: เห็นตัวจริง, คนถูกอุ้มนั่ง seat, คนอุ้มถือหน้าไม้ fake (`bridal`)
- สลับ `holder` ↔ `holder-walk` ตามความเร็วแนวนอน (hysteresis: เริ่มเดิน > 0.05, หยุด < 0.02 บล็อก/tick) กันท่ากระพริบ
- คนอุ้มเอง (first person): `hideFromSelf: ALL` เป็นค่าเริ่มต้น (กันแขน rig ลอยหน้ากล้อง), ตั้งเป็น `HEAD` ได้

## 6. ฟีเจอร์

### 6.1 หลัก (L2–L4)
- **ขออุ้ม**: ย่อ + คลิกขวาผู้เล่นมือว่าง / `/lift <player> [style]`; **ขอให้ถูกอุ้ม**: `/lift ask <player> [style]`
- **ตอบรับ**: Java = ข้อความกดได้ `[ยอมรับ] [ปฏิเสธ]`, Bedrock = form (§9.4), พิมพ์ `/lift accept|deny` ได้ทั้งคู่
- **เลือกท่า**: ไม่ใส่ style → เปิดเมนูเลือกท่า (GUI ของ OrionRP ถ้ามี / chat list / Bedrock form)
- **วางลง**: คนอุ้มย่อ + คลิกขวา หรือ `/lift drop`; **เปลี่ยนท่า** `/lift style <style>` (คนถูกอุ้มต้องยอมรับถ้าไม่ได้อยู่ใน `auto`)
- **หนี (struggle)**: กด shift รัวๆ เติมแถบ (`presses: 6` ใน `window: 3s`), แถบแสดงบน HUD
- **ตั้งค่าส่วนตัว** (เก็บใน PDC): `/lift toggle` (ไม่รับคำขอ), `/lift auto <player>` (ยอมรับคนนี้อัตโนมัติ), `/lift auto list|clear`
- **HUD**: "กำลังอุ้ม **X**" / "ถูก **X** อุ้ม" + แถบหนี (OrionRP `hud()` + glyph `lyralift:*`; ไม่มี OrionRP → action bar ข้อความล้วน)
- **เสียง/particle** ตอนยก/วาง/หนีสำเร็จ (ต่อท่า)
- **ข้อความ** `messages.yml` ไทย/อังกฤษ เลือกตาม `player.locale()` (MiniMessage + `<glyph:x>` เมื่อมี OrionRP)
- **`/lift doctor`** (admin): สถานะ hook ทั้งหมด, apiVersion ของ OrionRP, emote ที่หาไม่เจอ, ผู้ชมกลุ่มไหนกี่คน, error ล่าสุด, ms/tick

### 6.2 เพิ่มเติม (L5)
| ฟีเจอร์ | หมายเหตุ |
|---|---|
| วางบนเฟอร์นิเจอร์ OrionRP | คลิกขวา furniture ที่มี seat ระหว่างอุ้ม → วางคนนั้นนั่ง (`furnitureId` + ตรวจที่นั่งว่าง) |
| วางบนเตียง | คลิกเตียง → วางคนนั้นนอน (`sleep(loc, force)`), กลางวันแค่ท่านอนไม่ข้ามคืน |
| โยน `/lift throw` | default ปิด, cooldown, velocity จำกัด, ไม่มี fall damage ตาม config, ห้ามโยนเข้าเขต WorldGuard deny |
| ลาก `drag` | สำหรับคนล้ม — เปิดผ่าน API/permission เท่านั้น |
| อุ้มสัตว์/mob | `lyralift.carry.entity`, whitelist ชนิด (cat, wolf, fox, villager...), ไม่มี rig (มีแค่ holder) |
| ส่งต่อ (handoff) | คนอุ้มคลิกขวาผู้เล่นอื่น → ขอส่งต่อ; คนถูกอุ้มต้องยอมรับ |
| สถิติ | จำนวนครั้ง/ระยะทาง/เวลา ใน PDC, `%lyralift_stat_*%` |
| Paired emote (อนาคต) | กอด/ไฮไฟว์ ใช้ anchor ของ OrionRP O2 เหมือนกัน — อาจเป็นฟีเจอร์ของ OrionRP เอง |

## 7. ระบบป้องกัน

### 7.1 ยินยอม & ก่อกวน
- ยินยอมเป็นค่าเริ่มต้นเสมอ; ข้ามได้แค่ `lyralift.bypass.consent` (default **false** แม้แต่ op) หรือ API `force` (ต้องระบุ `Plugin` ผู้เรียก, log ทุกครั้ง)
- คำขอค้างได้ 1 รายการต่อคนถูกขอ, หมดเวลา 20 วิ, cooldown ขอคนเดิม 10 วิ, ถูกปฏิเสธ 3 ครั้ง → ขอคนนั้นไม่ได้ 5 นาที
- คนถูกอุ้มหนีได้เสมอ (`struggle.instant` = กดครั้งเดียว), `max-duration: 10m`, admin `/lift release <player>|all`
- `lyralift.immune`: staff ถูกอุ้มไม่ได้

### 7.2 สถานะที่อุ้ม/ถูกอุ้มไม่ได้ (Guard chain — ตรวจตอนขอ, ตอนยอมรับ และทุก 10 tick ระหว่างอุ้ม)
| Guard | เงื่อนไข |
|---|---|
| `StateGuard` | spectator, นอน, ขี่พาหนะ, ร่อน elytra, ตาย, ว่ายน้ำ (config) |
| `ChainGuard` | กำลังอุ้ม/ถูกอุ้มอยู่ → **ห้ามซ้อน** (A อุ้ม B ที่อุ้ม C ไม่ได้) |
| `ReachGuard` | ระยะ ≤ `max-distance` + `hasLineOfSight` (กันอุ้มทะลุกำแพง) |
| `CombatGuard` | PvP ภายใน `combat-tag` วิ (หรือ hook CombatLogX/PvPManager) → อุ้ม/ถูกอุ้มไม่ได้; ระหว่างอุ้มโดนตี → `on-damage: drop/keep` |
| `WorldGuard`* | `worlds` whitelist/blacklist, gamemode ที่อนุญาต (*ชื่อ class `WorldRuleGuard` กันสับสนกับ plugin) |
| `RegionGuard` | WorldGuard flag (§7.3) |
| `VanishGuard` | มองไม่เห็นกัน (`canSee`) หรือ vanish (metadata `vanished`) → ไม่ได้ |
| `NpcGuard` | มี metadata `NPC` (Citizens/FancyNpcs) → ไม่ได้ (ยกเว้น API) |
| `CustomGuard` | `LiftStartEvent` (cancellable) ให้ plugin อื่นเพิ่มกฎ |

### 7.3 พื้นที่ (WorldGuard, ลงทะเบียน flag ใน `onLoad`)
- `lyralift-carry` (allow/deny): deny = เริ่มอุ้มไม่ได้, เดินเข้าเขต deny ขณะอุ้ม → วางลงที่ตำแหน่งก่อนข้ามเขต
- `lyralift-carry-entry` (allow/deny): deny = พาคนที่ **ไม่ใช่สมาชิก/เจ้าของ region** เข้าไม่ได้ (กันพาคนเข้าบ้าน/คุกคนอื่น)
- `lyralift-throw` (allow/deny)
- ตรวจด้วย `PlayerMoveEvent` เฉพาะเมื่อเปลี่ยน block + ใช้ `RegionQuery` cache ของ WorldGuard

### 7.4 ช่องโหว่
| ช่องโหว่ | วิธีกัน |
|---|---|
| teleport ลักพาตัว (ender pearl, `/tp`, `/home`, portal, chorus, `/back`) | ทุก `PlayerTeleportEvent` / `PlayerPortalEvent` ของคนอุ้ม → วางลง **ก่อน** teleport (priority LOWEST + ตรวจ cause) |
| คำสั่ง teleport ระหว่างอุ้ม/ถูกอุ้ม | `blocked-commands` (`home, spawn, tpa, tpaccept, warp, back, rtp`) → `on-command: deny/drop` |
| คนถูกอุ้มเปิดกล่อง/คลิก block ทะลุกำแพง | cancel `PlayerInteractEvent`, `InventoryOpenEvent` (ยกเว้น inventory ตัวเอง), วาง/ทุบ block, ตีคนอุ้ม |
| ติดกำแพง / หายใจไม่ออก | §5.1 ดึง offset เข้า → วางลง; ยกเลิก `SUFFOCATION` damage ของคนถูกอุ้มระหว่างอุ้ม |
| dismount packet แล้วค้างในกำแพง | cancel `EntityDismountEvent` ของคนถูกอุ้ม ยกเว้น flag `releasing` ที่ LyraLift ตั้งเอง |
| fall damage หลังวาง/โยน | `fallDistance=0` + ยกเว้น fall damage 20 tick |
| คนอุ้มบิน (creative/`/fly`) | `drop-on-flight: true` |
| วาง/ปล่อยในที่อันตราย | safe-drop: หน้าคนอุ้ม 1–2 บล็อก → ซ้าย/ขวา → ที่ยืนคนอุ้ม; ห้าม lava/ไฟ/void/powder snow/ช่องไม่พอ 2 บล็อก |
| อุ้มคนข้ามโลก | `PlayerChangedWorldEvent` → วางลง (ป้องกันชั้นที่สองนอกจาก teleport) |
| ใช้การอุ้มหนีการต่อสู้ | `CombatGuard` + damage ระหว่างอุ้ม |
| ล่องหนค้างเพื่อใช้ซุ่ม | invisibility มาจาก OrionRP เฉพาะผู้ชม RIG + marker; join ใหม่ล้างเสมอ (§7.5) |
| anti-cheat flag (Grim/Vulcan/Matrix) | คนถูกอุ้มเป็น passenger (ปกติ exempt); ลด speed ผ่าน attribute (anti-cheat อ่านได้); เพิ่ม hook exempt ถ้าเจอ false flag ตอนทดสอบ |

### 7.5 ไม่ค้าง / ไม่รั่ว
- seat, rig = `persistent=false`; ทุก seat มี tag `lyralift_seat` → ลบตอน `EntitiesLoadEvent` ถ้าไม่อยู่ใน `LiftManager`
- attribute ใช้ `addTransientModifier` ด้วย key `lyralift:carry_speed`/`carry_jump` → ลบตาม key เสมอ (ไม่สะสม)
- marker PDC `lyralift:state` (role, lift id, เวลาเริ่ม) → ตอน `PlayerJoinEvent`: มี marker = server ปิดกลางทาง → ลบ modifier, `fallDistance=0`, ย้ายไปที่ safe-drop, ส่ง equipment จริงกลับ, ลบ marker
- ฝ่ายใดออกจากเกม → วางลงอย่างปลอดภัยก่อน, ตาย → ปล่อย (คนถูกอุ้มไม่ตายตาม)
- `onDisable` → ปล่อยทุกคู่ (sync) ก่อน OrionRP disable (LyraLift softdepend OrionRP → ถูก disable ก่อน)

### 7.6 ประสิทธิภาพ
- tick task เดียว ทำงานเฉพาะเมื่อมีคู่อุ้ม, แต่ละคู่อยู่ใน try/catch (คู่ที่ error → ENDING, ไม่ล้ม task)
- Guard แพง (line of sight, region) ตรวจทุก 10 tick; ระยะ/โลก ตรวจทุก tick
- `max-active: 50`, ไม่มีผู้ชมใน 64 บล็อก → ไม่ส่งภาพ (OrionRP จัดการ)

## 8. ไม่ให้ plugin ทั้ง 2 พัง

### 8.1 Contract & การตรวจเวอร์ชัน
- OrionRP เพิ่ม `apiVersion()` (1 = ก่อน O1 / ไม่มี method, 2 = O1, 3 = O2 ...) และ `supports(Capability)`:
  `PACK_STATUS`, `EMOTE_FOLLOW`, `EMOTE_PER_VIEWER`, `EMOTE_EVENTS`, `BEDROCK_DETECT`
- LyraLift ตอน enable (และทุกครั้ง OrionRP enable ใหม่):
  1. `OrionRP.available()` ไม่ได้ → โหมด VANILLA
  2. เรียก `apiVersion()` ใน try/catch `LinkageError` (OrionRP เก่าไม่มี method) → ไม่มี = โหมด VANILLA + แจ้ง admin ให้อัปเดต
  3. ตรวจ capability ทีละอย่าง → เปิดเฉพาะส่วนที่รองรับ (เช่น ไม่มี `EMOTE_PER_VIEWER` → RIG เฉพาะเมื่อผู้ชมในระยะเป็น RIG ทุกคน ไม่งั้น VANILLA)
- method ใหม่ใน `orionrp-api` เป็น `default` ที่คืนค่า "ไม่รองรับ" (false/null/no-op) → plugin ที่ compile กับ API ใหม่แต่รันบน core เก่าไม่ `AbstractMethodError`

### 8.2 กฎของ `orionrp-api` (อยู่ใน plan ของ OrionRP ด้วย)
- **ห้ามลบ/เปลี่ยน signature** ของ method/event ที่ปล่อยแล้ว → `@Deprecated(forRemoval = true)` อย่างน้อย 1 minor ก่อน
- ห้ามเปลี่ยนความหมายของ enum เดิม; เพิ่มค่าได้ (ผู้ใช้ต้องมี `default ->` ใน switch)
- CI ของ OrionRP มี API compatibility check (japicmp เทียบกับ release ล่าสุด) → fail ถ้าทำลาย binary compatibility
- version ของ API ตาม semver: minor = เพิ่ม, major = ทำลาย (หลีกเลี่ยง)

### 8.3 แยกความผิดพลาด (fault isolation)
- `OrionHook` = class เดียวที่ import `dev.orionrp.api`, ถูกสร้างเมื่อ OrionRP เปิดอยู่เท่านั้น
- ทุก method ของ hook ห่อด้วย `guarded(() -> ...)`: catch `RuntimeException | LinkageError` → log ครั้งแรกพร้อม stack, ครั้งต่อไปนับ
- **circuit breaker**: error ≥ 5 ครั้งใน 60 วิ → ปิด RIG ทั้ง server (ทุกคู่ย้ายไป VANILLA) จนกว่า `/lift reload` หรือ OrionRP enable ใหม่
- ฝั่ง OrionRP: ทุกจุดที่เรียก code ของ plugin อื่น (action, event listener) อยู่ใน try/catch — ตรวจให้ครอบทุกจุดที่เพิ่มใน O2 ด้วย
- rig หาย (`EmoteStopEvent` reason ไม่ใช่ `API`) → LyraLift **ไม่ปล่อยคู่อุ้ม** แค่ย้ายภาพไป VANILLA แล้วลองสร้าง rig ใหม่ (สูงสุด 3 ครั้ง/นาที)
- กัน loop: LyraLift หยุด rig เอง → ตั้ง flag ก่อนเรียก → ข้าม event ที่ตามมา

### 8.4 วงจรชีวิต
| เหตุการณ์ | LyraLift ทำ |
|---|---|
| OrionRP enable หลัง LyraLift (plugman/โหลดช้า) | `PluginEnableEvent` → สร้าง `OrionHook` → registerZip → คู่ที่ active ได้ RIG |
| OrionRP disable / reload | `PluginDisableEvent` (OrionRP) → ทิ้ง `OrionHook`, ทุกคู่เป็น VANILLA (ไม่ปล่อยคู่) |
| `/orp rebuild` | `PackBuiltEvent` → ตรวจ emote ของทุกท่ามีครบ; ผู้เล่นที่ pack กำลัง reload = PENDING → VANILLA ชั่วคราว |
| LyraLift disable | ปล่อยทุกคู่ (safe-drop) → หยุด rig ทั้งหมด → `unregister("lyralift")` (OrionRP ลบให้เองอยู่แล้ว) |
| server crash | marker PDC + tag entity (§7.5, O3) ล้างตอนเปิดใหม่ทั้งสองฝั่ง |

### 8.5 CI ข้าม repo
- LyraLift CI matrix: `orionrp: [main, <release ล่าสุด>]` × `paper: [pinned, 26.3.build.+]`
- contract test: compile `OrionHook` กับ API ขั้นต่ำที่ประกาศ (`minOrionApi`) เพื่อจับการเรียก method ใหม่โดยไม่ตรวจ capability
- OrionRP CI (เพิ่ม): job ที่ build LyraLift main กับ OrionRP branch ปัจจุบัน (เตือน ไม่ fail) → รู้ทันทีถ้า OrionRP ทำ LyraLift พัง
- ทุก release ของ LyraLift ระบุ "ต้องใช้ OrionRP ≥ x.y" ใน README และ release notes

### 8.6 config ผิด / ข้อมูลเสีย
- validate ทุก key: ผิด → warning + ใช้ค่าเริ่มต้นของ key นั้น (ไม่ปิด plugin); `config-version` + migrate อัตโนมัติ
- `styles.yml` ท่าผิด → ข้ามท่านั้น; ไม่เหลือท่าเลย → ใช้ค่าเริ่มต้นในหน่วยความจำ
- PDC ของผู้เล่นอ่านไม่ได้ → ลบแล้วเริ่มใหม่
- `/lift reload`: คู่ที่ใช้ท่าที่ถูกลบ → เปลี่ยนเป็นท่าแรกที่ใช้ได้ หรือวางลง

## 9. Geyser / Bedrock (เตรียมโครงไว้ — ลงมือ Phase L6)

### 9.1 สิ่งที่ Bedrock ทำไม่ได้/ต่างจาก Java
| เรื่อง | ผล |
|---|---|
| resource pack ของ Java | Bedrock ไม่ได้รับ → rig (item_model), glyph, HUD font ใช้ไม่ได้ |
| display entity | Geyser รองรับไม่ครบ/ไม่แน่นอน → **ห้ามแสดง rig ให้ Bedrock เห็น** |
| ข้อความกดได้ (click event) | Bedrock กดไม่ได้ → ใช้ form |
| skin | Floodgate อัปโหลด skin Bedrock เป็น texture Java (มาช้าหลังเข้าเกม, บาง skin แปลงไม่ได้) |
| input | ย่อ / คลิกขวา entity / คำสั่ง ใช้ได้ผ่าน Geyser; ย่อรัวๆ ได้ |
| UUID/ชื่อ | Floodgate prefix (เช่น `.Name`), UUID แบบพิเศษ → ห้ามเดา Bedrock จากชื่อ ต้องถาม API |

### 9.2 ตรวจผู้เล่น Bedrock
- `PlatformDetector`: `FloodgateHook` (`FloodgateApi.isFloodgatePlayer(uuid)`) → ไม่มี floodgate ลอง Geyser API → ไม่มีทั้งคู่ = Java ทั้งหมด
- cache ต่อ session (`PlayerJoinEvent` → `Platform.JAVA/BEDROCK`), API `LyraLift.platform(player)`
- OrionRP O1 `packStatus()` คืน `BEDROCK` ด้วย (ใช้ hook แบบเดียวกันใน OrionRP) → ถ้ามี capability `BEDROCK_DETECT` LyraLift ใช้ของ OrionRP เป็นแหล่งความจริงเดียว

### 9.3 ภาพสำหรับ Bedrock
- ผู้ชม Bedrock = กลุ่ม VANILLA เสมอ: เห็นตัวจริง, คนถูกอุ้มนั่ง seat, rig ถูก `hideEntity` จากผู้ชมคนนั้น
- ต้องใช้ per-viewer ของ OrionRP O2; ถ้า OrionRP ไม่มี `EMOTE_PER_VIEWER` และมี Bedrock ในระยะ → ใช้ VANILLA กับทุกคน (ภาพลดลงแต่ไม่มีใครเห็นตัวหาย)
- คนอุ้ม/ถูกอุ้มเป็น Bedrock: rig ที่ Java เห็นใช้ texture ที่ Floodgate อัปโหลด; ยังไม่มี → fallback skin ของ OrionRP แล้วสร้าง rig ใหม่เมื่อ skin มา

### 9.4 UI สำหรับ Bedrock
- `Prompt` interface: `ChatPrompt` (Java) / `FormPrompt` (Bedrock — Cumulus `ModalForm` ยอมรับ/ปฏิเสธ, `SimpleForm` เลือกท่า)
- HUD: action bar ข้อความล้วน (ไม่มี glyph); แถบหนีเป็นตัวอักษร `■■■□□□`
- ข้อความใน `messages.yml` มี 2 แบบ: `<key>` และ `<key>-plain` (ไม่มี glyph/คลิก) — ขาด `-plain` → ตัด tag อัตโนมัติ

### 9.5 อนาคตไกล (ขึ้นกับ Geyser/OrionRP)
- OrionRP สร้าง Bedrock pack (`.mcpack`) + Geyser custom item mappings สำหรับ glyph/item → HUD/glyph บน Bedrock
- ภาพ rig บน Bedrock ต้องใช้ custom entity/animation ของ Bedrock ผ่าน Geyser (ยังไม่มี API ที่เสถียร) → ติดตามเท่านั้น
- `Visual` เป็น interface ตั้งแต่แรก → เพิ่ม `BedrockVisual` ได้โดยไม่แก้ `LiftManager`

## 10. Integration กับ plugin อื่น
| Plugin | การจัดการ |
|---|---|
| GSit / plugin นั่ง/นอนอื่น | คนที่นั่ง/นอนอยู่ → อุ้มไม่ได้ (StateGuard: `isInsideVehicle`/pose), ระหว่างอุ้มห้ามใช้ (ฟัง event ของ GSit ถ้ามี) |
| LibsDisguises / disguise | ผู้เล่นปลอมตัว → ภาพ VANILLA (rig skin จะเปิดเผยตัวจริง) |
| Essentials/CMI vanish, `/tpa` | VanishGuard, blocked-commands |
| Citizens / FancyNpcs | NpcGuard; API ให้ NPC เป็นคนอุ้มได้ (`force`) — ภาพ holder อย่างเดียว |
| CombatLogX / PvPManager | CombatGuard ใช้ tag ของ plugin นั้นแทน timer ของเรา |
| plugin หมอ/ล้ม (downed) | API `carry(..., force)` + style `drag`; ฟัง `LiftEndEvent` เพื่อคืนสถานะ |
| PlaceholderAPI | `%lyralift_carrying%`, `%lyralift_carried_by%`, `%lyralift_style%`, `%lyralift_accepting%`, `%lyralift_stat_*%` |
| Anti-cheat | เพิ่ม exempt hook เมื่อพบ false flag (ไม่ใส่ล่วงหน้า) |

## 11. API (`dev.lyralift.api`)

```java
LyraLift api = LyraLift.get();                     // ตรวจ LyraLift.available() ก่อนถ้าเป็น softdepend
LiftResult r = api.carry(carrier, target, "bridal", LiftOptions.builder().force(myPlugin).build());
api.drop(carrier, EndReason.API);
api.liftOf(player).ifPresent(l -> { l.style(); l.carrier(); l.carried(); l.startedAt(); });
api.styles(); api.platform(player); api.isAccepting(player);
```
- `LiftResult`: `OK, PENDING_CONSENT, DENIED_GUARD(guardId), BUSY, UNKNOWN_STYLE, DISABLED`
- ไม่ throw (ยกเว้นเรียกนอก main thread → `IllegalStateException`)
- API แยก module `lyralift-api` เหมือน OrionRP (publish ได้) — กฎความเข้ากันได้เดียวกับ §8.2

| Event | cancel ได้ |
|---|---|
| `LiftRequestEvent` | ✓ |
| `LiftStartEvent` (หลังยอมรับ ก่อนยก — ให้ plugin อื่นเพิ่มกฎ) | ✓ |
| `LiftStyleChangeEvent` | ✓ |
| `LiftStruggleEvent` (ทุกครั้งที่กดหนี, แก้ progress ได้) | ✓ |
| `LiftEndEvent(reason)`: `DROP, STRUGGLE, DAMAGE, TELEPORT, WORLD, REGION, COMMAND, QUIT, DEATH, TIMEOUT, ADMIN, API, DISABLE, GUARD, ERROR` | |

## 12. คำสั่ง & permission

| คำสั่ง | permission (default) |
|---|---|
| `/lift <player> [style]`, `/lift ask <player> [style]` | `lyralift.use` (ทุกคน) |
| `/lift accept\|deny [player]`, `/lift drop`, `/lift style <style>`, `/lift styles` | `lyralift.use` |
| `/lift toggle`, `/lift auto <player>\|list\|clear` | `lyralift.use` |
| `/lift throw` | `lyralift.throw` (op) |
| `/lift release <player>\|all`, `/lift reload`, `/lift doctor` | `lyralift.admin` (op) |
| ท่า | `lyralift.style.<name>` (ทุกคน), `drag` = op |
| อุ้ม mob | `lyralift.carry.entity` (op) |
| ข้ามยินยอม | `lyralift.bypass.consent` (**false**) |
| ถูกอุ้มไม่ได้ | `lyralift.immune` (false) |
| alias | `/carry` (ตั้งใน config) |

## 13. config.yml (ร่าง)

```yaml
config-version: 1                 # migrate อัตโนมัติเมื่อเพิ่ม key
request: { timeout: 20s, cooldown: 10s, deny-mute-after: 3, deny-mute: 5m, sneak-click: true }
struggle: { instant: false, presses: 6, window: 3s }
max-duration: 10m
max-distance: 3.0
require-line-of-sight: true
combat-tag: 10s                   # ใช้ CombatLogX/PvPManager ถ้ามี
on-damage: drop                   # drop | keep
on-command: deny                  # deny | drop
blocked-commands: [home, spawn, tpa, tpaccept, warp, back, rtp]
drop-on-flight: true
allow-in-water: false
worlds: { mode: blacklist, list: [] }
gamemodes: [SURVIVAL, ADVENTURE, CREATIVE]
max-active: 50
visual:
  rig: true                       # ใช้ OrionRP rig ถ้ารองรับ
  hide-from-self: all             # all | head | none
  vanilla-fallback: true          # หน้าไม้ fake ฯลฯ
  walk-threshold: { start: 0.05, stop: 0.02 }
orionrp: { hud: true, glyphs: true, furniture-place: true, gui-style-menu: true }
bedrock: { forms: true, plain-hud: true }
safety: { circuit-breaker: { errors: 5, window: 60s }, rig-retry-per-minute: 3 }
debug: false
```

## 14. Phase การทำงาน

| Phase | Repo | งาน | ผลที่ตรวจได้ |
|---|---|---|---|
| **O1** | OrionRP | `apiVersion`, `supports`, `packStatus` (+ BEDROCK ผ่าน floodgate hook), กฎ API + japicmp ใน CI | LyraLift ตรวจความสามารถได้ |
| **O2** | OrionRP | `EmoteOptions`/`EmoteHandle`, follow ทุก tick, per-viewer, events, lock | `/emote` + follow ทดสอบด้วยคำสั่ง debug |
| **O3** | OrionRP | tag + cleanup rig ค้าง | kill server กลาง emote → เปิดใหม่ไม่มี rig ค้าง |
| **L1** | LyraLift | Gradle (`lyralift-api` + `lyralift-core`) + CI (checkout OrionRP), โครง package, config/messages + validate, PDC marker/cleanup | build ผ่าน, เปิด/ปิด server สะอาด |
| **L2** | LyraLift | LiftManager + SeatDriver + RequestBook + struggle + safe-drop + VANILLA visual, คำสั่งหลัก | อุ้ม/วาง/หนี ได้โดยไม่มี OrionRP |
| **L3** | LyraLift | Guard chain + WorldGuard flags + ช่องโหว่ §7.4 + combat | test matrix §15.2 ผ่าน |
| **L4** | LyraLift | OrionHook: capability, registerZip `lyralift.bbmodel` (3 ท่า × idle/walk/held), VisualRouter, HUD, circuit breaker, `/lift doctor` | client จริง: ท่าถูกทิศ ลื่น, ปิด OrionRP กลางทาง → ไม่พัง |
| **L5** | LyraLift | API + events, PAPI, furniture/เตียง, throw, handoff, drag, mob, สถิติ, README | plugin ตัวอย่างเรียก API ได้ |
| **L6** | ทั้งคู่ | Geyser: PlatformDetector, FormPrompt, plain HUD, Bedrock = ผู้ชม VANILLA, skin Floodgate | Java + Bedrock เห็นกันถูก |
| **L7** | ทั้งคู่ | ปล่อยสาธารณะ (Hangar/Modrinth), เอกสาร, ตัวอย่าง bbmodel | |

ลำดับที่ต้องรอกัน: O1 กับ L1 ทำคู่กันได้ → L2/L3 ไม่ต้องรอ OrionRP → O2 ต้องเสร็จก่อน L4 → O1 ก่อน L6

## 15. ทดสอบ

### 15.1 Unit test (ไม่ต้องมี server)
- offset หมุนตาม bodyYaw, hysteresis ยืน/เดิน, safe-drop search (grid จำลอง), RequestBook (timeout/cooldown/mute),
  Lift state machine (ทุก transition + re-entry), config validate/migrate, capability → โหมดภาพ, circuit breaker

### 15.2 Test matrix ในเกม (เช็คลิสต์ก่อนปล่อยแต่ละ phase)
- teleport ทุกแบบ (pearl, `/tp`, portal nether/end, chorus, `/home`) ระหว่างอุ้ม
- logout คนอุ้ม / คนถูกอุ้ม / kill server กลางอุ้ม แล้ว join ใหม่
- ปิด/เปิด OrionRP ด้วย plugman, `/orp rebuild`, ผู้เล่นปฏิเสธ pack, OrionRP เวอร์ชันเก่า (ไม่มี `apiVersion`)
- เดินชนกำแพง, ลงน้ำ, ตกเหว, ปีนบันได, ขึ้นเรือ/ม้า
- WorldGuard region deny/entry, PvP ระหว่างอุ้ม, คำสั่งต้องห้าม
- Java + Bedrock ในระยะเดียวกัน (L6)
- 20 คู่พร้อมกัน วัด ms/tick

## 16. ความเสี่ยง / ต้องเช็คก่อน
- rig ตามคนเดินลื่นไหม (teleport+interpolation 1 tick, ping สูง) → ถ้าไม่ลื่น ลองให้ rig **ขี่** seat/คนอุ้ม แล้วให้ client interpolate passenger เอง
- rig ของ OrionRP ยังไม่เคยทดสอบกับ client (ทิศหน้า, rotation หลายแกน) → L4 ขึ้นกับผลนี้
- per-viewer invisibility: ต้องดูว่า O2 ทำได้ด้วย Paper API ล้วนหรือต้องใช้ packet library (PacketEvents แบบ optional) → ตัดสินใจใน O2
- มุมกล้องคนถูกอุ้ม: นั่ง seat → กล้องตั้งตรงแม้ท่า rig นอน — ยอมรับได้
- Geyser/Floodgate เปลี่ยน API บ่อย → hook แยก + capability check แบบเดียวกับ OrionRP
- Folia: ตอนนี้ไม่รองรับ; LiftManager แยก "ตัดสินใจ" กับ "สั่ง entity" ไว้ เผื่อย้ายไปใช้ entity scheduler
- build: sandbox พัฒนายังโหลด Paper API ไม่ได้ → compile/test ผ่าน GitHub Actions
