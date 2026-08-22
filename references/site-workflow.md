# Site Workflow Notes

Source: `https://ctb.52hal.cc/`

## Main Modules

- 字幕產生器
- 逐字稿整理
- 部落格文章
- 社群貼文
- 電子報
- 輪播圖提示詞
- 資訊圖表提示詞
- YT 封面提示詞

## Global Settings

- Gemini API Key
- Worker 連線設定
- Google Blogger 連線
- 錯字替換管理
- 專有名詞設定
- AI 寫作風格客製化
- AI 社群風格客製化

## Key Constraints

- Gemini API key is stored in the browser.
- Multiple API keys can be configured and rotated.
- Cloudflare Worker is the advanced path for Whisper and other AI services.
- Blogger OAuth access token stays in page memory, not localStorage.
- Publishing supports draft or direct publish.

## Useful Input Fields

- Audio file upload for transcription.
- Transcript file upload for cleanup.
- Article title.
- YouTube video ID or URL.
- Social platform target.
- Social length and tone.
- Newsletter audience and style.
- Carousel / infographic / cover style settings.
- Optional main title and subtitle for cover generation.

