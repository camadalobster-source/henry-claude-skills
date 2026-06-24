# henry-claude-skills

我（Henry）自用並開源分享的 [Claude Code](https://claude.com/claude-code) Agent Skills 收藏。
每個 skill 封裝一條「可重複的流程＋判斷」，一個資料夾一個 skill，會持續長大。

## Skills

| Skill | 用途 | 觸發時機 |
|---|---|---|
| [`ga4-traffic-diagnosis`](./ga4-traffic-diagnosis) | GA4 流量異常診斷：用 GA4＋GSC 交叉找出某天某來源暴增/暴跌的根因 | 問「為什麼某天流量暴增/暴跌」「google/organic 哪來的」「哪幾篇高流量」時 |
| [`voice-script-to-audio`](./voice-script-to-audio) | 文字腳本 → 純語音旁白音檔：用 macOS `say`＋`afconvert`，正確處理停頓留白 | 有冥想/放鬆/有聲稿腳本，想做成單人朗讀的語音檔（含「停頓 X 秒」留白）時 |

## 安裝

把想要的 skill 資料夾放進 Claude Code 的 skills 目錄即可：

```bash
# 個人層級（所有專案可用）
cp -R ga4-traffic-diagnosis ~/.claude/skills/

# 或專案層級（限該專案）
cp -R ga4-traffic-diagnosis <your-project>/.claude/skills/
```

重啟 Claude Code session 後，skill 會依其 `description` 在相關提問時自動觸發，也可用 `/ga4-traffic-diagnosis` 主動呼叫。

## 設計原則

這些 skill 刻意保持**通用、不含任何個人/站別資料**：

- **方法論** → 寫進 skill（可公開、可分享）
- **個人情境**（網站、GA4 資源 ID、後台權限）→ 留在各自的 `CLAUDE.md` 或 memory，**不寫進 skill**

所以同一份 skill 既是我本機在用的版本，也是這裡公開的版本——沒有分叉。

## License

MIT
