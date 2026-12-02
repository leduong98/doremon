# Hành Trình Thời Gian — Doraemon Time Machine

Tài liệu đọc hiểu codebase. Toàn bộ app nằm trong **một file** `index.html` (~2400 dòng): HTML UI + CSS + JS (Three.js CDN).

---

## 1. Đây là gì?

Web experience 3D: Doraemon lên **cỗ máy thời gian**, bay trong đường hầm, dừng ở từng **mốc kỷ niệm** (ảnh + ngày + caption), rồi kết thúc bằng màn hình tình yêu. Người dùng có thể:

- Bắt đầu / xem lại hành trình
- Kéo chuột xoay góc nhìn 3D
- Bật/tắt âm thanh
- Đổi / thêm ảnh kỷ niệm qua editor modal

**Stack:** Tailwind CDN · Three.js r128 · Web Audio API · Canvas 2D (texture/fallback ảnh)

---

## 2. Cấu trúc file (theo thứ tự đọc)

| Vùng | Dòng (ước lượng) | Việc gì |
|------|------------------|---------|
| `<head>` CSS | ~13–166 | Style overlay, nút Doraemon, memory card, speech bubble |
| HTML overlays | ~168–312 | Canvas + HUD + start / memory / finale / editor |
| §1 Fallback ảnh | ~318–489 | `createFallbackIllustration(type)` — vẽ ảnh dự phòng bằng Canvas |
| §2 Data | ~494–513 | Mảng `milestones` (date, caption, imageSrc, fallbackSrc) |
| §3 Sound | ~518–608 | Class `SoundFX` (chuông, warp, arrival, finale melody) |
| §4 Three.js scene | ~610–1770 | Geometry helpers, texture, `buildTimeMachine`, `buildDoraemon`, props |
| Init scene | ~1772–1926 | `initThreeScene()` — camera, tunnel, lights, ship |
| §5 Journey UI | ~1977–2050 | `startJourney`, `openMilestoneCard`, `closeMilestoneCard` |
| §6 Animate loop | ~2055–2290 | State machine + animation mỗi frame |
| §7 Editor | ~2298–2360 | Modal chỉnh milestones (draft → save) |
| §8 Events + boot | ~2365+ | Click/drag/resize, gọi `initThreeScene()` + `animate()` |

---

## 3. Lớp giao diện (DOM overlays)

Tất cả overlay nằm **trên** canvas 3D (`z-index` cao hơn `#canvas-container`).

```
#canvas-container     → WebGL (Three.js)
#warp-flash           → flash trắng khi warp
HUD top bar           → #hud-text, #btn-sound, #btn-open-editor
#start-overlay        → màn hình mở đầu + #btn-start-journey
#memory-overlay       → thẻ kỷ niệm (#memory-card + ảnh/caption/progress)
#finale-overlay       → bubble “Anh luôn yêu em” + #btn-replay
#editor-modal         → form thêm/sửa milestones
```

CSS quan trọng:

- `.memory-portal.active` / `.speech-bubble.active` — hiện card bằng scale + opacity
- `.dora-btn` — nút gradient xanh kiểu Doraemon

---

## 4. Dữ liệu kỷ niệm

```js
milestones = [
  { date, caption, imageSrc, fallbackSrc },
  ...
]
```

- `imageSrc`: tên file ảnh local (vd. `image_a141a0.jpg`). Nếu load lỗi → dùng `fallbackSrc` (data URL từ Canvas).
- Editor tạo bản nháp `draftMilestones`, khi Save ghi đè `milestones` và rebuild list.

Muốn đổi nội dung hành trình: sửa mảng `milestones` hoặc dùng nút **Đổi / Thêm ảnh kỷ niệm**.

---

## 5. State machine hành trình

Trái tim logic nằm ở `STATE` + `currentState` + vòng `animate()`.

```
IDLE_START
    │  startJourney()
    ▼
 BOARDING          (~1.85s: hop lên máy + kéo lever)
    │
    ▼
 FLYING  ◄──────┐  (~2.8s bay nhanh trong tunnel)
    │           │
    │ còn mốc   │ hết 5s xem ảnh
    ▼           │
 SHOWING_PHOTO ─┘
    │ hết mốc
    ▼
 FINALE_APPROACH   (~1.8s làm mờ tunnel, đổi nền)
    │
    ▼
 FINALE_WAVE       (tim 3D + wave + nút Replay → startJourney)
```

Biến điều khiển chính:

| Biến | Ý nghĩa |
|------|---------|
| `currentState` | Trạng thái hiện tại |
| `stateTimer` | Thời gian đã ở state (giây) |
| `currentMilestoneIdx` | Mốc đang tới / đang xem |
| `tunnelProgress` / `tunnelSpeed` | Tiến độ & tốc độ scroll dọc curve |
| `targetFov` | FOV camera (bay = rộng hơn) |
| `userOrbit` | Offset góc nhìn khi user kéo chuột |

---

## 6. Cảnh 3D (Three.js)

### Khởi tạo (`initThreeScene`)

1. Scene + fog + PerspectiveCamera + WebGLRenderer (ACES tone mapping)
2. Ánh sáng Hemisphere + Directional (tone pastel)
3. **Đường hầm thời gian:** `CatmullRomCurve3` kín → `TubeGeometry` + texture canvas (`createTimeTunnelTexture`)
4. **Starfield:** `Points` ~1800 hạt
5. Props nổi trong tunnel (`createFloatingTunnelProps`)
6. `worldShipGroup` chứa:
   - `buildTimeMachine()` — platform, console, lever, beacon…
   - `buildDoraemon()` — chibi mesh + pivot tay/đầu/đuôi
7. Pool trái tim finale (`createFinaleHeartsPool`)

### Doraemon

- Face = CanvasTexture theo mode: `normal` | `blink` | `joyful` (`createDoraemonFaceTexture` / `setDoraemonExpression`)
- Pivot: `doraRightArmPivot`, `doraLeftArmPivot`, `doraHeadGroup`, `doraTailPivot` — animate trong từng state
- Blink tự động mỗi ~3.1s khi expression `normal`

### Camera theo tàu

`updateShipTransformOnCurve(progress)` đặt `worldShipGroup` trên `tunnelCurve`, rồi camera bám theo với offset + `userOrbit` (kéo chuột).

---

## 7. Âm thanh (`SoundFX`)

Không dùng file audio — synthesize bằng OscillatorNode:

| Method | Khi nào |
|--------|---------|
| `playBell()` | Bắt đầu hành trình |
| `playWarp()` | Chuyển FLYING / sau mỗi mốc / vào finale |
| `playArrival()` | Mở thẻ kỷ niệm |
| `playFinaleMelody()` | Vào FINALE_WAVE |

`enabled` toggle qua `#btn-sound`. `init()` tạo/resume `AudioContext` (cần gesture user).

---

## 8. Luồng chạy khi mở trang

```
DOMContentLoaded / boot
  → initThreeScene()
  → bind events (start, replay, sound, editor, pointer drag, resize)
  → animate()  // requestAnimationFrame loop mãi
```

Mỗi frame `animate()`:

1. Cập nhật `stateTimer`, blink, đuôi
2. Nhánh theo `currentState` (pose Doraemon, tốc độ tunnel, mở/đóng UI)
3. Lerp `tunnelSpeed`, FOV, scroll texture tunnel
4. Bob máy thời gian, beacon, hover rings
5. `updateShipTransformOnCurve` + `renderer.render`

---

## 9. Chỉnh sửa nhanh (cheat sheet)

| Muốn… | Sửa chỗ… |
|-------|----------|
| Đổi ảnh / caption mặc định | Mảng `milestones` (~494) |
| Thời gian xem mỗi ảnh | `photoDisplayDuration = 5.0` trong `SHOWING_PHOTO` |
| Thời gian bay giữa mốc | `flyDuration = 2.8` trong `FLYING` |
| Text cuối | HTML `#finale-bubble` |
| Nhanh/chậm tunnel idle | `targetTunnelSpeed` trong từng state |
| Thêm expression mặt | `createDoraemonFaceTexture` + `doraFaceTextures` |

---

## 10. Chạy local

Mở bằng static server (tránh CORS khi load ảnh local):

```bash
# từ thư mục doremon
npx serve .
# hoặc
python3 -m http.server 8080
```

Ảnh `image_*.jpg` nên đặt cùng thư mục với `index.html`. Không có ảnh → fallback Canvas vẫn hiện.

---

## Sơ đồ phụ thuộc (tóm tắt)

```
milestones ──► openMilestoneCard / editor
     │
STATE machine ◄── startJourney / animate
     │
     ├── SoundFX
     ├── DOM overlays
     └── Three.js (tunnel + ship + Doraemon + hearts)
```
