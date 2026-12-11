# 第三方元件

LocalCut 本身為專有（閉源）軟體，Copyright © 2026 OpenDodostudio，保留所有權利（見 LICENSE）。本軟體安裝檔內附或執行時下載的下列第三方元件，各自保有原本的授權，不受 LocalCut 專有授權限制：

| 元件 | 用途 | 授權 | 原始碼 |
|---|---|---|---|
| Python 3.13 | 執行環境 | PSF License | https://www.python.org/ |
| FastAPI、Starlette、Uvicorn、Pydantic、HTTPX、MCP SDK | 伺服器與 AI 工具介面 | MIT / BSD | 各專案的 PyPI 頁面 |
| NumPy | 數值運算 | BSD-3-Clause | https://numpy.org/ |
| OpenCV（Windows 版內附） | 動態追蹤 | Apache-2.0 | https://opencv.org/ |
| whisper.cpp / pywhispercpp | 本機語音辨識 | MIT | https://github.com/ggml-org/whisper.cpp |
| Breeze-ASR-25 模型（需要時才下載） | 中文語音辨識模型 | Apache-2.0 | https://huggingface.co/MediaTek-Research/Breeze-ASR-25 |
| sherpa-onnx 2.0.3（Windows 版內附） | 配音（ONNX）與分辨說話者 | Apache-2.0（其語音前處理使用 espeak-ng，GPL-3.0） | https://github.com/k2-fsa/sherpa-onnx |
| Kokoro-82M（int8 ONNX，在「設定 → 元件」下載） | 中英文配音聲音 | Apache-2.0（附帶的 espeak-ng-data 為 GPL-3.0） | https://huggingface.co/hexgrad/Kokoro-82M ；https://github.com/k2-fsa/sherpa-onnx/releases/tag/tts-models |
| pyannote segmentation-3.0（在「設定 → 元件」下載） | 分辨說話者：切段 | MIT | https://huggingface.co/pyannote/segmentation-3.0 |
| 3D-Speaker CAM++（在「設定 → 元件」下載） | 分辨說話者：聲紋 | Apache-2.0 | https://github.com/modelscope/3D-Speaker |
| Breeze2-VITS 台灣腔（使用者自行在「設定 → 元件」下載，**不隨程式附帶**） | 台灣腔配音 | 原作者未載明授權，請自行確認用途 | https://huggingface.co/MediaTek-Research/Breeze2-VITS-onnx |
| FFmpeg（macOS 版內附靜態版；Windows 版需要時才下載） | 影音編解碼 | GPL / LGPL（依組建設定） | https://ffmpeg.org/download.html ；macOS 組建來源：https://ffmpeg.martin-riedl.de/ |
| Noto Emoji Animation（Google，內附，轉成 WebM） | 動態表情貼圖（app/stickers/lib/anim/n_*） | CC BY 4.0 | https://googlefonts.github.io/noto-emoji-animation/ |
| Fluent Emoji 3D（Microsoft，內附，轉成 WebP） | 3D 貼圖（app/stickers/lib/fluent）；「動物迷因」貼圖（app/stickers/lib/meme，以 Fluent 3D 動物與符號合成，加上 LocalCut 自己的描邊、排版與文字） | MIT | https://github.com/microsoft/fluentui-emoji |
| Unicode CLDR 繁體中文註解 | 貼圖中文名稱與搜尋關鍵字 | Unicode License v3 | https://github.com/unicode-org/cldr |

FFmpeg 為獨立的執行檔，LocalCut 以命令列呼叫，不與其連結。依 GPL 的要求，可從上表連結取得對應版本的 FFmpeg 原始碼。

標題範本、活動範本（app/recipes）、示範素材與範本預覽（app/demo_media、app/template_previews，以吉祥物與貼圖合成，不含真人）、自動節奏配樂（程式合成）、背景、邊框、原創貼圖與動態塗鴉貼圖（app/stickers/lib/anim/d_*）、音效（程式合成）與 LUT 均為本專案（OpenDodostudio）原創，著作權歸 OpenDodostudio 所有，依 LICENSE 之專有授權條款使用，非開放原始碼。

Noto Emoji Animation 的修改：原始動畫 WebP 縮成 256 px、轉成 VP9 WebM（含透明），並產生縮圖；動畫內容未改。詳見 app/stickers/lib/anim/NOTICE.txt。

## 示範風景素材（CC0 / 公有領域）/ Demo scenery (CC0 / Public Domain)

LocalCut 內附的示範風景照片全部為 CC0 或公有領域（Public Domain），來自 Wikimedia Commons 與 Unsplash，無可辨識人物。此類授權不要求署名，以下為自願標註；完整清單（檔名、授權、來源網址）隨安裝附於 app/demo_scenery/CREDITS.txt。

The bundled demo scenery photographs are all CC0 or Public Domain (sources: Wikimedia Commons, Unsplash), with no identifiable people. These licenses require no attribution; the complete list (filename, license, source URL) ships with the app at app/demo_scenery/CREDITS.txt.
