# ALVR v21.0.0 — патч gemini v1 (отчёт)

- **Базовая версия**: `alvr-org/ALVR` `v21.0.0-dev17+nightly.2026.12.20` (коммит `a9abb6c`)
- **Окружение теста**: Windows, **Intel Arc A580** (VPL), **Meta Quest 2**, Wi-Fi 5 (**TP-Link Archer C6**), кодек **HEVC**
- **Папка сборки**: `C:\Users\m9518\Desktop\ALVR v21\ALVR v21.0.0 патч gemini v1`
- **Архив**: `C:\Users\m9518\ALVR\alvr_streamer_windows_vpl_fix.zip`

---

## Что пропатчено

### 1. Принудительное отключение B-кадров в Intel VPL
- **Файл**: `alvr/server_openvr/cpp/platform/win32/VideoEncoderVPL.cpp` (`InitVplEncode()`)
- **Как**: добавлены строки перед `MFXVideoENCODE_Query(...)`:
  ```cpp
  m_vplEncodeParams.mfx.GopRefDist = 1; // Disable B-frames to avoid decoder buffering latency
  m_vplEncodeParams.mfx.NumRefFrame = 1;
  ```
- **Зачем**: в стоковом v21 `AsyncDepth = 1` задан, но `GopRefDist` и `NumRefFrame` не задавались. Из-за этого VPL мог использовать B-кадры, а аппаратный декодер Quest 2 держал в буфере ~3.7 кадра перед выводом.

### 2. Защита от `VPL: query unsupported` при `10-bit ON` + `HDR OFF`
- **Файл**: `alvr/server_openvr/cpp/platform/win32/VideoEncoderVPL.cpp` (`ChooseParams()`)
- **Как**: установка `MFX_PROFILE_HEVC_MAIN10` / `MFX_PROFILE_AVC_HIGH10` ограничена условием `if (s->m_enableHdr)`; если `HDR` выключен — пишется `VPL_WARN` и используется 8-bit профиль.
- **Зачем**: без `HDR` ALVR выбирает `MFX_FOURCC_BGR4` / `YUV444`, а сочетание `BGR4/YUV444` + `HEVC_MAIN10` вызывает `MFX_ERR_UNSUPPORTED` (`VPL: query unsupported`).

### 3. Убрана зависимость от ATL (`<atlbase.h>`)
- **Файлы**: `VideoEncoderVPL.h`, `VideoEncoderVPL.cpp`
- **Как**: `CComPtr<ID3D11Texture2D>` заменён на стандартный `Microsoft::WRL::ComPtr<ID3D11Texture2D>` (`<wrl/client.h>`), `m_transferTex.p` → `m_transferTex.Get()`.
- **Зачем**: чтобы сборка проходила со стандартным Windows SDK без установки дополнительного компонента Visual Studio ATL.

---

## Результаты замеров

### До патча (`v21.0.0-dev17+nightly.2026.12.20` сток)
| Режим | Resolution | Preset | Bitrate | Encoder | Transport | Decoder | Total |
|---|---|---|---|---|---|---|---|
| 120 Hz | 2144×1072 | Quality | 31.7 Mbps | 5.67 ms | 2.89 ms | **31.23 ms** (~3.75 кадра) | 69 ms |
| 90 Hz | 2144×1072 | Speed | 24.9 Mbps | 6.73 ms | 2.79 ms | **41.05 ms** (~3.69 кадра) | 83 ms |

- При `10-bit ON` + `HDR OFF` → ошибка `VPL: query unsupported`.

### После патча (`gemini v1`)
| Режим | Resolution | Preset | Bitrate | Encoder | Transport | Decoder | Client/Streamer FPS |
|---|---|---|---|---|---|---|---|
| 90 Hz (89 FPS) | 2144×1072 | Quality | 37.0 Mbps | 6.58 ms | 4.22 ms | **38.44 ms** | 89 / 86 FPS |
| 120 Hz (упор в энкодер) | 3664×1832 | Quality | 7.3 Mbps | **33.44 ms** | 4.85 ms | 14.28 ms | 29 / 29 FPS |
| 120 Hz (упор в энкодер) | 3664×1832 | Speed | 12.2 Mbps | **22.12 ms** | 2.38 ms | 13.53 ms | 29 / 39 FPS |
| **120 Hz** | **2560×1280** | **Speed** | **29.7 Mbps** | **7.40 ms** | **2.15 ms** | **8.23 ms** | **59 / 116 FPS** *(Client упёрся в VSync `8.33 ms`)* |
| **120 Hz** | **2304×1152** | **Speed** | **29.8 Mbps** | **7.80 ms** | **3.47 ms** | **6.22 ms** | **59 / 113 FPS** *(Encoder упёрся в `8.33 ms` → пила 120↔59)* |

*Дальнейшие доработки вынесены в отдельную папку `ALVR v21.0.0 патч gemini v2`.*
