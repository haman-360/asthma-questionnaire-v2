# 新しい喘息問診プログラム v2 に引き継ぐべき項目

このファイルは、既存の喘息管理プログラムから v2 に引き継ぐべき問診・診療・保存項目を整理したものです。

参照元:

- `コード.js`
- `Index_patient_select.html`
- `Index_patient_full.html`
- `Index_patient_light.html`
- `Index_past_import.html`
- `Code_backup_20260409.js`

## 1. 患者基本情報

現行プログラムで患者単位に保持している項目です。

| 項目 | 現行キー | 備考 |
|---|---|---|
| 患者ID | `patientId` | 必須 |
| 性別 | `sex` | 選択肢: 男 / 女 |
| 生年月日 | `birthDate` | 患者サマリーに表示 |
| 初診日 | `firstVisitDate` | 患者一覧・患者ヒントに表示 |
| アレルギー性鼻炎 | `allergicRhinitis` | あり / なし |
| アトピー性皮膚炎 | `atopicDermatitis` | あり / なし |
| その他合併症 | `otherComorbidities` | 自由記載 |
| 有効フラグ | `active` | TRUE / FALSE |
| 作成日時 | `createdAt` | システム管理項目 |
| 更新日時 | `updatedAt` | システム管理項目 |

## 2. 喘息で確認すべき症状

現行プログラムで問診として確認している症状項目です。

| 項目 | 現行キー | 選択肢 |
|---|---|---|
| 日中症状 | `daytimeSymptoms` | なし / あり |
| 夜間症状 | `nightSymptoms` | なし / あり |
| 運動時症状 | `exerciseSymptoms` | なし / あり |
| 発作 | `attack` | なし / あり |
| 臨時受診 | `urgentVisit` | なし / あり |
| 全体評価 | `controlStatus` | 良好 / やや不十分 / 不良 |

v2 では、現行の「あり / なし」だけでなく、以下を追加できると診察前サマリーの精度が上がります。

- 咳
- 喘鳴
- 息苦しさ
- 胸苦しさ
- 痰
- 睡眠障害
- 学校・園・日常生活への支障
- 感冒時の悪化
- アレルゲン曝露時の悪化

## 3. 発作・頻度・夜間症状・運動時症状

現行プログラムには発作・夜間症状・運動時症状の有無はありますが、頻度は明示的な列としてはありません。

### 現行から引き継ぐ項目

| 項目 | 現行キー | 備考 |
|---|---|---|
| 発作の有無 | `attack` | なし / あり |
| 臨時受診の有無 | `urgentVisit` | なし / あり |
| 夜間症状の有無 | `nightSymptoms` | なし / あり |
| 運動時症状の有無 | `exerciseSymptoms` | なし / あり |
| コントロール評価 | `controlStatus` | 良好 / やや不十分 / 不良 |

### v2 で追加したい項目

| 項目案 | 推奨キー案 | 備考 |
|---|---|---|
| 発作頻度 | `attackFrequency` | 例: なし / 月1未満 / 月1以上 / 週1以上 / 毎日 |
| 夜間症状頻度 | `nightSymptomsFrequency` | 例: なし / 月1未満 / 月1以上 / 週1以上 |
| 運動時症状頻度 | `exerciseSymptomsFrequency` | 例: なし / 時々 / 毎回 / 運動を避けている |
| 発作の重症度 | `attackSeverity` | 例: 軽い / 中等度 / 強い / 救急受診あり |
| 欠席・活動制限 | `activityLimitation` | 学校・園・運動・睡眠への影響 |

## 4. 発作時薬の使用状況

現行プログラムには、発作時薬の薬剤名・使用回数・効果を保存する専用列は見当たりません。

v2 では必ず追加したい項目です。

| 項目案 | 推奨キー案 | 備考 |
|---|---|---|
| 発作時薬の有無 | `relieverUse` | なし / あり |
| 発作時薬名 | `relieverProduct` | 例: SABA 吸入、メプチン、サルタノールなど |
| 使用頻度 | `relieverFrequency` | 例: なし / 月数回 / 週数回 / 連日 |
| 直近使用日 | `relieverLastUsedAt` | 受診前の状況把握用 |
| 効果 | `relieverEffect` | よく効く / やや効く / 効きにくい |
| 追加受診・救急受診 | `urgentCareForAttack` | 現行の `urgentVisit` と統合または詳細化 |

## 5. 定期薬の一覧

現行プログラムで定期薬・関連治療として扱っている項目です。

| 治療項目 | 現行キー | 選択肢・内容 |
|---|---|---|
| ICS 使用 | `icsUse` | なし / あり |
| ICS 製剤 | `icsProduct` | オルベスコ / キュバール / その他 |
| ICS 用量メモ | `icsDoseNote` | 例: 100ug 1日1回 |
| モンテルカスト | `montelukastUse` | なし / あり |
| 抗ヒスタミン薬 | `antihistamine` | なし / ロラタジン / その他 |
| 点鼻ステロイド | `nasalSteroid` | なし / あり |
| 舌下免疫療法 | `slit` | なし / ダニ / スギ / 両方 |
| アドヒアランス | `adherence` | 良好 / やや不十分 / 不良 |

## 6. 吸入薬・内服薬・貼付薬などの治療項目

### 現行から引き継ぐ項目

- 吸入ステロイド薬: `icsUse`, `icsProduct`, `icsDoseNote`
- 内服薬: `montelukastUse`, `antihistamine`
- 点鼻薬: `nasalSteroid`
- 舌下免疫療法: `slit`
- 服薬状況: `adherence`

### v2 で追加したい項目

現行プログラムには、貼付薬や発作時吸入薬を独立して扱う列はありません。

| 治療カテゴリ | 推奨キー案 | 備考 |
|---|---|---|
| 吸入薬カテゴリ | `inhalerCategory` | ICS / ICS-LABA / SABA / その他 |
| 吸入薬名 | `inhalerProduct` | 現行の `icsProduct` を拡張してもよい |
| 吸入回数・用量 | `inhalerDoseNote` | 現行の `icsDoseNote` を拡張してもよい |
| 内服薬名 | `oralMedicationNote` | モンテルカスト以外も自由記載可能にする |
| 貼付薬の有無 | `patchUse` | なし / あり |
| 貼付薬名 | `patchProduct` | 例: ツロブテロールテープなど |
| 貼付薬用量 | `patchDoseNote` | 用量・貼付タイミング |
| 吸入手技確認 | `inhalationTechniqueChecked` | 未確認 / 問題なし / 要指導 |
| デバイス | `inhalerDevice` | pMDI / DPI / ネブライザーなど |

## 7. 検査項目

### 現行から引き継ぐ検査項目

| 項目 | 現行キー | 備考 |
|---|---|---|
| FeNO | `feno` | 数値 |
| %VC | `vcPercent` / `%VC` | ヘッダー別名対応あり |
| %FVC | `fvcPercent` / `%FVC` | ヘッダー別名対応あり |
| %FEV1 | `fev1Percent` / `%FEV1` | ヘッダー別名対応あり |
| FEV1/FVC、1秒率 | `fev1FvcRatio` / `FEV1/FVC` | ヘッダー別名対応あり |
| %V50 | `v50Percent` / `%V50` | ヘッダー別名対応あり |
| %V25 | `v25Percent` / `%V25` | ヘッダー別名対応あり |
| 好酸球 | `bloodEosinophils` | 採血 |
| 総IgE | `totalIgE` | 採血 |
| 特異的IgEメモ | `specificIgENote` | 自由記載 |

### v2 で追加したい検査・身体計測項目

現行プログラムには身長・体重の専用列はありません。

| 項目案 | 推奨キー案 | 備考 |
|---|---|---|
| 身長 | `heightCm` | cm |
| 体重 | `weightKg` | kg |
| BMI | `bmi` | 自動計算でもよい |
| スパイロメトリー実施日 | `spirometryDate` | 診察日と同じなら省略可 |
| FeNO実施日 | `fenoDate` | 診察日と同じなら省略可 |
| 検査実施可否 | `testPerformedNote` | 年齢・協力度など |

## 8. 医師が診察前に見たいサマリー項目

現行プログラムでは、患者サマリー、ダッシュボード、ChatGPT相談文に以下の情報をまとめています。

### 患者背景

- 患者ID
- 性別
- 生年月日
- 初診日
- 合併症
  - アレルギー性鼻炎
  - アトピー性皮膚炎
  - その他合併症

### 最新受診・最近の経過

- 最新受診日
- 最近3件または5件の受診履歴
- 日中症状
- 夜間症状
- 運動時症状
- 発作
- 臨時受診
- 全体評価
- 医師コメント

### 治療状況

- ICS 製剤・用量
- モンテルカスト
- 抗ヒスタミン薬
- 点鼻ステロイド
- 舌下免疫療法
- アドヒアランス
- 今回方針
- 次回予定

### 検査推移

- FeNO 直近2回
- 呼吸機能 直近2回
  - %VC
  - %FVC
  - %FEV1
  - FEV1/FVC
  - %V50
  - %V25
- 最新採血
  - 好酸球
  - 総IgE
  - 特異的IgEメモ

### 判断補助

既存バックアップコードには、減量候補判定の考え方が残っています。

- 直近3回の全体評価が良好
- 直近3回で発作・臨時受診がない
- アドヒアランス不良ではない
- 最新 FeNO が設定閾値未満
- ICS 使用中

設定値:

- `fenoGoodThreshold`: 25
- `stepDownStableMonths`: 3

v2 の診察前サマリーでは、以下を1画面で見たい項目として扱うとよいです。

| サマリー項目 | 内容 |
|---|---|
| 現在のコントロール | 最新の `controlStatus` と症状有無 |
| 発作リスク | 発作、臨時受診、発作時薬使用頻度 |
| 夜間・運動時症状 | あり / なしと頻度 |
| 現在治療 | 吸入薬、内服薬、貼付薬、免疫療法 |
| アドヒアランス | 良好 / やや不十分 / 不良 |
| FeNO推移 | 直近2回と増減 |
| 呼吸機能推移 | 直近2回と低下の有無 |
| 採血・アレルギー情報 | 好酸球、IgE、特異的IgE |
| 減量候補 | 条件を満たすか、満たさない理由 |
| 次回確認事項 | 次回予定、医師コメント、未確認項目 |

## 9. Googleスプレッドシートに保存すべき列

### Patients シート

現行の `PATIENT_HEADERS` から引き継ぐ列です。

```text
patientId
sex
birthDate
firstVisitDate
allergicRhinitis
atopicDermatitis
otherComorbidities
active
createdAt
updatedAt
```

### Visits シート

現行の `VISIT_HEADERS` から引き継ぐ列です。

```text
visitId
patientId
visitDate
daytimeSymptoms
nightSymptoms
exerciseSymptoms
attack
urgentVisit
controlStatus
feno
%VC
%FVC
%FEV1
FEV1/FVC
%V50
%V25
bloodEosinophils
totalIgE
specificIgENote
icsUse
icsProduct
icsDoseNote
montelukastUse
antihistamine
nasalSteroid
slit
adherence
allergicRhinitis
atopicDermatitis
otherComorbidities
plan
nextVisitPlan
doctorComment
createdAt
updatedAt
```

### RecentVisits シート

現行では `Visits` と同じ列構成を使っています。

```text
RECENT_VISIT_HEADERS = VISIT_HEADERS
```

役割:

- 患者ごとの直近3件を保持
- 入力画面で過去受診歴を軽く表示
- 患者確認時に最新情報を返す
- 診察前サマリーの高速表示に使う

### Choices シート

現行の選択肢マスタです。

```text
category
value
sortOrder
```

主なカテゴリ:

- `sex`
- `booleanJa`
- `activeFlag`
- `symptom`
- `controlStatus`
- `icsUse`
- `icsProduct`
- `montelukastUse`
- `antihistamine`
- `nasalSteroid`
- `slit`
- `adherence`
- `plan`

### Settings シート

現行の設定項目です。

```text
key
value
```

現行設定:

| key | value | 用途 |
|---|---:|---|
| `appName` | 喘息フォロー入力 | アプリ名 |
| `fenoGoodThreshold` | 25 | FeNO 良好判定の閾値 |
| `stepDownStableMonths` | 3 | 減量候補判定の安定期間 |

## 10. v2 で追加保存を検討すべき列

抽出対象のうち、現行プログラムに専用列がないものです。

### 症状・発作詳細

```text
attackFrequency
attackSeverity
nightSymptomsFrequency
exerciseSymptomsFrequency
activityLimitation
schoolAbsence
```

### 発作時薬

```text
relieverUse
relieverProduct
relieverFrequency
relieverLastUsedAt
relieverEffect
urgentCareForAttack
```

### 治療拡張

```text
inhalerCategory
inhalerProduct
inhalerDoseNote
inhalerDevice
inhalationTechniqueChecked
oralMedicationNote
patchUse
patchProduct
patchDoseNote
```

### 身体計測・検査補助

```text
heightCm
weightKg
bmi
fenoDate
spirometryDate
testPerformedNote
```

## 11. v2 の最小引き継ぎセット

v2 でまず落とさず引き継ぐべき最小セットです。

1. 患者基本情報
2. 日中・夜間・運動時症状
3. 発作・臨時受診
4. 全体評価
5. FeNO
6. 呼吸機能
7. 採血
8. ICS、モンテルカスト、抗ヒスタミン薬、点鼻ステロイド、SLIT
9. アドヒアランス
10. 方針、次回予定、医師コメント
11. 直近3から5回の受診サマリー
12. 減量候補判定に使う項目

## 12. v2 で特に追加優先度が高い項目

現行からの自然な拡張として、以下は優先して追加するとよいです。

1. 発作時薬の使用状況
2. 発作・夜間症状・運動時症状の頻度
3. 身長・体重
4. 貼付薬
5. 吸入手技・デバイス
6. 発作による日常生活・学校生活への影響
