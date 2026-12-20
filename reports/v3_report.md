# ALVR v21.0.0 — patch gemini v3 (отчёт)

- **Папка**: `C:\Users\m9518\Desktop\ALVR v21\ALVR v21.0.0 patch gemini v3`
- **База**: `alvr-org/ALVR` `v21.0.0-dev17+nightly.2026.12.20` (`a9abb6c`)
- **Статус**: **НЕ РЕКОМЕНДУЕТСЯ (даже как тест)** — работает крайне нестабильно (`client_fps` медиана `35 FPS` с провалами до `0–5 FPS`, `total_latency` медиана `102.7 ms`, `max 891 ms`, ошибка `MFXVideoENCODE_Reset (-14)`). Заменена на `patch gemini v4`.
- **Архив**: `ALVR_v21_gemini_v3_windows.zip` (31.5 MB)
- **Патч**: `vpl_low_latency_v3.patch`

## Что добавлено в v3 (поверх v1 + v2)

### 1. Исправлено 16-битное переполнение битрейта (`TargetKbps`) в Intel oneVPL
- **Файл**: `alvr/server_openvr/cpp/platform/win32/VideoEncoderVPL.cpp` (`Transmit()`, `InitVplEncode()`)
- **Причина**: поле `mfx.TargetKbps` имеет тип **`mfxU16` (макс. `65535` ≈ 65.5 Mbps)**. При заданном `CBR 130 Mbps` (`130000 kbps`) значение просто переполнялось, а `MFXVideoENCODE_Reset` не проверял код возврата — из-за этого фактический битрейт в 3-минутном тесте `v2` застрял на **`14.4 Mbps`**.
- **Фикс**: добавлено автоматическое масштабирование через **`mfx.BRCParamMultiplier`** (`while (scaled > 65535) { mult *= 2; ... }`), установка `MaxKbps` для режима `CBR` и логирование `VPL: bitrate updated: ...` (плюс предупреждение при ошибке `MFXVideoENCODE_Reset`).

### 2. Сохранены все фиксы из `v1` и `v2`
- `GopRefDist = 1`, `NumRefFrame = 1` (`decode_latency_ms` снизилась с `31.23 ms` до `5.01 ms` медиана)
- Постоянные oneVPL low-latency буферы (`mfxExtCodingOption` / `2` / `3`: `MaxDecFrameBuffering = 1`, `PicTimingSEI = OFF`, `NalHrdConformance = OFF`, `BRefType = OFF`, `LookAheadDepth = 0`, `RepeatPPS = ON`, `LowDelayHrd = ON`)
- Рабочий **H.264** на Intel VPL (`MFX_FRAMETYPE_I | MFX_FRAMETYPE_REF | MFX_FRAMETYPE_IDR`)
- Защита от `VPL: query unsupported` при `10-bit ON` + `HDR OFF`
- Попытка прямого импорта `MFX_SURFACE_FLAG_IMPORT_SHARED` с фоллбэком на single-copy / transfer texture
- `Microsoft::WRL::ComPtr` вместо ATL `CComPtr`

## Результаты тестов v3 (2 минуты реальной телеметрии, `n = 221`)

Записано через `ws://127.0.0.1:8082/api/events`, **37 036 событий / 221 сэмпл `StatisticsSummary`**.
Настройки: **HEVC, 2048×1024 (`Emulated 3664`), 120 Hz, Speed, CBR 130 Mbps, HDR OFF, 8-bit**.

| Метрика | `v2` (med / p95) | `v3` (med / p95 / max) |
|---|---|---|
| **`encode_latency_ms`** | 5.39 / 6.93 ms | 6.14 / 8.28 / 259.36 ms |
| **`network_latency_ms`** | **2.21 / 3.44 ms** | 3.17 / **7.46** / 15.17 ms |
| **`decode_latency_ms`** | **5.01 / 5.77 ms** | 8.21 / **19.15** / 30.19 ms |
| **`total_latency_ms`** | **50.90 / 71.43 ms** | **102.66 / 265.80** / 891.01 ms |
| **`video_mbits_per_sec`** | 14.40 / 15.89 Mbps | **29.64 / 36.93 / 173.85 Mbps** |
| **`client_fps`** | **71 FPS** (13.9% ≥115) | **35 FPS** (0% ≥115, 83.7% <55) |
| **`Clamping prediction`** | 0 | **32 652 предупреждения** |

### Что нашли логи `v3`
- `[Warning] VPL: MFXVideoENCODE_Reset failed (-14) for 80000 kbps (mult=2)` — **в oneVPL `BRCParamMultiplier` нельзя менять через `Reset()`** (ошибка `-14 MFX_ERR_INCOMPATIBLE_VIDEO_PARAM`); его нужно задавать фиксированно при `InitVplEncode()`.
- При `130 Mbps` без ограничения bursts долетали до **`173.85 Mbps`**, что забивало Wi-Fi 5 (Archer C6) и декодер Quest 2 (`total_latency` улетала до `891 ms`, `client_fps` падал до `0–5 FPS`).
- На данном этапе **`v2` (`med 14.4 Mbps`) стабильнее `v3`** — для `v3.1` / `v4` нужно выставить `BRCParamMultiplier` заранее в `Init()` и опустить `ConstantMbps` до адекватных **`40–60 Mbps`**.
