# Hiyori v2 for Windows

## [⬇ Download Hiyori v2 for Windows · 191 MiB](https://github.com/HoonCheeHin/AI-Companion/releases/download/v2/Hiyori-Windows-v2.zip)

**Already on v1?** [Download the v2 update only · 16.7 MiB](https://github.com/HoonCheeHin/AI-Companion/releases/download/v2/Hiyori-Update-v2.zip)

> [!IMPORTANT]
> **Japanese voice replies need a separate install.** [Download VOICEVOX for Windows](https://voicevox.hiroshiba.jp/) by clicking **ダウンロード** (Download). Install and open VOICEVOX, let it finish downloading the engine, then test the voice in Hiyori under **Settings → Setup**. You can use text chat without VOICEVOX.

## Installation

- **First install or pre-v1 upgrade** — Extract the full ZIP into a fresh folder. Open the **Hiyori** folder and run **Start Hiyori.exe**. Keep the folder together.
- **Updating from v1** — Leave the update ZIP unopened. In **Settings → Tools → Updates**, choose the ZIP, check the file code against the one below and approve the update. Exit Hiyori completely and run **Start Hiyori.exe** again. Return to **Updates** to see the result.
- **Update file code** — `72FC80E51DE69C184523419B` · [Download SHA-256 checksums](https://github.com/HoonCheeHin/AI-Companion/releases/download/v2/Hiyori-v2-SHA256.txt)

Only install releases from a trusted source.

[See what’s new in v2](https://github.com/HoonCheeHin/AI-Companion/releases/tag/v2)

Hiyori is a desktop companion with animated Live2D characters, Japanese voice replies and English subtitles. You can talk or type, control music, translate a region of your screen and save notes and reminders.

## First launch

Choose the permissions you want to grant. Open **Settings → Setup** anytime to revisit the guided setup.

- Chat uses your selected AI provider. Use your own credentials for cloud providers or choose an installed Ollama model.
- YouTube control needs the browser extension and connector described in the included guide.
- To check for updates at startup, enter `HoonCheeHin/AI-Companion` under **Settings → Tools → Updates** and click **Enable**.

Keep your API keys, exported notes and backups private. See **Start here.txt** for details and the **Notices** folder for licenses and credits.

## Credits

**Hiyori for Windows** was developed by [HoonCheeHin](https://github.com/HoonCheeHin).

### Characters and Japanese voices

The characters use [Live2D sample models](https://www.live2d.com/en/learn/sample/). [VOICEVOX](https://voicevox.hiroshiba.jp/) by Hiroshiba Kazuyuki synthesizes their Japanese dialogue. Each character starts with the voice below. You can change it in **Settings → Character → Edit look & voice**.

| Live2D model | Default voice | Original voice performer |
| --- | --- | --- |
| [Hiyori Momose](https://www.live2d.com/en/learn/sample/momose-hiyori/) | [VOICEVOX: 中国うさぎ](https://voicevox.hiroshiba.jp/product/chugoku_usagi/) (Chugoku Usagi) | [桃河りか](https://zunko.jp/) |
| [Koharu](https://www.live2d.com/en/learn/sample/koharu-haruto/) | [VOICEVOX: 春日部つむぎ](https://voicevox.hiroshiba.jp/product/kasukabe_tsumugi/) (Kasukabe Tsumugi) | [春日部つくし](https://tsukushinyoki10.wixsite.com/ktsumugiofficial/about) |
| [Mao Niziiro](https://www.live2d.com/en/learn/sample/niziiro-mao/) | [VOICEVOX: 四国めたん](https://voicevox.hiroshiba.jp/product/shikoku_metan/) (Shikoku Metan) | [田中小雪](https://zunko.jp/) |
| [Ren Foster](https://www.live2d.com/en/learn/sample/ren-foster/) | [VOICEVOX: 玄野武宏](https://voicevox.hiroshiba.jp/product/kurono_takehiro/) (Kurono Takehiro) | [ガロ](https://virvoxproject.wixsite.com/official/en/%E7%8E%84%E9%87%8E%E6%AD%A6%E5%AE%8F) |

**Kani Biimu** illustrated Hiyori Momose, and **Live2D** created her model. The additional outfits for Koharu, Mao and Ren are customizations made for this app.

> This content uses sample data owned and copyrighted by Live2D Inc. The sample data are utilized in accordance with terms and conditions set by Live2D Inc. This content itself is created at the author’s sole discretion.

[Live2D sample terms](https://www.live2d.com/eula/live2d-sample-model-terms_en.html) · [Free Material License](https://www.live2d.com/eula/live2d-free-material-license-agreement_en.html) · [VOICEVOX terms](https://voicevox.hiroshiba.jp/term/)

### Software included in the Windows download

- **Animation and rendering** — [Unity 6](https://unity.com/) by Unity Technologies and the [Live2D Cubism SDK for Unity](https://github.com/Live2D/CubismUnityComponents), including [Cubism Components](https://www.live2d.com/eula/live2d-open-software-license-agreement_en.html) and [Cubism Core](https://www.live2d.com/eula/live2d-proprietary-software-license-agreement_en.html).
- **Speech recognition** — [Whisper](https://github.com/openai/whisper) by OpenAI, [whisper.cpp](https://github.com/ggml-org/whisper.cpp) and [ggml](https://github.com/ggml-org/ggml) by the ggml authors.
- **Text recognition** — [Tesseract OCR](https://github.com/tesseract-ocr/tesseract), [tessdata](https://github.com/tesseract-ocr/tessdata) for English, Japanese, Simplified Chinese and Traditional Chinese, [Tesseract for .NET](https://github.com/charlesw/tesseract) by Charles Weld and [Leptonica](https://github.com/DanBloomberg/leptonica) for image processing.
- **Interface font** — [Nunito](https://github.com/google/fonts/tree/main/ofl/nunito) by the Nunito Project Authors, under the SIL Open Font License 1.1.
- **Windows components** — Microsoft .NET, ASP.NET Core, Visual C++ runtime libraries and Direct3D 12.

### Optional integrations

- **Chat** — Google Gemini, OpenAI, DeepSeek, Anthropic Claude, OpenRouter or local models through Ollama.
- **Live Translate** — [Ollama](https://ollama.com/) with the Qwen team's [Qwen3-VL 2B Instruct](https://ollama.com/library/qwen3-vl:2b-instruct) model.
- **Web search and music** — Tavily for search and YouTube for browser playback through Hiyori’s Chrome and Edge extension.

### License files

In the extracted **Hiyori** folder, open `Notices` for the model, voice, SDK, font, speech recognition and Leptonica credits. The Apache 2.0 license for OCR is in `App/Desktop/LiveTranslate/tessdata/LICENSE`. The `Runtime` folder contains the .NET license and third-party notices for .NET and ASP.NET Core.
