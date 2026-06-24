# `say` / `afconvert` 配方與排錯小抄

macOS 內建 TTS 與音訊轉檔的常用指令、踩雷與判讀。

## 1. 列出與挑選語音

```bash
say -v '?'                         # 全部語音
say -v '?' | grep zh               # 中文（zh_TW / zh_CN / zh_HK）
say -v '?' | grep -iE 'zh_TW'      # 只看台灣
```

常見中文女聲：
- `Meijia`（美佳，zh_TW）— 經典台灣女聲，標準清楚，**確定已內建**
- `Tingting`（婷婷，zh_CN）— 大陸腔女聲
- `Sandy` / `Shelley` / `Flo`（台灣）— 較新神經語音，聽感較柔，**需先在系統設定下載**

### 判斷某聲音是否真的安裝

同一句話用多個聲音各產一檔，比大小：

```bash
LINE='現在，輕輕地閉上眼睛。'
for v in Meijia Sandy Shelley Flo; do
  say -v "$v" "$LINE" -o "demo_${v}.aiff"
  echo "$v -> $(stat -f%z demo_${v}.aiff) bytes"
done
```

→ 若 Sandy/Shelley/Flo 的 bytes **完全相同**，代表它們未安裝、全退回同一預設聲音。改用 Meijia。

## 2. 內嵌停頓 `[[slnc N]]`（N = 毫秒）

`say` 支援文字內嵌語音指令，最常用的是靜默：

```
早安。[[slnc 1000]] 歡迎來到今天的練習。[[slnc 2000]]
```

- 1 秒 = `[[slnc 1000]]`；1 分鐘 = `[[slnc 60000]]`；1 分 30 秒 = `[[slnc 90000]]`
- 數拍呼吸範例（每拍約 0.9–1 秒）：
  ```
  吸氣[[slnc 1000]] 二[[slnc 900]] 三[[slnc 900]] 四[[slnc 900]] 五。[[slnc 1200]] 慢慢吐氣[[slnc 1000]] 二[[slnc 900]] 三[[slnc 900]] 四[[slnc 900]] 五。
  ```
- 用 `-f 檔案` 從檔案讀文字（含這些內嵌指令），避免在命令列處理長文字與引號。

## 3. 生成音檔

```bash
say -v Meijia -r 140 -f script.txt -o out.aiff
```

- `-r N`：語速（每分鐘字數概念）。冥想 ~140；一般朗讀 ~160–180。
- `-o out.aiff`：輸出檔。`.aiff` 無損、體積大（適合中介檔）。

## 4. 轉檔 `afconvert`（AIFF → M4A/AAC）

```bash
afconvert out.aiff "成品.m4a" -d aac -f m4af
```

### 兩個必踩的雷

| 症狀 | 原因 | 解法 |
|---|---|---|
| `Error: Couldn't open input file ('wht?')` | 參數順序反了 | **輸入檔在前、輸出檔在後** |
| `Error: Couldn't set audio converter property ('!dat')` | 指定了不相容的 `-b` bitrate | **拿掉 `-b`**，讓它用預設 |

- `-d aac`：編碼格式 AAC（手機/AirPods 通用）
- `-f m4af`：容器格式 .m4a

## 5. 量長度

```bash
afinfo "成品.m4a" | grep duration
# estimated duration: 428.204626 sec   → 約 7 分 8 秒
```

換算：`秒 / 60`。要對齊目標長度時用此值回頭調 `-r` 或停頓。

## 6. 清理暫存

```bash
# 一般情況
rm out.aiff demo_*.aiff

# 若 rm 被權限規則擋下（deny 清單）
mv out.aiff demo_*.aiff ~/.Trash/
```

## 整段一次跑完（範例）

```bash
say -v Meijia -r 140 -f script.txt -o /tmp/out.aiff
afconvert /tmp/out.aiff "$HOME/Documents/冥想/五分鐘練習_美佳.m4a" -d aac -f m4af
afinfo "$HOME/Documents/冥想/五分鐘練習_美佳.m4a" | grep duration
mv /tmp/out.aiff ~/.Trash/
```
