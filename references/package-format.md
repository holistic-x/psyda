# 套件格式與命名規則

> 以下每一條都來自 EAP 平台實際的驗證程式（`SkillPackageService::validatePackage`）與
> 讀取程式（`SkillPackageReader::buildPrompt`），並以真實樣本跑過驗證。不是慣例推測。

## 套件結構

```
skill.zip
├── SKILL.md                          必填
├── skill.json                        必填
├── references/                       每次都要在場的內容
│   ├── zh_TW/                        ⚠️ 語系目錄用「底線」
│   │   ├── 01-risk-signals.md        風險訊號（放最前面）
│   │   └── 02-how-to-talk.md         談法要點
│   └── zh_CN/                        ⚠️ 必須同時產，沒有 fallback
│       ├── 01-risk-signals.md
│       └── 02-how-to-talk.md
└── assets/                           選配：大量知識走檢索
    └── cases.tsv                     案例庫、QA 對照等
```

## SKILL.md

檔頭必須是 YAML frontmatter，**一定要有 `name` 與 `description`**：

```markdown
---
name: workplace-burnout-support
description: 職場過勞與情緒耗竭的主題諮詢。協助員工辨識耗竭訊號、釐清壓力來源。
---

# 主題名稱

## 這個主題的談法
（⛔ 不要寫「你是 XX 師」—— AI 的身分平台已經給了，再定義一次會互相蓋掉）

## 適用對象與情境

## 優先序
（⛔ 不要寫「第 3 回合做 X」—— 回合上限是每日輪數且企業可設無限，綁編號會失準）

## 有效的回應方式

## 應避免的回應方式

## 風險訊號
（⛔ 只寫怎麼辨識與「要停下來」，不要寫轉介說法、專線號碼或聯絡管道）

## 開場與收尾
（⚠️ 平台限制每則回應 60–90 字，寫太長會與該規則衝突）

## 界線
```

## `name` 的規則

平台逐條驗，不合就整包退回：

- 只用**小寫英文、數字、連字號**
- **首尾不可是連字號**
- **最多 64 字**
- 不要用中文、大寫、空白或斜線

> ⛔ **絕對不要取名為 `zh-tw`、`zh-cn`，或任何像語系代碼的名字。**
> 套件解壓到 `storage/skills/{name}/`，而同一層已有 `zh-tw/`、`zh-cn/` 兩個目錄放著
> 評測系統的設定檔（各約 30 個）。同名會**直接蓋掉那些檔案**，而平台的命名檢查
> **擋不住**（那兩個名字完全符合小寫加連字號的規則）。名字請帶主題語意。

## skill.json

五個欄位全部必填，少一個就退回：

```json
{
  "schema_version": "1.0",
  "name": "workplace-burnout-support",
  "version": "1.0.0",
  "description": "職場過勞與情緒耗竭的主題諮詢",
  "entrypoint": "SKILL.md",
  "license": "proprietary"
}
```

- `name` 必須與 SKILL.md frontmatter 的 `name` **逐字元完全一致**
- `entrypoint` **必須正好是** `"SKILL.md"`
- `version` 必須符合 **SemVer**（`1.0` 或 `v1.0.0` 都會被拒）
- `license` 選填
- `handler` 選填，**不需要就不要放** —— 一旦放了，平台會檢查該 PHP 檔存在、語法正確、
  函式真的有定義，任一項不符就整包退回

## `references/` 的四個規則

1. **語系目錄必須是 `zh_TW` / `zh_CN`（底線）** —— 跟套件根目錄的連字號命名**剛好相反**
2. **必須同時產繁體與簡體。** 目錄不存在時平台**直接回空、不 fallback、也不報錯** ——
   只做繁體的話，簡體使用者會拿到零參考內容且完全無感
3. **依檔名排序、由前往後注入，超過位元組預算的後段會被截掉** —— 檔名加數字前綴，
   **最重要的放最前面**
4. 內容依 `## ` 標題切段，段落切清楚比較不會被攔腰截斷

## `references/` 與 `assets/` 的分工

| | 放什麼 | 為什麼 |
|---|---|---|
| `references/{locale}/` | **每次都要在場**的：風險訊號、界線、談法要點 | 直接注入 prompt，但有預算，放太多會被截掉 |
| `assets/*.tsv` | **大量、按需取用**的：案例庫、QA 對照 | 平台依使用者當下的話做本地檢索，只注入最相關的少量內容 |

> 平台原始碼註解明講：「被預算略過的知識，改由檢索從 assets 補上」。
> 所以**案例不要塞進 references** —— 塞進去只會把風險訊號擠掉；放 `assets/cases.tsv`
> 反而每次都能取到最相關的幾則。

## 驗證狀態

樣本已跑過平台真實程式：

| 檢查 | 結果 |
|---|---|
| `validatePackage` 正例 | ✅ 通過 |
| name 在 md 與 json 不一致 | ✅ 被擋 |
| `entrypoint` 不是 `SKILL.md` | ✅ 被擋 |
| `version` 寫 `1.0` | ✅ 被擋 |
| `name` 首尾連字號 / 有大寫 | ✅ 被擋 |
| 缺 `description` | ✅ 被擋 |
| `buildPrompt` zh_TW / zh_CN | ✅ 兩個語系都讀得出內容，references 確實被注入 |
