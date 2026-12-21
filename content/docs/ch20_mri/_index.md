---
title: "CH20 磁振造影：了解原理與基礎判讀"
description: "Learning Radiology Chapter 20 學習指南"
weight: 20
---

# CH20 磁振造影：了解原理與基礎判讀（Magnetic Resonance Imaging）

## 章節摘要

磁振造影（MRI）是一種診斷工具，能產生解剖和生理資料，利用組織的分子成分（尤其是水）生成具有卓越軟組織對比度的影像，**靈敏度超過其他所有成像方式**。

---

![MRI 掃描儀示意圖](/learning_radiology/images/ch20/ch20_p257_1.jpeg)

## 1. MRI 運作原理（How MRI Works）

### 氫原子核與磁場

- 臨床 MRI 掃描儀利用**氫原子核（ hydrogen nuclei）** 的特性（一個質子）
- 每個質子帶正電荷並有**自旋（spin）**——移動的電荷產生磁場，使每個質子像一個小磁鐵（**magnetic moment，磁矩**）

**當患者進入 MRI 掃描儀：**
- 質子對齊外部主磁場（ external magnetic field）
- 大多數質子與磁場**平行（parallel）**，少數**反平行（antiparallel）**
- 質子不像懶骨頭，會沿著磁場線**進動（precess/wobble like a spinning top）**

---

### 射頻脈衝（Radiofrequency Pulse）

1. 發射線圈（Transmitter coils）發送短暫的**射頻（RF）脈衝**
2. RF 脈衝使質子偏離原本與主磁場對齊的方向
3. 當 RF 脈衝**關閉**，質子**弛緩（relax）** 並重新對齊主磁場
4. 質子釋放能量，產生**射頻訊號（echo）**，被接收線圈偵測
5. 電腦將接收到的訊號重建為影像

---

## 2. MRI 硬體（Hardware）

### 主磁鐵（Main Magnet）

- 通常為**超導磁鐵（superconducting magnet）**
- 線圈冷卻至 **4K（-269°C）**，電阻實際消失
- 電流一旦通入，流動**永不停止**——MRI 磁鐵**永遠是「開」的**

**磁場強度：**
- 目前大多數掃描儀為 **0.5–3 Tesla（T）**
- 開放式 MRI（不完整环绕患者）為 **0.2–1.0 T**，影像品質較差
- 地球磁場僅約 **50 microTesla**

---

### 線圈（Coils）

| 類型 | 功能 |
|------|------|
| **發射線圈（Transmitter coils）** | 發射射頻脈衝激發質子 |
| **接收線圈（Receiver coils）** | 接收質子釋放的訊號 |

---

## 3. 脈衝序列與 T1/T2（Pulse Sequences & T1/T2）

### T1 弛緩（T1 Relaxation）

- T1 = **縱向弛緩時間（longitudinal relaxation time）**
- 質子從橫向平面**恢復到縱向（平行於磁場）** 所需的時間

### T2 弛緩（T2 Relaxation）

- T2 = **橫向弛緩時間（transverse relaxation time）**
- 質子**橫向相位相干性衰減**所需的時間

---

### TR 與 TE

| 參數 | 全名 | 影響 |
|------|------|------|
| **TR** | Repetition Time（重複時間） | 影響 **T1 權重**——短 TR → T1 權重影像 |
| **TE** | Echo Time（迴波時間） | 影響 **T2 權重**——長 TE → T2 權重影像 |

---

### 如何識別 T1 與 T2 權重影像

**記憶口號：「水是 T1 暗（T1-dark）且 T2 亮（T2-bright）」**

| 組織 | T1 權重 | T2 權重 |
|------|--------|--------|
| **脂肪（Fat）** | **亮（Bright）** | **亮（Bright）** |
| **液體/水（Water）** | **暗（Dark）** | **亮（Bright）** |
| **肌肉** | 中等信號 | 中等信號 |

**快速判斷方法：** 找 CSF 或尿液
- **CSF/尿液暗** → T1 權重
- **CSF/尿液亮** → T2 權重

---

### 水與脂肪在 MRI 的表現

**液體（Simple cysts, edema）：**
- T1：暗（Dark）
- T2：亮（Bright）
- 囊腫、囊性腫瘤實質部分均如此

**脂肪（Fat）：**
- T1：**亮（Bright）**
- T2：**亮（Bright）**
- 正常可見於皮下脂肪、腹內脂肪、黃骨髓

---

### 脂肪抑制（Fat Suppression）

- MRI 可選擇性**抑制（cancel out）** 某些組織的信號
- 最常用於脂肪——使脂肪在脂肪抑制影像上變**暗（Dark）**

**臨床應用：**
- 辨識脂肪含量病變（脂肪瘤、卵巢皮樣囊腫、腎上腺骨髓脂肪瘤、脂肪肉瘤）
- **注射 gadolinium 對比劑後評估時至關重要**

---

### 出血（Hemorrhage）在 MRI 的表現

| 出血階段 | T1 | T2 |
|---------|----|----|
| **超急性（Hyperacute）** | 等信號 | **亮** |
| **亞急性（Subacute）** | **亮** | **亮** |
| 慢性（Chronic） | 暗 | 暗 |

**注意：脂肪和亞急性出血都是 T1 亮、T2 亮**

---

### 其他在 T1 亮的物質（脂肪抑制後仍亮）

| 物質 | 表現 |
|------|------|
| 蛋白質豐富液體（proteinaceous fluid） | T1 亮 |
| 黑色素（melanin） | T1 亮 |
| 順磁性物質（gadolinium、錳、銅） | T1 亮 |

---

## 4. MRI 對比劑（MRI Contrast）

![Gadolinium 肝臟腫瘤增強 MRI](/learning_radiology/images/ch20/ch20_p265_1.jpeg)

### Gadolinium（釓）

- 最常用的靜脈注射 MRI 對比劑
- **作用：縮短 T1 弛緩時間** → T1 權重影像上信號更亮
- 經腎臟腎小球過濾排除

**臨床意義：**
- 注射 gadolinium 後的影像通常是 **T1 脂肪抑制**序列
- 因為脂肪原本就亮，脂肪抑制可以增加對比劑增強效果的可見度
- **血管結構和腫瘤**注射對比劑後會變亮（enhance）

---

### 特殊族群考量

#### 孕婦
- **MRI 無電離輻射**，對胎兒發育風險未知
- ACR 指出：若風險-收益比合適，孕期任何階段都可做 MRI
- **Gadolinium 不建議用於孕婦**——會穿過胎盤

#### 腎功能不全
- **Nephrogenic Systemic Fibrosis（NSF，腎源性全身纖維化）** 與 gadolinium 相關
- 現今常用的**group II gadolinium 製劑** NSF 風險可忽略不計

---

## 5. MRI 安全問題（MRI Safety）

### 幽閉恐懼症（Claustrophobia）

- 70 cm 大口徑 MRI（傳統 60 cm）或開放式磁鐵可緩解

### 磁性物體（Ferromagnetic Objects）

| 物體類型 | 危險 |
|---------|------|
| 體內 | 可移動並損傷組織、加熱造成燒傷 |
| 子彈、彈片、眼內金屬異物 | 可能具有磁性 |
| 體外（氧氣瓶、剪刀、手术刀） | 進入磁場後可能**飛起傷人** |

**眼內有疑似金屬異物者：MRI 前須先做眼眶X光確認無金屬**

### 體內裝置

| 裝置 | MRI 安全性 |
|------|-----------|
| 腦动脉瘤夾、血管夾 | 可能是絕對禁忌，取決於類型 |
| 心律調節器（pacemaker） | 通常**禁止**，除非是 MRI conditional 裝置 |
| 胰島素泵、疼痛刺激器 | 通常**禁止** |
| 人工電子耳（cochlear implant） | 通常**禁止** |

### MRI 相容性術語

| 標籤 | 意義 |
|------|------|
| **MRI safe** | 任何 MRI 環境均無已知危險 |
| **MRI conditional** | 在特定條件下安全（如 ≤ 3 Tesla） |
| **MRI unsafe** | 已知在所有 MRI 環境中都有危險 |

---

## 6. MRI 診斷應用（MRI Diagnostic Applications）

| 系統 | 應用 |
|------|------|
| **肌肉骨骼** | 骨髓評估、半月板/韌帶/肌腱病變、隱匿性或壓力骨折、骨髓炎 |
| **脊椎** | 椎間盤疾病、骨髓浸潤、術後疤痕 vs. 新病變、脊髓評估 |
| **神經** | 腦部（後顱窩優先）、腫瘤、腦梗塞、出血、多發性硬化症 |
| **胃腸** | 肝臟病變特徵化、膽道（MRCP）、小/大腸（MR enterography） |
| **內分泌/生殖** | 腎上腺、子宮卵巢解剖、子宮肌瘤、卵巢皮樣囊腫 |
| **泌尿** | 腎臟腫塊、囊腫 vs. 腫瘤 |

---

![Case Quiz 20 解答：脂肪瘤](/learning_radiology/images/ch20/ch20_p267_1.jpeg)

## Case Quiz 20 解答

圖 A 的 T1 權重影像顯示左大腿前側有一個大肌肉內腫塊，**T1 信號亮（bright）**，與周圍皮下脂肪信號相同。

圖 B 套用脂肪抑制後，腫塊的信號與皮下脂肪一起**變暗（dark）**，因此排除血腫，確診為**簡單脂肪瘤（simple lipoma）**。

---

## Take Home Points

- **MRI 利用強磁場影響氫原子核（質子）的電磁活動**
- 質子帶電荷並有自旋，移動的電荷產生磁場，使質子像小磁鐵
- **RF 脈衝**使質子偏離主磁場，關閉後質子弛緩並釋放訊號
- **接收線圈**接收訊號，電腦重建影像
- 主磁鐵通常是**超導磁鐵**，冷卻至極低溫
- 兩個主要脈衝序列：**Spin Echo（SE）** 和 **Gradient-Recalled Echo（GRE）**
- **T1 = 縱向弛緩時間，T2 = 橱向弛緩時間**
- **TR 短 → T1 權重；TE 長 → T2 權重**
- **T1 亮：脂肪、亞急性出血、蛋白質液、黑色素、gadolinium**
- **T2 亮：脂肪、水、水腫、發炎、感染、囊腫、急性/亞急性出血**
- **脂肪抑制**最常用於脂肪，可幫助區分脂肪瘤與血腫
- **Gadolinium** 縮短 T1，使血管和發炎/腫瘤組織變亮
- **鐵磁性物體**必須遠離 MRI 掃描室
- **孕婦**可做 MRI，但 gadolinium 禁用
- **NSF** 與腎功能不全患者注射 gadolinium 有關，但新型 group II 製劑風險可忽略

---

## 專有名詞對照表

| 英文 | 中文 |
|------|------|
| Magnetic resonance imaging (MRI) | 磁振造影 |
| Proton | 質子 |
| Spin | 自旋 |
| Magnetic moment | 磁矩 |
| Precession | 進動 |
| Radiofrequency (RF) pulse | 射頻脈衝 |
| T1 relaxation | T1 弛緩（縱向弛緩） |
| T2 relaxation | T2 弛緩（橫向弛緩） |
| Repetition time (TR) | 重複時間 |
| Echo time (TE) | 迴波時間 |
| Fat suppression | 脂肪抑制 |
| Gadolinium | 釓（MRI 對比劑） |
| Nephrogenic systemic fibrosis (NSF) | 腎源性全身纖維化 |
| Superconducting magnet | 超導磁鐵 |
| Pulse sequence | 脈衝序列 |
| Spin echo (SE) | 自旋迴波 |
| Gradient-recalled echo (GRE) | 梯度迴波 |
| Hemorrhage | 出血 |
| Enhancements | 對比劑增強 |
| Ferromagnetic | 鐵磁性 |
| Artifact | 偽影 |
