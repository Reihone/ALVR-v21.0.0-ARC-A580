**English** | **[Русский](#русская-версия)**

<a id="english"></a>

# ALVR v21.0.0 ARC A580 — Experimental Intel oneVPL Patches

Community test builds and `.patch` files for **Intel Arc A580** (Windows, oneVPL) based on [`alvr-org/ALVR`](https://github.com/alvr-org/ALVR) **`v21.0.0-dev17+nightly.2026.12.20`** (commit `a9abb6c`).

Tested with: **Intel Arc A580** + **Meta Quest 2** (Wi-Fi 5, TP-Link Archer C6, **Beat Saber** @ 120 Hz).

> **Recommended release:** **`v4`** (`4-frame strict CBR` + `TCP`, `HDR OFF`, `8-bit`).  
> Do **not** use **`v3`** — it is kept only for historical comparison.

## Version Comparison

| Version | Status | `decode` med / max | `encode` med | `total` med | `bitrate` med / max | `client_fps` avg / `≥115` | `Clamping` |
|---|---|---|---|---|---|---|---|
| **Stock nightly** (`a9abb6c`) | Baseline | 31.23 ms (41.05 @ 90Hz) | 5.67 ms | 69 ms | 31.7 Mbps | — | — |
| **`v1`** | Superseded | 6.22–8.23 ms | 7.4–7.8 ms | 83–96 ms | 29.7 Mbps | 59 FPS (sawtooth) | frequent |
| **`v2`** | Stable low bitrate | **5.01 / 8.65 ms** | **5.39 ms** | **50.9 ms** | 14.4 / 20.3 Mbps | 75.5 / 13.9% | **0** |
| **`v3`** | **BROKEN (do not use)** | 8.21 / 30.19 ms | 6.14 ms | 102.7 ms | 29.6 / 173.8 Mbps | 36.6 / 0.0% | 32,652 |
| **`v4` (strict CBR + TCP)** | **Latest / Recommended** | 8.72 / **19.97 ms** | **5.89 ms** | 56.2 ms | **99.1 / 105.0 Mbps** | **103.1 / 79.6%** | **0** |

*(Detailed reports and full min/med/avg/p95/p99/max telemetry tables are inside [`reports/`](reports/).)*

## Key Fixes in `v4`
1. **Disabled B-frames (`GopRefDist = 1`, `NumRefFrame = 1`)** + persistent oneVPL low-latency extended buffers (`mfxExtCodingOption`, `mfxExtCodingOption2`, `mfxExtCodingOption3`) — drops Quest 2 decoder latency from **31.23 ms → 5.01–8.72 ms**.
2. **Fixed `H.264` on Intel VPL** (upstream issue #3065) — sets `MFX_FRAMETYPE_I | MFX_FRAMETYPE_REF | MFX_FRAMETYPE_IDR` and removes the forced HEVC fallback.
3. **Fixed `mfxU16 TargetKbps` overflow (`>65535 kbps`)** — fixed `BRCParamMultiplier = 4` set at `InitVplEncode()` (avoids `MFXVideoENCODE_Reset (-14)`), reads initial bitrate from `GetDynamicEncoderParams()` (fallback `60 Mbps`).
4. **Strict CBR rate control (no 248–735 Mbps bursts)** — `MaxKbps = TargetKbps`, `GopPicSize = m_refreshRate`, `NalHrdConformance = ON`, 4-frame `BufferSizeInKB` (`min 96 KB`), `InitialDelayInKB = buf/2`.
5. **Fixed `VPL: query unsupported` crash** when `10-bit ON` + `HDR OFF` (falls back to 8-bit with warning).
6. **Removed ATL dependency** — replaced `CComPtr` (`<atlbase.h>`) with `Microsoft::WRL::ComPtr` (`<wrl/client.h>`).

## Known Findings / Tips
- **White grain artifacts on the right edge** were caused by **`Enable HDR` + `Clamp HDR extended range`** — turn HDR **OFF** (`8-bit SDR`) to eliminate them.
- **TCP transport** (`Settings → Connection → Preferred stream transports`) removes missing grey slices over Wi-Fi 5; `70–80 Mbps` gives even smoother headroom than `100 Mbps`.

## Patches
- [`patches/vpl_low_latency_v1.patch`](patches/vpl_low_latency_v1.patch)
- [`patches/vpl_low_latency_v2.patch`](patches/vpl_low_latency_v2.patch)
- [`patches/vpl_low_latency_v3.patch`](patches/vpl_low_latency_v3.patch) *(broken — kept for reference)*
- [`patches/vpl_low_latency_v4.patch`](patches/vpl_low_latency_v4.patch) *(recommended)*

## Disclaimer
Upstream ALVR belongs to [`alvr-org/ALVR`](https://github.com/alvr-org/ALVR) (MIT license). These are unofficial community test builds.

> *Note: code analysis, patches, telemetry scripts, and English documentation were assisted by AI; all builds, live Beat Saber tests, and measurements were performed on my Intel Arc A580 + Quest 2 setup.*

---

<a id="русская-версия"></a>

**[English](#english)** | **Русский**

# ALVR v21.0.0 ARC A580 — Экспериментальные патчи Intel oneVPL

Тестовые сборки и `.patch`-файлы для **Intel Arc A580** (Windows, oneVPL) на базе [`alvr-org/ALVR`](https://github.com/alvr-org/ALVR) **`v21.0.0-dev17+nightly.2026.12.20`** (коммит `a9abb6c`).

Тестировалось на связке: **Intel Arc A580** + **Meta Quest 2** (Wi-Fi 5, TP-Link Archer C6, **Beat Saber** @ 120 Hz).

> **Рекомендуемая версия:** **`v4`** (`4-frame strict CBR` + `TCP`, `HDR OFF`, `8-bit`).  
> Не используйте **`v3`** — она оставлена только для истории и сравнения.

## Сравнение версий

| Версия | Статус | `decode` med / max | `encode` med | `total` med | `bitrate` med / max | `client_fps` avg / `≥115` | `Clamping` |
|---|---|---|---|---|---|---|---|
| **Stock nightly** (`a9abb6c`) | База | 31.23 ms (41.05 @ 90Hz) | 5.67 ms | 69 ms | 31.7 Mbps | — | — |
| **`v1`** | Устарела | 6.22–8.23 ms | 7.4–7.8 ms | 83–96 ms | 29.7 Mbps | 59 FPS (пила) | частые |
| **`v2`** | Стабильный, низкий битрейт | **5.01 / 8.65 ms** | **5.39 ms** | **50.9 ms** | 14.4 / 20.3 Mbps | 75.5 / 13.9% | **0** |
| **`v3`** | **СЛОМАНА (не использовать)** | 8.21 / 30.19 ms | 6.14 ms | 102.7 ms | 29.6 / 173.8 Mbps | 36.6 / 0.0% | 32,652 |
| **`v4` (strict CBR + TCP)** | **Актуальная / Рекомендуется** | 8.72 / **19.97 ms** | **5.89 ms** | 56.2 ms | **99.1 / 105.0 Mbps** | **103.1 / 79.6%** | **0** |

*(Подробные отчёты и полные таблицы телеметрии min/med/avg/p95/p99/max лежат в папке [`reports/`](reports/).)*

## Основные фиксы в `v4`
1. **Отключены B-кадры (`GopRefDist = 1`, `NumRefFrame = 1`)** + постоянные low-latency буферы oneVPL (`mfxExtCodingOption`, `mfxExtCodingOption2`, `mfxExtCodingOption3`) — задержка декодера Quest 2 снижена с **31.23 ms → 5.01–8.72 ms**.
2. **Исправлен `H.264` на Intel VPL** (issue #3065) — передаются флаги `MFX_FRAMETYPE_I | MFX_FRAMETYPE_REF | MFX_FRAMETYPE_IDR`, убран принудительный откат на HEVC.
3. **Исправлено переполнение `mfxU16 TargetKbps` (`>65535 kbps`)** — фиксированный `BRCParamMultiplier = 4` при `InitVplEncode()` (без ошибки `MFXVideoENCODE_Reset (-14)`), стартовый битрейт читается из `GetDynamicEncoderParams()` (фоллбэк `60 Mbps`).
4. **Строгий CBR без всплесков по 248–735 Mbps** — `MaxKbps = TargetKbps`, `GopPicSize = m_refreshRate`, `NalHrdConformance = ON`, `BufferSizeInKB` = 4 кадра (`min 96 KB`), `InitialDelayInKB = buf/2`.
5. **Исправлен краш `VPL: query unsupported`** при `10-bit ON` + `HDR OFF` (автоматический фоллбэк на 8-bit с предупреждением).
6. **Убрана зависимость от ATL** — `CComPtr` (`<atlbase.h>`) заменён на `Microsoft::WRL::ComPtr` (`<wrl/client.h>`).

## Известные нюансы и советы
- **Белые зёрна на правом краю** вызывались **`Enable HDR` + `Clamp HDR extended range`** — выключите HDR (`8-bit SDR`), и они полностью пропадут.
- **Транспорт TCP** (`Settings → Connection → Preferred stream transports`) убирает серые потерянные куски кадра по Wi-Fi 5; на `70–80 Mbps` плавность может быть ещё выше, чем на `100 Mbps`.

## Патчи
- [`patches/vpl_low_latency_v1.patch`](patches/vpl_low_latency_v1.patch)
- [`patches/vpl_low_latency_v2.patch`](patches/vpl_low_latency_v2.patch)
- [`patches/vpl_low_latency_v3.patch`](patches/vpl_low_latency_v3.patch) *(сломан — только для истории)*
- [`patches/vpl_low_latency_v4.patch`](patches/vpl_low_latency_v4.patch) *(рекомендуемый)*

## Отказ от ответственности
Оригинальный ALVR принадлежит [`alvr-org/ALVR`](https://github.com/alvr-org/ALVR) (лицензия MIT). Это неофициальные тестовые сборки сообщества.

> *Примечание: разбор кода, патчи, скрипты телеметрии и документация подготовлены с помощью ИИ; все сборки, реальные тесты в Beat Saber и замеры выполнены на моей связке Intel Arc A580 + Quest 2.*
