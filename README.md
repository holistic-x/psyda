# PSYDA 主題諮詢 Skill Builder

把領域專家的諮詢經驗，訪談成可上傳到 PSYDA／EAP「主題諮詢」的 skill 套件。

## 這是什麼

- [`SKILL.md`](./SKILL.md) — 訪談流程本身。Claude 載入後可直接跑這套訪談。
- [`references/package-format.md`](./references/package-format.md) — 套件格式與命名規則，
  每條都對過 EAP 平台的驗證程式並實測。
- [`references/eap-requirements.md`](./references/eap-requirements.md) — EAP 場域四條不可
  省略的規範，以及兩個會影響寫法的平台限制。

## 兩種用法

**A. 由 Claude 直接訪談**
把這個 repo 放進專案，`SKILL.md` 會在相關情境被載入，Claude 直接跟專家對談並產出套件。

**B. 交給對方貼進他自己的 GPT**
把 `SKILL.md` 的內容整段給對方。這樣做的理由是：**對方自己的 GPT 已經累積了他的
對話史、用語習慣與實務脈絡**，平台端的訪談再細也問不出那些。

兩種方式產出的套件格式相同。

## 產出後怎麼用

得到 `skill.zip` 後，到 EAP 後台 → 主題諮詢 → 編輯主題 → 上傳 skill 套件。
上傳成功後平台會把套件名稱寫進該主題的 `skill_id`，對話時自動載入。

## 維護

套件契約若有變動（`references/` 佈局、命名保留字、必填欄位），
`references/package-format.md` 要同步更新 —— 該文件與平台驗證程式不同步，
是這類問題最常見的根因。
