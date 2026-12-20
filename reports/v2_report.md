# ALVR v21.0.0 — патч gemini v2 (отчёт)

- **Папка**: `C:\Users\m9518\Desktop\ALVR v21\ALVR v21.0.0 патч gemini v2`
- **База**: `alvr-org/ALVR` `v21.0.0-dev17+nightly.2026.12.20` (`a9abb6c`)
- **Железо**: Intel Arc A580 (Windows, oneVPL) + Meta Quest 2 (Wi-Fi 5, TP-Link Archer C6)
- **Архив**: `ALVR_v21_gemini_v2_windows.zip` (31.5 MB)
- **Патч**: `vpl_low_latency_v2.patch` (8.9 KB)

---

## Что реализовано в v2

### 1. Расширенные low-latency буферы Intel oneVPL
- **Файлы**: `VideoEncoderVPL.h`, `VideoEncoderVPL.cpp` (`InitVplEncode()`)
- Структуры сохранены полями класса (безопасно для `MFXVideoENCODE_Reset`):
  - `mfxExtCodingOption`: `MaxDecFrameBuffering = 1`, `PicTimingSEI = MFX_CODINGOPTION_OFF`, `NalHrdConformance = MFX_CODINGOPTION_OFF`
  - `mfxExtCodingOption2`: `BRefType = MFX_B_REF_OFF`, `LookAheadDepth = 0`, `RepeatPPS = MFX_CODINGOPTION_ON`
  - `mfxExtCodingOption3`: `LowDelayHrd = MFX_CODINGOPTION_ON`
- Добавлено логирование `VPL: initialized: ...` со всеми параметрами после `MFXVideoENCODE_Init`.

### 2. Попытка zero-copy импорта текстуры
- **Файл**: `VideoEncoderVPL.cpp` (`VplImportTexture()`)
- Сначала пробует `MFX_SURFACE_FLAG_IMPORT_SHARED` напрямую, при ошибке — фоллбэк на `MFX_SURFACE_FLAG_IMPORT_COPY`, затем на `m_transferTex`.

### 3. Рабочий H.264 на Intel VPL (issue #3065)
- **Файл**: `VideoEncoderVPL.cpp` (`Transmit()`, `ChooseParams()`)
- Флаг IDR заменён на `MFX_FRAMETYPE_I | MFX_FRAMETYPE_REF | MFX_FRAMETYPE_IDR`.
- Убрано принудительное переключение `ALVR_CODEC_H264` → `ALVR_CODEC_HEVC`.

### 4. Сохранены фиксы из `gemini v1`
- `GopRefDist = 1`, `NumRefFrame = 1`
- Защита от `VPL: query unsupported` при `10-bit ON` + `HDR OFF`
- Замена `CComPtr` (`<atlbase.h>`) на `Microsoft::WRL::ComPtr` (`<wrl/client.h>`)

---

## Реальная телеметрия `v2` (3 минуты игры в Beat Saber)

Записано через локальный API ALVR (`ws://127.0.0.1:8082/api/events`), **14 158 событий / 360 сэмплов `StatisticsSummary`**.
Настройки: **HEVC, 2048×1024 (`Emulated 3664`), 120 Hz, Speed, CBR 130 Mbps, HDR OFF, 8-bit, Foveated encoding ON**.

| Метрика | min | median | avg | p95 | p99 | max |
|---|---:|---:|---:|---:|---:|---:|
| **`encode_latency_ms`** | 3.91 | **5.39** | 5.63 | 6.93 | 8.77 | 57.18 |
| **`network_latency_ms`** | 1.61 | **2.21** | 2.43 | 3.44 | 4.45 | 12.28 |
| **`decode_latency_ms`** | 4.63 | **5.01** | 5.12 | 5.77 | 6.64 | 8.65 |
| **`total_latency_ms`** | 30.93 | **50.90** | 57.89 | 71.43 | 324.02 | 668.01 |
| **`video_mbits_per_sec`** | 1.34 | **14.40** | 14.10 | 15.89 | 17.32 | 20.27 |
| **`video_packets_per_sec`** | 12 | **120** | 116.4 | 122 | 124 | 124 |
| **`server_fps`** | 3 | **119** | 116.4 | 129 | 132 | 137 |
| **`client_fps`** | 4 | **71** | 75.5 | 119 | 119 | 119 |

### Распределение `client_fps` (`n = 360`)
- **`>= 115 FPS`**: 50 сэмплов (**13.9%**)
- **`90–114 FPS`**: 0 сэмплов (**0.0%**)
- **`55–89 FPS` (в основном 71 FPS)**: 297 сэмплов (**82.5%**)
- **`< 55 FPS`**: 13 сэмплов (**3.6%**)

### Сравнение со стоком (`v21.0.0-dev17+nightly.2026.12.20`)
- **`decode_latency_ms`**: было **`31.23 ms`** (120 Hz) / **`41.05 ms`** (90 Hz) → стало **`5.01 ms` медиана** (`p95 = 5.77 ms`, **в 6.2 раза ниже**).
- **`H.264` на Intel VPL**: работает (`decode = 6.13 ms`, `encode = 9.14 ms` на `2304×1152`).
- **`total_latency_ms`**: медиана **`50.90 ms`**, но с редкими выбросами (`p99 = 324 ms`, `max = 668 ms`).

---

## Честные выводы и открытые проблемы (на `v3`)

1. **Белые зёрна на правом краю** — найдена причина: **`Enable HDR` + `Clamp HDR extended range`**. После выключения HDR (`8-bit`, `SDR`) зёрна полностью пропали на всех кодеках.
2. **Фактический битрейт застрял на ~`14.4 Mbps`**, хотя в настройках задано **`CBR 130 Mbps`** (максимум за 3 минуты — `20.27 Mbps`). Нужно проверить, как `VideoEncoderVPL.cpp` задаёт `TargetKbps` / `MaxKbps` / `BRCParamMultiplier` и почему oneVPL не набирает запрошенный битрейт.
3. **`client_fps` 82.5% времени держится на `71 FPS`**, хотя сервер шлёт **`120 packets/s` (`server_fps = 119`)**, а `encode` (`5.39 ms`), `network` (`2.21 ms`) и `decode` (`5.01 ms`) все быстрые. Нужно проверить частоту дисплея / frame pacing клиента Quest 2 (почему он не удерживает `120 Hz` и сбрасывается в `~71–72 FPS`).
4. **Редкие крупные фризы** (`total_latency p99 = 324 ms`, `max = 668 ms`, `encode max = 57.18 ms`, 1 потеря аудиопакета за 3 мин).
