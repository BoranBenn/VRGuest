# Girdi Atamaları — VR orijinali ve geçici masaüstü test modu

## 1. Orijinal VR atamaları (DEĞİŞTİRİLMEDİ)

`/Game/XRFramework/Input/IMC_Default` **olduğu gibi duruyor**. Birebir yedeği: `/Game/Backup/IMC_Default_VR_Original`.

| Input Action | Tuşlar |
|---|---|
| IA_Grab_Left_Pressed / Released | ValveIndex_Left_Grip_Axis, OculusTouch_Left_Grip_Axis (DeadZone modifier, yalnız Pressed'de), Vive_Left_Grip_Click, PICO_Left_Grip_Axis |
| IA_Grab_Right_Pressed / Released | ValveIndex_Right_Grip_Axis, OculusTouch_Right_Grip_Axis (DeadZone modifier, yalnız Pressed'de), Vive_Right_Grip_Click, PICO_Right_Grip_Axis |
| IA_Laser_Left_Pressed / Released | OculusTouch_Left_Trigger_Axis, ValveIndex_Left_Trigger_Axis, Vive_Left_Trigger_Click, PICO_Left_Trigger_Axis |
| IA_Laser_Right_Pressed / Released | OculusTouch_Right_Trigger_Axis, ValveIndex_Right_Trigger_Axis, Vive_Right_Trigger_Click, PICO_Right_Trigger_Axis |
| IA_Move | ValveIndex_Right_Thumbstick_Y, OculusTouch_Right_Thumbstick_Y, Vive_Right_Trackpad_Y, PICO_Right_Thumbstick_Y — **pawn tarafı 2026-11-14'te kesildi** (aşağıya bak) |
| IA_Turn | ValveIndex_Left_Thumbstick_X, OculusTouch_Left_Thumbstick_X, Vive_Left_Trackpad_X, PICO_Left_Thumbstick_X → pawn'da `SnapTurn` (hâlâ aktif) |
| IA_Menu_Toggle_Left | ValveIndex_Left_Thumbstick_Click, Vive_Left_Menu_Click, OculusTouch_Left_Menu_Click, OculusTouch_Left_Y_Click, PICO_Left_Menu_Click, PICO_Left_Y_Click |
| IA_Menu_Toggle_Right | ValveIndex_Right_Thumbstick_Click, Vive_Right_Menu_Click, OculusTouch_Right_B_Click, PICO_Right_B_Click |
| IA_Rotate | Mouse2D (Negate Y) — önceki prototipten; pawn'da X → AddControllerYawInput, Y → AddControllerPitchInput (masaüstü mouse bakışı bunu kullanıyor) |

## 1b. Silah girdileri (2026-11-19, A7 için geçici, `IMC_Default`'a eklendi)

| Input Action (`/Game/Input/Actions/`) | Tuşlar |
|---|---|
| IA_Knife_Right_Pressed / Released | OculusTouch_Right_B_Click, ValveIndex_Right_B_Click, PICO_Right_B_Click |
| IA_Knife_Left_Pressed / Released | OculusTouch_Left_Y_Click, ValveIndex_Left_B_Click, PICO_Left_Y_Click |
| IA_Shuriken_Right_Pressed / Released | OculusTouch_Right_A_Click, ValveIndex_Right_A_Click, PICO_Right_A_Click |
| IA_Shuriken_Left_Pressed / Released | OculusTouch_Left_X_Click, ValveIndex_Left_A_Click, PICO_Left_X_Click |

Not: Oculus B/Y şablonun `IA_Menu_Toggle_*` eylemine de bağlı; o olaylar aslında `ToggleMenu`'ya bağlıydı (menü açılıyordu) — 2026-12-07'de kesildi, bkz. §1e. Vive için silah tuşu atanmadı. `IA_*` asset'leri lazer eylemlerinden kopyalandı (Pressed/Released tetikleri aynı).

## 1c. Oyun girdileri — `IMC_Gameplay` (2026-11-28)

`/Game/Input/IMC_Gameplay` (yeni; `IMC_Default`'a dokunulmadı). `BP_XRPawn.SetupGameplayInput` → `DesktopSetup`'ın başında, her modda (VR + masaüstü) priority 2 ile eklenir (2026-12-07'ye kadar 0).

| Input Action | Tuşlar | Pawn |
|---|---|---|
| `/Game/Input/Actions/IA_TeleportLast_Pressed` (IA_Laser_Right_Pressed kopyası, Pressed tetiği) | OculusTouch / ValveIndex / PICO `_Left_` ve `_Right_Thumbstick_Click`, Vive `_Left_`/`_Right_Trackpad_Click` | EventGraph: Triggered → `TeleportToLastThrown` |

Not: Index thumbstick click ayrıca `IA_Menu_Toggle_*`'a bağlı; 2026-12-07'den beri `IMC_Gameplay` priority 2 ile önce işlenir ve tuşu tüketir (bkz. §1e). Masaüstündeki E hâlâ `DesktopTeleportKey` ile yoklanır (IMC'de değil).

## 1d. Oyuncu için tuş listesi (2026-11-28)

**VR (Quest/Oculus Touch adlarıyla; Index'te aynı yerler):**

| Tuş | İşlev |
|---|---|
| Grip (sağ/sol) basılı | Yakındaki kasayı tut; lazer bir yerdeki kasaya yapışıksa o kasa ele uçar |
| Grip bırak | Fırlat (el hareketinin hızı ve yönüyle) |
| Tetik (sağ/sol) basılı | Lazer: yerdeki kasaya nişan (çekmek için) veya düşmana nişan |
| Tetik bırak | Lazer düşmandaysa onunla yer değiştir. (Havadaki kasaya ışınlanma lazerde kapalı: `LaserTeleportToWood`.) |
| Thumbstick'e bas (sağ veya sol) | Son fırlatılan kasaya ışınlan (hâlâ havadaysa) — Vive: trackpad bas |
| B (sağ) / Y (sol) basılı tut ~0.15 sn | Bıçağı o ele al / bele koy — Index: B (iki el) |
| A (sağ) / X (sol) | Shuriken: bas → ele al, savurup bırak → fırlat — Index: A |
| Sol thumbstick sağ/sol | Snap turn |
| Sağ thumbstick ileri/geri | Boş (eski thumbstick teleport kapalı) |
| Fiziksel yürüme | Hareket (kafa duvara girerse ekran kararır) |

**Masaüstü (VR başlığı yokken):** sol tık tut/fırlat (sağ el) · sağ tık lazer (sağ el) · E son kasaya ışınlan · Q sol elle tut/fırlat · R bıçak · F shuriken · V bıçak darbesi · ~~WASD yürü~~ (2026-12-08 kapatıldı: `DesktopMoveSpeed` = 0; geri açmak için 300) · mouse bakış. Sol el lazeri masaüstünde yok.

## 1e. VR girdi düzeltmeleri (2026-12-07)

VR başlığıyla oynanınca bozulacak, masaüstünde görünmeyen dört sorun giderildi:

| Sorun | Düzeltme |
|---|---|
| `IA_Menu_Toggle_{Left,Right}` → `ToggleMenu`'ya bağlıydı (dokümanda "boş" yazıyordu). Quest'te B/Y bıçağı alırken şablon menüsünü de açıyordu; Index thumbstick bas, Quest sol Menü de menü açıyordu. | EventGraph'ta iki olayın `Triggered → ToggleMenu` bağlantısı kesildi (olaylar ve `ToggleMenu` duruyor). |
| `DefaultInput.ini` ile global eklenen `IMC_Menu` tetikleri (`IA_Menu_Interact_*`, tüketen) ve `IMC_Weapon_*` (Vive tetiği → `IA_Shoot_*`) `IMC_Default` ile aynı öncelikteydi → hangi IMC önce işlenirse tetiği o yiyordu; lazer hiç tetiklenmeyebilirdi. | İki IMC `DefaultMappingContexts`'ten çıkarıldı (hiçbir asset kullanmıyor; asset'ler duruyor). |
| `IMC_Hands` (el animasyonu, tüketmeyen) `IMC_Default`'un tükettiği grip/tetik eksenlerini paylaşıyordu. | Öncelikler: `IMC_Hands` 3 → `IMC_Gameplay` 2 → `IMC_Default` 1 (yüksek önce işlenir; Hands tüketmediği için hepsine geçer). |
| Index thumbstick bas: `IA_Menu_Toggle` (IMC_Default) ile `IA_TeleportLast_Pressed` (IMC_Gameplay) aynı öncelikte yarışıyordu. | `SetupGameplayInput` → `IMC_Gameplay` priority 0 → 2. |
| BeginPlay kamerada `bUsePawnControlRotation = true` yapıyordu; VR'da bu HMD dönüşünü kontrol dönüşüyle ezebilir (mouse da kafayı çevirir). | Değer artık `NOT IsHeadMountedDisplayEnabled` (yalnız masaüstünde true). |

Geri almak için: ini'ye eski 5 satırı (hepsi Priority=0) geri yaz, iki bağlantıyı yeniden kur, priority 0, pin'e `true`.

## 2. Geçici masaüstü test modu (eklenenler)

Otomatik: VR başlığı aktif değilse (`IsHeadMountedDisplayEnabled == false`) `BP_XRPawn.DesktopMode = true` olur.

- `/Game/Input/IMC_DesktopDebug` (yeni): LMB → Grab_Right, RMB → Laser_Right, Q → Grab_Left, ~~E → Laser_Left~~ (2026-11-27 kaldırıldı; masaüstünde sol el lazeri yok), R → Knife_Right (basılı tut), F → Shuriken_Right (basılı tut, mouse'u savurup bırak). **V → bıçak darbesi** (2026-11-23; `DesktopTick` içinde `WasInputKeyJustPressed` ile yoklanır, IMC'de değil): bıçak sağ elde değilse ve el boşsa önce `EquipKnife`, sonra `DesktopStab` → `UpdateDesktopStab` sağ eli `DesktopStabOutTime` (0.07 sn) içinde `DesktopStabReach` (50 cm) ileri itip `DesktopStabBackTime` (0.15 sn) içinde geri çeker. Arkadan kuralı (R14b) geçerli. Yalnız masaüstü modunda, `DesktopSetup` içinde priority 1 ile eklenir. **E → son fırlatılan kasaya ışınlan** (önce Space'ti, kullanıcı isteğiyle E). Sağ tık (lazer) artık kasaya ışınlamaz (`Tuning.LaserTeleportToWood` = false); yalnız çekme ve düşmanla yer değiştirme. (2026-11-27; `DesktopTick` → `DesktopTeleportKey`, `WasInputKeyJustPressed` ile yoklanır, IMC'de değil): `TeleportToLastThrown` — `CurrentThrownWood` hâlâ havadaysa (`IsTargetable`) ve blink/ölüm yoksa nişana bakmadan `StartBlink`. VR tuşu henüz atanmadı.
- `BP_XRPawn` → kategori **Desktop**: `DesktopMode`, `DesktopEyeHeight` 165, `DesktopGrabRadius` 200, `DesktopThrowSpeed` 1500, `DesktopMoveSpeed` 300, `DesktopMinFlickSpeed` 150, `DesktopHandOffsetRight` (45,22,-22), `DesktopHandOffsetLeft` (45,-22,-22).
- `BP_XRPawn.DesktopSetup` (BeginPlay'den çağrılır): IMC ekler, kamerayı göz yüksekliğine alır, 4 motion controller'ı kameraya bağlar, `GrabRadiusfromGripPosition`'ı DesktopGrabRadius yapar.
- `BP_XRPawn.DesktopTick` (Tick'te, yalnız DesktopMode): WASD → yatay kayma. 2026-11-27'den beri dünya ile çarpışma var: `DesktopBlockByWorld` (her `AddActorWorldOffset` öncesi) oyuncu kapsülüyle (`PlayerCapsuleRadius` 25 / `PlayerCapsuleHalfHeight` 85, alt ucu zeminden `DesktopStepClearance` 20 cm yukarıda) Visibility kanalında kapsül izi atar; engel varsa hareket duvar normaline göre kaydırılır, kaydırma da engelliyse durur; başlangıçta içerideyse (InitialOverlap) engellemez (çıkabilsin diye). Eldeki tahtalar yok sayılır. 2026-11-23'ten beri düşmanların (`BP_RunningEnemy` ve alt sınıfları) içinden geçilmez: kamera, düşman merkezine yatayda `DesktopEnemyBlockRadius` (60 cm) yakın olamaz, kenarından kayar (`DesktopMoveTarget`). Mouse bakışı ayrıca eklenmedi; mevcut `IA_Rotate` kullanılıyor.
- `BP_XRPawn.DesktopAimAtCrosshair` (2026-11-27, `DesktopTick` başında): kameradan `DesktopAimTraceDistance` (5000 cm) ileri trace; iki Aim bileşeni isabet noktasına (yoksa iz sonuna; isabet bir `BP_Wood`/`BP_RunningEnemy` ise o aktörün merkezine) döndürülür. Trace eldeki tahtaları yok sayar. Lazer elden çıkar ama nişangâhın gösterdiği yere gider; yakın kasalarda el ofsetinin yarattığı açı hatası kalmaz.
- `BP_XRPawn.GetThrowVelocity`: DesktopMode'da da el geçmişi kullanılır (eller kameraya bağlı, mouse savurması/WASD el hızını oluşturur): el hızı ≥ `DesktopMinFlickSpeed` ise yön = el hareketi, hız = max(el hızı, `DesktopThrowSpeed`); daha yavaşsa kamera ileri × `DesktopThrowSpeed`. VR'da eskisi gibi el geçmişi. (Geri alırken bu dal kaldırılmalı.)

## 3. VR haline geri dönmek için

1. `BP_XRPawn` EventBeginPlay'den `DesktopSetup` çağrısını, EventTick'ten `DesktopMode → DesktopTick` dalını kaldır.
2. `GetThrowVelocity` içindeki `DesktopMode` dalını kaldır (yalnız el geçmişi kalsın).
3. `DesktopSetup`, `DesktopTick`, `DesktopAimAtCrosshair`, `DesktopStab`, `UpdateDesktopStab` fonksiyonlarını ve **Desktop** kategorisindeki değişkenleri sil.
4. `/Game/Input/IMC_DesktopDebug` asset'ini sil.
5. `IMC_Default` değişmediği için ona dokunma; şüphe olursa `/Game/Backup/IMC_Default_VR_Original` ile karşılaştır.

Not: VR başlığı takılıyken masaüstü kodu zaten devre dışıdır; geri alma yalnızca temizlik içindir.

## 4. Masaüstü modundan bağımsız değişiklik: thumbstick teleport kapatıldı

GDD §12 thumbstick ile hareketi reddediyor. VR template'in `IA_Move` → teleport bağlantısı bu yüzden kesildi. `IMC_Default` ve teleport fonksiyonları yerinde duruyor.
Geri bağlamak için EventGraph'ta `IA_Move` olayında: Triggered → `TeleportTrace`, Started → `StartTeleportTrace`, Completed → `EndTeleportTrace`.
