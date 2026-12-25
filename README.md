# 影片封面縮圖設計 Thumbnail Design

影片封面縮圖設計：YouTube 縮圖、節目封面同 Open Graph 連結預覽圖，高對比、細尺寸易讀、標題封面互相配合；適用於各類影片頻道出片。

## 用途
呢個係一個俾 AI 助手（例如 Muse）用嘅 Skill：將上面嘅工作流程寫成 `SKILL.md`，助手喺相關任務時按流程做，唔使每次重新交代規則。

## 適用場景
- 影片封面縮圖設計：YouTube 縮圖、節目封面同 Open Graph 連結預覽圖，高對比、細尺寸易讀、標題封面互相配合；適用於各類影片頻道出片。
- 需要可重複、可核實、講清限制嘅交付，而唔係即興估算。

## 點裝
1. 將呢個倉庫嘅 `SKILL.md`（同 `skill.yaml`，如有）複製到你助手嘅 custom-skills 目錄下一個新資料夾，例如 `custom-skills/thumbnail_design/`。
2. 重新載入／重啟助手，確認技能清單搵到呢個技能。
3. 唔需要額外 API Key；如流程涉及第三方服務，會先問你先用。

> 唔同助手平台嘅技能目錄位置可能唔同，請跟返你平台嘅文件；本倉庫唔提供官方安裝指令。

## 點用（例子）
- 「幫呢集設計封面：三秒睇明、手機細尺寸都讀到。」
- 「Check this thumbnail at list size for contrast and title overlap.」

## 限制同安全邊界
- 唔做標題黨：唔誇大、唔用未核實數字搶點擊，封面承諾要同內容相符。
- 唔用未授權圖片；AI 生成圖要標示；兒童／SEN 相關封面零恐嚇、零負面情緒。

## 授權
MIT，見 [LICENSE](LICENSE)。內容為原創撰寫；如有借鑑概念來源，已喺 `SKILL.md` 致謝並註明授權，唔複製原文。

---

## English

Video thumbnail and cover design: YouTube thumbnails, programme covers and Open Graph previews that stay readable at small sizes and match the title's promise.

**Install:** copy `SKILL.md` (and `skill.yaml` if present) into a new folder under your assistant's custom-skills directory, then reload the assistant. No extra API key is required; third-party services are only used with your explicit choice.

**Use:** ask in your own language, for example: “Check this thumbnail at list size for contrast and title overlap.”

**Limits:** see the Chinese section above — findings only cover what was actually checked, unverified items are labelled, and private data is not uploaded to third parties.

**License:** MIT. Original writing; any concept sources are credited in `SKILL.md`.
