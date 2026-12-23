# Cars Mod BK35Lab & 3D Radio Mod — Minecraft 26.3 (NeoForge)

**[English](#english) | [Tiếng Việt](#tiếng-việt)**

---

<a name="english"></a>
# English

A compact, Minecraft-styled vehicle mod designed to fit comfortably on **3-block-wide roads** for **Minecraft Java Edition 26.3 (NeoForge)** — with full support for both **Singleplayer** and **Multiplayer (LAN / Dedicated Server)**.

## 1. Key Features
- **12 Diverse Vehicles**: Everyday sedans, luxury sedans/SUVs, an electric SUV, mid-engine V8/V12 supercars, a JDM sports car, a dedicated Vietnam Traffic Police (CSGT) patrol Camry (blue plates, roof LED strobe bar & siren), a 27-slot cargo mini truck, and a nimble 2-seat street motorbike.
- **3-Block Road Friendly & 1-Block Step-Up**: All cars/SUVs are `1.80 – 1.86 blocks` wide (motorbike is `0.95 blocks` wide) and smoothly climb **1-block** elevation changes without getting stuck.
- **3D Cockpit Interiors & Clear Glass**: Visible 3D interiors with smooth crystal-clear windows, a steering wheel that turns in the correct steering direction, glowing digital displays, and proper seated player posture.
- **Nighttime Road-Illuminating Headlights & Turn Signals**: Xenon front headlights and ruby-red LED taillights (automatically turn on when entering a vehicle at night and cast **real light level 14** onto the road ahead), plus amber left/right turn signals with relay clicking audio.
- **Built-in FM Radio & Custom Music Player (`.ogg` / `.wav`)**: 10 built-in driving tracks plus support for playing your own `.ogg` / `.wav` songs through 3D car speakers.
- **Full Multiplayer / LAN / Server Sync**: Other players see your vehicle moving smoothly, wheels spinning, steering turning, headlights/signals/police strobes flashing, and hear your **horn, dynamic engine revving when accelerating, police siren, and 3D radio music** with realistic distance attenuation.

---

## 2. Requirements & Installation

### Requirements
- **Minecraft Version**: Minecraft Java Edition **26.3**
- **Mod Loader**: **NeoForge 26.3** (`26.3.0.119` or newer in the `26.3.x` branch)
- **Mod File**: `cars-mod-bk35lab-mc26.3-neoforge.jar`

### Singleplayer
1. Install **NeoForge 26.3** in your Minecraft Launcher.
2. Press `Windows + R`, type `%appdata%\.minecraft\mods`, and press `Enter` (create the `mods` folder if it does not exist).
3. Copy **`cars-mod-bk35lab-mc26.3-neoforge.jar`** into the `mods` folder.
4. Launch Minecraft with the **NeoForge 26.3** profile. All vehicles are available in the **"Supercars, Cars, Police & Motorbike Mod"** Creative tab or craftable in Survival.

### Multiplayer (LAN / Dedicated Server)
- **LAN (Open to LAN / Radmin VPN / ZeroTier / Hamachi)**:
  - **Both the host and all joining players** must install NeoForge `26.3` and place `cars-mod-bk35lab-mc26.3-neoforge.jar` in their `.minecraft\mods` folder.
- **Dedicated Server (Aternos / Hosting / Self-hosted NeoForge 26.3 Server)**:
  - Place `cars-mod-bk35lab-mc26.3-neoforge.jar` in the **server's** `mods/` folder AND in **every player's** `.minecraft/mods/` folder.

---

## 3. Default Keybinds
*(Rebindable in `Options -> Controls -> Key Binds -> Vehicle & Radio Controls`)*

| Key | Action | Notes |
| :---: | :--- | :--- |
| **`W`** / **`S`** | Accelerate / Brake & Reverse | Smooth progressive launch curve for easy control in tight roads |
| **`A`** / **`D`** | Steer Left / Right | Car steering wheel and motorbike handlebars rotate with the turn |
| **`B`** | **Toggle Sport / Turbo Mode** | Press once to keep Sport mode ON; press again for Comfort/City mode |
| **`X`** | **Toggle Headlights & Taillights** | Lights up the road ahead at night; auto-enables when boarding in darkness |
| **`Z`** / **`C`** | **Left / Right Turn Signal** | Blinking amber corner/mirror lights with cabin relay ticking sound |
| **`H`** | **Vehicle Horn** | Distinct horn pitch per vehicle; audible to nearby players |
| **`V`** | **Switch Seat** | Cycle between driver and passenger seats |
| **`J`** | **CSGT: Toggle Strobe & Siren** | Exclusive to **Camry 2022 CSGT** (flashing blue-red LED bar + siren) |
| **`Alt + J`** | **CSGT: Silent Strobe Only** | Flashing blue-red LED bar without siren (siren also stops when exiting) |
| **`E`** | **Open Mini Truck Cargo (27 Slots)** | While riding the **Mini Cargo Truck** (or `Shift + Right-Click` outside) |
| **`R`** | **Radio: Play / Next Station** | Works for both driver and passengers |
| **`Alt + R`** | **Radio: Turn OFF** | Quick mute without dismounting |
| **`G`** | **Open Car Radio Touchscreen** | Pick stations directly, adjust volume `10%–100%`, manage custom songs |
| **`Left Shift`** | **Dismount Vehicle** | Safely places the player beside the vehicle |

---

## 4. All 12 Vehicles & Survival Crafting Recipes

> **3×3 Crafting Key:**
> `I` = Iron Ingot | `I_B` = Iron Block | `G` = Glass | `Au` = Gold Ingot
> `D` = Diamond | `Em` = Emerald | `R` = Redstone | `R_B` = Redstone Block
> `F` = Furnace | `Ch` = Chest | `Le` = Leather | `Gl` = Glowstone
> `Red` = Red Dye | `Blue` = Blue Dye

| # | Vehicle & ID | Seats | City / Sport (`B`) Speed | Highlights | 3×3 Recipe (Row 1 / Row 2 / Row 3) |
| :-: | :--- | :-: | :-: | :--- | :--- |
| **1** | **Toyota Camry 2022**<br>`bk35lab:camry_car` | 2 | ~29 / **~38 km/h** | 3-tier boomerang Bi-LED headlights, C-shaped bumper cheeks, cream leather interior, white plate | `I - G - I`<br>`R - F - R`<br>`I - I - I` |
| **2** | **Camry 2022 Vietnam Traffic Police (CSGT)**<br>`bk35lab:camry_csgt` | 2 | ~32 / **~46 km/h** | Standalone patrol unit: fixed white paint, royal-blue side stripes, **blue plates (front & rear)**, **blue-white-red roof LED bar & siren (`J` / `Alt+J`)** | `Blue - Gl - Red`<br>`I - G - I`<br>`I - F - I` |
| **3** | **Honda Civic Type R**<br>`bk35lab:honda_civic_type_r` | 2 | ~37 / **~51 km/h** | Hood vent, high black GT rear wing, **center triple chrome exhaust**, red sport seats, Sport exhaust flames | `I - Red - I`<br>`R - F - R`<br>`I - I_B - I` |
| **4** | **Mercedes-Benz C300 AMG**<br>`bk35lab:mercedes_c300` | 2 | ~32 / **~42 km/h** | A-shape star grille, twin power-dome hood ribs, slanted eyebrow LEDs & split triangle taillights, saddle-tan interior + cyan ambient strip | `I - Au - I`<br>`Au - F - Au`<br>`I - I - I` |
| **5** | **BMW M4 Competition**<br>`bk35lab:bmw_m4` | 2 | ~38 / **~53 km/h** | Twin kidney grille, carbon roof & rear wing, quad exhaust, red-black sport seats, Sport exhaust flames | `G - D - G`<br>`R - F - R`<br>`I - I - I` |
| **6** | **VinFast Lux A2.0 Turbo**<br>`bk35lab:vinfast_lux_a20` | 2 | ~35 / **~48 km/h** | Signature **V-wing LEDs** front & rear, lower matrix headlamps, portrait touchscreen, twin Turbo exhaust with flames | `I - Au - I`<br>`R - I_B - R`<br>`I - I - I` |
| **7** | **VinFast VF 9**<br>`bk35lab:vinfast_vf9` | **4** | ~34 / **~45 km/h** | Spacious 4-seat electric SUV, front/rear **V-LEDs**, large touchscreen, smokeless drive, accepts both Redstone & Coal | `G - G - G`<br>`R - R_B - R`<br>`I - I - I` |
| **8** | **Lexus LX 600 VIP**<br>`bk35lab:lexus_lx600` | **4** | ~33 / **~44 km/h** | Flagship 4-seat VIP SUV (red-black seats), large chrome spindle grille, **full-width ruby-red rear LED blade**, dual center screens | `Au - D - Au`<br>`Au - F - Au`<br>`I - I - I` |
| **9** | **Ferrari F8 Tributo**<br>`bk35lab:ferrari_f8` | 2 | ~42 / **~63 km/h** | Low mid-engine Italian supercar, S-duct nose, **transparent rear glass over red-head V8 engine**, quad round taillights, twin exhaust flames | `R_B - D - R_B`<br>`D - F - D`<br>`I - I - I` |
| **10** | **Lamborghini Revuelto V12**<br>`bk35lab:lamborghini_revuelto` | 2 | ~46 / **~68 km/h** | Wedge V12 hypercar, **Y-shaped LEDs** front & rear, **exposed V12 engine bay with gold X-brace**, high twin exhaust, 3 screens | `Em - D - Em`<br>`D - F - D`<br>`I - I - I` |
| **11** | **Mini Cargo Truck**<br>`bk35lab:mini_truck` | 2 | ~26 / **~33 km/h** | **27-slot cargo bed** (`E` or `Shift + Right-Click`); dynamically shows 3D wooden crates in the bed as items are stored | `I - G - Ch`<br>`R - F - R`<br>`I - I - I` |
| **12** | **Street Motorbike**<br>`bk35lab:motorbike` | **2 (tandem)** | ~30 / **~41 km/h** | Ultra-compact (`0.95 blocks`), front-rear 2-person saddle, steerable fork/handlebars, **leans naturally into corners** | `Empty - Le - Empty`<br>`I - F - I`<br>`I - Empty - I` |

---

## 5. Fuel, Painting & Vehicle Pickup
- **Refueling / Charging** *(Right-Click the vehicle from outside or while seated)*:
  - **Coal** or **Charcoal**: **`+25%`** fuel.
  - **Coal Block**: **`+100%`** full tank immediately.
  - The electric **VinFast VF 9** also accepts **Redstone (+25%)** and **Redstone Block (+100%)**.
  - Crafted vehicles start with **50% fuel**; Creative tab vehicles start with **100% fuel**.
- **Repainting (16 Colors)**:
  - Right-Click any civilian vehicle with any of Minecraft's 16 **Dyes** to repaint it immediately.
  - The **Camry 2022 CSGT** keeps its official white & royal-blue livery.
- **Picking Up Vehicles**:
  - When empty: **`Shift + Left-Click`** (or **`Shift + Right-Click` with an empty hand** for non-cargo vehicles) returns the vehicle to your inventory while **preserving its paint color and fuel level** (on the Mini Truck, stored cargo items drop safely first).

---

## 6. 3D Car Radio & Custom Music
1. **10 Built-in FM Stations** *(synced in multiplayer for riders and nearby players)*:
   - 3 original driving beats: **FM 88.8 Lofi Chill Night Drive**, **FM 95.5 Outrun Synthwave Highway**, **FM 102.7 Electro Bass Club**.
   - 7 curated Minecraft tracks: *Otherside, Pigstep, Creator, Relic, Precipice, Cat, Wait*.
2. **Adding Your Own Music (`.ogg` or `.wav`)**:
   - **Step 1**: Sit in any vehicle, press **`G`** to open the **Radio Touchscreen**, and click **"📂 Music Folder (.ogg/.wav)"** (opens `.minecraft/camrycar_radio`).
   - **Step 2**: Copy `.ogg` or `.wav` tracks into `camrycar_radio` *(on multiplayer servers, share the same audio files with friends so they can place them in their own `camrycar_radio` folder and hear them too)*.
   - **Step 3**: Return to the Radio screen, click **"🔄 Rescan Music"**, and select your track to play it through the 3D vehicle speakers.

---

## 7. Project Source Structure
- `src/main/java/com/trung/camrycar/CamryCarMod.java`: Registers all 12 entities, items, data components, sounds, network payloads, and Creative tabs.
- `src/main/java/com/trung/camrycar/entity/`: Driving physics, progressive launch curve, multiplayer speed sync (`CamryCarEntity.java`), 12 vehicle specs (`VehicleVariant.java`), and 27-slot cargo bed (`MiniTruckEntity.java`).
- `src/main/java/com/trung/camrycar/client/`: 3D exterior & cockpit models (`CamryCarModel.java`), multi-layer emissive renderer (`CamryCarRenderer.java`), keybinds, and 3D engine/siren audio (`CamryCarClient.java`, `CarEngineSoundInstance.java`, `PoliceSirenSoundInstance.java`).
- `src/main/java/com/trung/camrycar/client/radio/`: FM radio manager, touchscreen GUI (`CarRadioScreen.java`), and custom `.ogg`/`.wav` mono 3D audio stream decoder (`CustomFileMonoAudioStream.java`).
- **Offline Build Command**:
  ```powershell
  .\gradlew.bat build --offline
  ```
  Output JAR: `build\libs\camrycar-1.0.0.jar` (ready-to-install copy: `cars-mod-bk35lab-mc26.3-neoforge.jar`).

---

<a name="tiếng-việt"></a>
# Tiếng Việt

Bản mod phương tiện phong cách Minecraft tinh gọn, tối ưu cho đường phố và đường làng rộng **3 block** trên **Minecraft Java Edition 26.3 (NeoForge)** — hỗ trợ đầy đủ cả **Chơi Đơn (Singleplayer)** lẫn **Chơi Chung Nhiều Người (LAN / Dedicated Server)**.

## 1. Điểm Nổi Bật Của Bản Mod
- **12 dòng phương tiện đa dạng**: Sedan phổ thông, Sedan/SUV hạng sang, Xe điện, Siêu xe V8/V12 lộ máy, Xe thể thao JDM, Xe tuần tra Cảnh Sát Giao Thông Việt Nam (biển xanh, đèn LED ưu tiên & còi hụ), Xe tải nhỏ chở đồ 27 ô và Xe máy 2 bánh nhỏ gọn.
- **Kích thước chuẩn đường 3 block & Tự leo dốc 1 block**: Tất cả ô tô/SUV rộng `1.80 – 1.86 block` (xe máy rộng `0.95 block`), tự động leo bậc địa hình cao **1 block** mượt mà không bị khựng.
- **Nội thất 3D & Kính xe trong suốt**: Khoang lái 3D nhìn rõ từ bên ngoài, vô lăng xoay đúng chiều đánh lái, màn hình điện tử phát sáng, tư thế nhân vật ngồi gọn bên trong cabin.
- **Đèn pha chiếu sáng mặt đường ban đêm & Xi nhan**: Đèn pha Xenon trước + đèn hậu LED đỏ (tự bật khi lên xe vào ban đêm và **tỏa ánh sáng thực tế mức 14 xuống mặt đường phía trước**); xi nhan cam nhấp nháy trái/phải kèm tiếng rơ-le tạch-tạch.
- **Đài Radio FM & Phát nhạc cá nhân (`.ogg` / `.wav`) qua loa xe 3D**: Tích hợp sẵn 10 kênh nhạc lái xe + hỗ trợ chép nhạc từ máy tính phát trực tiếp qua loa xe 3D.
- **Đồng bộ 100% Đa Người Chơi (Multiplayer / LAN / Server)**: Bạn bè chơi cùng thấy xe di chuyển, bánh xe lăn, vô lăng xoay, đèn pha/xi nhan/đèn ưu tiên CSGT chớp sáng, đồng thời nghe rõ **tiếng bấm còi, tiếng nổ máy & tiếng rú ga khi tăng tốc, tiếng còi hụ CSGT và tiếng nhạc Radio 3D** phát ra từ xe của bạn theo khoảng cách thực tế.

---

## 2. Yêu Cầu & Hướng Dẫn Cài Đặt

### Yêu cầu hệ thống
- **Phiên bản game**: Minecraft Java Edition **26.3**
- **Mod Loader**: **NeoForge 26.3** (`26.3.0.119` hoặc mới hơn trong nhánh `26.3.x`)
- **File cài đặt**: `cars-mod-bk35lab-mc26.3-neoforge.jar`

### Cài đặt Chơi Đơn (Singleplayer)
1. Cài đặt **NeoForge 26.3** vào Minecraft Launcher.
2. Nhấn `Windows + R`, gõ `%appdata%\.minecraft\mods` rồi nhấn `Enter` (nếu chưa có thư mục `mods` thì tạo mới).
3. Chép file **`cars-mod-bk35lab-mc26.3-neoforge.jar`** vào thư mục `mods`.
4. Mở Minecraft bằng cấu hình **NeoForge 26.3** và vào tab Sáng tạo **"Siêu Xe, Ô Tô, CSGT & Xe Máy Mod"** (hoặc chế tạo trong Sinh tồn).

### Cài đặt Chơi Chung Với Bạn Bè (Mở LAN hoặc Server Riêng)
- **Khi mở mạng LAN (Open to LAN / Radmin VPN / ZeroTier / Hamachi)**:
  - **Cả chủ phòng lẫn tất cả bạn bè tham gia** đều cài NeoForge `26.3` và bỏ cùng file `cars-mod-bk35lab-mc26.3-neoforge.jar` vào thư mục `.minecraft\mods` trên máy mình.
- **Khi chạy Dedicated Server (Aternos / Hosting / Tự mở Server NeoForge 26.3)**:
  - Bỏ file `cars-mod-bk35lab-mc26.3-neoforge.jar` vào thư mục `mods/` của **Server** VÀ thư mục `.minecraft/mods/` của **tất cả người chơi**.

---

## 3. Bảng Điều Khiển Phím Tắt Mặc Định
*(Có thể tùy chỉnh lại toàn bộ trong `Options -> Controls -> Key Binds -> Điều Khiển Phương Tiện & Radio`)*

| Phím mặc định | Chức năng | Ghi chú |
| :---: | :--- | :--- |
| **`W`** / **`S`** | Tăng tốc tiến lên / Phanh & Lùi xe | Đề-pa êm ái theo đường cong quán tính, dễ căn đường hẹp |
| **`A`** / **`D`** | Đánh lái rẽ Trái / rẽ Phải | Vô lăng ô tô & ghi-đông xe máy xoay đúng theo hướng rẽ |
| **`B`** | **Bật / Tắt chế độ Sport (Turbo)** | Bấm 1 lần để giữ chế độ Sport liên tục, bấm lại để về chạy phố |
| **`X`** | **Bật / Tắt đèn pha & đèn hậu** | Chiếu sáng mặt đường ban đêm; tự bật khi lên xe lúc trời tối |
| **`Z`** / **`C`** | **Bật / Tắt Xi nhan Trái / Phải** | Đèn cam nhấp nháy ở góc xe & gương kèm tiếng tạch-tạch trong cabin |
| **`H`** | **Bấm còi xe** | Âm sắc còi riêng theo từng dòng xe, bạn bè xung quanh đều nghe rõ |
| **`V`** | **Đổi ghế ngồi** | Đổi giữa ghế lái và các ghế phụ trên xe |
| **`J`** | **CSGT: Bật / Tắt Đèn ưu tiên & Còi hụ** | Chỉ dành cho xe **Camry 2022 CSGT** (nháy kép LED Xanh-Đỏ + còi hụ) |
| **`Alt + J`** | **CSGT: Chỉ nháy Đèn LED ưu tiên (Tắt còi)** | Chế độ tuần tra êm; khi bước ra khỏi xe còi hụ cũng tự ngắt |
| **`E`** | **Mở thùng hàng Xe Tải Nhỏ (27 ô)** | Khi đang ngồi trên **Xe Tải Nhỏ** (hoặc `Shift + Chuột phải` từ bên ngoài) |
| **`R`** | **Radio: Bật / Chuyển nhanh kênh nhạc** | Hoạt động cho cả tài xế lẫn hành khách ngồi ghế phụ |
| **`Alt + R`** | **Radio: Tắt nhanh Radio** | Tắt nhạc ngay khi đang lái mà không bị nhảy ra khỏi xe |
| **`G`** | **Mở Màn Hình Cảm Ứng Radio Ô Tô** | Chọn kênh trực tiếp, tăng/giảm âm lượng `10%–100%`, thêm nhạc cá nhân |
| **`Left Shift`** | **Bước xuống xe** | Tự động đặt người chơi xuống vị trí an toàn bên cạnh xe |

---

## 4. Danh Sách 12 Phương Tiện & Công Thức Chế Tạo (Sinh Tồn)

> **Ký hiệu nguyên liệu trên bàn chế tạo 3×3:**
> `I` = Thỏi sắt (`Iron Ingot`) | `I_B` = Khối sắt (`Iron Block`) | `G` = Kính (`Glass`) | `Au` = Thỏi vàng (`Gold Ingot`)
> `D` = Kim cương (`Diamond`) | `Em` = Ngọc lục bảo (`Emerald`) | `R` = Bột đá đỏ (`Redstone`) | `R_B` = Khối đá đỏ (`Redstone Block`)
> `F` = Lò nung (`Furnace`) | `Ch` = Rương (`Chest`) | `Le` = Da thuộc (`Leather`) | `Gl` = Đá phát sáng (`Glowstone`)
> `Đỏ` = Thuốc nhuộm đỏ (`Red Dye`) | `Xanh` = Thuốc nhuộm xanh lam (`Blue Dye`)

| # | Phương tiện & Mã ID | Số chỗ | Tốc độ Phố / Sport (`B`) | Đặc điểm nổi bật | Công thức chế tạo 3×3 (Hàng 1 / Hàng 2 / Hàng 3) |
| :-: | :--- | :-: | :-: | :--- | :--- |
| **1** | **Toyota Camry 2022**<br>`bk35lad:camry_car` | 2 ghế | ~29 / **~38 km/h** | Cụm đèn pha Bi-LED 3 tầng Boomerang, hốc cản chữ C, nội thất da kem, biển trắng | `I - G - I`<br>`R - F - R`<br>`I - I - I` |
| **2** | **Camry 2022 Cảnh Sát Giao Thông**<br>`bk35lad:camry_csgt` | 2 ghế | ~32 / **~46 km/h** | Bản công vụ độc lập: sơn Trắng cố định, sọc xanh dọc thân, **biển số xanh trước & sau**, **đèn LED nóc Xanh-Trắng-Đỏ & còi hụ (`J` / `Alt+J`)** | `Xanh - Gl - Đỏ`<br>`I - G - I`<br>`I - F - I` |
| **3** | **Honda Civic Type R**<br>`bk35lad:honda_civic_type_r` | 2 ghế | ~37 / **~51 km/h** | Hốc gió nắp capo, cánh gió thể thao GT cao màu đen, **3 ống xả giữa cản sau**, ghế đua đỏ, lửa pô khi bật Sport | `I - Đỏ - I`<br>`R - F - R`<br>`I - I_B - I` |
| **4** | **Mercedes-Benz C300 AMG**<br>`bk35lad:mercedes_c300` | 2 ghế | ~32 / **~42 km/h** | Lưới tản nhiệt chữ A gắn sao 3 cánh, nắp capo 2 gân nổi, đèn mí chéo & hậu tam giác đôi, ghế da nâu + đèn viền Ambient xanh | `I - Au - I`<br>`Au - F - Au`<br>`I - I - I` |
| **5** | **BMW M4 Competition**<br>`bk35lad:bmw_m4` | 2 ghế | ~38 / **~53 km/h** | Lưới tản nhiệt quả thận kép lớn, mui & cánh gió Carbon, 4 ống xả thể thao, ghế đua đỏ-đen, lửa pô Sport | `G - D - G`<br>`R - F - R`<br>`I - I - I` |
| **6** | **VinFast Lux A2.0 Turbo**<br>`bk35lad:vinfast_lux_a20` | 2 ghế | ~35 / **~48 km/h** | Dải LED cánh chim chữ **V** trước & sau, đèn pha Matrix đặt thấp, màn hình dọc, ống xả kép Turbo kèm lửa pô Sport | `I - Au - I`<br>`R - I_B - R`<br>`I - I - I` |
| **7** | **VinFast VF 9**<br>`bk35lad:vinfast_vf9` | **4 ghế** | ~34 / **~45 km/h** | SUV điện 4 chỗ rộng rãi, LED chữ **V** trước & sau, màn hình lớn, chạy êm không khói, sạc được bằng cả Đá đỏ & Than | `G - G - G`<br>`R - R_B - R`<br>`I - I - I` |
| **8** | **Lexus LX 600 VIP**<br>`bk35lad:lexus_lx600` | **4 ghế** | ~33 / **~44 km/h** | SUV hạng sang 4 ghế VIP đỏ-đen, mặt ca-lăng con suốt mạ crôm lớn, **dải đèn hậu LED đỏ Ruby liền mạch**, màn hình đôi | `Au - D - Au`<br>`Au - F - Au`<br>`I - I - I` |
| **9** | **Ferrari F8 Tributo**<br>`bk35lad:ferrari_f8` | 2 ghế | ~42 / **~63 km/h** | Siêu xe Ý thấp khí động học, hốc gió S-Duct, **kính sau trong suốt lộ máy V8 đỏ**, 4 đèn hậu tròn, lửa pô đôi | `R_B - D - R_B`<br>`D - F - D`<br>`I - I - I` |
| **10** | **Lamborghini Revuelto V12**<br>`bk35lad:lamborghini_revuelto` | 2 ghế | ~46 / **~68 km/h** | Siêu xe V12 mũi nhọn, **đèn LED chữ Y trước & sau**, **khoang máy V12 lộ thiên giằng chữ X vàng**, pô kép đặt cao, 3 màn hình | `Em - D - Em`<br>`D - F - D`<br>`I - I - I` |
| **11** | **Xe Tải Nhỏ Chở Đồ**<br>`bk35lad:mini_truck` | 2 ghế | ~26 / **~33 km/h** | Tích hợp **thùng hàng 27 ô** (`E` hoặc `Shift + Chuột phải`), tự động hiện các kiện hàng gỗ 3D trên thùng theo số lượng đồ | `I - G - Ch`<br>`R - F - R`<br>`I - I - I` |
| **12** | **Xe Máy Đường Phố**<br>`bk35lad:motorbike` | **2 chỗ trước-sau** | ~30 / **~41 km/h** | Siêu gọn (`0.95 block`), chở 2 người ngồi trước - sau, ghi-đông & phuộc xoay thực tế, **thân xe tự nghiêng khi ôm cua** | `Trống - Le - Trống`<br>`I - F - I`<br>`I - Trống - I` |

---

## 5. Nhiên Liệu, Đổi Màu Sơn & Thu Hồi Xe
- **Nạp nhiên liệu / Pin** *(cầm vật phẩm bấm `Chuột phải` vào xe từ bên ngoài hoặc ngay khi đang ngồi trên xe)*:
  - **Than (`Coal`)** hoặc **Than củi (`Charcoal`)**: **`+25%`** bình nhiên liệu.
  - **Khối than (`Coal Block`)**: **`+100%`** đầy bình ngay lập tức.
  - Riêng mẫu SUV điện **VinFast VF 9** nhận thêm cả **Bột đá đỏ (`Redstone`, +25%)** và **Khối đá đỏ (`Redstone Block`, +100%)**.
  - Xe mới chế tạo trong Sinh tồn có sẵn **50% nhiên liệu**; xe lấy từ Tab Sáng Tạo có sẵn **100% nhiên liệu**.
- **Sơn đổi 16 màu sắc**:
  - Cầm bất kỳ **Thuốc nhuộm (`Dye`)** nào trong 16 màu của Minecraft bấm `Chuột phải` vào xe dân dụng để đổi màu sơn ngay lập tức.
  - Riêng xe **Camry 2022 Cảnh Sát Giao Thông** giữ cố định màu sơn Trắng sọc xanh công vụ đặc trưng.
- **Thu hồi xe về túi đồ**:
  - Khi không có ai ngồi trên xe: giữ **`Shift + Chuột trái`** (hoặc **`Shift + Chuột phải` bằng tay không** đối với các xe không có thùng hàng) — chiếc xe sẽ thu hồi ngay vào túi đồ của bạn và **giữ nguyên màu sơn cùng % nhiên liệu hiện tại** (trên Xe Tải Nhỏ, hàng hóa trong thùng sẽ rơi ra an toàn trước khi thu hồi).

---

## 6. Hệ Thống Đài Radio 3D & Cách Thêm Nhạc Cá Nhân
1. **10 Kênh FM Tích Hợp Sẵn** *(bạn bè đứng gần hoặc ngồi cùng xe trên Server đều nghe chung đồng bộ 100%)*:
   - 3 kênh nhạc lái xe độc quyền của mod: **FM 88.8 Lofi Chill Night Drive**, **FM 95.5 Outrun Synthwave Highway**, **FM 102.7 Electro Bass Club**.
   - 7 bản nhạc tuyển chọn: *Otherside, Pigstep, Creator, Relic, Precipice, Cat, Wait*.
2. **Cách phát nhạc riêng từ máy tính (`.ogg` hoặc `.wav`)**:
   - **Bước 1**: Ngồi lên xe, nhấn phím **`G`** mở **Màn Hình Cảm Ứng Radio** -> bấm nút **"📂 Mở thư mục nhạc (.ogg/.wav)"** (thư mục `.minecraft/camrycar_radio` sẽ tự mở ra).
   - **Bước 2**: Chép các file bài hát đuôi **`.ogg`** hoặc **`.wav`** vào thư mục `camrycar_radio` đó *(nếu chơi Server cùng bạn bè và muốn bạn bè nghe đúng bài hát cá nhân đó, hãy gửi file nhạc cho bạn bè bỏ vào thư mục `camrycar_radio` của họ)*.
   - **Bước 3**: Quay lại màn hình Radio bấm **"🔄 Quét nhạc mới"** rồi bấm chọn tên bài hát để thưởng thức qua hệ thống loa xe 3D!

---

## 7. Cấu Trúc Thư Mục Mã Nguồn Dự Án
- `src/main/java/com/trung/camrycar/CamryCarMod.java`: Đăng ký 12 Entity, Item, DataComponent, Âm thanh, Gói mạng và Tab Sáng Tạo.
- `src/main/java/com/trung/camrycar/entity/`: Logic vật lý lái xe, đường cong gia tốc đề-pa, đồng bộ Server Multiplayer (`CamryCarEntity.java`), thông số 12 xe (`VehicleVariant.java`) và thùng đồ 27 ô (`MiniTruckEntity.java`).
- `src/main/java/com/trung/camrycar/client/`: Mô hình 3D ngoại thất & khoang lái (`CamryCarModel.java`), bộ kết xuất đa lớp & đèn phát sáng (`CamryCarRenderer.java`), điều khiển phím & đồng bộ âm thanh động cơ / còi hụ CSGT 3D (`CamryCarClient.java`, `CarEngineSoundInstance.java`, `PoliceSirenSoundInstance.java`).
- `src/main/java/com/trung/camrycar/client/radio/`: Quản lý Đài Radio FM, màn hình cảm ứng (`CarRadioScreen.java`) và bộ giải mã luồng nhạc `.ogg`/`.wav` Mono 3D (`CustomFileMonoAudioStream.java`).
- **Lệnh biên dịch lại dự án (Offline)**:
  ```powershell
  .\gradlew.bat build --offline
  ```
  File `.jar` sau khi biên dịch nằm tại `build\libs\camrycar-1.0.0.jar` (và bản sẵn sàng cài đặt tại `cars-mod-bk35lab-mc26.3-neoforge.jar`).
