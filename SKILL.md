---
name: ctb-52hal-content-assistant
description: Operate the ㄚ亮笑長的內容創作助手 workflow for subtitles, transcript cleanup, blog posts, social copy, newsletters, visual prompt generation, and Blogger publishing.
---

# ㄚ亮笑長的內容創作助手

Use this skill when the user wants to work in `https://ctb.52hal.cc/` and needs help turning video, audio, transcripts, or source text into publishable content.

This skill covers:

- 字幕產生器
- 逐字稿整理與優化
- 部落格文章生成
- 社群貼文生成
- 電子報內容生成
- 社群輪播圖提示詞
- 資訊圖表提示詞
- YT 封面提示詞
- Blogger 發佈

## Core Rules

- Start by identifying the target output, not by generating everything.
- Use the source type the site expects: audio/video, transcript file, pasted text, YouTube URL/ID, or prior cleaned content.
- Prefer Traditional Chinese unless the user asks for another language.
- Treat the grade/level, style, and platform settings as output-shaping controls, not optional decorations.
- If AI generation is needed, the user must supply a Gemini API key or a Cloudflare Worker setup depending on the path being used.
- Do not assume publishing permission. Blogger publishing needs an explicit user request.

## Source Intake

Choose the intake flow that matches the user’s material:

- Audio or video file for subtitle generation.
- Existing transcript for cleanup.
- `.srt`, `.txt`, or `.pdf` for transcript refinement.
- YouTube URL or video ID for article and content generation.
- Cleaned transcript when the user wants better downstream results.

If subtitles are unavailable, the site’s workflow supports alternative acquisition paths such as DownSub or Faster Whisper before cleanup.

## Subtitle and Transcript Work

When the task is transcription or cleanup:

- Expect a source audio/video upload and an engine choice.
- Use Gemini mode when the user wants the simplest setup.
- Use Whisper/Cloudflare mode when the user wants the more advanced path and has a Worker configured.
- After transcription, apply typo replacement rules and proper-noun protection before generating summaries or chapters.
- Preserve punctuation, paragraph flow, and timestamp logic unless the user asks to change them.

## Blog Article Generation

For article generation, gather or confirm:

- Article title.
- Source transcript or YouTube reference.
- Target style and length.
- SEO or CTA preferences.
- Whether the user wants HTML, Markdown, or a preview only.

If the user wants SEO help, include internal-link suggestions and keyword analysis where useful.

## Social, Newsletter, and Prompt Outputs

For social posts:

- Ask for the target platform.
- Ask for length and tone.
- Collect hashtags and CTA if needed.

For newsletters:

- Ask for audience and writing style.
- Keep the message concise and conversion-oriented unless the user wants otherwise.

For carousel prompts, infographic prompts, and YouTube cover prompts:

- Ask for style, layout, image ratio, and visual focus.
- Allow custom subject or character setup when the user wants consistent visuals.
- For infographic prompts, prefer cleaned transcript input first.
- For YouTube cover prompts, ask for an optional main title and subtitle only if the user cares about them; otherwise let the AI infer them from the content.

## Global Settings

Use the site’s global settings when the task depends on them:

- Gemini API key setup for AI generation.
- Cloudflare Worker connection for Whisper and other Cloudflare-backed AI flows.
- Blogger connection for publishing.
- Typo replacement rules for recurring speech recognition errors.
- Proper noun management for domain-specific terms.
- Writing-style presets for article and social outputs.

## Blogger Publishing

When the user asks to publish:

- Confirm the Google account connection and default blog.
- Prefer draft publication unless the user explicitly requests immediate publish.
- Do not invent SEO metadata beyond what the site already generates.
- Treat publishing as a distinct approval step from generation.

## Practical Constraints

- If a required field is missing, ask only for that field.
- Preserve the site’s existing workflow and labels instead of redesigning it.
- Do not expand the task into unrelated editing or publishing decisions.

For the field map and site-specific notes, see [references/site-workflow.md](references/site-workflow.md).

## 使用速查版

### 什麼時候用

- 要把影片、音訊、逐字稿或文字素材轉成可發布內容。
- 要在 `ctb.52hal.cc` 裡做字幕、逐字稿整理、文章、社群貼文、電子報或視覺提示詞。
- 要連結或發佈到 Blogger。
- 要先處理 AI 生成前的全域設定，例如 Gemini API Key、Cloudflare Worker、錯字替換、專有名詞、寫作風格。

### 怎麼問

- 「把這段影片做成逐字稿，順便整理成文章。」
- 「幫我把這份 `.srt` 清稿，保留標點、合併段落。」
- 「我有一段 YouTube 內容，請幫我生成 SEO 部落格文章。」
- 「把這篇文章改成 Facebook、Instagram、LINE 三版社群貼文。」
- 「幫我根據這段內容做電子報文案。」
- 「請幫我把內容整理成 4 頁輪播圖提示詞。」
- 「幫我產生資訊圖表的提示詞，輸出 16:9。」
- 「把這支影片做成 YT 封面提示詞，標題要醒目。」
- 「連結 Blogger，先存成草稿不要直接發佈。」

### 先問哪些關鍵資訊

- 內容來源是音訊、影片、逐字稿、文字，還是 YouTube 連結。
- 最終輸出要字幕、文章、貼文、電子報，還是提示詞。
- 目標平台與語氣。
- 需不需要發佈到 Blogger。
- 需不需要套用 Gemini、Cloudflare Worker、錯字替換或專有名詞規則。

### 實際使用範例

- 「請把我上傳的訪談影片轉成繁體中文逐字稿，修正明顯錯字、保留時間軸，完成後再整理成一篇約 1,200 字的部落格文章。」
- 「請清理我提供的 `.srt` 字幕檔：保留原本時間碼，修正錯字與標點，合併不自然的斷句，最後輸出可直接使用的字幕內容。」
- 「請讀取這支 YouTube 影片 `https://youtu.be/xxxx`，整理重點並產生一篇繁體中文 SEO 部落格文章，包含標題、摘要、段落小標、關鍵字與行動呼籲。」
- 「請把下面這篇文章改寫成 Facebook、Instagram 和 LINE 各一版貼文；Facebook 約 300 字、Instagram 要有 5 個 hashtag、LINE 要簡短口語，三版都保留原文重點。」
- 「請根據我提供的逐字稿寫一封寄給國小教師的繁體中文電子報，語氣親切實用，包含主旨、預覽文字、正文和明確 CTA，不要自行捏造資料。」
- 「請把這份文章整理成 4 頁社群輪播圖提示詞，每頁提供主標、畫面重點、文字層級、配色方向和圖片生成描述，比例使用 1:1。」
- 「請根據這份已清稿的逐字稿產生一組 16:9 資訊圖表提示詞，讀者是一般家長，內容要簡明、分區清楚，並避免放入未經來源支持的數字。」
- 「請根據這支影片內容產生 YouTube 封面提示詞，畫面要有高對比主視覺，主標題醒目、文字不超過 8 個字，比例 16:9，另外提供 3 個標題版本。」
- 「請把這篇已完成的部落格文章連結到我的 Blogger，確認預設網誌後先存成草稿，不要直接公開；完成後回報草稿標題與狀態。」

