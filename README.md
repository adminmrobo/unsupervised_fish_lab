**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 비지도학습 물고기 연구실 — 라벨링 없이 맞추는 AI (unsupervised_fish_lab)

> 정답표가 없어도, 데이터 안에 숨은 모양을 찾아낼 수 있을까?

어시장에서 잰 물고기 1,554마리의 **종 이름표를 덮고**, 측정값 여섯 개(무게·길이 세 가지·높이·폭)만으로 비지도학습을 기초부터 배우는 연구실 해설 시리즈입니다. 박사·조수 하루·초파리 연구원·주판봇이 진행하고, 인턴 모아가 장마다 「지도학습 노트」로 앞 시리즈(같은 물고기로 종을 맞힌 지도학습)와 지금 배우는 것을 나란히 보여 줍니다. 모든 그래프와 표는 페이지 안에서 실제 데이터로 직접 계산합니다.

- 사이트: https://adminmrobo.github.io/unsupervised_fish_lab/
- 저장소: https://github.com/adminmrobo/unsupervised_fish_lab
- 앞 시리즈(지도학습): [Fish Market Data로 쉽게 따라하는 머신러닝](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- 분야: 인공지능 (비지도학습 · 군집화 · 차원 축소 · 자기지도학습)

글 · 안상선 (www.ahnboat.xyz) · (주)M-Robo 대표

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 목차

| 장 | 파일 | 단계 | 대결 |
|---|---|---|---|
| 목차 | `index.html` | 3줄 안내 · 연구실 식구 · 지도학습과 비지도학습 비교 · 목차 · 대결 전적 · 데이터 | — |
| 1 정답표 없이 배운다 | `01_no_answer_key.html` | 1-1 세 가지 배우는 법 · 1-2 거리 · 1-3 표준화 | 표준화를 할까, 말까 → F 초파리 승 |
| 2 묶기 | `02_grouping.html` | 2-1 k-평균 · 2-2 엘보 · 2-3 실루엣 · 2-4 계층 군집 · 2-5 체형 세 갈래와 이름표 | 주머니 3개 vs 7개 → F 초파리 승 |
| 3 접기 | `03_folding.html` | 3-1 겹친 정보 · 3-2 가장 길게 뻗은 방향 · 3-3 PCA 네 걸음 · 3-4 물고기 지도 · 3-5 복원 | 두 축 vs 여섯 축 → R 주판봇 승 |
| 4 맞히기 | `04_guessing.html` | 4-1 가린 무게 맞히기 · 4-2 오토인코더 · 4-3 지도 위 이웃 찾기 · 4-4 배운 범위 밖 경보 | PCA vs 오토인코더 → R 주판봇 승 |
| 마지막 장 · 실전 연습장 | `practice/index.html` | 어시장 운영 시뮬레이터: 진열대 정리 · 물고기 지도 · 검수대 (미션 9개) | — |

## 핵심 숫자 (code/analysis.py 재현)

| 무엇 | 값 |
|---|---|
| 가장 가까운 이웃이 같은 종인 비율 (원 단위 → 표준화) | 78.9% → 92.3% |
| 체형 비율 k-평균 k=3 실루엣 / 이름표 대조 점수(ARI) | 0.680 / 0.609 (원 단위 6개로 나누면 ARI 0.109) |
| PCA 설명된 분산 PC1 / PC1+PC2 | 87.6% / 96.1% |
| 가린 무게 맞히기 시험 평균 빗나감 (평균으로 찍으면) | 48.7g (318.8g) |
| 시험 복원 오차 오토인코더 6-16-2-16-6 / PCA 두 축 | 0.0102 / 0.0581 |
| 이름표 없이 그린 지도 위 이웃 5마리 정답률 (이름표 7장만이면) | 83.1% (45.9%) |
| 지도학습 비교: KNN(이웃 1) / 로지스틱 회귀, 물고기 단위 5겹 교차검증 | 92.0% / 89.8% |

## 원자료와 다르게 적은 곳

- 원자료 슬라이드의 PC1 설명된 분산 87.8%를 같은 데이터로 다시 계산한 **87.6%**로 바꿨습니다(3장 3-3).
- 원자료의 "물고기 데이터처럼 대개 직선으로 접히면 PCA면 충분하다"를, 다시 계산한 결과(오토인코더 복원 오차가 PCA의 약 1/6)에 맞춰 **"무게처럼 휜 관계가 있으면 곡선 접기(오토인코더)가 복원에 유리하다"**로 바꿨습니다(4장 4-2).
- 원자료의 "무대"(군집)를 이 시리즈에서는 **"주머니"**라고 부릅니다.
- 원자료의 얼굴 사진 예(고유 얼굴, 정면·옆모습)는 그림 없이 말로만 설명하고, 같은 원리를 물고기 지도와 "배운 범위 밖" 경보로 옮겼습니다.

## 폴더

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 데이터

원 자료는 Kaggle "Fish market"(Aung Pyae, 물고기 7종 159마리)입니다. 지도학습 시리즈에서 종별 평균·분산을 지키며 정규분포로 늘린 1,590행을 만들었고, 무게 0인 1행과 똑같은 35행을 빼 1,554마리를 씁니다. 같은 원본에서 늘린 물고기는 같은 `seed_id`를 가지며, 학습·시험을 나눌 때는 이 묶음을 갈라 놓지 않습니다.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## 숫자 표시 원칙

- "실제 데이터"로 표시한 그래프는 1,554마리를 그대로 그렸습니다. "scikit-learn 값"은 `code/analysis.py`의 결과이고, 나머지 실험은 페이지가 브라우저에서 직접 계산합니다(k-평균 시작점 방식 차이로 소수 셋째 자리가 다를 수 있음).
- 종 이름표는 학습에 쓰지 않고, 채점·대조에만 씁니다.
- 실전 연습장의 측정 오차, 이상 물고기, 검수 시간은 설명용 예시값입니다. 교육용이며 경영·투자 권고가 아닙니다.

## 저작권

캐릭터(박사·조수 하루·초파리 연구원·주판봇·인턴 시아·인턴 모아)의 이름·설정·그림 저작권은 안상선에게 있으며 허락 없이 쓸 수 없습니다. 데이터는 원 출처의 조건을 따릅니다. 페이지 본문과 코드의 라이선스는 저자가 정합니다.

---

<a id="en"></a>

# Unsupervised Learning Fish Lab — AI That Finds Patterns Without Labels (unsupervised_fish_lab)

> Without an answer key, can we still find hidden shapes in the data?

This is a lab commentary series that teaches unsupervised learning from the ground up, using 1,554 fish weighed at the fish market with **their species labels covered**, and only six measurements (weight, three lengths, height, width). The Doctor, assistant Haru, the Fruit Fly Researcher, and AbaBot guide the series, and intern Moa shows in each chapter's "Supervised learning note" how the previous series (predicting species from the same fish) compares with what we're learning now. Every graph and table is computed directly from real data on the page.

- Site: https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html
- Repository: https://github.com/adminmrobo/unsupervised_fish_lab
- Previous series (supervised learning): [Machine Learning Made Easy with Fish Market Data](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- Field: Artificial intelligence (unsupervised learning · clustering · dimensionality reduction · self-supervised learning)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc.

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector at the top of the menu, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switch: when you first open the Korean page, if your browser language is a supported language, the page moves to that language's version. Opening a translated address opens it as is.
- Adding `?lang=en` (for example) to the end of the URL opens that language directly.
- Translated files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Chapter | Files | Stage | Showdown |
|---|---|---|---|
| Contents | `index.html` | Three-line guide · Lab members · Comparing supervised and unsupervised learning · Contents · Showdown record · Data | — |
| 1 Learning without an answer key | `01_no_answer_key.html` | 1-1 Three ways to learn · 1-2 Distance · 1-3 Standardization | Should we standardize or not? → F Fruit Fly wins |
| 2 Grouping | `02_grouping.html` | 2-1 k-평균 · 2-2 엘보 · 2-3 실루엣 · 2-4 계층 군집 · 2-5 체형 세 갈래와 이름표 | 3 pockets vs 7 pockets → F Fruit Fly wins |
| 3 Folding | `03_folding.html` | 3-1 Overlapping information · 3-2 The direction of greatest spread · 3-3 Four steps of PCA · 3-4 Fish map · 3-5 Reconstruction | Two axes vs six axes → R AbaBot wins |
| 4 Predicting | `04_guessing.html` | 4-1 Predicting hidden weight · 4-2 Autoencoder · 4-3 Finding neighbors on the map · 4-4 Alerts for beyond what was learned | PCA vs autoencoder → R AbaBot wins |
| Final chapter · Practice Lab | `practice/index.html` | Fish Market Operations Simulator: organize shelves · fish map · inspection desk (9 missions) | — |

## Key numbers (reproduced by code/analysis.py)

| Item | Value |
|---|---|
| Share of nearest neighbors in the same species (raw units → standardized) | 78.9% → 92.3% |
| Body-shape ratio k-means k=3 silhouette / name-tag agreement (ARI) | 0.680 / 0.609 (splitting into 6 raw-unit measurements gives an ARI of 0.109) |
| PCA variance explained PC1 / PC1+PC2 | 87.6% / 96.1% |
| Mean error when predicting hidden weight on the test set (guessing the average) | 48.7g (318.8g) |
| Held-out reconstruction error: autoencoder 6-16-2-16-6 / PCA two axes | 0.0102 / 0.0581 |
| Accuracy of 5 nearest neighbors on the map without name tags (with 7 name-tagged fish only) | 83.1% (45.9%) |
| Supervised comparison: KNN (1 neighbor) / logistic regression, 5-fold cross-validation by fish | 92.0% / 89.8% |

## Where this differs from the original

- We changed the PC1 explained variance of 87.8% on the original slides to **87.6%**, the value recomputed on the same data (Chapter 3, section 3-3).
- We changed the original's "if data bends mostly in a straight line, as with fish, PCA is enough" to **"if the relationship curves, as weight does, folding along a curve (an autoencoder) is better for reconstruction"** (Chapter 4, section 4-2), to match the recomputed result (the autoencoder's reconstruction error is about 1/6 of PCA's).
- In this series the original's "stage" (cluster) is called a **"pocket."**
- The original's face-photo example (eigenfaces, frontal and side views) is explained in words without pictures, and the same principle is carried over to the fish map and the "beyond what was learned" alert.

## Folder

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Data

The source data is the Kaggle "Fish market" dataset (Aung Pyae, 159 fish, 7 species). In the supervised series we made 1,590 rows by augmenting with normal distributions that keep each species' mean and variance; we then removed 1 row with weight 0 and 35 rows identical to it, using 1,554 fish. Fish augmented from the same original share a `seed_id`, and when we split into training and test sets we never separate that group.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## Principles for displaying numbers

- Graphs marked "Real data" plot all 1,554 fish as they are. "scikit-learn values" come from the results of `code/analysis.py`; the other experiments are computed in the browser on the page (the third decimal may differ due to differences in k-means starting points).
- The species name tags are not used for training; they are used only for grading and checking.
- The measurement error, odd fish, and inspection times in the practice lab are illustrative example values. This is for education and not management or investment advice.

## Copyright

The names, settings, and illustrations of the characters (Doctor, Assistant Haru, Fruit Fly Researcher, AbaBot, Intern Sia, Intern Moa) belong to Ahn Sangsun and may not be used without permission. The data follows the conditions of its original source. The license for the page text and code is set by the author.

---

<a id="zh"></a>

# 无监督学习鱼类研究室 — 不靠标签也能分类的AI（unsupervised_fish_lab）

> 没有答案表，能否找到数据中隐藏的形状？

这是一个连载讲解系列，把在鱼市场测量的1,554条鱼的**物种标签盖住**，只用六个测量值（体重、三种长度、高度、宽度）从零学习无监督学习。博士、助手Haru、果蝇研究员、算盘宝主持，实习生茉雅在每章以「监督学习笔记」对比前一系列（用同样的鱼进行物种预测的监督学习）和本次要学的内容。所有图表和表格都在页面中用真实数据直接计算。

- 网站：https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html
- 代码仓库：https://github.com/adminmrobo/unsupervised_fish_lab
- 前一系列（监督学习）：[用Fish Market Data轻松学机器学习](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- 领域：人工智能（无监督学习 · 聚类 · 降维 · 自监督学习）

作者：安相善（www.ahnboat.xyz）· M-Robo 公司 CEO

## 语言

本系列有韩语原版和6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩语页面时，如果浏览器语言是支持的语言，会跳转到对应语言版本。通过翻译版网址访问时则直接打开。
- 在网址末尾加上 `?lang=en` 之类可直接打开该语言。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 目录

| 章 | 文件 | 步骤 | 对决 |
|---|---|---|---|
| 目录 | `index.html` | 三句话说明 · 研究室成员 · 监督与无监督对比 · 目录 · 对决战绩 · 数据 | — |
| 1 没有答案表也能学 | `01_no_answer_key.html` | 1-1 三种学习方法 · 1-2 距离 · 1-3 标准化 | 要不要做标准化？ → F 果蝇胜 |
| 2 分组 | `02_grouping.html` | 2-1 k-평균 · 2-2 엘보 · 2-3 실루엣 · 2-4 계층 군집 · 2-5 체형 세 갈래와 이름표 | 3个口袋 vs 7个口袋 → F 果蝇胜 |
| 3 压缩 | `03_folding.html` | 3-1 重叠的信息 · 3-2 延伸最远的方向 · 3-3 PCA四步 · 3-4 鱼类地图 · 3-5 还原 | 两轴 vs 六轴全部 → R 算盘宝胜 |
| 4 猜测 | `04_guessing.html` | 4-1 遮住体重猜测 · 4-2 自编码器 · 4-3 地图上找邻居 · 4-4 学过范围外的警报 | PCA vs 自编码器 → R 算盘宝胜 |
| 最后一章 · 实战练习场 | `practice/index.html` | 鱼市场运营模拟器：货架整理 · 鱼类地图 · 验收台（共9个任务） | — |

## 关键数字（code/analysis.py 复现）

| 内容 | 数值 |
|---|---|
| 最近邻属于同一物种的比例（原始单位 → 标准化） | 78.9% → 92.3% |
| 体形比例 k-均值 k=3 轮廓系数 / 对照分数（ARI） | 0.680 / 0.609（用原始单位6个则 ARI 为0.109） |
| PCA 解释方差 PC1 / PC1+PC2 | 87.6% / 96.1% |
| 遮住体重猜测测试的平均误差（用平均值猜时） | 48.7g (318.8g) |
| 测试还原误差 自编码器6-16-2-16-6 / PCA两轴 | 0.0102 / 0.0581 |
| 无标签地图上5个邻居的正确率（仅7张标签时） | 83.1% (45.9%) |
| 监督学习对比：KNN（邻居1）/ 逻辑回归，按鱼的5折交叉验证 | 92.0% / 89.8% |

## 与原始资料不同的地方

- 原始讲义幻灯片中的PC1解释方差87.8%，已按同一数据重新计算为**87.6%**（第3章3-3）。
- 原始资料中“像鱼类数据这样通常沿直线弯曲，用PCA就够了”的说法，根据重新计算结果（自编码器的还原误差约为PCA的1/6），改为**“有像体重那样弯曲的关系时，曲线压缩（自编码器）更利于还原”**（第4章4-2）。
- 原始资料中的“舞台”（聚类）在本系列中称为**“口袋”**。
- 原始资料中的人脸照片例子（特征脸、正面与侧面）只用文字说明，没有配图，同样的原理转移到了鱼类地图和“学过范围外”警报上。

## 文件夹

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 数据

原始数据是Kaggle “Fish market”（Aung Pyae，7种159条鱼）。在监督学习系列中，保持各物种均值与方差并按正态分布扩增，得到1,590行，去掉体重为0的1行和与之相同的35行，共使用1,554条。从同一原始数据扩增出的鱼拥有相同的 `seed_id`，划分训练与测试时不会把这一组拆开。

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## 数字标注原则

- 标为“实际数据”的图表使用全部1,554条鱼绘制。“scikit-learn值”来自 `code/analysis.py` 的结果，其余实验由页面在浏览器中直接计算（因k-均值起始点方式不同，小数点第三位可能略有差异）。
- 物种标签不用于学习，只用于评分和对照。
- 实战练习场中的测量误差、异常鱼和验收时间为说明用的示例值。仅供教学，不是经营·投资建议。

## 版权

角色（博士、助手Haru、果蝇研究员、算盘宝、实习生西娅、实习生茉雅）的名称、设定和插画版权归安相善所有，未经许可不得使用。数据遵循原始来源的条件。页面正文与代码的许可由作者决定。

---

<a id="ja"></a>

# 教師なし学習 魚の研究室 — 名札なしで当てるAI（unsupervised_fish_lab）

> 答えの表がなくても、データの中に隠れた形を見つけられるだろうか？

魚市場で測った魚1,554匹の**種の名札を隠し**、測定値六つ（重さ・長さ三種・高さ・幅）だけで教師なし学習を基礎から学ぶ研究室の解説シリーズです。博士・助手のハル・ショウジョウバエ研究員・アバボットが進行し、インターンのモアが各章で「教師あり学習ノート」として前のシリーズ（同じ魚で種を当てた教師あり学習）と今学んでいることを並べて示します。すべての図と表は、ページ上で実データを使って直接計算します。

- サイト：https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html
- リポジトリ：https://github.com/adminmrobo/unsupervised_fish_lab
- 前のシリーズ（教師あり学習）：[Fish Market Dataで手軽に学ぶ機械学習](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- 分野：人工知能（教師なし学習 · クラスタリング · 次元削減 · 自己教師あり学習）

執筆 · アン・サンソン（www.ahnboat.xyz） · (株)M-Robo 代表

## 言語

このシリーズは韓国語の原本と、外国語版6つで読めます。

- 選び方：画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ったとき、ブラウザの言語が対応言語なら、その言語版に移動します。翻訳版のURLから入ったときはそのまま開きます。
- URLの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 目次

| 章 | ファイル | 段階 | 対決 |
|---|---|---|---|
| 目次 | `index.html` | 3行案内 · 研究室のメンバー · 教師あり学習と教師なし学習の比較 · 目次 · 対決の戦績 · データ | — |
| 1 答えの表なしで学ぶ | `01_no_answer_key.html` | 1-1 三つの学び方 · 1-2 距離 · 1-3 標準化 | 標準化をするか、しないか → F ショウジョウバエの勝ち |
| 2 まとめる | `02_grouping.html` | 2-1 k平均 · 2-2 エルボー · 2-3 シルエット · 2-4 階層クラスタリング · 2-5 体型の三つの枝と名札 | かごの数 3個 vs 7個 → F ショウジョウバエの勝ち |
| 3 折りたたむ | `03_folding.html` | 3-1 重なった情報 · 3-2 最も長く伸びた方向 · 3-3 PCA四つのステップ · 3-4 魚の地図 · 3-5 復元 | 二軸 vs 六軸 → R アバボットの勝ち |
| 4 当てる | `04_guessing.html` | 4-1 隠れた重さを当てる · 4-2 オートエンコーダー · 4-3 地図上の隣人探し · 4-4 学んだ範囲外の警告 | PCA vs オートエンコーダー → R アバボットの勝ち |
| 最終章 · 実践演習場 | `practice/index.html` | 魚市場運営シミュレーター：売り場の整理 · 魚の地図 · 検収台（ミッション9つ） | — |

## 主要な数字（code/analysis.py で再現）

| 何を | 値 |
|---|---|
| 最も近い隣人が同じ種である割合（元の単位 → 標準化） | 78.9% → 92.3% |
| 体型の比率 k-平均 k=3 のシルエット / 名札照合の点（ARI） | 0.680 / 0.609（元の単位6つで分けると ARI 0.109） |
| PCA 説明された分散 PC1 / PC1+PC2 | 87.6% / 96.1% |
| 隠れた重さを当てるテストの平均のずれ（平均で当てた場合） | 48.7g (318.8g) |
| テストの復元誤差 オートエンコーダー 6-16-2-16-6 / PCA 二軸 | 0.0102 / 0.0581 |
| 名札なしで描いた地図の上の隣人5匹の正答率（名札7枚だけの場合） | 83.1% (45.9%) |
| 教師あり学習の比較：KNN（隣人1） / ロジスティック回帰、魚単位5分割交差検証 | 92.0% / 89.8% |

## 元の資料と違えた箇所

- 元資料のスライドにあった PC1 の説明された分散 87.8% を、同じデータで計算し直した **87.6%** に変えました（3章 3-3）。
- 元資料の「魚のデータのように大抵は直線で折り畳めるならPCAで十分」を、計算し直した結果（オートエンコーダーの復元誤差はPCAの約1/6）に合わせて、**「重さのように曲がった関係があるなら、曲線で折りたたむ（オートエンコーダー）方が復元に有利」**に変えました（4章 4-2）。
- 元資料の「舞台」（クラスタ）を、このシリーズでは**「かご」**と呼びます。
- 元資料の顔写真の例（固有の顔、正面・横顔）は絵なしで言葉だけで説明し、同じ原理を魚の地図と「学んだ範囲外」の警告に移しました。

## フォルダ

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## データ

元のデータは Kaggle "Fish market"（Aung Pyae、魚7種159匹）です。教師あり学習シリーズで、種ごとの平均・分散を保って正規分布で増やした1,590行を作り、重さ0の1行と同じ35行を除いた1,554匹を使います。同じ元データから増やした魚は同じ `seed_id` を持ち、学習・テストに分けるときはこのまとまりを分けません。

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## 数字表示の原則

- 「実際のデータ」と表示したグラフは1,554匹をそのまま描いています。「scikit-learn の値」は `code/analysis.py` の結果で、残りの実験はページがブラウザ上で直接計算します（k-平均の開始点の違いで小数第3位が異なることがあります）。
- 種の名札は学習には使わず、採点と照合にだけ使います。
- 実践演習場の測定誤差、変わった魚、検収時間は説明用の例の値です。教育用であり、経営・投資の助言ではありません。

## 著作権

キャラクター（博士・助手のハル・ショウジョウバエ研究員・アバボット・インターンのシア・インターンのモア）の名前・設定・絵の著作権はアン・サンソンにあり、許可なく使用できません。データは元の出典の条件に従います。ページ本文とコードのライセンスは作者が定めます。

---

<a id="uz"></a>

# Nazoratsiz o‘rganish baliq tadqiqot xonasi — yorliqsiz topadigan AI (unsupervised_fish_lab)

> Javob kaliti bo‘lmasa ham ma’lumot ichidagi yashirin shaklni topa olamizmi?

Baliq bozorida oʻlchangan 1,554 ta baliqning **tur belgilarini yopib**, oltita oʻlchov qiymati (vazn, uch xil uzunlik, boʻyi, eni) bilan nazoratsiz oʻrganishni asosdan oʻrgatadigan laboratoriya sharhlari seriyasi. Doktor, yordamchi Haru, meva pashshasi tadqiqotchisi va AbaBot olib boradi, stajyor Moa har bobda «Nazoratli oʻrganish daftari» orqali oldingi seriya (xuddi shu baliqlar bilan turni taxmin qilgan nazoratli oʻrganish) va hozir oʻrganilayotgan narsani yonma-yon koʻrsatadi. Barcha grafik va jadvallar sahifada haqiqiy maʼlumotdan toʻgʻridan-toʻgʻri hisoblanadi.

- Sayt: https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html
- Repozitoriy: https://github.com/adminmrobo/unsupervised_fish_lab
- Oldingi seriya (nazoratli o‘rganish): [Fish Market Data bilan oson mashina o‘rganishi](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- Soha: sun’iy intellekt (nazoratsiz o‘rganish · klasterlash · o‘lchamni kamaytirish · o‘z-o‘zini nazorat qilish)

Muallif · Ahn Sangsun (www.ahnboat.xyz) · (MChJ) M-Robo rahbari

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi variantda o‘qilishi mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxati yoki o‘ng pastki 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi kirganda brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, shu tildagi variantga o‘tiladi. Tarjima manziliga kirilsa, o‘sha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Til variantining fayl nomi `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija

| Bob | Fayllar | Bosqich | Bellashuv |
|---|---|---|---|
| Mundarija | `index.html` | 3 qadam yo‘riqnomasi · tadqiqot xonasi a’zolari · nazoratli va nazoratsiz o‘rganishni solishtirish · mundarija · bellashuv hisobi · ma’lumot | — |
| 1 Javob kalitisiz o‘rganish | `01_no_answer_key.html` | 1-1 uch xil o‘rganish usuli · 1-2 masofa · 1-3 standartlashtirish | Standartlashtirish qilishmi, yo‘qmi? → F Pashsha gʻolib |
| 2 Guruhlash | `02_grouping.html` | 2-1 k-평균 · 2-2 엘보 · 2-3 실루엣 · 2-4 계층 군집 · 2-5 체형 세 갈래와 이름표 | 3 ta yoki 7 ta xalta → F Pashsha gʻolib |
| 3 Yassilash | `03_folding.html` | 3-1 takrorlangan ma’lumot · 3-2 eng uzun yo‘nalish · 3-3 PCA to‘rt qadam · 3-4 baliq xaritasi · 3-5 tiklash | Ikki o‘q va olti o‘q → R AbaBot gʻolib |
| 4 Taxmin | `04_guessing.html` | 4-1 yashirilgan og‘irlikni topish · 4-2 avtokoder · 4-3 xaritada qo‘shnini topish · 4-4 o‘rganilgan diapazondan tashqari signal | PCA yoki avtokoder → R AbaBot gʻolib |
| Oxirgi bob · Amaliy mashq | `practice/index.html` | Baliq bozori operatsion simulyatori: tokchalarga ajratish · baliq xaritasi · tekshiruv stoli (9 ta vazifa) | — |

## Asosiy raqamlar (code/analysis.py takrori)

| Nima | Qiymat |
|---|---|
| Eng yaqin qo‘shni bir xil tur bo‘lish ulushi (birlik → standartlashtirish) | 78.9% → 92.3% |
| Tana nisbati k-o‘rtacha k=3 siluet / yorliq solishtirish (ARI) | 0.680 / 0.609 (asl 6 o'lchov bilan bo'lsak, ARI 0.109) |
| PCA tushuntirilgan dispersiya PC1 / PC1+PC2 | 87.6% / 96.1% |
| Yashirilgan og‘irlikni taxmin testi o‘rtacha xato (o‘rtacha bilan taxmin qilsak) | 48.7g (318.8g) |
| Sinov tiklash xatosi avtokoder 6-16-2-16-6 / PCA ikki o‘q | 0.0102 / 0.0581 |
| Yorliqsiz chizilgan xaritada 5 qo‘shni to‘g‘riligi (faqat 7 yorliq bo‘lsa) | 83.1% (45.9%) |
| Nazoratli o‘rganish solishtiruvi: KNN (1 qo‘shni) / logistik regressiya, baliq darajasida 5 qatlamli kesishgan tekshiruv | 92.0% / 89.8% |

## Asl manbadan farq qilgan joylar

- Asl slaydda PC1 tushuntirilgan dispersiya 87,8% edi, xuddi shu ma’lumotda qayta hisoblangan **87,6%** bilan almashtirildi (3-bob 3-3).
- Asldagi «baliq ma’lumotidek odatda to‘g‘ri chiziq bo‘ylab egilsa PCA yetarli» gapi, qayta hisoblash natijasiga (avtokoder tiklash xatosi PCA dan taxminan 1/6 ga teng) mos ravishda **«og‘irlik kabi egri bog‘liqlik bo‘lsa, egri yassilash (avtokoder) tiklash uchun foydali»** deb o‘zgartirildi (4-bob 4-2).
- Asldagi «sahna» (klaster) bu seriyada **«xalta»** deb ataladi.
- Asldagi yuz rasmi misoli (xos yuzlar, old va yon ko‘rinish) rasmsiz og‘zaki tushuntirildi, xuddi shu printsip baliq xaritasi va «o‘rganilgan diapazondan tashqari» signaliga ko‘chirildi.

## Papka

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Maʼlumot

Asl maʼlumot Kaggle "Fish market" (Aung Pyae, 7 tur, 159 ta baliq). Nazoratli oʻrganish seriyasida har tur oʻrtacha va dispersiyasini saqlab normal taqsimot bilan koʻpaytirilgan 1,590 qator yaratilgan, vazni 0 boʻlgan 1 qator va unga teng 35 qator olib tashlanib 1,554 ta ishlatiladi. Bir asl maʼlumotdan koʻpaytirilgan baliqlar bir xil `seed_id` ga ega va oʻquv-sinovga boʻlinganda bu guruh boʻlinmaydi.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## Raqamlarni ko‘rsatish qoidasi

- "Haqiqiy maʼlumot" deb belgilangan grafiklar 1,554 ta toʻgʻridan-toʻgʻri chizilgan. "scikit-learn qiymati" — `code/analysis.py` natijasi, qolgan tajribalarni sahifa brauzerda oʻzi hisoblaydi (k-oʻrtacha boshlangʻich nuqta usuli farqi sababli oʻnlik kasrning uchinchi xonasi farq qilishi mumkin).
- Tur yorlig‘i o‘rganishda ishlatilmaydi, faqat baholash va solishtirishda ishlatiladi.
- Amaliy mashqdagi o‘lchov xatosi, g‘alati baliqlar va tekshiruv vaqti o‘quv uchun misol qiymatlar. O‘quv maqsadida, tijorat yoki investitsiya bo‘yicha tavsiya emas.

## Mualliflik huquqi

Personajlar (doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi, AbaBot, stajyor Sia, stajyor Moa) nomi, sozlamasi va rasmlarining mualliflik huquqi Ahn Sangsun’ga tegishli, ruxsatsiz ishlatib bo‘lmaydi. Ma’lumot asl manba shartlariga bo‘ysunadi. Sahifa matni va koddagi litsenziyani muallif belgilaydi.

---

<a id="ru"></a>

# Unsupervised learning fish lab — learning to predict without labels (unsupervised_fish_lab)

> Even without an answer key, can we find hidden shapes in the data?

Это лабораторная серия разборов обучения без учителя с нуля, в которой **скрыты метки видов** 1 554 рыб с рыбного рынка, а используются только шесть измерений (вес, три длины, высота, ширина). Ведут доктор, ассистентка Хару, исследователь-дрозофила и АбаБот, а стажёрка Моа в каждой главе показывает «заметки к обучению с учителем» — что было в предыдущей серии (там те же рыбы, виды угадывались) и что изучаем сейчас. Все графики и таблицы считаются прямо на странице по реальным данным.

- Site: https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html
- Repository: https://github.com/adminmrobo/unsupervised_fish_lab
- Previous series (supervised learning): [Machine learning easily followed with Fish Market Data](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- Field: Artificial intelligence (unsupervised learning · clustering · dimensionality reduction · self-supervised learning)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo

## Language

This series is available in the original Korean and six foreign-language editions.

- How to choose: Pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. The chosen language is remembered in the browser.
- Automatic switching: When you first visit a Korean page, if your browser language is supported, you are moved to that language edition. If you enter through a translated address, it opens as is.
- Add something like `?lang=en` to the end of the address to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Chapter | Файлы | Step | Head-to-head |
|---|---|---|---|
| Contents | `index.html` | 3-line guide · lab members · comparing supervised and unsupervised learning · contents · head-to-head record · data | — |
| 1 Learning without an answer key | `01_no_answer_key.html` | 1-1 Three ways to learn · 1-2 Distance · 1-3 Standardization | Should we standardize or not? → F Fruit fly wins |
| 2 Grouping | `02_grouping.html` | 2-1 k-평균 · 2-2 엘보 · 2-3 실루엣 · 2-4 계층 군집 · 2-5 체형 세 갈래와 이름표 | 3 bins vs 7 bins → F Fruit fly wins |
| 3 Folding | `03_folding.html` | 3-1 Overlapping information · 3-2 Direction of greatest stretch · 3-3 Four steps of PCA · 3-4 Fish map · 3-5 Reconstruction | Two axes vs six axes → R AbaBot wins |
| 4 Guessing | `04_guessing.html` | 4-1 Guessing hidden weight · 4-2 Autoencoder · 4-3 Finding neighbors on the map · 4-4 Alerts outside the learned range | PCA vs autoencoder → R AbaBot wins |
| Final chapter · Practice room | `practice/index.html` | Fish market operation simulator: shelf sorting · fish map · inspection desk (9 missions) | — |

## Key numbers (reproduced with code/analysis.py)

| What | Value |
|---|---|
| Share of nearest neighbors from the same species (raw units → standardized) | 78.9% → 92.3% |
| Body-shape ratio k-means k=3 silhouette / name-tag comparison score (ARI) | 0.680 / 0.609 (dividing by six raw-unit measurements gives ARI 0.109) |
| PCA explained variance PC1 / PC1+PC2 | 87.6% / 96.1% |
| Average miss in hidden-weight test (when guessing with the mean) | 48.7g (318.8g) |
| Test reconstruction error autoencoder 6-16-2-16-6 / PCA two axes | 0.0102 / 0.0581 |
| Accuracy of 5 neighbors on the map without name tags (with only 7 name-tag fish) | 83.1% (45.9%) |
| Supervised comparison: KNN (1 neighbor) / logistic regression, fish-level 5-fold cross-validation | 92.0% / 89.8% |

## Where this differs from the original material

- The PC1 explained variance of 87.8% on the original slide was replaced with **87.6%**, recalculated on the same data (Chapter 3, section 3-3).
- The original statement "like fish data, if it bends straight, PCA is usually enough" was replaced with **"if there is a curved relationship like weight, curved folding (autoencoder) is better for reconstruction"**, to match the recalculated result (autoencoder reconstruction error about 1/6 of PCA's) (Chapter 4, section 4-2).
- The original "stage" (cluster) is called **"bag"** in this series.
- The original face-photo example (eigenfaces, front and side views) is explained only in words without pictures, and the same principle was carried over to the fish map and the "outside the learned range" alert.

## Folder

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## данные

Исходные данные — Kaggle «Fish market» (Aung Pyae, 159 рыб 7 видов). В серии по обучению с учителем мы увеличили данные до 1 590 строк нормальным распределением с сохранением средних и дисперсий по видам, затем удалили 1 строку с весом 0 и 35 её точных дубликатов, получилось 1 554 рыбы. Рыбы, увеличенные из одной исходной, имеют одинаковый `seed_id`, и при разбиении на обучающие и проверочные данные эта группа не разрывается.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## Principles for displaying numbers

- Графики с пометкой «реальные данные» нарисованы по всем 1 554 рыбам без изменений. «Значения scikit-learn» — результаты `code/analysis.py`, остальные эксперименты страница считает прямо в браузере (из-за разного выбора начальных точек k-средних в третьем знаке после запятой возможны отличия).
- Species name tags are not used for training, only for grading and comparison.
- The measurement error, unusual fish, and inspection time in the practice room are illustrative example values. They are for education and are not management or investment advice.

## Copyright

The names, settings, and illustrations of the characters (Doctor, assistant Haru, the fruit fly researcher, AbaBot, intern Sia, intern Moa) are copyrighted by Ahn Sangsun and may not be used without permission. The data follows the conditions of its original source. The license for the page text and code is determined by the author.

---

<a id="vi"></a>

# Phòng thí nghiệm cá không nhãn — AI khớp mẫu không cần nhãn (unsupervised_fish_lab)

> Không có bảng đáp án, liệu có tìm được hình mẫu ẩn trong dữ liệu không?

Chuỗi bài giải thích phòng thí nghiệm này dạy học không giám sát từ đầu, với 1.554 con cá đo ở chợ cá, **đã che nhãn loài**, chỉ dùng sáu số đo (trọng lượng, ba chiều dài, chiều cao, chiều rộng). Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt; thực tập sinh Moa, ở mỗi chương, đưa ra "Ghi chú học có giám sát" để so sánh chuỗi trước (học có giám sát dùng cùng loài cá) với chủ đề hiện tại. Mọi đồ thị và bảng đều được tính trực tiếp trên trang bằng dữ liệu thật.

- Trang web: https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html
- Kho mã: https://github.com/adminmrobo/unsupervised_fish_lab
- Chuỗi trước (học có giám sát): [Machine learning dễ theo với Fish Market Data](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- Lĩnh vực: Trí tuệ nhân tạo (học không giám sát · phân cụm · giảm chiều · tự học có giám sát)

Tác giả · An Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo

## Ngôn ngữ

Chuỗi bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: Dùng hộp 🌐 chọn ngôn ngữ ở đầu menu hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu mở địa chỉ bản dịch thì giữ nguyên.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tên file bản dịch có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem |
|---|---|---|
| 한국어 | `index.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Mục lục

| Chương | Tệp | Bước | Đối đầu |
|---|---|---|---|
| Mục lục | `index.html` | Hướng dẫn 3 dòng · Thành viên phòng thí nghiệm · So sánh học có giám sát và không giám sát · Mục lục · Thành tích đối đầu · Dữ liệu | — |
| 1 Học không cần đáp án | `01_no_answer_key.html` | 1-1 Ba cách học · 1-2 Khoảng cách · 1-3 Chuẩn hóa | Có nên chuẩn hóa không? → F Ruồi giấm thắng |
| 2 Gom nhóm | `02_grouping.html` | 2-1 k-평균 · 2-2 엘보 · 2-3 실루엣 · 2-4 계층 군집 · 2-5 체형 세 갈래와 이름표 | 3 túi vs 7 túi → F Ruồi giấm thắng |
| 3 Gấp | `03_folding.html` | 3-1 Thông tin trùng lặp · 3-2 Hướng kéo dài nhất · 3-3 PCA bốn bước · 3-4 Bản đồ cá · 3-5 Tái tạo | Hai trục vs sáu trục → R AbaBot thắng |
| 4 Đoán | `04_guessing.html` | 4-1 Đoán trọng lượng bị che · 4-2 Autoencoder · 4-3 Tìm láng giềng trên bản đồ · 4-4 Cảnh báo ngoài phạm vi đã học | PCA vs autoencoder → R AbaBot thắng |
| Chương cuối · Phòng luyện tập | `practice/index.html` | Mô phỏng vận hành chợ cá: sắp xếp kệ · bản đồ cá · bàn kiểm tra (9 nhiệm vụ) | — |

## Số liệu chính (tái tạo từ code/analysis.py)

| Cái gì | Giá trị |
|---|---|
| Tỉ lệ láng giềng gần nhất cùng loài (đơn vị gốc → chuẩn hóa) | 78.9% → 92.3% |
| Silhouette k-means k=3 tỉ lệ hình thể / điểm đối chiếu nhãn (ARI) | 0.680 / 0.609 (chia bằng 6 giá trị ở đơn vị gốc thì ARI 0.109) |
| Phương sai giải thích PCA PC1 / PC1+PC2 | 87.6% / 96.1% |
| Sai số trung bình khi đoán trọng lượng bị che (nếu đoán bằng trung bình) | 48.7g (318.8g) |
| Sai số tái tạo khi kiểm tra autoencoder 6-16-2-16-6 / PCA hai trục | 0.0102 / 0.0581 |
| Tỉ lệ đúng khi tìm 5 láng giềng trên bản đồ không nhãn (chỉ với 7 nhãn) | 83.1% (45.9%) |
| So sánh học có giám sát: KNN (1 láng giềng) / hồi quy logistic, kiểm định chéo 5 gấp theo từng con cá | 92.0% / 89.8% |

## Chỗ khác so với bản gốc

- Đã đổi phương sai giải thích PC1 87,8% trên slide gốc thành **87,6%** do tính lại trên cùng dữ liệu (chương 3, mục 3-3).
- Đã đổi câu gốc "như dữ liệu cá, nếu thường gập theo đường thẳng thì PCA là đủ" thành **"nếu quan hệ cong như trọng lượng, gấp theo đường cong (autoencoder) tái tạo tốt hơn"** cho khớp với kết quả tính lại (sai số tái tạo autoencoder khoảng 1/6 PCA) (chương 4, mục 4-2).
- "Mâm" trong bản gốc (cụm) được gọi trong chuỗi này là **"túi"**.
- Ví dụ khuôn mặt (khuôn mặt riêng, chính diện và nghiêng) trong bản gốc chỉ mô tả bằng lời, không có hình; cùng nguyên lý được chuyển sang bản đồ cá và cảnh báo "ngoài phạm vi đã học".

## Thư mục

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Dữ liệu

Dữ liệu gốc là Kaggle "Fish market" (Aung Pyae, 159 con thuộc 7 loài). Trong chuỗi học có giám sát, chúng tôi nhân lên thành 1.590 hàng bằng phân phối chuẩn giữ trung bình và phương sai theo loài, rồi bỏ 1 hàng trọng lượng 0 và 35 hàng trùng lặp để còn 1.554 con. Cá nhân bản từ cùng một gốc có cùng `seed_id`, và khi chia học·kiểm tra không tách nhóm này ra.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## Nguyên tắc ghi số

- Đồ thị ghi "dữ liệu thật" vẽ đủ 1.554 con. "Giá trị scikit-learn" là kết quả của `code/analysis.py`; các thí nghiệm khác do trang tự tính trên trình duyệt (chữ số thập phân thứ ba có thể khác do điểm khởi đầu của k-means).
- Nhãn loài không dùng để học, chỉ dùng để chấm điểm và đối chiếu.
- Sai số đo, cá lạ và thời gian kiểm tra trong phòng luyện tập là giá trị minh họa. Chỉ dùng cho giáo dục, không phải khuyến nghị kinh doanh hay đầu tư.

## Bản quyền

Tên, thiết lập và hình vẽ của nhân vật (Tiến sĩ · Trợ lý Haru · Nhà nghiên cứu Ruồi giấm · AbaBot · Thực tập sinh Sia · Thực tập sinh Moa) thuộc bản quyền An Sangsun và không được sử dụng khi chưa có phép. Dữ liệu tuân theo điều kiện của nguồn gốc. Giấy phép cho nội dung trang và mã do tác giả quyết định.

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Unsupervised Learning Fish Lab — AI That Finds Patterns Without Labels (unsupervised_fish_lab)

> Without an answer key, can we still find hidden shapes in the data?

This is a lab commentary series that teaches unsupervised learning from the ground up, using 1,554 fish weighed at the fish market with **their species labels covered**, and only six measurements (weight, three lengths, height, width). The Doctor, assistant Haru, the Fruit Fly Researcher, and AbaBot guide the series, and intern Moa shows in each chapter's "Supervised learning note" how the previous series (predicting species from the same fish) compares with what we're learning now. Every graph and table is computed directly from real data on the page.

- Site: https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html
- Repository: https://github.com/adminmrobo/unsupervised_fish_lab
- Previous series (supervised learning): [Machine Learning Made Easy with Fish Market Data](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- Field: Artificial intelligence (unsupervised learning · clustering · dimensionality reduction · self-supervised learning)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc.

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector at the top of the menu, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switch: when you first open the Korean page, if your browser language is a supported language, the page moves to that language's version. Opening a translated address opens it as is.
- Adding `?lang=en` (for example) to the end of the URL opens that language directly.
- Translated files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Chapter | Files | Stage | Showdown |
|---|---|---|---|
| Contents | `index.html` | Three-line guide · Lab members · Comparing supervised and unsupervised learning · Contents · Showdown record · Data | — |
| 1 Learning without an answer key | `01_no_answer_key.html` | 1-1 Three ways to learn · 1-2 Distance · 1-3 Standardization | Should we standardize or not? → F Fruit Fly wins |
| 2 Grouping | `02_grouping.html` | 2-1 k-평균 · 2-2 엘보 · 2-3 실루엣 · 2-4 계층 군집 · 2-5 체형 세 갈래와 이름표 | 3 pockets vs 7 pockets → F Fruit Fly wins |
| 3 Folding | `03_folding.html` | 3-1 Overlapping information · 3-2 The direction of greatest spread · 3-3 Four steps of PCA · 3-4 Fish map · 3-5 Reconstruction | Two axes vs six axes → R AbaBot wins |
| 4 Predicting | `04_guessing.html` | 4-1 Predicting hidden weight · 4-2 Autoencoder · 4-3 Finding neighbors on the map · 4-4 Alerts for beyond what was learned | PCA vs autoencoder → R AbaBot wins |
| Final chapter · Practice Lab | `practice/index.html` | Fish Market Operations Simulator: organize shelves · fish map · inspection desk (9 missions) | — |

## Key numbers (reproduced by code/analysis.py)

| Item | Value |
|---|---|
| Share of nearest neighbors in the same species (raw units → standardized) | 78.9% → 92.3% |
| Body-shape ratio k-means k=3 silhouette / name-tag agreement (ARI) | 0.680 / 0.609 (splitting into 6 raw-unit measurements gives an ARI of 0.109) |
| PCA variance explained PC1 / PC1+PC2 | 87.6% / 96.1% |
| Mean error when predicting hidden weight on the test set (guessing the average) | 48.7g (318.8g) |
| Held-out reconstruction error: autoencoder 6-16-2-16-6 / PCA two axes | 0.0102 / 0.0581 |
| Accuracy of 5 nearest neighbors on the map without name tags (with 7 name-tagged fish only) | 83.1% (45.9%) |
| Supervised comparison: KNN (1 neighbor) / logistic regression, 5-fold cross-validation by fish | 92.0% / 89.8% |

## Where this differs from the original

- We changed the PC1 explained variance of 87.8% on the original slides to **87.6%**, the value recomputed on the same data (Chapter 3, section 3-3).
- We changed the original's "if data bends mostly in a straight line, as with fish, PCA is enough" to **"if the relationship curves, as weight does, folding along a curve (an autoencoder) is better for reconstruction"** (Chapter 4, section 4-2), to match the recomputed result (the autoencoder's reconstruction error is about 1/6 of PCA's).
- In this series the original's "stage" (cluster) is called a **"pocket."**
- The original's face-photo example (eigenfaces, frontal and side views) is explained in words without pictures, and the same principle is carried over to the fish map and the "beyond what was learned" alert.

## Folder

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Data

The source data is the Kaggle "Fish market" dataset (Aung Pyae, 159 fish, 7 species). In the supervised series we made 1,590 rows by augmenting with normal distributions that keep each species' mean and variance; we then removed 1 row with weight 0 and 35 rows identical to it, using 1,554 fish. Fish augmented from the same original share a `seed_id`, and when we split into training and test sets we never separate that group.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## Principles for displaying numbers

- Graphs marked "Real data" plot all 1,554 fish as they are. "scikit-learn values" come from the results of `code/analysis.py`; the other experiments are computed in the browser on the page (the third decimal may differ due to differences in k-means starting points).
- The species name tags are not used for training; they are used only for grading and checking.
- The measurement error, odd fish, and inspection times in the practice lab are illustrative example values. This is for education and not management or investment advice.

## Copyright

The names, settings, and illustrations of the characters (Doctor, Assistant Haru, Fruit Fly Researcher, AbaBot, Intern Sia, Intern Moa) belong to Ahn Sangsun and may not be used without permission. The data follows the conditions of its original source. The license for the page text and code is set by the author.

---

<a id="en"></a>

# Unsupervised Learning Fish Lab — AI That Finds Patterns Without Labels (unsupervised_fish_lab)

> Without an answer key, can we still find hidden shapes in the data?

This is a lab commentary series that teaches unsupervised learning from the ground up, using 1,554 fish weighed at the fish market with **their species labels covered**, and only six measurements (weight, three lengths, height, width). The Doctor, assistant Haru, the Fruit Fly Researcher, and AbaBot guide the series, and intern Moa shows in each chapter's "Supervised learning note" how the previous series (predicting species from the same fish) compares with what we're learning now. Every graph and table is computed directly from real data on the page.

- Site: https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html
- Repository: https://github.com/adminmrobo/unsupervised_fish_lab
- Previous series (supervised learning): [Machine Learning Made Easy with Fish Market Data](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- Field: Artificial intelligence (unsupervised learning · clustering · dimensionality reduction · self-supervised learning)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc.

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector at the top of the menu, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switch: when you first open the Korean page, if your browser language is a supported language, the page moves to that language's version. Opening a translated address opens it as is.
- Adding `?lang=en` (for example) to the end of the URL opens that language directly.
- Translated files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Chapter | Files | Stage | Showdown |
|---|---|---|---|
| Contents | `index.html` | Three-line guide · Lab members · Comparing supervised and unsupervised learning · Contents · Showdown record · Data | — |
| 1 Learning without an answer key | `01_no_answer_key.html` | 1-1 Three ways to learn · 1-2 Distance · 1-3 Standardization | Should we standardize or not? → F Fruit Fly wins |
| 2 Grouping | `02_grouping.html` | 2-1 k-평균 · 2-2 엘보 · 2-3 실루엣 · 2-4 계층 군집 · 2-5 체형 세 갈래와 이름표 | 3 pockets vs 7 pockets → F Fruit Fly wins |
| 3 Folding | `03_folding.html` | 3-1 Overlapping information · 3-2 The direction of greatest spread · 3-3 Four steps of PCA · 3-4 Fish map · 3-5 Reconstruction | Two axes vs six axes → R AbaBot wins |
| 4 Predicting | `04_guessing.html` | 4-1 Predicting hidden weight · 4-2 Autoencoder · 4-3 Finding neighbors on the map · 4-4 Alerts for beyond what was learned | PCA vs autoencoder → R AbaBot wins |
| Final chapter · Practice Lab | `practice/index.html` | Fish Market Operations Simulator: organize shelves · fish map · inspection desk (9 missions) | — |

## Key numbers (reproduced by code/analysis.py)

| Item | Value |
|---|---|
| Share of nearest neighbors in the same species (raw units → standardized) | 78.9% → 92.3% |
| Body-shape ratio k-means k=3 silhouette / name-tag agreement (ARI) | 0.680 / 0.609 (splitting into 6 raw-unit measurements gives an ARI of 0.109) |
| PCA variance explained PC1 / PC1+PC2 | 87.6% / 96.1% |
| Mean error when predicting hidden weight on the test set (guessing the average) | 48.7g (318.8g) |
| Held-out reconstruction error: autoencoder 6-16-2-16-6 / PCA two axes | 0.0102 / 0.0581 |
| Accuracy of 5 nearest neighbors on the map without name tags (with 7 name-tagged fish only) | 83.1% (45.9%) |
| Supervised comparison: KNN (1 neighbor) / logistic regression, 5-fold cross-validation by fish | 92.0% / 89.8% |

## Where this differs from the original

- We changed the PC1 explained variance of 87.8% on the original slides to **87.6%**, the value recomputed on the same data (Chapter 3, section 3-3).
- We changed the original's "if data bends mostly in a straight line, as with fish, PCA is enough" to **"if the relationship curves, as weight does, folding along a curve (an autoencoder) is better for reconstruction"** (Chapter 4, section 4-2), to match the recomputed result (the autoencoder's reconstruction error is about 1/6 of PCA's).
- In this series the original's "stage" (cluster) is called a **"pocket."**
- The original's face-photo example (eigenfaces, frontal and side views) is explained in words without pictures, and the same principle is carried over to the fish map and the "beyond what was learned" alert.

## Folder

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Data

The source data is the Kaggle "Fish market" dataset (Aung Pyae, 159 fish, 7 species). In the supervised series we made 1,590 rows by augmenting with normal distributions that keep each species' mean and variance; we then removed 1 row with weight 0 and 35 rows identical to it, using 1,554 fish. Fish augmented from the same original share a `seed_id`, and when we split into training and test sets we never separate that group.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## Principles for displaying numbers

- Graphs marked "Real data" plot all 1,554 fish as they are. "scikit-learn values" come from the results of `code/analysis.py`; the other experiments are computed in the browser on the page (the third decimal may differ due to differences in k-means starting points).
- The species name tags are not used for training; they are used only for grading and checking.
- The measurement error, odd fish, and inspection times in the practice lab are illustrative example values. This is for education and not management or investment advice.

## Copyright

The names, settings, and illustrations of the characters (Doctor, Assistant Haru, Fruit Fly Researcher, AbaBot, Intern Sia, Intern Moa) belong to Ahn Sangsun and may not be used without permission. The data follows the conditions of its original source. The license for the page text and code is set by the author.

---

<a id="zh"></a>

# 无监督学习鱼类研究室 — 不靠标签也能分类的AI（unsupervised_fish_lab）

> 没有答案表，能否找到数据中隐藏的形状？

这是一个连载讲解系列，把在鱼市场测量的1,554条鱼的**物种标签盖住**，只用六个测量值（体重、三种长度、高度、宽度）从零学习无监督学习。博士、助手Haru、果蝇研究员、算盘宝主持，实习生茉雅在每章以「监督学习笔记」对比前一系列（用同样的鱼进行物种预测的监督学习）和本次要学的内容。所有图表和表格都在页面中用真实数据直接计算。

- 网站：https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html
- 代码仓库：https://github.com/adminmrobo/unsupervised_fish_lab
- 前一系列（监督学习）：[用Fish Market Data轻松学机器学习](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- 领域：人工智能（无监督学习 · 聚类 · 降维 · 自监督学习）

作者：安相善（www.ahnboat.xyz）· M-Robo 公司 CEO

## 语言

本系列有韩语原版和6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩语页面时，如果浏览器语言是支持的语言，会跳转到对应语言版本。通过翻译版网址访问时则直接打开。
- 在网址末尾加上 `?lang=en` 之类可直接打开该语言。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 目录

| 章 | 文件 | 步骤 | 对决 |
|---|---|---|---|
| 目录 | `index.html` | 三句话说明 · 研究室成员 · 监督与无监督对比 · 目录 · 对决战绩 · 数据 | — |
| 1 没有答案表也能学 | `01_no_answer_key.html` | 1-1 三种学习方法 · 1-2 距离 · 1-3 标准化 | 要不要做标准化？ → F 果蝇胜 |
| 2 分组 | `02_grouping.html` | 2-1 k-평균 · 2-2 엘보 · 2-3 실루엣 · 2-4 계층 군집 · 2-5 체형 세 갈래와 이름표 | 3个口袋 vs 7个口袋 → F 果蝇胜 |
| 3 压缩 | `03_folding.html` | 3-1 重叠的信息 · 3-2 延伸最远的方向 · 3-3 PCA四步 · 3-4 鱼类地图 · 3-5 还原 | 两轴 vs 六轴全部 → R 算盘宝胜 |
| 4 猜测 | `04_guessing.html` | 4-1 遮住体重猜测 · 4-2 自编码器 · 4-3 地图上找邻居 · 4-4 学过范围外的警报 | PCA vs 自编码器 → R 算盘宝胜 |
| 最后一章 · 实战练习场 | `practice/index.html` | 鱼市场运营模拟器：货架整理 · 鱼类地图 · 验收台（共9个任务） | — |

## 关键数字（code/analysis.py 复现）

| 内容 | 数值 |
|---|---|
| 最近邻属于同一物种的比例（原始单位 → 标准化） | 78.9% → 92.3% |
| 体形比例 k-均值 k=3 轮廓系数 / 对照分数（ARI） | 0.680 / 0.609（用原始单位6个则 ARI 为0.109） |
| PCA 解释方差 PC1 / PC1+PC2 | 87.6% / 96.1% |
| 遮住体重猜测测试的平均误差（用平均值猜时） | 48.7g (318.8g) |
| 测试还原误差 自编码器6-16-2-16-6 / PCA两轴 | 0.0102 / 0.0581 |
| 无标签地图上5个邻居的正确率（仅7张标签时） | 83.1% (45.9%) |
| 监督学习对比：KNN（邻居1）/ 逻辑回归，按鱼的5折交叉验证 | 92.0% / 89.8% |

## 与原始资料不同的地方

- 原始讲义幻灯片中的PC1解释方差87.8%，已按同一数据重新计算为**87.6%**（第3章3-3）。
- 原始资料中“像鱼类数据这样通常沿直线弯曲，用PCA就够了”的说法，根据重新计算结果（自编码器的还原误差约为PCA的1/6），改为**“有像体重那样弯曲的关系时，曲线压缩（自编码器）更利于还原”**（第4章4-2）。
- 原始资料中的“舞台”（聚类）在本系列中称为**“口袋”**。
- 原始资料中的人脸照片例子（特征脸、正面与侧面）只用文字说明，没有配图，同样的原理转移到了鱼类地图和“学过范围外”警报上。

## 文件夹

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 数据

原始数据是Kaggle “Fish market”（Aung Pyae，7种159条鱼）。在监督学习系列中，保持各物种均值与方差并按正态分布扩增，得到1,590行，去掉体重为0的1行和与之相同的35行，共使用1,554条。从同一原始数据扩增出的鱼拥有相同的 `seed_id`，划分训练与测试时不会把这一组拆开。

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## 数字标注原则

- 标为“实际数据”的图表使用全部1,554条鱼绘制。“scikit-learn值”来自 `code/analysis.py` 的结果，其余实验由页面在浏览器中直接计算（因k-均值起始点方式不同，小数点第三位可能略有差异）。
- 物种标签不用于学习，只用于评分和对照。
- 实战练习场中的测量误差、异常鱼和验收时间为说明用的示例值。仅供教学，不是经营·投资建议。

## 版权

角色（博士、助手Haru、果蝇研究员、算盘宝、实习生西娅、实习生茉雅）的名称、设定和插画版权归安相善所有，未经许可不得使用。数据遵循原始来源的条件。页面正文与代码的许可由作者决定。

---

<a id="ja"></a>

# 教師なし学習 魚の研究室 — 名札なしで当てるAI（unsupervised_fish_lab）

> 答えの表がなくても、データの中に隠れた形を見つけられるだろうか？

魚市場で測った魚1,554匹の**種の名札を隠し**、測定値六つ（重さ・長さ三種・高さ・幅）だけで教師なし学習を基礎から学ぶ研究室の解説シリーズです。博士・助手のハル・ショウジョウバエ研究員・アバボットが進行し、インターンのモアが各章で「教師あり学習ノート」として前のシリーズ（同じ魚で種を当てた教師あり学習）と今学んでいることを並べて示します。すべての図と表は、ページ上で実データを使って直接計算します。

- サイト：https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html
- リポジトリ：https://github.com/adminmrobo/unsupervised_fish_lab
- 前のシリーズ（教師あり学習）：[Fish Market Dataで手軽に学ぶ機械学習](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- 分野：人工知能（教師なし学習 · クラスタリング · 次元削減 · 自己教師あり学習）

執筆 · アン・サンソン（www.ahnboat.xyz） · (株)M-Robo 代表

## 言語

このシリーズは韓国語の原本と、外国語版6つで読めます。

- 選び方：画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ったとき、ブラウザの言語が対応言語なら、その言語版に移動します。翻訳版のURLから入ったときはそのまま開きます。
- URLの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 目次

| 章 | ファイル | 段階 | 対決 |
|---|---|---|---|
| 目次 | `index.html` | 3行案内 · 研究室のメンバー · 教師あり学習と教師なし学習の比較 · 目次 · 対決の戦績 · データ | — |
| 1 答えの表なしで学ぶ | `01_no_answer_key.html` | 1-1 三つの学び方 · 1-2 距離 · 1-3 標準化 | 標準化をするか、しないか → F ショウジョウバエの勝ち |
| 2 まとめる | `02_grouping.html` | 2-1 k平均 · 2-2 エルボー · 2-3 シルエット · 2-4 階層クラスタリング · 2-5 体型の三つの枝と名札 | かごの数 3個 vs 7個 → F ショウジョウバエの勝ち |
| 3 折りたたむ | `03_folding.html` | 3-1 重なった情報 · 3-2 最も長く伸びた方向 · 3-3 PCA四つのステップ · 3-4 魚の地図 · 3-5 復元 | 二軸 vs 六軸 → R アバボットの勝ち |
| 4 当てる | `04_guessing.html` | 4-1 隠れた重さを当てる · 4-2 オートエンコーダー · 4-3 地図上の隣人探し · 4-4 学んだ範囲外の警告 | PCA vs オートエンコーダー → R アバボットの勝ち |
| 最終章 · 実践演習場 | `practice/index.html` | 魚市場運営シミュレーター：売り場の整理 · 魚の地図 · 検収台（ミッション9つ） | — |

## 主要な数字（code/analysis.py で再現）

| 何を | 値 |
|---|---|
| 最も近い隣人が同じ種である割合（元の単位 → 標準化） | 78.9% → 92.3% |
| 体型の比率 k-平均 k=3 のシルエット / 名札照合の点（ARI） | 0.680 / 0.609（元の単位6つで分けると ARI 0.109） |
| PCA 説明された分散 PC1 / PC1+PC2 | 87.6% / 96.1% |
| 隠れた重さを当てるテストの平均のずれ（平均で当てた場合） | 48.7g (318.8g) |
| テストの復元誤差 オートエンコーダー 6-16-2-16-6 / PCA 二軸 | 0.0102 / 0.0581 |
| 名札なしで描いた地図の上の隣人5匹の正答率（名札7枚だけの場合） | 83.1% (45.9%) |
| 教師あり学習の比較：KNN（隣人1） / ロジスティック回帰、魚単位5分割交差検証 | 92.0% / 89.8% |

## 元の資料と違えた箇所

- 元資料のスライドにあった PC1 の説明された分散 87.8% を、同じデータで計算し直した **87.6%** に変えました（3章 3-3）。
- 元資料の「魚のデータのように大抵は直線で折り畳めるならPCAで十分」を、計算し直した結果（オートエンコーダーの復元誤差はPCAの約1/6）に合わせて、**「重さのように曲がった関係があるなら、曲線で折りたたむ（オートエンコーダー）方が復元に有利」**に変えました（4章 4-2）。
- 元資料の「舞台」（クラスタ）を、このシリーズでは**「かご」**と呼びます。
- 元資料の顔写真の例（固有の顔、正面・横顔）は絵なしで言葉だけで説明し、同じ原理を魚の地図と「学んだ範囲外」の警告に移しました。

## フォルダ

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## データ

元のデータは Kaggle "Fish market"（Aung Pyae、魚7種159匹）です。教師あり学習シリーズで、種ごとの平均・分散を保って正規分布で増やした1,590行を作り、重さ0の1行と同じ35行を除いた1,554匹を使います。同じ元データから増やした魚は同じ `seed_id` を持ち、学習・テストに分けるときはこのまとまりを分けません。

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## 数字表示の原則

- 「実際のデータ」と表示したグラフは1,554匹をそのまま描いています。「scikit-learn の値」は `code/analysis.py` の結果で、残りの実験はページがブラウザ上で直接計算します（k-平均の開始点の違いで小数第3位が異なることがあります）。
- 種の名札は学習には使わず、採点と照合にだけ使います。
- 実践演習場の測定誤差、変わった魚、検収時間は説明用の例の値です。教育用であり、経営・投資の助言ではありません。

## 著作権

キャラクター（博士・助手のハル・ショウジョウバエ研究員・アバボット・インターンのシア・インターンのモア）の名前・設定・絵の著作権はアン・サンソンにあり、許可なく使用できません。データは元の出典の条件に従います。ページ本文とコードのライセンスは作者が定めます。

---

<a id="uz"></a>

# Nazoratsiz o‘rganish baliq tadqiqot xonasi — yorliqsiz topadigan AI (unsupervised_fish_lab)

> Javob kaliti bo‘lmasa ham ma’lumot ichidagi yashirin shaklni topa olamizmi?

Baliq bozorida oʻlchangan 1,554 ta baliqning **tur belgilarini yopib**, oltita oʻlchov qiymati (vazn, uch xil uzunlik, boʻyi, eni) bilan nazoratsiz oʻrganishni asosdan oʻrgatadigan laboratoriya sharhlari seriyasi. Doktor, yordamchi Haru, meva pashshasi tadqiqotchisi va AbaBot olib boradi, stajyor Moa har bobda «Nazoratli oʻrganish daftari» orqali oldingi seriya (xuddi shu baliqlar bilan turni taxmin qilgan nazoratli oʻrganish) va hozir oʻrganilayotgan narsani yonma-yon koʻrsatadi. Barcha grafik va jadvallar sahifada haqiqiy maʼlumotdan toʻgʻridan-toʻgʻri hisoblanadi.

- Sayt: https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html
- Repozitoriy: https://github.com/adminmrobo/unsupervised_fish_lab
- Oldingi seriya (nazoratli o‘rganish): [Fish Market Data bilan oson mashina o‘rganishi](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- Soha: sun’iy intellekt (nazoratsiz o‘rganish · klasterlash · o‘lchamni kamaytirish · o‘z-o‘zini nazorat qilish)

Muallif · Ahn Sangsun (www.ahnboat.xyz) · (MChJ) M-Robo rahbari

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi variantda o‘qilishi mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxati yoki o‘ng pastki 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi kirganda brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, shu tildagi variantga o‘tiladi. Tarjima manziliga kirilsa, o‘sha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Til variantining fayl nomi `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija

| Bob | Fayllar | Bosqich | Bellashuv |
|---|---|---|---|
| Mundarija | `index.html` | 3 qadam yo‘riqnomasi · tadqiqot xonasi a’zolari · nazoratli va nazoratsiz o‘rganishni solishtirish · mundarija · bellashuv hisobi · ma’lumot | — |
| 1 Javob kalitisiz o‘rganish | `01_no_answer_key.html` | 1-1 uch xil o‘rganish usuli · 1-2 masofa · 1-3 standartlashtirish | Standartlashtirish qilishmi, yo‘qmi? → F Pashsha gʻolib |
| 2 Guruhlash | `02_grouping.html` | 2-1 k-평균 · 2-2 엘보 · 2-3 실루엣 · 2-4 계층 군집 · 2-5 체형 세 갈래와 이름표 | 3 ta yoki 7 ta xalta → F Pashsha gʻolib |
| 3 Yassilash | `03_folding.html` | 3-1 takrorlangan ma’lumot · 3-2 eng uzun yo‘nalish · 3-3 PCA to‘rt qadam · 3-4 baliq xaritasi · 3-5 tiklash | Ikki o‘q va olti o‘q → R AbaBot gʻolib |
| 4 Taxmin | `04_guessing.html` | 4-1 yashirilgan og‘irlikni topish · 4-2 avtokoder · 4-3 xaritada qo‘shnini topish · 4-4 o‘rganilgan diapazondan tashqari signal | PCA yoki avtokoder → R AbaBot gʻolib |
| Oxirgi bob · Amaliy mashq | `practice/index.html` | Baliq bozori operatsion simulyatori: tokchalarga ajratish · baliq xaritasi · tekshiruv stoli (9 ta vazifa) | — |

## Asosiy raqamlar (code/analysis.py takrori)

| Nima | Qiymat |
|---|---|
| Eng yaqin qo‘shni bir xil tur bo‘lish ulushi (birlik → standartlashtirish) | 78.9% → 92.3% |
| Tana nisbati k-o‘rtacha k=3 siluet / yorliq solishtirish (ARI) | 0.680 / 0.609 (asl 6 o'lchov bilan bo'lsak, ARI 0.109) |
| PCA tushuntirilgan dispersiya PC1 / PC1+PC2 | 87.6% / 96.1% |
| Yashirilgan og‘irlikni taxmin testi o‘rtacha xato (o‘rtacha bilan taxmin qilsak) | 48.7g (318.8g) |
| Sinov tiklash xatosi avtokoder 6-16-2-16-6 / PCA ikki o‘q | 0.0102 / 0.0581 |
| Yorliqsiz chizilgan xaritada 5 qo‘shni to‘g‘riligi (faqat 7 yorliq bo‘lsa) | 83.1% (45.9%) |
| Nazoratli o‘rganish solishtiruvi: KNN (1 qo‘shni) / logistik regressiya, baliq darajasida 5 qatlamli kesishgan tekshiruv | 92.0% / 89.8% |

## Asl manbadan farq qilgan joylar

- Asl slaydda PC1 tushuntirilgan dispersiya 87,8% edi, xuddi shu ma’lumotda qayta hisoblangan **87,6%** bilan almashtirildi (3-bob 3-3).
- Asldagi «baliq ma’lumotidek odatda to‘g‘ri chiziq bo‘ylab egilsa PCA yetarli» gapi, qayta hisoblash natijasiga (avtokoder tiklash xatosi PCA dan taxminan 1/6 ga teng) mos ravishda **«og‘irlik kabi egri bog‘liqlik bo‘lsa, egri yassilash (avtokoder) tiklash uchun foydali»** deb o‘zgartirildi (4-bob 4-2).
- Asldagi «sahna» (klaster) bu seriyada **«xalta»** deb ataladi.
- Asldagi yuz rasmi misoli (xos yuzlar, old va yon ko‘rinish) rasmsiz og‘zaki tushuntirildi, xuddi shu printsip baliq xaritasi va «o‘rganilgan diapazondan tashqari» signaliga ko‘chirildi.

## Papka

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Maʼlumot

Asl maʼlumot Kaggle "Fish market" (Aung Pyae, 7 tur, 159 ta baliq). Nazoratli oʻrganish seriyasida har tur oʻrtacha va dispersiyasini saqlab normal taqsimot bilan koʻpaytirilgan 1,590 qator yaratilgan, vazni 0 boʻlgan 1 qator va unga teng 35 qator olib tashlanib 1,554 ta ishlatiladi. Bir asl maʼlumotdan koʻpaytirilgan baliqlar bir xil `seed_id` ga ega va oʻquv-sinovga boʻlinganda bu guruh boʻlinmaydi.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## Raqamlarni ko‘rsatish qoidasi

- "Haqiqiy maʼlumot" deb belgilangan grafiklar 1,554 ta toʻgʻridan-toʻgʻri chizilgan. "scikit-learn qiymati" — `code/analysis.py` natijasi, qolgan tajribalarni sahifa brauzerda oʻzi hisoblaydi (k-oʻrtacha boshlangʻich nuqta usuli farqi sababli oʻnlik kasrning uchinchi xonasi farq qilishi mumkin).
- Tur yorlig‘i o‘rganishda ishlatilmaydi, faqat baholash va solishtirishda ishlatiladi.
- Amaliy mashqdagi o‘lchov xatosi, g‘alati baliqlar va tekshiruv vaqti o‘quv uchun misol qiymatlar. O‘quv maqsadida, tijorat yoki investitsiya bo‘yicha tavsiya emas.

## Mualliflik huquqi

Personajlar (doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi, AbaBot, stajyor Sia, stajyor Moa) nomi, sozlamasi va rasmlarining mualliflik huquqi Ahn Sangsun’ga tegishli, ruxsatsiz ishlatib bo‘lmaydi. Ma’lumot asl manba shartlariga bo‘ysunadi. Sahifa matni va koddagi litsenziyani muallif belgilaydi.

---

<a id="ru"></a>

# Unsupervised learning fish lab — learning to predict without labels (unsupervised_fish_lab)

> Even without an answer key, can we find hidden shapes in the data?

Это лабораторная серия разборов обучения без учителя с нуля, в которой **скрыты метки видов** 1 554 рыб с рыбного рынка, а используются только шесть измерений (вес, три длины, высота, ширина). Ведут доктор, ассистентка Хару, исследователь-дрозофила и АбаБот, а стажёрка Моа в каждой главе показывает «заметки к обучению с учителем» — что было в предыдущей серии (там те же рыбы, виды угадывались) и что изучаем сейчас. Все графики и таблицы считаются прямо на странице по реальным данным.

- Site: https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html
- Repository: https://github.com/adminmrobo/unsupervised_fish_lab
- Previous series (supervised learning): [Machine learning easily followed with Fish Market Data](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- Field: Artificial intelligence (unsupervised learning · clustering · dimensionality reduction · self-supervised learning)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo

## Language

This series is available in the original Korean and six foreign-language editions.

- How to choose: Pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. The chosen language is remembered in the browser.
- Automatic switching: When you first visit a Korean page, if your browser language is supported, you are moved to that language edition. If you enter through a translated address, it opens as is.
- Add something like `?lang=en` to the end of the address to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Chapter | Файлы | Step | Head-to-head |
|---|---|---|---|
| Contents | `index.html` | 3-line guide · lab members · comparing supervised and unsupervised learning · contents · head-to-head record · data | — |
| 1 Learning without an answer key | `01_no_answer_key.html` | 1-1 Three ways to learn · 1-2 Distance · 1-3 Standardization | Should we standardize or not? → F Fruit fly wins |
| 2 Grouping | `02_grouping.html` | 2-1 k-평균 · 2-2 엘보 · 2-3 실루엣 · 2-4 계층 군집 · 2-5 체형 세 갈래와 이름표 | 3 bins vs 7 bins → F Fruit fly wins |
| 3 Folding | `03_folding.html` | 3-1 Overlapping information · 3-2 Direction of greatest stretch · 3-3 Four steps of PCA · 3-4 Fish map · 3-5 Reconstruction | Two axes vs six axes → R AbaBot wins |
| 4 Guessing | `04_guessing.html` | 4-1 Guessing hidden weight · 4-2 Autoencoder · 4-3 Finding neighbors on the map · 4-4 Alerts outside the learned range | PCA vs autoencoder → R AbaBot wins |
| Final chapter · Practice room | `practice/index.html` | Fish market operation simulator: shelf sorting · fish map · inspection desk (9 missions) | — |

## Key numbers (reproduced with code/analysis.py)

| What | Value |
|---|---|
| Share of nearest neighbors from the same species (raw units → standardized) | 78.9% → 92.3% |
| Body-shape ratio k-means k=3 silhouette / name-tag comparison score (ARI) | 0.680 / 0.609 (dividing by six raw-unit measurements gives ARI 0.109) |
| PCA explained variance PC1 / PC1+PC2 | 87.6% / 96.1% |
| Average miss in hidden-weight test (when guessing with the mean) | 48.7g (318.8g) |
| Test reconstruction error autoencoder 6-16-2-16-6 / PCA two axes | 0.0102 / 0.0581 |
| Accuracy of 5 neighbors on the map without name tags (with only 7 name-tag fish) | 83.1% (45.9%) |
| Supervised comparison: KNN (1 neighbor) / logistic regression, fish-level 5-fold cross-validation | 92.0% / 89.8% |

## Where this differs from the original material

- The PC1 explained variance of 87.8% on the original slide was replaced with **87.6%**, recalculated on the same data (Chapter 3, section 3-3).
- The original statement "like fish data, if it bends straight, PCA is usually enough" was replaced with **"if there is a curved relationship like weight, curved folding (autoencoder) is better for reconstruction"**, to match the recalculated result (autoencoder reconstruction error about 1/6 of PCA's) (Chapter 4, section 4-2).
- The original "stage" (cluster) is called **"bag"** in this series.
- The original face-photo example (eigenfaces, front and side views) is explained only in words without pictures, and the same principle was carried over to the fish map and the "outside the learned range" alert.

## Folder

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## данные

Исходные данные — Kaggle «Fish market» (Aung Pyae, 159 рыб 7 видов). В серии по обучению с учителем мы увеличили данные до 1 590 строк нормальным распределением с сохранением средних и дисперсий по видам, затем удалили 1 строку с весом 0 и 35 её точных дубликатов, получилось 1 554 рыбы. Рыбы, увеличенные из одной исходной, имеют одинаковый `seed_id`, и при разбиении на обучающие и проверочные данные эта группа не разрывается.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## Principles for displaying numbers

- Графики с пометкой «реальные данные» нарисованы по всем 1 554 рыбам без изменений. «Значения scikit-learn» — результаты `code/analysis.py`, остальные эксперименты страница считает прямо в браузере (из-за разного выбора начальных точек k-средних в третьем знаке после запятой возможны отличия).
- Species name tags are not used for training, only for grading and comparison.
- The measurement error, unusual fish, and inspection time in the practice room are illustrative example values. They are for education and are not management or investment advice.

## Copyright

The names, settings, and illustrations of the characters (Doctor, assistant Haru, the fruit fly researcher, AbaBot, intern Sia, intern Moa) are copyrighted by Ahn Sangsun and may not be used without permission. The data follows the conditions of its original source. The license for the page text and code is determined by the author.

---

<a id="vi"></a>

# Phòng thí nghiệm cá không nhãn — AI khớp mẫu không cần nhãn (unsupervised_fish_lab)

> Không có bảng đáp án, liệu có tìm được hình mẫu ẩn trong dữ liệu không?

Chuỗi bài giải thích phòng thí nghiệm này dạy học không giám sát từ đầu, với 1.554 con cá đo ở chợ cá, **đã che nhãn loài**, chỉ dùng sáu số đo (trọng lượng, ba chiều dài, chiều cao, chiều rộng). Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt; thực tập sinh Moa, ở mỗi chương, đưa ra "Ghi chú học có giám sát" để so sánh chuỗi trước (học có giám sát dùng cùng loài cá) với chủ đề hiện tại. Mọi đồ thị và bảng đều được tính trực tiếp trên trang bằng dữ liệu thật.

- Trang web: https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html
- Kho mã: https://github.com/adminmrobo/unsupervised_fish_lab
- Chuỗi trước (học có giám sát): [Machine learning dễ theo với Fish Market Data](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- Lĩnh vực: Trí tuệ nhân tạo (học không giám sát · phân cụm · giảm chiều · tự học có giám sát)

Tác giả · An Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo

## Ngôn ngữ

Chuỗi bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: Dùng hộp 🌐 chọn ngôn ngữ ở đầu menu hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu mở địa chỉ bản dịch thì giữ nguyên.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tên file bản dịch có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem |
|---|---|---|
| 한국어 | `index.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Mục lục

| Chương | Tệp | Bước | Đối đầu |
|---|---|---|---|
| Mục lục | `index.html` | Hướng dẫn 3 dòng · Thành viên phòng thí nghiệm · So sánh học có giám sát và không giám sát · Mục lục · Thành tích đối đầu · Dữ liệu | — |
| 1 Học không cần đáp án | `01_no_answer_key.html` | 1-1 Ba cách học · 1-2 Khoảng cách · 1-3 Chuẩn hóa | Có nên chuẩn hóa không? → F Ruồi giấm thắng |
| 2 Gom nhóm | `02_grouping.html` | 2-1 k-평균 · 2-2 엘보 · 2-3 실루엣 · 2-4 계층 군집 · 2-5 체형 세 갈래와 이름표 | 3 túi vs 7 túi → F Ruồi giấm thắng |
| 3 Gấp | `03_folding.html` | 3-1 Thông tin trùng lặp · 3-2 Hướng kéo dài nhất · 3-3 PCA bốn bước · 3-4 Bản đồ cá · 3-5 Tái tạo | Hai trục vs sáu trục → R AbaBot thắng |
| 4 Đoán | `04_guessing.html` | 4-1 Đoán trọng lượng bị che · 4-2 Autoencoder · 4-3 Tìm láng giềng trên bản đồ · 4-4 Cảnh báo ngoài phạm vi đã học | PCA vs autoencoder → R AbaBot thắng |
| Chương cuối · Phòng luyện tập | `practice/index.html` | Mô phỏng vận hành chợ cá: sắp xếp kệ · bản đồ cá · bàn kiểm tra (9 nhiệm vụ) | — |

## Số liệu chính (tái tạo từ code/analysis.py)

| Cái gì | Giá trị |
|---|---|
| Tỉ lệ láng giềng gần nhất cùng loài (đơn vị gốc → chuẩn hóa) | 78.9% → 92.3% |
| Silhouette k-means k=3 tỉ lệ hình thể / điểm đối chiếu nhãn (ARI) | 0.680 / 0.609 (chia bằng 6 giá trị ở đơn vị gốc thì ARI 0.109) |
| Phương sai giải thích PCA PC1 / PC1+PC2 | 87.6% / 96.1% |
| Sai số trung bình khi đoán trọng lượng bị che (nếu đoán bằng trung bình) | 48.7g (318.8g) |
| Sai số tái tạo khi kiểm tra autoencoder 6-16-2-16-6 / PCA hai trục | 0.0102 / 0.0581 |
| Tỉ lệ đúng khi tìm 5 láng giềng trên bản đồ không nhãn (chỉ với 7 nhãn) | 83.1% (45.9%) |
| So sánh học có giám sát: KNN (1 láng giềng) / hồi quy logistic, kiểm định chéo 5 gấp theo từng con cá | 92.0% / 89.8% |

## Chỗ khác so với bản gốc

- Đã đổi phương sai giải thích PC1 87,8% trên slide gốc thành **87,6%** do tính lại trên cùng dữ liệu (chương 3, mục 3-3).
- Đã đổi câu gốc "như dữ liệu cá, nếu thường gập theo đường thẳng thì PCA là đủ" thành **"nếu quan hệ cong như trọng lượng, gấp theo đường cong (autoencoder) tái tạo tốt hơn"** cho khớp với kết quả tính lại (sai số tái tạo autoencoder khoảng 1/6 PCA) (chương 4, mục 4-2).
- "Mâm" trong bản gốc (cụm) được gọi trong chuỗi này là **"túi"**.
- Ví dụ khuôn mặt (khuôn mặt riêng, chính diện và nghiêng) trong bản gốc chỉ mô tả bằng lời, không có hình; cùng nguyên lý được chuyển sang bản đồ cá và cảnh báo "ngoài phạm vi đã học".

## Thư mục

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Dữ liệu

Dữ liệu gốc là Kaggle "Fish market" (Aung Pyae, 159 con thuộc 7 loài). Trong chuỗi học có giám sát, chúng tôi nhân lên thành 1.590 hàng bằng phân phối chuẩn giữ trung bình và phương sai theo loài, rồi bỏ 1 hàng trọng lượng 0 và 35 hàng trùng lặp để còn 1.554 con. Cá nhân bản từ cùng một gốc có cùng `seed_id`, và khi chia học·kiểm tra không tách nhóm này ra.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## Nguyên tắc ghi số

- Đồ thị ghi "dữ liệu thật" vẽ đủ 1.554 con. "Giá trị scikit-learn" là kết quả của `code/analysis.py`; các thí nghiệm khác do trang tự tính trên trình duyệt (chữ số thập phân thứ ba có thể khác do điểm khởi đầu của k-means).
- Nhãn loài không dùng để học, chỉ dùng để chấm điểm và đối chiếu.
- Sai số đo, cá lạ và thời gian kiểm tra trong phòng luyện tập là giá trị minh họa. Chỉ dùng cho giáo dục, không phải khuyến nghị kinh doanh hay đầu tư.

## Bản quyền

Tên, thiết lập và hình vẽ của nhân vật (Tiến sĩ · Trợ lý Haru · Nhà nghiên cứu Ruồi giấm · AbaBot · Thực tập sinh Sia · Thực tập sinh Moa) thuộc bản quyền An Sangsun và không được sử dụng khi chưa có phép. Dữ liệu tuân theo điều kiện của nguồn gốc. Giấy phép cho nội dung trang và mã do tác giả quyết định.

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 无监督学习鱼类研究室 — 不靠标签也能分类的AI（unsupervised_fish_lab）

> 没有答案表，能否找到数据中隐藏的形状？

这是一个连载讲解系列，把在鱼市场测量的1,554条鱼的**物种标签盖住**，只用六个测量值（体重、三种长度、高度、宽度）从零学习无监督学习。博士、助手Haru、果蝇研究员、算盘宝主持，实习生茉雅在每章以「监督学习笔记」对比前一系列（用同样的鱼进行物种预测的监督学习）和本次要学的内容。所有图表和表格都在页面中用真实数据直接计算。

- 网站：https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html
- 代码仓库：https://github.com/adminmrobo/unsupervised_fish_lab
- 前一系列（监督学习）：[用Fish Market Data轻松学机器学习](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- 领域：人工智能（无监督学习 · 聚类 · 降维 · 自监督学习）

作者：安相善（www.ahnboat.xyz）· M-Robo 公司 CEO

## 语言

本系列有韩语原版和6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩语页面时，如果浏览器语言是支持的语言，会跳转到对应语言版本。通过翻译版网址访问时则直接打开。
- 在网址末尾加上 `?lang=en` 之类可直接打开该语言。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 目录

| 章 | 文件 | 步骤 | 对决 |
|---|---|---|---|
| 目录 | `index.html` | 三句话说明 · 研究室成员 · 监督与无监督对比 · 目录 · 对决战绩 · 数据 | — |
| 1 没有答案表也能学 | `01_no_answer_key.html` | 1-1 三种学习方法 · 1-2 距离 · 1-3 标准化 | 要不要做标准化？ → F 果蝇胜 |
| 2 分组 | `02_grouping.html` | 2-1 k均值 · 2-2 肘部法 · 2-3 轮廓系数 · 2-4 层次聚类 · 2-5 三类体型与命名 | 3个口袋 vs 7个口袋 → F 果蝇胜 |
| 3 压缩 | `03_folding.html` | 3-1 重叠的信息 · 3-2 延伸最远的方向 · 3-3 PCA四步 · 3-4 鱼类地图 · 3-5 还原 | 两轴 vs 六轴全部 → R 算盘宝胜 |
| 4 猜测 | `04_guessing.html` | 4-1 遮住体重猜测 · 4-2 自编码器 · 4-3 地图上找邻居 · 4-4 学过范围外的警报 | PCA vs 自编码器 → R 算盘宝胜 |
| 最后一章 · 实战练习场 | `practice/index.html` | 鱼市场运营模拟器：货架整理 · 鱼类地图 · 验收台（共9个任务） | — |

## 关键数字（code/analysis.py 复现）

| 内容 | 数值 |
|---|---|
| 最近邻属于同一物种的比例（原始单位 → 标准化） | 78.9% → 92.3% |
| 体形比例 k-均值 k=3 轮廓系数 / 对照分数（ARI） | 0.680 / 0.609（用原始单位6个则 ARI 为0.109） |
| PCA 解释方差 PC1 / PC1+PC2 | 87.6% / 96.1% |
| 遮住体重猜测测试的平均误差（用平均值猜时） | 48.7g (318.8g) |
| 测试还原误差 自编码器6-16-2-16-6 / PCA两轴 | 0.0102 / 0.0581 |
| 无标签地图上5个邻居的正确率（仅7张标签时） | 83.1% (45.9%) |
| 监督学习对比：KNN（邻居1）/ 逻辑回归，按鱼的5折交叉验证 | 92.0% / 89.8% |

## 与原始资料不同的地方

- 原始讲义幻灯片中的PC1解释方差87.8%，已按同一数据重新计算为**87.6%**（第3章3-3）。
- 原始资料中“像鱼类数据这样通常沿直线弯曲，用PCA就够了”的说法，根据重新计算结果（自编码器的还原误差约为PCA的1/6），改为**“有像体重那样弯曲的关系时，曲线压缩（自编码器）更利于还原”**（第4章4-2）。
- 原始资料中的“舞台”（聚类）在本系列中称为**“口袋”**。
- 原始资料中的人脸照片例子（特征脸、正面与侧面）只用文字说明，没有配图，同样的原理转移到了鱼类地图和“学过范围外”警报上。

## 文件夹

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 数据

原始数据是Kaggle “Fish market”（Aung Pyae，7种159条鱼）。在监督学习系列中，保持各物种均值与方差并按正态分布扩增，得到1,590行，去掉体重为0的1行和与之相同的35行，共使用1,554条。从同一原始数据扩增出的鱼拥有相同的 `seed_id`，划分训练与测试时不会把这一组拆开。

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## 数字标注原则

- 标为“实际数据”的图表使用全部1,554条鱼绘制。“scikit-learn值”来自 `code/analysis.py` 的结果，其余实验由页面在浏览器中直接计算（因k-均值起始点方式不同，小数点第三位可能略有差异）。
- 物种标签不用于学习，只用于评分和对照。
- 实战练习场中的测量误差、异常鱼和验收时间为说明用的示例值。仅供教学，不是经营·投资建议。

## 版权

角色（博士、助手Haru、果蝇研究员、算盘宝、实习生西娅、实习生茉雅）的名称、设定和插画版权归安相善所有，未经许可不得使用。数据遵循原始来源的条件。页面正文与代码的许可由作者决定。

---

<a id="en"></a>

# Unsupervised Learning Fish Lab — AI That Finds Patterns Without Labels (unsupervised_fish_lab)

> Without an answer key, can we still find hidden shapes in the data?

This is a lab commentary series that teaches unsupervised learning from the ground up, using 1,554 fish weighed at the fish market with **their species labels covered**, and only six measurements (weight, three lengths, height, width). The Doctor, assistant Haru, the Fruit Fly Researcher, and AbaBot guide the series, and intern Moa shows in each chapter's "Supervised learning note" how the previous series (predicting species from the same fish) compares with what we're learning now. Every graph and table is computed directly from real data on the page.

- Site: https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html
- Repository: https://github.com/adminmrobo/unsupervised_fish_lab
- Previous series (supervised learning): [Machine Learning Made Easy with Fish Market Data](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- Field: Artificial intelligence (unsupervised learning · clustering · dimensionality reduction · self-supervised learning)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc.

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector at the top of the menu, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switch: when you first open the Korean page, if your browser language is a supported language, the page moves to that language's version. Opening a translated address opens it as is.
- Adding `?lang=en` (for example) to the end of the URL opens that language directly.
- Translated files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Chapter | Files | Stage | Showdown |
|---|---|---|---|
| Contents | `index.html` | Three-line guide · Lab members · Comparing supervised and unsupervised learning · Contents · Showdown record · Data | — |
| 1 Learning without an answer key | `01_no_answer_key.html` | 1-1 Three ways to learn · 1-2 Distance · 1-3 Standardization | Should we standardize or not? → F Fruit Fly wins |
| 2 Grouping | `02_grouping.html` | 2-1 k均值 · 2-2 肘部法 · 2-3 轮廓系数 · 2-4 层次聚类 · 2-5 三类体型与命名 | 3 pockets vs 7 pockets → F Fruit Fly wins |
| 3 Folding | `03_folding.html` | 3-1 Overlapping information · 3-2 The direction of greatest spread · 3-3 Four steps of PCA · 3-4 Fish map · 3-5 Reconstruction | Two axes vs six axes → R AbaBot wins |
| 4 Predicting | `04_guessing.html` | 4-1 Predicting hidden weight · 4-2 Autoencoder · 4-3 Finding neighbors on the map · 4-4 Alerts for beyond what was learned | PCA vs autoencoder → R AbaBot wins |
| Final chapter · Practice Lab | `practice/index.html` | Fish Market Operations Simulator: organize shelves · fish map · inspection desk (9 missions) | — |

## Key numbers (reproduced by code/analysis.py)

| Item | Value |
|---|---|
| Share of nearest neighbors in the same species (raw units → standardized) | 78.9% → 92.3% |
| Body-shape ratio k-means k=3 silhouette / name-tag agreement (ARI) | 0.680 / 0.609 (splitting into 6 raw-unit measurements gives an ARI of 0.109) |
| PCA variance explained PC1 / PC1+PC2 | 87.6% / 96.1% |
| Mean error when predicting hidden weight on the test set (guessing the average) | 48.7g (318.8g) |
| Held-out reconstruction error: autoencoder 6-16-2-16-6 / PCA two axes | 0.0102 / 0.0581 |
| Accuracy of 5 nearest neighbors on the map without name tags (with 7 name-tagged fish only) | 83.1% (45.9%) |
| Supervised comparison: KNN (1 neighbor) / logistic regression, 5-fold cross-validation by fish | 92.0% / 89.8% |

## Where this differs from the original

- We changed the PC1 explained variance of 87.8% on the original slides to **87.6%**, the value recomputed on the same data (Chapter 3, section 3-3).
- We changed the original's "if data bends mostly in a straight line, as with fish, PCA is enough" to **"if the relationship curves, as weight does, folding along a curve (an autoencoder) is better for reconstruction"** (Chapter 4, section 4-2), to match the recomputed result (the autoencoder's reconstruction error is about 1/6 of PCA's).
- In this series the original's "stage" (cluster) is called a **"pocket."**
- The original's face-photo example (eigenfaces, frontal and side views) is explained in words without pictures, and the same principle is carried over to the fish map and the "beyond what was learned" alert.

## Folder

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Data

The source data is the Kaggle "Fish market" dataset (Aung Pyae, 159 fish, 7 species). In the supervised series we made 1,590 rows by augmenting with normal distributions that keep each species' mean and variance; we then removed 1 row with weight 0 and 35 rows identical to it, using 1,554 fish. Fish augmented from the same original share a `seed_id`, and when we split into training and test sets we never separate that group.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## Principles for displaying numbers

- Graphs marked "Real data" plot all 1,554 fish as they are. "scikit-learn values" come from the results of `code/analysis.py`; the other experiments are computed in the browser on the page (the third decimal may differ due to differences in k-means starting points).
- The species name tags are not used for training; they are used only for grading and checking.
- The measurement error, odd fish, and inspection times in the practice lab are illustrative example values. This is for education and not management or investment advice.

## Copyright

The names, settings, and illustrations of the characters (Doctor, Assistant Haru, Fruit Fly Researcher, AbaBot, Intern Sia, Intern Moa) belong to Ahn Sangsun and may not be used without permission. The data follows the conditions of its original source. The license for the page text and code is set by the author.

---

<a id="zh"></a>

# 无监督学习鱼类研究室 — 不靠标签也能分类的AI（unsupervised_fish_lab）

> 没有答案表，能否找到数据中隐藏的形状？

这是一个连载讲解系列，把在鱼市场测量的1,554条鱼的**物种标签盖住**，只用六个测量值（体重、三种长度、高度、宽度）从零学习无监督学习。博士、助手Haru、果蝇研究员、算盘宝主持，实习生茉雅在每章以「监督学习笔记」对比前一系列（用同样的鱼进行物种预测的监督学习）和本次要学的内容。所有图表和表格都在页面中用真实数据直接计算。

- 网站：https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html
- 代码仓库：https://github.com/adminmrobo/unsupervised_fish_lab
- 前一系列（监督学习）：[用Fish Market Data轻松学机器学习](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- 领域：人工智能（无监督学习 · 聚类 · 降维 · 自监督学习）

作者：安相善（www.ahnboat.xyz）· M-Robo 公司 CEO

## 语言

本系列有韩语原版和6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩语页面时，如果浏览器语言是支持的语言，会跳转到对应语言版本。通过翻译版网址访问时则直接打开。
- 在网址末尾加上 `?lang=en` 之类可直接打开该语言。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 目录

| 章 | 文件 | 步骤 | 对决 |
|---|---|---|---|
| 目录 | `index.html` | 三句话说明 · 研究室成员 · 监督与无监督对比 · 目录 · 对决战绩 · 数据 | — |
| 1 没有答案表也能学 | `01_no_answer_key.html` | 1-1 三种学习方法 · 1-2 距离 · 1-3 标准化 | 要不要做标准化？ → F 果蝇胜 |
| 2 分组 | `02_grouping.html` | 2-1 k均值 · 2-2 肘部法 · 2-3 轮廓系数 · 2-4 层次聚类 · 2-5 三类体型与命名 | 3个口袋 vs 7个口袋 → F 果蝇胜 |
| 3 压缩 | `03_folding.html` | 3-1 重叠的信息 · 3-2 延伸最远的方向 · 3-3 PCA四步 · 3-4 鱼类地图 · 3-5 还原 | 两轴 vs 六轴全部 → R 算盘宝胜 |
| 4 猜测 | `04_guessing.html` | 4-1 遮住体重猜测 · 4-2 自编码器 · 4-3 地图上找邻居 · 4-4 学过范围外的警报 | PCA vs 自编码器 → R 算盘宝胜 |
| 最后一章 · 实战练习场 | `practice/index.html` | 鱼市场运营模拟器：货架整理 · 鱼类地图 · 验收台（共9个任务） | — |

## 关键数字（code/analysis.py 复现）

| 内容 | 数值 |
|---|---|
| 最近邻属于同一物种的比例（原始单位 → 标准化） | 78.9% → 92.3% |
| 体形比例 k-均值 k=3 轮廓系数 / 对照分数（ARI） | 0.680 / 0.609（用原始单位6个则 ARI 为0.109） |
| PCA 解释方差 PC1 / PC1+PC2 | 87.6% / 96.1% |
| 遮住体重猜测测试的平均误差（用平均值猜时） | 48.7g (318.8g) |
| 测试还原误差 自编码器6-16-2-16-6 / PCA两轴 | 0.0102 / 0.0581 |
| 无标签地图上5个邻居的正确率（仅7张标签时） | 83.1% (45.9%) |
| 监督学习对比：KNN（邻居1）/ 逻辑回归，按鱼的5折交叉验证 | 92.0% / 89.8% |

## 与原始资料不同的地方

- 原始讲义幻灯片中的PC1解释方差87.8%，已按同一数据重新计算为**87.6%**（第3章3-3）。
- 原始资料中“像鱼类数据这样通常沿直线弯曲，用PCA就够了”的说法，根据重新计算结果（自编码器的还原误差约为PCA的1/6），改为**“有像体重那样弯曲的关系时，曲线压缩（自编码器）更利于还原”**（第4章4-2）。
- 原始资料中的“舞台”（聚类）在本系列中称为**“口袋”**。
- 原始资料中的人脸照片例子（特征脸、正面与侧面）只用文字说明，没有配图，同样的原理转移到了鱼类地图和“学过范围外”警报上。

## 文件夹

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 数据

原始数据是Kaggle “Fish market”（Aung Pyae，7种159条鱼）。在监督学习系列中，保持各物种均值与方差并按正态分布扩增，得到1,590行，去掉体重为0的1行和与之相同的35行，共使用1,554条。从同一原始数据扩增出的鱼拥有相同的 `seed_id`，划分训练与测试时不会把这一组拆开。

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## 数字标注原则

- 标为“实际数据”的图表使用全部1,554条鱼绘制。“scikit-learn值”来自 `code/analysis.py` 的结果，其余实验由页面在浏览器中直接计算（因k-均值起始点方式不同，小数点第三位可能略有差异）。
- 物种标签不用于学习，只用于评分和对照。
- 实战练习场中的测量误差、异常鱼和验收时间为说明用的示例值。仅供教学，不是经营·投资建议。

## 版权

角色（博士、助手Haru、果蝇研究员、算盘宝、实习生西娅、实习生茉雅）的名称、设定和插画版权归安相善所有，未经许可不得使用。数据遵循原始来源的条件。页面正文与代码的许可由作者决定。

---

<a id="ja"></a>

# 教師なし学習 魚の研究室 — 名札なしで当てるAI（unsupervised_fish_lab）

> 答えの表がなくても、データの中に隠れた形を見つけられるだろうか？

魚市場で測った魚1,554匹の**種の名札を隠し**、測定値六つ（重さ・長さ三種・高さ・幅）だけで教師なし学習を基礎から学ぶ研究室の解説シリーズです。博士・助手のハル・ショウジョウバエ研究員・アバボットが進行し、インターンのモアが各章で「教師あり学習ノート」として前のシリーズ（同じ魚で種を当てた教師あり学習）と今学んでいることを並べて示します。すべての図と表は、ページ上で実データを使って直接計算します。

- サイト：https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html
- リポジトリ：https://github.com/adminmrobo/unsupervised_fish_lab
- 前のシリーズ（教師あり学習）：[Fish Market Dataで手軽に学ぶ機械学習](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- 分野：人工知能（教師なし学習 · クラスタリング · 次元削減 · 自己教師あり学習）

執筆 · アン・サンソン（www.ahnboat.xyz） · (株)M-Robo 代表

## 言語

このシリーズは韓国語の原本と、外国語版6つで読めます。

- 選び方：画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ったとき、ブラウザの言語が対応言語なら、その言語版に移動します。翻訳版のURLから入ったときはそのまま開きます。
- URLの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 目次

| 章 | ファイル | 段階 | 対決 |
|---|---|---|---|
| 目次 | `index.html` | 3行案内 · 研究室のメンバー · 教師あり学習と教師なし学習の比較 · 目次 · 対決の戦績 · データ | — |
| 1 答えの表なしで学ぶ | `01_no_answer_key.html` | 1-1 三つの学び方 · 1-2 距離 · 1-3 標準化 | 標準化をするか、しないか → F ショウジョウバエの勝ち |
| 2 まとめる | `02_grouping.html` | 2-1 k平均 · 2-2 エルボー · 2-3 シルエット · 2-4 階層クラスタリング · 2-5 体型の三つの枝と名札 | かごの数 3個 vs 7個 → F ショウジョウバエの勝ち |
| 3 折りたたむ | `03_folding.html` | 3-1 重なった情報 · 3-2 最も長く伸びた方向 · 3-3 PCA四つのステップ · 3-4 魚の地図 · 3-5 復元 | 二軸 vs 六軸 → R アバボットの勝ち |
| 4 当てる | `04_guessing.html` | 4-1 隠れた重さを当てる · 4-2 オートエンコーダー · 4-3 地図上の隣人探し · 4-4 学んだ範囲外の警告 | PCA vs オートエンコーダー → R アバボットの勝ち |
| 最終章 · 実践演習場 | `practice/index.html` | 魚市場運営シミュレーター：売り場の整理 · 魚の地図 · 検収台（ミッション9つ） | — |

## 主要な数字（code/analysis.py で再現）

| 何を | 値 |
|---|---|
| 最も近い隣人が同じ種である割合（元の単位 → 標準化） | 78.9% → 92.3% |
| 体型の比率 k-平均 k=3 のシルエット / 名札照合の点（ARI） | 0.680 / 0.609（元の単位6つで分けると ARI 0.109） |
| PCA 説明された分散 PC1 / PC1+PC2 | 87.6% / 96.1% |
| 隠れた重さを当てるテストの平均のずれ（平均で当てた場合） | 48.7g (318.8g) |
| テストの復元誤差 オートエンコーダー 6-16-2-16-6 / PCA 二軸 | 0.0102 / 0.0581 |
| 名札なしで描いた地図の上の隣人5匹の正答率（名札7枚だけの場合） | 83.1% (45.9%) |
| 教師あり学習の比較：KNN（隣人1） / ロジスティック回帰、魚単位5分割交差検証 | 92.0% / 89.8% |

## 元の資料と違えた箇所

- 元資料のスライドにあった PC1 の説明された分散 87.8% を、同じデータで計算し直した **87.6%** に変えました（3章 3-3）。
- 元資料の「魚のデータのように大抵は直線で折り畳めるならPCAで十分」を、計算し直した結果（オートエンコーダーの復元誤差はPCAの約1/6）に合わせて、**「重さのように曲がった関係があるなら、曲線で折りたたむ（オートエンコーダー）方が復元に有利」**に変えました（4章 4-2）。
- 元資料の「舞台」（クラスタ）を、このシリーズでは**「かご」**と呼びます。
- 元資料の顔写真の例（固有の顔、正面・横顔）は絵なしで言葉だけで説明し、同じ原理を魚の地図と「学んだ範囲外」の警告に移しました。

## フォルダ

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## データ

元のデータは Kaggle "Fish market"（Aung Pyae、魚7種159匹）です。教師あり学習シリーズで、種ごとの平均・分散を保って正規分布で増やした1,590行を作り、重さ0の1行と同じ35行を除いた1,554匹を使います。同じ元データから増やした魚は同じ `seed_id` を持ち、学習・テストに分けるときはこのまとまりを分けません。

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## 数字表示の原則

- 「実際のデータ」と表示したグラフは1,554匹をそのまま描いています。「scikit-learn の値」は `code/analysis.py` の結果で、残りの実験はページがブラウザ上で直接計算します（k-平均の開始点の違いで小数第3位が異なることがあります）。
- 種の名札は学習には使わず、採点と照合にだけ使います。
- 実践演習場の測定誤差、変わった魚、検収時間は説明用の例の値です。教育用であり、経営・投資の助言ではありません。

## 著作権

キャラクター（博士・助手のハル・ショウジョウバエ研究員・アバボット・インターンのシア・インターンのモア）の名前・設定・絵の著作権はアン・サンソンにあり、許可なく使用できません。データは元の出典の条件に従います。ページ本文とコードのライセンスは作者が定めます。

---

<a id="uz"></a>

# Nazoratsiz o‘rganish baliq tadqiqot xonasi — yorliqsiz topadigan AI (unsupervised_fish_lab)

> Javob kaliti bo‘lmasa ham ma’lumot ichidagi yashirin shaklni topa olamizmi?

Baliq bozorida oʻlchangan 1,554 ta baliqning **tur belgilarini yopib**, oltita oʻlchov qiymati (vazn, uch xil uzunlik, boʻyi, eni) bilan nazoratsiz oʻrganishni asosdan oʻrgatadigan laboratoriya sharhlari seriyasi. Doktor, yordamchi Haru, meva pashshasi tadqiqotchisi va AbaBot olib boradi, stajyor Moa har bobda «Nazoratli oʻrganish daftari» orqali oldingi seriya (xuddi shu baliqlar bilan turni taxmin qilgan nazoratli oʻrganish) va hozir oʻrganilayotgan narsani yonma-yon koʻrsatadi. Barcha grafik va jadvallar sahifada haqiqiy maʼlumotdan toʻgʻridan-toʻgʻri hisoblanadi.

- Sayt: https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html
- Repozitoriy: https://github.com/adminmrobo/unsupervised_fish_lab
- Oldingi seriya (nazoratli o‘rganish): [Fish Market Data bilan oson mashina o‘rganishi](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- Soha: sun’iy intellekt (nazoratsiz o‘rganish · klasterlash · o‘lchamni kamaytirish · o‘z-o‘zini nazorat qilish)

Muallif · Ahn Sangsun (www.ahnboat.xyz) · (MChJ) M-Robo rahbari

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi variantda o‘qilishi mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxati yoki o‘ng pastki 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi kirganda brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, shu tildagi variantga o‘tiladi. Tarjima manziliga kirilsa, o‘sha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Til variantining fayl nomi `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija

| Bob | Fayllar | Bosqich | Bellashuv |
|---|---|---|---|
| Mundarija | `index.html` | 3 qadam yo‘riqnomasi · tadqiqot xonasi a’zolari · nazoratli va nazoratsiz o‘rganishni solishtirish · mundarija · bellashuv hisobi · ma’lumot | — |
| 1 Javob kalitisiz o‘rganish | `01_no_answer_key.html` | 1-1 uch xil o‘rganish usuli · 1-2 masofa · 1-3 standartlashtirish | Standartlashtirish qilishmi, yo‘qmi? → F Pashsha gʻolib |
| 2 Guruhlash | `02_grouping.html` | 2-1 k均值 · 2-2 肘部法 · 2-3 轮廓系数 · 2-4 层次聚类 · 2-5 三类体型与命名 | 3 ta yoki 7 ta xalta → F Pashsha gʻolib |
| 3 Yassilash | `03_folding.html` | 3-1 takrorlangan ma’lumot · 3-2 eng uzun yo‘nalish · 3-3 PCA to‘rt qadam · 3-4 baliq xaritasi · 3-5 tiklash | Ikki o‘q va olti o‘q → R AbaBot gʻolib |
| 4 Taxmin | `04_guessing.html` | 4-1 yashirilgan og‘irlikni topish · 4-2 avtokoder · 4-3 xaritada qo‘shnini topish · 4-4 o‘rganilgan diapazondan tashqari signal | PCA yoki avtokoder → R AbaBot gʻolib |
| Oxirgi bob · Amaliy mashq | `practice/index.html` | Baliq bozori operatsion simulyatori: tokchalarga ajratish · baliq xaritasi · tekshiruv stoli (9 ta vazifa) | — |

## Asosiy raqamlar (code/analysis.py takrori)

| Nima | Qiymat |
|---|---|
| Eng yaqin qo‘shni bir xil tur bo‘lish ulushi (birlik → standartlashtirish) | 78.9% → 92.3% |
| Tana nisbati k-o‘rtacha k=3 siluet / yorliq solishtirish (ARI) | 0.680 / 0.609 (asl 6 o'lchov bilan bo'lsak, ARI 0.109) |
| PCA tushuntirilgan dispersiya PC1 / PC1+PC2 | 87.6% / 96.1% |
| Yashirilgan og‘irlikni taxmin testi o‘rtacha xato (o‘rtacha bilan taxmin qilsak) | 48.7g (318.8g) |
| Sinov tiklash xatosi avtokoder 6-16-2-16-6 / PCA ikki o‘q | 0.0102 / 0.0581 |
| Yorliqsiz chizilgan xaritada 5 qo‘shni to‘g‘riligi (faqat 7 yorliq bo‘lsa) | 83.1% (45.9%) |
| Nazoratli o‘rganish solishtiruvi: KNN (1 qo‘shni) / logistik regressiya, baliq darajasida 5 qatlamli kesishgan tekshiruv | 92.0% / 89.8% |

## Asl manbadan farq qilgan joylar

- Asl slaydda PC1 tushuntirilgan dispersiya 87,8% edi, xuddi shu ma’lumotda qayta hisoblangan **87,6%** bilan almashtirildi (3-bob 3-3).
- Asldagi «baliq ma’lumotidek odatda to‘g‘ri chiziq bo‘ylab egilsa PCA yetarli» gapi, qayta hisoblash natijasiga (avtokoder tiklash xatosi PCA dan taxminan 1/6 ga teng) mos ravishda **«og‘irlik kabi egri bog‘liqlik bo‘lsa, egri yassilash (avtokoder) tiklash uchun foydali»** deb o‘zgartirildi (4-bob 4-2).
- Asldagi «sahna» (klaster) bu seriyada **«xalta»** deb ataladi.
- Asldagi yuz rasmi misoli (xos yuzlar, old va yon ko‘rinish) rasmsiz og‘zaki tushuntirildi, xuddi shu printsip baliq xaritasi va «o‘rganilgan diapazondan tashqari» signaliga ko‘chirildi.

## Papka

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Maʼlumot

Asl maʼlumot Kaggle "Fish market" (Aung Pyae, 7 tur, 159 ta baliq). Nazoratli oʻrganish seriyasida har tur oʻrtacha va dispersiyasini saqlab normal taqsimot bilan koʻpaytirilgan 1,590 qator yaratilgan, vazni 0 boʻlgan 1 qator va unga teng 35 qator olib tashlanib 1,554 ta ishlatiladi. Bir asl maʼlumotdan koʻpaytirilgan baliqlar bir xil `seed_id` ga ega va oʻquv-sinovga boʻlinganda bu guruh boʻlinmaydi.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## Raqamlarni ko‘rsatish qoidasi

- "Haqiqiy maʼlumot" deb belgilangan grafiklar 1,554 ta toʻgʻridan-toʻgʻri chizilgan. "scikit-learn qiymati" — `code/analysis.py` natijasi, qolgan tajribalarni sahifa brauzerda oʻzi hisoblaydi (k-oʻrtacha boshlangʻich nuqta usuli farqi sababli oʻnlik kasrning uchinchi xonasi farq qilishi mumkin).
- Tur yorlig‘i o‘rganishda ishlatilmaydi, faqat baholash va solishtirishda ishlatiladi.
- Amaliy mashqdagi o‘lchov xatosi, g‘alati baliqlar va tekshiruv vaqti o‘quv uchun misol qiymatlar. O‘quv maqsadida, tijorat yoki investitsiya bo‘yicha tavsiya emas.

## Mualliflik huquqi

Personajlar (doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi, AbaBot, stajyor Sia, stajyor Moa) nomi, sozlamasi va rasmlarining mualliflik huquqi Ahn Sangsun’ga tegishli, ruxsatsiz ishlatib bo‘lmaydi. Ma’lumot asl manba shartlariga bo‘ysunadi. Sahifa matni va koddagi litsenziyani muallif belgilaydi.

---

<a id="ru"></a>

# Unsupervised learning fish lab — learning to predict without labels (unsupervised_fish_lab)

> Even without an answer key, can we find hidden shapes in the data?

Это лабораторная серия разборов обучения без учителя с нуля, в которой **скрыты метки видов** 1 554 рыб с рыбного рынка, а используются только шесть измерений (вес, три длины, высота, ширина). Ведут доктор, ассистентка Хару, исследователь-дрозофила и АбаБот, а стажёрка Моа в каждой главе показывает «заметки к обучению с учителем» — что было в предыдущей серии (там те же рыбы, виды угадывались) и что изучаем сейчас. Все графики и таблицы считаются прямо на странице по реальным данным.

- Site: https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html
- Repository: https://github.com/adminmrobo/unsupervised_fish_lab
- Previous series (supervised learning): [Machine learning easily followed with Fish Market Data](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- Field: Artificial intelligence (unsupervised learning · clustering · dimensionality reduction · self-supervised learning)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo

## Language

This series is available in the original Korean and six foreign-language editions.

- How to choose: Pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. The chosen language is remembered in the browser.
- Automatic switching: When you first visit a Korean page, if your browser language is supported, you are moved to that language edition. If you enter through a translated address, it opens as is.
- Add something like `?lang=en` to the end of the address to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Chapter | Файлы | Step | Head-to-head |
|---|---|---|---|
| Contents | `index.html` | 3-line guide · lab members · comparing supervised and unsupervised learning · contents · head-to-head record · data | — |
| 1 Learning without an answer key | `01_no_answer_key.html` | 1-1 Three ways to learn · 1-2 Distance · 1-3 Standardization | Should we standardize or not? → F Fruit fly wins |
| 2 Grouping | `02_grouping.html` | 2-1 k均值 · 2-2 肘部法 · 2-3 轮廓系数 · 2-4 层次聚类 · 2-5 三类体型与命名 | 3 bins vs 7 bins → F Fruit fly wins |
| 3 Folding | `03_folding.html` | 3-1 Overlapping information · 3-2 Direction of greatest stretch · 3-3 Four steps of PCA · 3-4 Fish map · 3-5 Reconstruction | Two axes vs six axes → R AbaBot wins |
| 4 Guessing | `04_guessing.html` | 4-1 Guessing hidden weight · 4-2 Autoencoder · 4-3 Finding neighbors on the map · 4-4 Alerts outside the learned range | PCA vs autoencoder → R AbaBot wins |
| Final chapter · Practice room | `practice/index.html` | Fish market operation simulator: shelf sorting · fish map · inspection desk (9 missions) | — |

## Key numbers (reproduced with code/analysis.py)

| What | Value |
|---|---|
| Share of nearest neighbors from the same species (raw units → standardized) | 78.9% → 92.3% |
| Body-shape ratio k-means k=3 silhouette / name-tag comparison score (ARI) | 0.680 / 0.609 (dividing by six raw-unit measurements gives ARI 0.109) |
| PCA explained variance PC1 / PC1+PC2 | 87.6% / 96.1% |
| Average miss in hidden-weight test (when guessing with the mean) | 48.7g (318.8g) |
| Test reconstruction error autoencoder 6-16-2-16-6 / PCA two axes | 0.0102 / 0.0581 |
| Accuracy of 5 neighbors on the map without name tags (with only 7 name-tag fish) | 83.1% (45.9%) |
| Supervised comparison: KNN (1 neighbor) / logistic regression, fish-level 5-fold cross-validation | 92.0% / 89.8% |

## Where this differs from the original material

- The PC1 explained variance of 87.8% on the original slide was replaced with **87.6%**, recalculated on the same data (Chapter 3, section 3-3).
- The original statement "like fish data, if it bends straight, PCA is usually enough" was replaced with **"if there is a curved relationship like weight, curved folding (autoencoder) is better for reconstruction"**, to match the recalculated result (autoencoder reconstruction error about 1/6 of PCA's) (Chapter 4, section 4-2).
- The original "stage" (cluster) is called **"bag"** in this series.
- The original face-photo example (eigenfaces, front and side views) is explained only in words without pictures, and the same principle was carried over to the fish map and the "outside the learned range" alert.

## Folder

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## данные

Исходные данные — Kaggle «Fish market» (Aung Pyae, 159 рыб 7 видов). В серии по обучению с учителем мы увеличили данные до 1 590 строк нормальным распределением с сохранением средних и дисперсий по видам, затем удалили 1 строку с весом 0 и 35 её точных дубликатов, получилось 1 554 рыбы. Рыбы, увеличенные из одной исходной, имеют одинаковый `seed_id`, и при разбиении на обучающие и проверочные данные эта группа не разрывается.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## Principles for displaying numbers

- Графики с пометкой «реальные данные» нарисованы по всем 1 554 рыбам без изменений. «Значения scikit-learn» — результаты `code/analysis.py`, остальные эксперименты страница считает прямо в браузере (из-за разного выбора начальных точек k-средних в третьем знаке после запятой возможны отличия).
- Species name tags are not used for training, only for grading and comparison.
- The measurement error, unusual fish, and inspection time in the practice room are illustrative example values. They are for education and are not management or investment advice.

## Copyright

The names, settings, and illustrations of the characters (Doctor, assistant Haru, the fruit fly researcher, AbaBot, intern Sia, intern Moa) are copyrighted by Ahn Sangsun and may not be used without permission. The data follows the conditions of its original source. The license for the page text and code is determined by the author.

---

<a id="vi"></a>

# Phòng thí nghiệm cá không nhãn — AI khớp mẫu không cần nhãn (unsupervised_fish_lab)

> Không có bảng đáp án, liệu có tìm được hình mẫu ẩn trong dữ liệu không?

Chuỗi bài giải thích phòng thí nghiệm này dạy học không giám sát từ đầu, với 1.554 con cá đo ở chợ cá, **đã che nhãn loài**, chỉ dùng sáu số đo (trọng lượng, ba chiều dài, chiều cao, chiều rộng). Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt; thực tập sinh Moa, ở mỗi chương, đưa ra "Ghi chú học có giám sát" để so sánh chuỗi trước (học có giám sát dùng cùng loài cá) với chủ đề hiện tại. Mọi đồ thị và bảng đều được tính trực tiếp trên trang bằng dữ liệu thật.

- Trang web: https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html
- Kho mã: https://github.com/adminmrobo/unsupervised_fish_lab
- Chuỗi trước (học có giám sát): [Machine learning dễ theo với Fish Market Data](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- Lĩnh vực: Trí tuệ nhân tạo (học không giám sát · phân cụm · giảm chiều · tự học có giám sát)

Tác giả · An Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo

## Ngôn ngữ

Chuỗi bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: Dùng hộp 🌐 chọn ngôn ngữ ở đầu menu hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu mở địa chỉ bản dịch thì giữ nguyên.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tên file bản dịch có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem |
|---|---|---|
| 한국어 | `index.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Mục lục

| Chương | Tệp | Bước | Đối đầu |
|---|---|---|---|
| Mục lục | `index.html` | Hướng dẫn 3 dòng · Thành viên phòng thí nghiệm · So sánh học có giám sát và không giám sát · Mục lục · Thành tích đối đầu · Dữ liệu | — |
| 1 Học không cần đáp án | `01_no_answer_key.html` | 1-1 Ba cách học · 1-2 Khoảng cách · 1-3 Chuẩn hóa | Có nên chuẩn hóa không? → F Ruồi giấm thắng |
| 2 Gom nhóm | `02_grouping.html` | 2-1 k均值 · 2-2 肘部法 · 2-3 轮廓系数 · 2-4 层次聚类 · 2-5 三类体型与命名 | 3 túi vs 7 túi → F Ruồi giấm thắng |
| 3 Gấp | `03_folding.html` | 3-1 Thông tin trùng lặp · 3-2 Hướng kéo dài nhất · 3-3 PCA bốn bước · 3-4 Bản đồ cá · 3-5 Tái tạo | Hai trục vs sáu trục → R AbaBot thắng |
| 4 Đoán | `04_guessing.html` | 4-1 Đoán trọng lượng bị che · 4-2 Autoencoder · 4-3 Tìm láng giềng trên bản đồ · 4-4 Cảnh báo ngoài phạm vi đã học | PCA vs autoencoder → R AbaBot thắng |
| Chương cuối · Phòng luyện tập | `practice/index.html` | Mô phỏng vận hành chợ cá: sắp xếp kệ · bản đồ cá · bàn kiểm tra (9 nhiệm vụ) | — |

## Số liệu chính (tái tạo từ code/analysis.py)

| Cái gì | Giá trị |
|---|---|
| Tỉ lệ láng giềng gần nhất cùng loài (đơn vị gốc → chuẩn hóa) | 78.9% → 92.3% |
| Silhouette k-means k=3 tỉ lệ hình thể / điểm đối chiếu nhãn (ARI) | 0.680 / 0.609 (chia bằng 6 giá trị ở đơn vị gốc thì ARI 0.109) |
| Phương sai giải thích PCA PC1 / PC1+PC2 | 87.6% / 96.1% |
| Sai số trung bình khi đoán trọng lượng bị che (nếu đoán bằng trung bình) | 48.7g (318.8g) |
| Sai số tái tạo khi kiểm tra autoencoder 6-16-2-16-6 / PCA hai trục | 0.0102 / 0.0581 |
| Tỉ lệ đúng khi tìm 5 láng giềng trên bản đồ không nhãn (chỉ với 7 nhãn) | 83.1% (45.9%) |
| So sánh học có giám sát: KNN (1 láng giềng) / hồi quy logistic, kiểm định chéo 5 gấp theo từng con cá | 92.0% / 89.8% |

## Chỗ khác so với bản gốc

- Đã đổi phương sai giải thích PC1 87,8% trên slide gốc thành **87,6%** do tính lại trên cùng dữ liệu (chương 3, mục 3-3).
- Đã đổi câu gốc "như dữ liệu cá, nếu thường gập theo đường thẳng thì PCA là đủ" thành **"nếu quan hệ cong như trọng lượng, gấp theo đường cong (autoencoder) tái tạo tốt hơn"** cho khớp với kết quả tính lại (sai số tái tạo autoencoder khoảng 1/6 PCA) (chương 4, mục 4-2).
- "Mâm" trong bản gốc (cụm) được gọi trong chuỗi này là **"túi"**.
- Ví dụ khuôn mặt (khuôn mặt riêng, chính diện và nghiêng) trong bản gốc chỉ mô tả bằng lời, không có hình; cùng nguyên lý được chuyển sang bản đồ cá và cảnh báo "ngoài phạm vi đã học".

## Thư mục

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Dữ liệu

Dữ liệu gốc là Kaggle "Fish market" (Aung Pyae, 159 con thuộc 7 loài). Trong chuỗi học có giám sát, chúng tôi nhân lên thành 1.590 hàng bằng phân phối chuẩn giữ trung bình và phương sai theo loài, rồi bỏ 1 hàng trọng lượng 0 và 35 hàng trùng lặp để còn 1.554 con. Cá nhân bản từ cùng một gốc có cùng `seed_id`, và khi chia học·kiểm tra không tách nhóm này ra.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## Nguyên tắc ghi số

- Đồ thị ghi "dữ liệu thật" vẽ đủ 1.554 con. "Giá trị scikit-learn" là kết quả của `code/analysis.py`; các thí nghiệm khác do trang tự tính trên trình duyệt (chữ số thập phân thứ ba có thể khác do điểm khởi đầu của k-means).
- Nhãn loài không dùng để học, chỉ dùng để chấm điểm và đối chiếu.
- Sai số đo, cá lạ và thời gian kiểm tra trong phòng luyện tập là giá trị minh họa. Chỉ dùng cho giáo dục, không phải khuyến nghị kinh doanh hay đầu tư.

## Bản quyền

Tên, thiết lập và hình vẽ của nhân vật (Tiến sĩ · Trợ lý Haru · Nhà nghiên cứu Ruồi giấm · AbaBot · Thực tập sinh Sia · Thực tập sinh Moa) thuộc bản quyền An Sangsun và không được sử dụng khi chưa có phép. Dữ liệu tuân theo điều kiện của nguồn gốc. Giấy phép cho nội dung trang và mã do tác giả quyết định.

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 教師なし学習 魚の研究室 — 名札なしで当てるAI（unsupervised_fish_lab）

> 答えの表がなくても、データの中に隠れた形を見つけられるだろうか？

魚市場で測った魚1,554匹の**種の名札を隠し**、測定値六つ（重さ・長さ三種・高さ・幅）だけで教師なし学習を基礎から学ぶ研究室の解説シリーズです。博士・助手のハル・ショウジョウバエ研究員・アバボットが進行し、インターンのモアが各章で「教師あり学習ノート」として前のシリーズ（同じ魚で種を当てた教師あり学習）と今学んでいることを並べて示します。すべての図と表は、ページ上で実データを使って直接計算します。

- サイト：https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html
- リポジトリ：https://github.com/adminmrobo/unsupervised_fish_lab
- 前のシリーズ（教師あり学習）：[Fish Market Dataで手軽に学ぶ機械学習](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- 分野：人工知能（教師なし学習 · クラスタリング · 次元削減 · 自己教師あり学習）

執筆 · アン・サンソン（www.ahnboat.xyz） · (株)M-Robo 代表

## 言語

このシリーズは韓国語の原本と、外国語版6つで読めます。

- 選び方：画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ったとき、ブラウザの言語が対応言語なら、その言語版に移動します。翻訳版のURLから入ったときはそのまま開きます。
- URLの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 目次

| 章 | ファイル | 段階 | 対決 |
|---|---|---|---|
| 目次 | `index.html` | 3行案内 · 研究室のメンバー · 教師あり学習と教師なし学習の比較 · 目次 · 対決の戦績 · データ | — |
| 1 答えの表なしで学ぶ | `01_no_answer_key.html` | 1-1 三つの学び方 · 1-2 距離 · 1-3 標準化 | 標準化をするか、しないか → F ショウジョウバエの勝ち |
| 2 まとめる | `02_grouping.html` | 2-1 k平均 · 2-2 エルボー · 2-3 シルエット · 2-4 階層クラスタリング · 2-5 体型の三つの枝と名札 | かごの数 3個 vs 7個 → F ショウジョウバエの勝ち |
| 3 折りたたむ | `03_folding.html` | 3-1 重なった情報 · 3-2 最も長く伸びた方向 · 3-3 PCA四つのステップ · 3-4 魚の地図 · 3-5 復元 | 二軸 vs 六軸 → R アバボットの勝ち |
| 4 当てる | `04_guessing.html` | 4-1 隠れた重さを当てる · 4-2 オートエンコーダー · 4-3 地図上の隣人探し · 4-4 学んだ範囲外の警告 | PCA vs オートエンコーダー → R アバボットの勝ち |
| 最終章 · 実践演習場 | `practice/index.html` | 魚市場運営シミュレーター：売り場の整理 · 魚の地図 · 検収台（ミッション9つ） | — |

## 主要な数字（code/analysis.py で再現）

| 何を | 値 |
|---|---|
| 最も近い隣人が同じ種である割合（元の単位 → 標準化） | 78.9% → 92.3% |
| 体型の比率 k-平均 k=3 のシルエット / 名札照合の点（ARI） | 0.680 / 0.609（元の単位6つで分けると ARI 0.109） |
| PCA 説明された分散 PC1 / PC1+PC2 | 87.6% / 96.1% |
| 隠れた重さを当てるテストの平均のずれ（平均で当てた場合） | 48.7g (318.8g) |
| テストの復元誤差 オートエンコーダー 6-16-2-16-6 / PCA 二軸 | 0.0102 / 0.0581 |
| 名札なしで描いた地図の上の隣人5匹の正答率（名札7枚だけの場合） | 83.1% (45.9%) |
| 教師あり学習の比較：KNN（隣人1） / ロジスティック回帰、魚単位5分割交差検証 | 92.0% / 89.8% |

## 元の資料と違えた箇所

- 元資料のスライドにあった PC1 の説明された分散 87.8% を、同じデータで計算し直した **87.6%** に変えました（3章 3-3）。
- 元資料の「魚のデータのように大抵は直線で折り畳めるならPCAで十分」を、計算し直した結果（オートエンコーダーの復元誤差はPCAの約1/6）に合わせて、**「重さのように曲がった関係があるなら、曲線で折りたたむ（オートエンコーダー）方が復元に有利」**に変えました（4章 4-2）。
- 元資料の「舞台」（クラスタ）を、このシリーズでは**「かご」**と呼びます。
- 元資料の顔写真の例（固有の顔、正面・横顔）は絵なしで言葉だけで説明し、同じ原理を魚の地図と「学んだ範囲外」の警告に移しました。

## フォルダ

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## データ

元のデータは Kaggle "Fish market"（Aung Pyae、魚7種159匹）です。教師あり学習シリーズで、種ごとの平均・分散を保って正規分布で増やした1,590行を作り、重さ0の1行と同じ35行を除いた1,554匹を使います。同じ元データから増やした魚は同じ `seed_id` を持ち、学習・テストに分けるときはこのまとまりを分けません。

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## 数字表示の原則

- 「実際のデータ」と表示したグラフは1,554匹をそのまま描いています。「scikit-learn の値」は `code/analysis.py` の結果で、残りの実験はページがブラウザ上で直接計算します（k-平均の開始点の違いで小数第3位が異なることがあります）。
- 種の名札は学習には使わず、採点と照合にだけ使います。
- 実践演習場の測定誤差、変わった魚、検収時間は説明用の例の値です。教育用であり、経営・投資の助言ではありません。

## 著作権

キャラクター（博士・助手のハル・ショウジョウバエ研究員・アバボット・インターンのシア・インターンのモア）の名前・設定・絵の著作権はアン・サンソンにあり、許可なく使用できません。データは元の出典の条件に従います。ページ本文とコードのライセンスは作者が定めます。

---

<a id="en"></a>

# Unsupervised Learning Fish Lab — AI That Finds Patterns Without Labels (unsupervised_fish_lab)

> Without an answer key, can we still find hidden shapes in the data?

This is a lab commentary series that teaches unsupervised learning from the ground up, using 1,554 fish weighed at the fish market with **their species labels covered**, and only six measurements (weight, three lengths, height, width). The Doctor, assistant Haru, the Fruit Fly Researcher, and AbaBot guide the series, and intern Moa shows in each chapter's "Supervised learning note" how the previous series (predicting species from the same fish) compares with what we're learning now. Every graph and table is computed directly from real data on the page.

- Site: https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html
- Repository: https://github.com/adminmrobo/unsupervised_fish_lab
- Previous series (supervised learning): [Machine Learning Made Easy with Fish Market Data](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- Field: Artificial intelligence (unsupervised learning · clustering · dimensionality reduction · self-supervised learning)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc.

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector at the top of the menu, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switch: when you first open the Korean page, if your browser language is a supported language, the page moves to that language's version. Opening a translated address opens it as is.
- Adding `?lang=en` (for example) to the end of the URL opens that language directly.
- Translated files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Chapter | Files | Stage | Showdown |
|---|---|---|---|
| Contents | `index.html` | Three-line guide · Lab members · Comparing supervised and unsupervised learning · Contents · Showdown record · Data | — |
| 1 Learning without an answer key | `01_no_answer_key.html` | 1-1 Three ways to learn · 1-2 Distance · 1-3 Standardization | Should we standardize or not? → F Fruit Fly wins |
| 2 Grouping | `02_grouping.html` | 2-1 k平均 · 2-2 エルボー · 2-3 シルエット · 2-4 階層クラスタリング · 2-5 体型の三つの枝と名札 | 3 pockets vs 7 pockets → F Fruit Fly wins |
| 3 Folding | `03_folding.html` | 3-1 Overlapping information · 3-2 The direction of greatest spread · 3-3 Four steps of PCA · 3-4 Fish map · 3-5 Reconstruction | Two axes vs six axes → R AbaBot wins |
| 4 Predicting | `04_guessing.html` | 4-1 Predicting hidden weight · 4-2 Autoencoder · 4-3 Finding neighbors on the map · 4-4 Alerts for beyond what was learned | PCA vs autoencoder → R AbaBot wins |
| Final chapter · Practice Lab | `practice/index.html` | Fish Market Operations Simulator: organize shelves · fish map · inspection desk (9 missions) | — |

## Key numbers (reproduced by code/analysis.py)

| Item | Value |
|---|---|
| Share of nearest neighbors in the same species (raw units → standardized) | 78.9% → 92.3% |
| Body-shape ratio k-means k=3 silhouette / name-tag agreement (ARI) | 0.680 / 0.609 (splitting into 6 raw-unit measurements gives an ARI of 0.109) |
| PCA variance explained PC1 / PC1+PC2 | 87.6% / 96.1% |
| Mean error when predicting hidden weight on the test set (guessing the average) | 48.7g (318.8g) |
| Held-out reconstruction error: autoencoder 6-16-2-16-6 / PCA two axes | 0.0102 / 0.0581 |
| Accuracy of 5 nearest neighbors on the map without name tags (with 7 name-tagged fish only) | 83.1% (45.9%) |
| Supervised comparison: KNN (1 neighbor) / logistic regression, 5-fold cross-validation by fish | 92.0% / 89.8% |

## Where this differs from the original

- We changed the PC1 explained variance of 87.8% on the original slides to **87.6%**, the value recomputed on the same data (Chapter 3, section 3-3).
- We changed the original's "if data bends mostly in a straight line, as with fish, PCA is enough" to **"if the relationship curves, as weight does, folding along a curve (an autoencoder) is better for reconstruction"** (Chapter 4, section 4-2), to match the recomputed result (the autoencoder's reconstruction error is about 1/6 of PCA's).
- In this series the original's "stage" (cluster) is called a **"pocket."**
- The original's face-photo example (eigenfaces, frontal and side views) is explained in words without pictures, and the same principle is carried over to the fish map and the "beyond what was learned" alert.

## Folder

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Data

The source data is the Kaggle "Fish market" dataset (Aung Pyae, 159 fish, 7 species). In the supervised series we made 1,590 rows by augmenting with normal distributions that keep each species' mean and variance; we then removed 1 row with weight 0 and 35 rows identical to it, using 1,554 fish. Fish augmented from the same original share a `seed_id`, and when we split into training and test sets we never separate that group.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## Principles for displaying numbers

- Graphs marked "Real data" plot all 1,554 fish as they are. "scikit-learn values" come from the results of `code/analysis.py`; the other experiments are computed in the browser on the page (the third decimal may differ due to differences in k-means starting points).
- The species name tags are not used for training; they are used only for grading and checking.
- The measurement error, odd fish, and inspection times in the practice lab are illustrative example values. This is for education and not management or investment advice.

## Copyright

The names, settings, and illustrations of the characters (Doctor, Assistant Haru, Fruit Fly Researcher, AbaBot, Intern Sia, Intern Moa) belong to Ahn Sangsun and may not be used without permission. The data follows the conditions of its original source. The license for the page text and code is set by the author.

---

<a id="zh"></a>

# 无监督学习鱼类研究室 — 不靠标签也能分类的AI（unsupervised_fish_lab）

> 没有答案表，能否找到数据中隐藏的形状？

这是一个连载讲解系列，把在鱼市场测量的1,554条鱼的**物种标签盖住**，只用六个测量值（体重、三种长度、高度、宽度）从零学习无监督学习。博士、助手Haru、果蝇研究员、算盘宝主持，实习生茉雅在每章以「监督学习笔记」对比前一系列（用同样的鱼进行物种预测的监督学习）和本次要学的内容。所有图表和表格都在页面中用真实数据直接计算。

- 网站：https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html
- 代码仓库：https://github.com/adminmrobo/unsupervised_fish_lab
- 前一系列（监督学习）：[用Fish Market Data轻松学机器学习](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- 领域：人工智能（无监督学习 · 聚类 · 降维 · 自监督学习）

作者：安相善（www.ahnboat.xyz）· M-Robo 公司 CEO

## 语言

本系列有韩语原版和6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩语页面时，如果浏览器语言是支持的语言，会跳转到对应语言版本。通过翻译版网址访问时则直接打开。
- 在网址末尾加上 `?lang=en` 之类可直接打开该语言。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 目录

| 章 | 文件 | 步骤 | 对决 |
|---|---|---|---|
| 目录 | `index.html` | 三句话说明 · 研究室成员 · 监督与无监督对比 · 目录 · 对决战绩 · 数据 | — |
| 1 没有答案表也能学 | `01_no_answer_key.html` | 1-1 三种学习方法 · 1-2 距离 · 1-3 标准化 | 要不要做标准化？ → F 果蝇胜 |
| 2 分组 | `02_grouping.html` | 2-1 k平均 · 2-2 エルボー · 2-3 シルエット · 2-4 階層クラスタリング · 2-5 体型の三つの枝と名札 | 3个口袋 vs 7个口袋 → F 果蝇胜 |
| 3 压缩 | `03_folding.html` | 3-1 重叠的信息 · 3-2 延伸最远的方向 · 3-3 PCA四步 · 3-4 鱼类地图 · 3-5 还原 | 两轴 vs 六轴全部 → R 算盘宝胜 |
| 4 猜测 | `04_guessing.html` | 4-1 遮住体重猜测 · 4-2 自编码器 · 4-3 地图上找邻居 · 4-4 学过范围外的警报 | PCA vs 自编码器 → R 算盘宝胜 |
| 最后一章 · 实战练习场 | `practice/index.html` | 鱼市场运营模拟器：货架整理 · 鱼类地图 · 验收台（共9个任务） | — |

## 关键数字（code/analysis.py 复现）

| 内容 | 数值 |
|---|---|
| 最近邻属于同一物种的比例（原始单位 → 标准化） | 78.9% → 92.3% |
| 体形比例 k-均值 k=3 轮廓系数 / 对照分数（ARI） | 0.680 / 0.609（用原始单位6个则 ARI 为0.109） |
| PCA 解释方差 PC1 / PC1+PC2 | 87.6% / 96.1% |
| 遮住体重猜测测试的平均误差（用平均值猜时） | 48.7g (318.8g) |
| 测试还原误差 自编码器6-16-2-16-6 / PCA两轴 | 0.0102 / 0.0581 |
| 无标签地图上5个邻居的正确率（仅7张标签时） | 83.1% (45.9%) |
| 监督学习对比：KNN（邻居1）/ 逻辑回归，按鱼的5折交叉验证 | 92.0% / 89.8% |

## 与原始资料不同的地方

- 原始讲义幻灯片中的PC1解释方差87.8%，已按同一数据重新计算为**87.6%**（第3章3-3）。
- 原始资料中“像鱼类数据这样通常沿直线弯曲，用PCA就够了”的说法，根据重新计算结果（自编码器的还原误差约为PCA的1/6），改为**“有像体重那样弯曲的关系时，曲线压缩（自编码器）更利于还原”**（第4章4-2）。
- 原始资料中的“舞台”（聚类）在本系列中称为**“口袋”**。
- 原始资料中的人脸照片例子（特征脸、正面与侧面）只用文字说明，没有配图，同样的原理转移到了鱼类地图和“学过范围外”警报上。

## 文件夹

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 数据

原始数据是Kaggle “Fish market”（Aung Pyae，7种159条鱼）。在监督学习系列中，保持各物种均值与方差并按正态分布扩增，得到1,590行，去掉体重为0的1行和与之相同的35行，共使用1,554条。从同一原始数据扩增出的鱼拥有相同的 `seed_id`，划分训练与测试时不会把这一组拆开。

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## 数字标注原则

- 标为“实际数据”的图表使用全部1,554条鱼绘制。“scikit-learn值”来自 `code/analysis.py` 的结果，其余实验由页面在浏览器中直接计算（因k-均值起始点方式不同，小数点第三位可能略有差异）。
- 物种标签不用于学习，只用于评分和对照。
- 实战练习场中的测量误差、异常鱼和验收时间为说明用的示例值。仅供教学，不是经营·投资建议。

## 版权

角色（博士、助手Haru、果蝇研究员、算盘宝、实习生西娅、实习生茉雅）的名称、设定和插画版权归安相善所有，未经许可不得使用。数据遵循原始来源的条件。页面正文与代码的许可由作者决定。

---

<a id="ja"></a>

# 教師なし学習 魚の研究室 — 名札なしで当てるAI（unsupervised_fish_lab）

> 答えの表がなくても、データの中に隠れた形を見つけられるだろうか？

魚市場で測った魚1,554匹の**種の名札を隠し**、測定値六つ（重さ・長さ三種・高さ・幅）だけで教師なし学習を基礎から学ぶ研究室の解説シリーズです。博士・助手のハル・ショウジョウバエ研究員・アバボットが進行し、インターンのモアが各章で「教師あり学習ノート」として前のシリーズ（同じ魚で種を当てた教師あり学習）と今学んでいることを並べて示します。すべての図と表は、ページ上で実データを使って直接計算します。

- サイト：https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html
- リポジトリ：https://github.com/adminmrobo/unsupervised_fish_lab
- 前のシリーズ（教師あり学習）：[Fish Market Dataで手軽に学ぶ機械学習](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- 分野：人工知能（教師なし学習 · クラスタリング · 次元削減 · 自己教師あり学習）

執筆 · アン・サンソン（www.ahnboat.xyz） · (株)M-Robo 代表

## 言語

このシリーズは韓国語の原本と、外国語版6つで読めます。

- 選び方：画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ったとき、ブラウザの言語が対応言語なら、その言語版に移動します。翻訳版のURLから入ったときはそのまま開きます。
- URLの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 目次

| 章 | ファイル | 段階 | 対決 |
|---|---|---|---|
| 目次 | `index.html` | 3行案内 · 研究室のメンバー · 教師あり学習と教師なし学習の比較 · 目次 · 対決の戦績 · データ | — |
| 1 答えの表なしで学ぶ | `01_no_answer_key.html` | 1-1 三つの学び方 · 1-2 距離 · 1-3 標準化 | 標準化をするか、しないか → F ショウジョウバエの勝ち |
| 2 まとめる | `02_grouping.html` | 2-1 k平均 · 2-2 エルボー · 2-3 シルエット · 2-4 階層クラスタリング · 2-5 体型の三つの枝と名札 | かごの数 3個 vs 7個 → F ショウジョウバエの勝ち |
| 3 折りたたむ | `03_folding.html` | 3-1 重なった情報 · 3-2 最も長く伸びた方向 · 3-3 PCA四つのステップ · 3-4 魚の地図 · 3-5 復元 | 二軸 vs 六軸 → R アバボットの勝ち |
| 4 当てる | `04_guessing.html` | 4-1 隠れた重さを当てる · 4-2 オートエンコーダー · 4-3 地図上の隣人探し · 4-4 学んだ範囲外の警告 | PCA vs オートエンコーダー → R アバボットの勝ち |
| 最終章 · 実践演習場 | `practice/index.html` | 魚市場運営シミュレーター：売り場の整理 · 魚の地図 · 検収台（ミッション9つ） | — |

## 主要な数字（code/analysis.py で再現）

| 何を | 値 |
|---|---|
| 最も近い隣人が同じ種である割合（元の単位 → 標準化） | 78.9% → 92.3% |
| 体型の比率 k-平均 k=3 のシルエット / 名札照合の点（ARI） | 0.680 / 0.609（元の単位6つで分けると ARI 0.109） |
| PCA 説明された分散 PC1 / PC1+PC2 | 87.6% / 96.1% |
| 隠れた重さを当てるテストの平均のずれ（平均で当てた場合） | 48.7g (318.8g) |
| テストの復元誤差 オートエンコーダー 6-16-2-16-6 / PCA 二軸 | 0.0102 / 0.0581 |
| 名札なしで描いた地図の上の隣人5匹の正答率（名札7枚だけの場合） | 83.1% (45.9%) |
| 教師あり学習の比較：KNN（隣人1） / ロジスティック回帰、魚単位5分割交差検証 | 92.0% / 89.8% |

## 元の資料と違えた箇所

- 元資料のスライドにあった PC1 の説明された分散 87.8% を、同じデータで計算し直した **87.6%** に変えました（3章 3-3）。
- 元資料の「魚のデータのように大抵は直線で折り畳めるならPCAで十分」を、計算し直した結果（オートエンコーダーの復元誤差はPCAの約1/6）に合わせて、**「重さのように曲がった関係があるなら、曲線で折りたたむ（オートエンコーダー）方が復元に有利」**に変えました（4章 4-2）。
- 元資料の「舞台」（クラスタ）を、このシリーズでは**「かご」**と呼びます。
- 元資料の顔写真の例（固有の顔、正面・横顔）は絵なしで言葉だけで説明し、同じ原理を魚の地図と「学んだ範囲外」の警告に移しました。

## フォルダ

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## データ

元のデータは Kaggle "Fish market"（Aung Pyae、魚7種159匹）です。教師あり学習シリーズで、種ごとの平均・分散を保って正規分布で増やした1,590行を作り、重さ0の1行と同じ35行を除いた1,554匹を使います。同じ元データから増やした魚は同じ `seed_id` を持ち、学習・テストに分けるときはこのまとまりを分けません。

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## 数字表示の原則

- 「実際のデータ」と表示したグラフは1,554匹をそのまま描いています。「scikit-learn の値」は `code/analysis.py` の結果で、残りの実験はページがブラウザ上で直接計算します（k-平均の開始点の違いで小数第3位が異なることがあります）。
- 種の名札は学習には使わず、採点と照合にだけ使います。
- 実践演習場の測定誤差、変わった魚、検収時間は説明用の例の値です。教育用であり、経営・投資の助言ではありません。

## 著作権

キャラクター（博士・助手のハル・ショウジョウバエ研究員・アバボット・インターンのシア・インターンのモア）の名前・設定・絵の著作権はアン・サンソンにあり、許可なく使用できません。データは元の出典の条件に従います。ページ本文とコードのライセンスは作者が定めます。

---

<a id="uz"></a>

# Nazoratsiz o‘rganish baliq tadqiqot xonasi — yorliqsiz topadigan AI (unsupervised_fish_lab)

> Javob kaliti bo‘lmasa ham ma’lumot ichidagi yashirin shaklni topa olamizmi?

Baliq bozorida oʻlchangan 1,554 ta baliqning **tur belgilarini yopib**, oltita oʻlchov qiymati (vazn, uch xil uzunlik, boʻyi, eni) bilan nazoratsiz oʻrganishni asosdan oʻrgatadigan laboratoriya sharhlari seriyasi. Doktor, yordamchi Haru, meva pashshasi tadqiqotchisi va AbaBot olib boradi, stajyor Moa har bobda «Nazoratli oʻrganish daftari» orqali oldingi seriya (xuddi shu baliqlar bilan turni taxmin qilgan nazoratli oʻrganish) va hozir oʻrganilayotgan narsani yonma-yon koʻrsatadi. Barcha grafik va jadvallar sahifada haqiqiy maʼlumotdan toʻgʻridan-toʻgʻri hisoblanadi.

- Sayt: https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html
- Repozitoriy: https://github.com/adminmrobo/unsupervised_fish_lab
- Oldingi seriya (nazoratli o‘rganish): [Fish Market Data bilan oson mashina o‘rganishi](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- Soha: sun’iy intellekt (nazoratsiz o‘rganish · klasterlash · o‘lchamni kamaytirish · o‘z-o‘zini nazorat qilish)

Muallif · Ahn Sangsun (www.ahnboat.xyz) · (MChJ) M-Robo rahbari

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi variantda o‘qilishi mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxati yoki o‘ng pastki 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi kirganda brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, shu tildagi variantga o‘tiladi. Tarjima manziliga kirilsa, o‘sha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Til variantining fayl nomi `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija

| Bob | Fayllar | Bosqich | Bellashuv |
|---|---|---|---|
| Mundarija | `index.html` | 3 qadam yo‘riqnomasi · tadqiqot xonasi a’zolari · nazoratli va nazoratsiz o‘rganishni solishtirish · mundarija · bellashuv hisobi · ma’lumot | — |
| 1 Javob kalitisiz o‘rganish | `01_no_answer_key.html` | 1-1 uch xil o‘rganish usuli · 1-2 masofa · 1-3 standartlashtirish | Standartlashtirish qilishmi, yo‘qmi? → F Pashsha gʻolib |
| 2 Guruhlash | `02_grouping.html` | 2-1 k平均 · 2-2 エルボー · 2-3 シルエット · 2-4 階層クラスタリング · 2-5 体型の三つの枝と名札 | 3 ta yoki 7 ta xalta → F Pashsha gʻolib |
| 3 Yassilash | `03_folding.html` | 3-1 takrorlangan ma’lumot · 3-2 eng uzun yo‘nalish · 3-3 PCA to‘rt qadam · 3-4 baliq xaritasi · 3-5 tiklash | Ikki o‘q va olti o‘q → R AbaBot gʻolib |
| 4 Taxmin | `04_guessing.html` | 4-1 yashirilgan og‘irlikni topish · 4-2 avtokoder · 4-3 xaritada qo‘shnini topish · 4-4 o‘rganilgan diapazondan tashqari signal | PCA yoki avtokoder → R AbaBot gʻolib |
| Oxirgi bob · Amaliy mashq | `practice/index.html` | Baliq bozori operatsion simulyatori: tokchalarga ajratish · baliq xaritasi · tekshiruv stoli (9 ta vazifa) | — |

## Asosiy raqamlar (code/analysis.py takrori)

| Nima | Qiymat |
|---|---|
| Eng yaqin qo‘shni bir xil tur bo‘lish ulushi (birlik → standartlashtirish) | 78.9% → 92.3% |
| Tana nisbati k-o‘rtacha k=3 siluet / yorliq solishtirish (ARI) | 0.680 / 0.609 (asl 6 o'lchov bilan bo'lsak, ARI 0.109) |
| PCA tushuntirilgan dispersiya PC1 / PC1+PC2 | 87.6% / 96.1% |
| Yashirilgan og‘irlikni taxmin testi o‘rtacha xato (o‘rtacha bilan taxmin qilsak) | 48.7g (318.8g) |
| Sinov tiklash xatosi avtokoder 6-16-2-16-6 / PCA ikki o‘q | 0.0102 / 0.0581 |
| Yorliqsiz chizilgan xaritada 5 qo‘shni to‘g‘riligi (faqat 7 yorliq bo‘lsa) | 83.1% (45.9%) |
| Nazoratli o‘rganish solishtiruvi: KNN (1 qo‘shni) / logistik regressiya, baliq darajasida 5 qatlamli kesishgan tekshiruv | 92.0% / 89.8% |

## Asl manbadan farq qilgan joylar

- Asl slaydda PC1 tushuntirilgan dispersiya 87,8% edi, xuddi shu ma’lumotda qayta hisoblangan **87,6%** bilan almashtirildi (3-bob 3-3).
- Asldagi «baliq ma’lumotidek odatda to‘g‘ri chiziq bo‘ylab egilsa PCA yetarli» gapi, qayta hisoblash natijasiga (avtokoder tiklash xatosi PCA dan taxminan 1/6 ga teng) mos ravishda **«og‘irlik kabi egri bog‘liqlik bo‘lsa, egri yassilash (avtokoder) tiklash uchun foydali»** deb o‘zgartirildi (4-bob 4-2).
- Asldagi «sahna» (klaster) bu seriyada **«xalta»** deb ataladi.
- Asldagi yuz rasmi misoli (xos yuzlar, old va yon ko‘rinish) rasmsiz og‘zaki tushuntirildi, xuddi shu printsip baliq xaritasi va «o‘rganilgan diapazondan tashqari» signaliga ko‘chirildi.

## Papka

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Maʼlumot

Asl maʼlumot Kaggle "Fish market" (Aung Pyae, 7 tur, 159 ta baliq). Nazoratli oʻrganish seriyasida har tur oʻrtacha va dispersiyasini saqlab normal taqsimot bilan koʻpaytirilgan 1,590 qator yaratilgan, vazni 0 boʻlgan 1 qator va unga teng 35 qator olib tashlanib 1,554 ta ishlatiladi. Bir asl maʼlumotdan koʻpaytirilgan baliqlar bir xil `seed_id` ga ega va oʻquv-sinovga boʻlinganda bu guruh boʻlinmaydi.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## Raqamlarni ko‘rsatish qoidasi

- "Haqiqiy maʼlumot" deb belgilangan grafiklar 1,554 ta toʻgʻridan-toʻgʻri chizilgan. "scikit-learn qiymati" — `code/analysis.py` natijasi, qolgan tajribalarni sahifa brauzerda oʻzi hisoblaydi (k-oʻrtacha boshlangʻich nuqta usuli farqi sababli oʻnlik kasrning uchinchi xonasi farq qilishi mumkin).
- Tur yorlig‘i o‘rganishda ishlatilmaydi, faqat baholash va solishtirishda ishlatiladi.
- Amaliy mashqdagi o‘lchov xatosi, g‘alati baliqlar va tekshiruv vaqti o‘quv uchun misol qiymatlar. O‘quv maqsadida, tijorat yoki investitsiya bo‘yicha tavsiya emas.

## Mualliflik huquqi

Personajlar (doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi, AbaBot, stajyor Sia, stajyor Moa) nomi, sozlamasi va rasmlarining mualliflik huquqi Ahn Sangsun’ga tegishli, ruxsatsiz ishlatib bo‘lmaydi. Ma’lumot asl manba shartlariga bo‘ysunadi. Sahifa matni va koddagi litsenziyani muallif belgilaydi.

---

<a id="ru"></a>

# Unsupervised learning fish lab — learning to predict without labels (unsupervised_fish_lab)

> Even without an answer key, can we find hidden shapes in the data?

Это лабораторная серия разборов обучения без учителя с нуля, в которой **скрыты метки видов** 1 554 рыб с рыбного рынка, а используются только шесть измерений (вес, три длины, высота, ширина). Ведут доктор, ассистентка Хару, исследователь-дрозофила и АбаБот, а стажёрка Моа в каждой главе показывает «заметки к обучению с учителем» — что было в предыдущей серии (там те же рыбы, виды угадывались) и что изучаем сейчас. Все графики и таблицы считаются прямо на странице по реальным данным.

- Site: https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html
- Repository: https://github.com/adminmrobo/unsupervised_fish_lab
- Previous series (supervised learning): [Machine learning easily followed with Fish Market Data](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- Field: Artificial intelligence (unsupervised learning · clustering · dimensionality reduction · self-supervised learning)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo

## Language

This series is available in the original Korean and six foreign-language editions.

- How to choose: Pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. The chosen language is remembered in the browser.
- Automatic switching: When you first visit a Korean page, if your browser language is supported, you are moved to that language edition. If you enter through a translated address, it opens as is.
- Add something like `?lang=en` to the end of the address to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Chapter | Файлы | Step | Head-to-head |
|---|---|---|---|
| Contents | `index.html` | 3-line guide · lab members · comparing supervised and unsupervised learning · contents · head-to-head record · data | — |
| 1 Learning without an answer key | `01_no_answer_key.html` | 1-1 Three ways to learn · 1-2 Distance · 1-3 Standardization | Should we standardize or not? → F Fruit fly wins |
| 2 Grouping | `02_grouping.html` | 2-1 k平均 · 2-2 エルボー · 2-3 シルエット · 2-4 階層クラスタリング · 2-5 体型の三つの枝と名札 | 3 bins vs 7 bins → F Fruit fly wins |
| 3 Folding | `03_folding.html` | 3-1 Overlapping information · 3-2 Direction of greatest stretch · 3-3 Four steps of PCA · 3-4 Fish map · 3-5 Reconstruction | Two axes vs six axes → R AbaBot wins |
| 4 Guessing | `04_guessing.html` | 4-1 Guessing hidden weight · 4-2 Autoencoder · 4-3 Finding neighbors on the map · 4-4 Alerts outside the learned range | PCA vs autoencoder → R AbaBot wins |
| Final chapter · Practice room | `practice/index.html` | Fish market operation simulator: shelf sorting · fish map · inspection desk (9 missions) | — |

## Key numbers (reproduced with code/analysis.py)

| What | Value |
|---|---|
| Share of nearest neighbors from the same species (raw units → standardized) | 78.9% → 92.3% |
| Body-shape ratio k-means k=3 silhouette / name-tag comparison score (ARI) | 0.680 / 0.609 (dividing by six raw-unit measurements gives ARI 0.109) |
| PCA explained variance PC1 / PC1+PC2 | 87.6% / 96.1% |
| Average miss in hidden-weight test (when guessing with the mean) | 48.7g (318.8g) |
| Test reconstruction error autoencoder 6-16-2-16-6 / PCA two axes | 0.0102 / 0.0581 |
| Accuracy of 5 neighbors on the map without name tags (with only 7 name-tag fish) | 83.1% (45.9%) |
| Supervised comparison: KNN (1 neighbor) / logistic regression, fish-level 5-fold cross-validation | 92.0% / 89.8% |

## Where this differs from the original material

- The PC1 explained variance of 87.8% on the original slide was replaced with **87.6%**, recalculated on the same data (Chapter 3, section 3-3).
- The original statement "like fish data, if it bends straight, PCA is usually enough" was replaced with **"if there is a curved relationship like weight, curved folding (autoencoder) is better for reconstruction"**, to match the recalculated result (autoencoder reconstruction error about 1/6 of PCA's) (Chapter 4, section 4-2).
- The original "stage" (cluster) is called **"bag"** in this series.
- The original face-photo example (eigenfaces, front and side views) is explained only in words without pictures, and the same principle was carried over to the fish map and the "outside the learned range" alert.

## Folder

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## данные

Исходные данные — Kaggle «Fish market» (Aung Pyae, 159 рыб 7 видов). В серии по обучению с учителем мы увеличили данные до 1 590 строк нормальным распределением с сохранением средних и дисперсий по видам, затем удалили 1 строку с весом 0 и 35 её точных дубликатов, получилось 1 554 рыбы. Рыбы, увеличенные из одной исходной, имеют одинаковый `seed_id`, и при разбиении на обучающие и проверочные данные эта группа не разрывается.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## Principles for displaying numbers

- Графики с пометкой «реальные данные» нарисованы по всем 1 554 рыбам без изменений. «Значения scikit-learn» — результаты `code/analysis.py`, остальные эксперименты страница считает прямо в браузере (из-за разного выбора начальных точек k-средних в третьем знаке после запятой возможны отличия).
- Species name tags are not used for training, only for grading and comparison.
- The measurement error, unusual fish, and inspection time in the practice room are illustrative example values. They are for education and are not management or investment advice.

## Copyright

The names, settings, and illustrations of the characters (Doctor, assistant Haru, the fruit fly researcher, AbaBot, intern Sia, intern Moa) are copyrighted by Ahn Sangsun and may not be used without permission. The data follows the conditions of its original source. The license for the page text and code is determined by the author.

---

<a id="vi"></a>

# Phòng thí nghiệm cá không nhãn — AI khớp mẫu không cần nhãn (unsupervised_fish_lab)

> Không có bảng đáp án, liệu có tìm được hình mẫu ẩn trong dữ liệu không?

Chuỗi bài giải thích phòng thí nghiệm này dạy học không giám sát từ đầu, với 1.554 con cá đo ở chợ cá, **đã che nhãn loài**, chỉ dùng sáu số đo (trọng lượng, ba chiều dài, chiều cao, chiều rộng). Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt; thực tập sinh Moa, ở mỗi chương, đưa ra "Ghi chú học có giám sát" để so sánh chuỗi trước (học có giám sát dùng cùng loài cá) với chủ đề hiện tại. Mọi đồ thị và bảng đều được tính trực tiếp trên trang bằng dữ liệu thật.

- Trang web: https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html
- Kho mã: https://github.com/adminmrobo/unsupervised_fish_lab
- Chuỗi trước (học có giám sát): [Machine learning dễ theo với Fish Market Data](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- Lĩnh vực: Trí tuệ nhân tạo (học không giám sát · phân cụm · giảm chiều · tự học có giám sát)

Tác giả · An Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo

## Ngôn ngữ

Chuỗi bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: Dùng hộp 🌐 chọn ngôn ngữ ở đầu menu hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu mở địa chỉ bản dịch thì giữ nguyên.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tên file bản dịch có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem |
|---|---|---|
| 한국어 | `index.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Mục lục

| Chương | Tệp | Bước | Đối đầu |
|---|---|---|---|
| Mục lục | `index.html` | Hướng dẫn 3 dòng · Thành viên phòng thí nghiệm · So sánh học có giám sát và không giám sát · Mục lục · Thành tích đối đầu · Dữ liệu | — |
| 1 Học không cần đáp án | `01_no_answer_key.html` | 1-1 Ba cách học · 1-2 Khoảng cách · 1-3 Chuẩn hóa | Có nên chuẩn hóa không? → F Ruồi giấm thắng |
| 2 Gom nhóm | `02_grouping.html` | 2-1 k平均 · 2-2 エルボー · 2-3 シルエット · 2-4 階層クラスタリング · 2-5 体型の三つの枝と名札 | 3 túi vs 7 túi → F Ruồi giấm thắng |
| 3 Gấp | `03_folding.html` | 3-1 Thông tin trùng lặp · 3-2 Hướng kéo dài nhất · 3-3 PCA bốn bước · 3-4 Bản đồ cá · 3-5 Tái tạo | Hai trục vs sáu trục → R AbaBot thắng |
| 4 Đoán | `04_guessing.html` | 4-1 Đoán trọng lượng bị che · 4-2 Autoencoder · 4-3 Tìm láng giềng trên bản đồ · 4-4 Cảnh báo ngoài phạm vi đã học | PCA vs autoencoder → R AbaBot thắng |
| Chương cuối · Phòng luyện tập | `practice/index.html` | Mô phỏng vận hành chợ cá: sắp xếp kệ · bản đồ cá · bàn kiểm tra (9 nhiệm vụ) | — |

## Số liệu chính (tái tạo từ code/analysis.py)

| Cái gì | Giá trị |
|---|---|
| Tỉ lệ láng giềng gần nhất cùng loài (đơn vị gốc → chuẩn hóa) | 78.9% → 92.3% |
| Silhouette k-means k=3 tỉ lệ hình thể / điểm đối chiếu nhãn (ARI) | 0.680 / 0.609 (chia bằng 6 giá trị ở đơn vị gốc thì ARI 0.109) |
| Phương sai giải thích PCA PC1 / PC1+PC2 | 87.6% / 96.1% |
| Sai số trung bình khi đoán trọng lượng bị che (nếu đoán bằng trung bình) | 48.7g (318.8g) |
| Sai số tái tạo khi kiểm tra autoencoder 6-16-2-16-6 / PCA hai trục | 0.0102 / 0.0581 |
| Tỉ lệ đúng khi tìm 5 láng giềng trên bản đồ không nhãn (chỉ với 7 nhãn) | 83.1% (45.9%) |
| So sánh học có giám sát: KNN (1 láng giềng) / hồi quy logistic, kiểm định chéo 5 gấp theo từng con cá | 92.0% / 89.8% |

## Chỗ khác so với bản gốc

- Đã đổi phương sai giải thích PC1 87,8% trên slide gốc thành **87,6%** do tính lại trên cùng dữ liệu (chương 3, mục 3-3).
- Đã đổi câu gốc "như dữ liệu cá, nếu thường gập theo đường thẳng thì PCA là đủ" thành **"nếu quan hệ cong như trọng lượng, gấp theo đường cong (autoencoder) tái tạo tốt hơn"** cho khớp với kết quả tính lại (sai số tái tạo autoencoder khoảng 1/6 PCA) (chương 4, mục 4-2).
- "Mâm" trong bản gốc (cụm) được gọi trong chuỗi này là **"túi"**.
- Ví dụ khuôn mặt (khuôn mặt riêng, chính diện và nghiêng) trong bản gốc chỉ mô tả bằng lời, không có hình; cùng nguyên lý được chuyển sang bản đồ cá và cảnh báo "ngoài phạm vi đã học".

## Thư mục

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Dữ liệu

Dữ liệu gốc là Kaggle "Fish market" (Aung Pyae, 159 con thuộc 7 loài). Trong chuỗi học có giám sát, chúng tôi nhân lên thành 1.590 hàng bằng phân phối chuẩn giữ trung bình và phương sai theo loài, rồi bỏ 1 hàng trọng lượng 0 và 35 hàng trùng lặp để còn 1.554 con. Cá nhân bản từ cùng một gốc có cùng `seed_id`, và khi chia học·kiểm tra không tách nhóm này ra.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## Nguyên tắc ghi số

- Đồ thị ghi "dữ liệu thật" vẽ đủ 1.554 con. "Giá trị scikit-learn" là kết quả của `code/analysis.py`; các thí nghiệm khác do trang tự tính trên trình duyệt (chữ số thập phân thứ ba có thể khác do điểm khởi đầu của k-means).
- Nhãn loài không dùng để học, chỉ dùng để chấm điểm và đối chiếu.
- Sai số đo, cá lạ và thời gian kiểm tra trong phòng luyện tập là giá trị minh họa. Chỉ dùng cho giáo dục, không phải khuyến nghị kinh doanh hay đầu tư.

## Bản quyền

Tên, thiết lập và hình vẽ của nhân vật (Tiến sĩ · Trợ lý Haru · Nhà nghiên cứu Ruồi giấm · AbaBot · Thực tập sinh Sia · Thực tập sinh Moa) thuộc bản quyền An Sangsun và không được sử dụng khi chưa có phép. Dữ liệu tuân theo điều kiện của nguồn gốc. Giấy phép cho nội dung trang và mã do tác giả quyết định.

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Nazoratsiz o‘rganish baliq tadqiqot xonasi — yorliqsiz topadigan AI (unsupervised_fish_lab)

> Javob kaliti bo‘lmasa ham ma’lumot ichidagi yashirin shaklni topa olamizmi?

Baliq bozorida oʻlchangan 1,554 ta baliqning **tur belgilarini yopib**, oltita oʻlchov qiymati (vazn, uch xil uzunlik, boʻyi, eni) bilan nazoratsiz oʻrganishni asosdan oʻrgatadigan laboratoriya sharhlari seriyasi. Doktor, yordamchi Haru, meva pashshasi tadqiqotchisi va AbaBot olib boradi, stajyor Moa har bobda «Nazoratli oʻrganish daftari» orqali oldingi seriya (xuddi shu baliqlar bilan turni taxmin qilgan nazoratli oʻrganish) va hozir oʻrganilayotgan narsani yonma-yon koʻrsatadi. Barcha grafik va jadvallar sahifada haqiqiy maʼlumotdan toʻgʻridan-toʻgʻri hisoblanadi.

- Sayt: https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html
- Repozitoriy: https://github.com/adminmrobo/unsupervised_fish_lab
- Oldingi seriya (nazoratli o‘rganish): [Fish Market Data bilan oson mashina o‘rganishi](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- Soha: sun’iy intellekt (nazoratsiz o‘rganish · klasterlash · o‘lchamni kamaytirish · o‘z-o‘zini nazorat qilish)

Muallif · Ahn Sangsun (www.ahnboat.xyz) · (MChJ) M-Robo rahbari

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi variantda o‘qilishi mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxati yoki o‘ng pastki 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi kirganda brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, shu tildagi variantga o‘tiladi. Tarjima manziliga kirilsa, o‘sha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Til variantining fayl nomi `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija

| Bob | Fayllar | Bosqich | Bellashuv |
|---|---|---|---|
| Mundarija | `index.html` | 3 qadam yo‘riqnomasi · tadqiqot xonasi a’zolari · nazoratli va nazoratsiz o‘rganishni solishtirish · mundarija · bellashuv hisobi · ma’lumot | — |
| 1 Javob kalitisiz o‘rganish | `01_no_answer_key.html` | 1-1 uch xil o‘rganish usuli · 1-2 masofa · 1-3 standartlashtirish | Standartlashtirish qilishmi, yo‘qmi? → F Pashsha gʻolib |
| 2 Guruhlash | `02_grouping.html` | 2-1 k-평균 · 2-2 엘보 · 2-3 실루엣 · 2-4 계층 군집 · 2-5 체형 세 갈래와 이름표 | 3 ta yoki 7 ta xalta → F Pashsha gʻolib |
| 3 Yassilash | `03_folding.html` | 3-1 takrorlangan ma’lumot · 3-2 eng uzun yo‘nalish · 3-3 PCA to‘rt qadam · 3-4 baliq xaritasi · 3-5 tiklash | Ikki o‘q va olti o‘q → R AbaBot gʻolib |
| 4 Taxmin | `04_guessing.html` | 4-1 yashirilgan og‘irlikni topish · 4-2 avtokoder · 4-3 xaritada qo‘shnini topish · 4-4 o‘rganilgan diapazondan tashqari signal | PCA yoki avtokoder → R AbaBot gʻolib |
| Oxirgi bob · Amaliy mashq | `practice/index.html` | Baliq bozori operatsion simulyatori: tokchalarga ajratish · baliq xaritasi · tekshiruv stoli (9 ta vazifa) | — |

## Asosiy raqamlar (code/analysis.py takrori)

| Nima | Qiymat |
|---|---|
| Eng yaqin qo‘shni bir xil tur bo‘lish ulushi (birlik → standartlashtirish) | 78.9% → 92.3% |
| Tana nisbati k-o‘rtacha k=3 siluet / yorliq solishtirish (ARI) | 0.680 / 0.609 (asl 6 o'lchov bilan bo'lsak, ARI 0.109) |
| PCA tushuntirilgan dispersiya PC1 / PC1+PC2 | 87.6% / 96.1% |
| Yashirilgan og‘irlikni taxmin testi o‘rtacha xato (o‘rtacha bilan taxmin qilsak) | 48.7g (318.8g) |
| Sinov tiklash xatosi avtokoder 6-16-2-16-6 / PCA ikki o‘q | 0.0102 / 0.0581 |
| Yorliqsiz chizilgan xaritada 5 qo‘shni to‘g‘riligi (faqat 7 yorliq bo‘lsa) | 83.1% (45.9%) |
| Nazoratli o‘rganish solishtiruvi: KNN (1 qo‘shni) / logistik regressiya, baliq darajasida 5 qatlamli kesishgan tekshiruv | 92.0% / 89.8% |

## Asl manbadan farq qilgan joylar

- Asl slaydda PC1 tushuntirilgan dispersiya 87,8% edi, xuddi shu ma’lumotda qayta hisoblangan **87,6%** bilan almashtirildi (3-bob 3-3).
- Asldagi «baliq ma’lumotidek odatda to‘g‘ri chiziq bo‘ylab egilsa PCA yetarli» gapi, qayta hisoblash natijasiga (avtokoder tiklash xatosi PCA dan taxminan 1/6 ga teng) mos ravishda **«og‘irlik kabi egri bog‘liqlik bo‘lsa, egri yassilash (avtokoder) tiklash uchun foydali»** deb o‘zgartirildi (4-bob 4-2).
- Asldagi «sahna» (klaster) bu seriyada **«xalta»** deb ataladi.
- Asldagi yuz rasmi misoli (xos yuzlar, old va yon ko‘rinish) rasmsiz og‘zaki tushuntirildi, xuddi shu printsip baliq xaritasi va «o‘rganilgan diapazondan tashqari» signaliga ko‘chirildi.

## Papka

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Maʼlumot

Asl maʼlumot Kaggle "Fish market" (Aung Pyae, 7 tur, 159 ta baliq). Nazoratli oʻrganish seriyasida har tur oʻrtacha va dispersiyasini saqlab normal taqsimot bilan koʻpaytirilgan 1,590 qator yaratilgan, vazni 0 boʻlgan 1 qator va unga teng 35 qator olib tashlanib 1,554 ta ishlatiladi. Bir asl maʼlumotdan koʻpaytirilgan baliqlar bir xil `seed_id` ga ega va oʻquv-sinovga boʻlinganda bu guruh boʻlinmaydi.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## Raqamlarni ko‘rsatish qoidasi

- "Haqiqiy maʼlumot" deb belgilangan grafiklar 1,554 ta toʻgʻridan-toʻgʻri chizilgan. "scikit-learn qiymati" — `code/analysis.py` natijasi, qolgan tajribalarni sahifa brauzerda oʻzi hisoblaydi (k-oʻrtacha boshlangʻich nuqta usuli farqi sababli oʻnlik kasrning uchinchi xonasi farq qilishi mumkin).
- Tur yorlig‘i o‘rganishda ishlatilmaydi, faqat baholash va solishtirishda ishlatiladi.
- Amaliy mashqdagi o‘lchov xatosi, g‘alati baliqlar va tekshiruv vaqti o‘quv uchun misol qiymatlar. O‘quv maqsadida, tijorat yoki investitsiya bo‘yicha tavsiya emas.

## Mualliflik huquqi

Personajlar (doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi, AbaBot, stajyor Sia, stajyor Moa) nomi, sozlamasi va rasmlarining mualliflik huquqi Ahn Sangsun’ga tegishli, ruxsatsiz ishlatib bo‘lmaydi. Ma’lumot asl manba shartlariga bo‘ysunadi. Sahifa matni va koddagi litsenziyani muallif belgilaydi.

---

<a id="en"></a>

# Unsupervised Learning Fish Lab — AI That Finds Patterns Without Labels (unsupervised_fish_lab)

> Without an answer key, can we still find hidden shapes in the data?

This is a lab commentary series that teaches unsupervised learning from the ground up, using 1,554 fish weighed at the fish market with **their species labels covered**, and only six measurements (weight, three lengths, height, width). The Doctor, assistant Haru, the Fruit Fly Researcher, and AbaBot guide the series, and intern Moa shows in each chapter's "Supervised learning note" how the previous series (predicting species from the same fish) compares with what we're learning now. Every graph and table is computed directly from real data on the page.

- Site: https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html
- Repository: https://github.com/adminmrobo/unsupervised_fish_lab
- Previous series (supervised learning): [Machine Learning Made Easy with Fish Market Data](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- Field: Artificial intelligence (unsupervised learning · clustering · dimensionality reduction · self-supervised learning)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc.

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector at the top of the menu, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switch: when you first open the Korean page, if your browser language is a supported language, the page moves to that language's version. Opening a translated address opens it as is.
- Adding `?lang=en` (for example) to the end of the URL opens that language directly.
- Translated files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Chapter | Files | Stage | Showdown |
|---|---|---|---|
| Contents | `index.html` | Three-line guide · Lab members · Comparing supervised and unsupervised learning · Contents · Showdown record · Data | — |
| 1 Learning without an answer key | `01_no_answer_key.html` | 1-1 Three ways to learn · 1-2 Distance · 1-3 Standardization | Should we standardize or not? → F Fruit Fly wins |
| 2 Grouping | `02_grouping.html` | 2-1 k-평균 · 2-2 엘보 · 2-3 실루엣 · 2-4 계층 군집 · 2-5 체형 세 갈래와 이름표 | 3 pockets vs 7 pockets → F Fruit Fly wins |
| 3 Folding | `03_folding.html` | 3-1 Overlapping information · 3-2 The direction of greatest spread · 3-3 Four steps of PCA · 3-4 Fish map · 3-5 Reconstruction | Two axes vs six axes → R AbaBot wins |
| 4 Predicting | `04_guessing.html` | 4-1 Predicting hidden weight · 4-2 Autoencoder · 4-3 Finding neighbors on the map · 4-4 Alerts for beyond what was learned | PCA vs autoencoder → R AbaBot wins |
| Final chapter · Practice Lab | `practice/index.html` | Fish Market Operations Simulator: organize shelves · fish map · inspection desk (9 missions) | — |

## Key numbers (reproduced by code/analysis.py)

| Item | Value |
|---|---|
| Share of nearest neighbors in the same species (raw units → standardized) | 78.9% → 92.3% |
| Body-shape ratio k-means k=3 silhouette / name-tag agreement (ARI) | 0.680 / 0.609 (splitting into 6 raw-unit measurements gives an ARI of 0.109) |
| PCA variance explained PC1 / PC1+PC2 | 87.6% / 96.1% |
| Mean error when predicting hidden weight on the test set (guessing the average) | 48.7g (318.8g) |
| Held-out reconstruction error: autoencoder 6-16-2-16-6 / PCA two axes | 0.0102 / 0.0581 |
| Accuracy of 5 nearest neighbors on the map without name tags (with 7 name-tagged fish only) | 83.1% (45.9%) |
| Supervised comparison: KNN (1 neighbor) / logistic regression, 5-fold cross-validation by fish | 92.0% / 89.8% |

## Where this differs from the original

- We changed the PC1 explained variance of 87.8% on the original slides to **87.6%**, the value recomputed on the same data (Chapter 3, section 3-3).
- We changed the original's "if data bends mostly in a straight line, as with fish, PCA is enough" to **"if the relationship curves, as weight does, folding along a curve (an autoencoder) is better for reconstruction"** (Chapter 4, section 4-2), to match the recomputed result (the autoencoder's reconstruction error is about 1/6 of PCA's).
- In this series the original's "stage" (cluster) is called a **"pocket."**
- The original's face-photo example (eigenfaces, frontal and side views) is explained in words without pictures, and the same principle is carried over to the fish map and the "beyond what was learned" alert.

## Folder

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Data

The source data is the Kaggle "Fish market" dataset (Aung Pyae, 159 fish, 7 species). In the supervised series we made 1,590 rows by augmenting with normal distributions that keep each species' mean and variance; we then removed 1 row with weight 0 and 35 rows identical to it, using 1,554 fish. Fish augmented from the same original share a `seed_id`, and when we split into training and test sets we never separate that group.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## Principles for displaying numbers

- Graphs marked "Real data" plot all 1,554 fish as they are. "scikit-learn values" come from the results of `code/analysis.py`; the other experiments are computed in the browser on the page (the third decimal may differ due to differences in k-means starting points).
- The species name tags are not used for training; they are used only for grading and checking.
- The measurement error, odd fish, and inspection times in the practice lab are illustrative example values. This is for education and not management or investment advice.

## Copyright

The names, settings, and illustrations of the characters (Doctor, Assistant Haru, Fruit Fly Researcher, AbaBot, Intern Sia, Intern Moa) belong to Ahn Sangsun and may not be used without permission. The data follows the conditions of its original source. The license for the page text and code is set by the author.

---

<a id="zh"></a>

# 无监督学习鱼类研究室 — 不靠标签也能分类的AI（unsupervised_fish_lab）

> 没有答案表，能否找到数据中隐藏的形状？

这是一个连载讲解系列，把在鱼市场测量的1,554条鱼的**物种标签盖住**，只用六个测量值（体重、三种长度、高度、宽度）从零学习无监督学习。博士、助手Haru、果蝇研究员、算盘宝主持，实习生茉雅在每章以「监督学习笔记」对比前一系列（用同样的鱼进行物种预测的监督学习）和本次要学的内容。所有图表和表格都在页面中用真实数据直接计算。

- 网站：https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html
- 代码仓库：https://github.com/adminmrobo/unsupervised_fish_lab
- 前一系列（监督学习）：[用Fish Market Data轻松学机器学习](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- 领域：人工智能（无监督学习 · 聚类 · 降维 · 自监督学习）

作者：安相善（www.ahnboat.xyz）· M-Robo 公司 CEO

## 语言

本系列有韩语原版和6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩语页面时，如果浏览器语言是支持的语言，会跳转到对应语言版本。通过翻译版网址访问时则直接打开。
- 在网址末尾加上 `?lang=en` 之类可直接打开该语言。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 目录

| 章 | 文件 | 步骤 | 对决 |
|---|---|---|---|
| 目录 | `index.html` | 三句话说明 · 研究室成员 · 监督与无监督对比 · 目录 · 对决战绩 · 数据 | — |
| 1 没有答案表也能学 | `01_no_answer_key.html` | 1-1 三种学习方法 · 1-2 距离 · 1-3 标准化 | 要不要做标准化？ → F 果蝇胜 |
| 2 分组 | `02_grouping.html` | 2-1 k-평균 · 2-2 엘보 · 2-3 실루엣 · 2-4 계층 군집 · 2-5 체형 세 갈래와 이름표 | 3个口袋 vs 7个口袋 → F 果蝇胜 |
| 3 压缩 | `03_folding.html` | 3-1 重叠的信息 · 3-2 延伸最远的方向 · 3-3 PCA四步 · 3-4 鱼类地图 · 3-5 还原 | 两轴 vs 六轴全部 → R 算盘宝胜 |
| 4 猜测 | `04_guessing.html` | 4-1 遮住体重猜测 · 4-2 自编码器 · 4-3 地图上找邻居 · 4-4 学过范围外的警报 | PCA vs 自编码器 → R 算盘宝胜 |
| 最后一章 · 实战练习场 | `practice/index.html` | 鱼市场运营模拟器：货架整理 · 鱼类地图 · 验收台（共9个任务） | — |

## 关键数字（code/analysis.py 复现）

| 内容 | 数值 |
|---|---|
| 最近邻属于同一物种的比例（原始单位 → 标准化） | 78.9% → 92.3% |
| 体形比例 k-均值 k=3 轮廓系数 / 对照分数（ARI） | 0.680 / 0.609（用原始单位6个则 ARI 为0.109） |
| PCA 解释方差 PC1 / PC1+PC2 | 87.6% / 96.1% |
| 遮住体重猜测测试的平均误差（用平均值猜时） | 48.7g (318.8g) |
| 测试还原误差 自编码器6-16-2-16-6 / PCA两轴 | 0.0102 / 0.0581 |
| 无标签地图上5个邻居的正确率（仅7张标签时） | 83.1% (45.9%) |
| 监督学习对比：KNN（邻居1）/ 逻辑回归，按鱼的5折交叉验证 | 92.0% / 89.8% |

## 与原始资料不同的地方

- 原始讲义幻灯片中的PC1解释方差87.8%，已按同一数据重新计算为**87.6%**（第3章3-3）。
- 原始资料中“像鱼类数据这样通常沿直线弯曲，用PCA就够了”的说法，根据重新计算结果（自编码器的还原误差约为PCA的1/6），改为**“有像体重那样弯曲的关系时，曲线压缩（自编码器）更利于还原”**（第4章4-2）。
- 原始资料中的“舞台”（聚类）在本系列中称为**“口袋”**。
- 原始资料中的人脸照片例子（特征脸、正面与侧面）只用文字说明，没有配图，同样的原理转移到了鱼类地图和“学过范围外”警报上。

## 文件夹

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 数据

原始数据是Kaggle “Fish market”（Aung Pyae，7种159条鱼）。在监督学习系列中，保持各物种均值与方差并按正态分布扩增，得到1,590行，去掉体重为0的1行和与之相同的35行，共使用1,554条。从同一原始数据扩增出的鱼拥有相同的 `seed_id`，划分训练与测试时不会把这一组拆开。

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## 数字标注原则

- 标为“实际数据”的图表使用全部1,554条鱼绘制。“scikit-learn值”来自 `code/analysis.py` 的结果，其余实验由页面在浏览器中直接计算（因k-均值起始点方式不同，小数点第三位可能略有差异）。
- 物种标签不用于学习，只用于评分和对照。
- 实战练习场中的测量误差、异常鱼和验收时间为说明用的示例值。仅供教学，不是经营·投资建议。

## 版权

角色（博士、助手Haru、果蝇研究员、算盘宝、实习生西娅、实习生茉雅）的名称、设定和插画版权归安相善所有，未经许可不得使用。数据遵循原始来源的条件。页面正文与代码的许可由作者决定。

---

<a id="ja"></a>

# 教師なし学習 魚の研究室 — 名札なしで当てるAI（unsupervised_fish_lab）

> 答えの表がなくても、データの中に隠れた形を見つけられるだろうか？

魚市場で測った魚1,554匹の**種の名札を隠し**、測定値六つ（重さ・長さ三種・高さ・幅）だけで教師なし学習を基礎から学ぶ研究室の解説シリーズです。博士・助手のハル・ショウジョウバエ研究員・アバボットが進行し、インターンのモアが各章で「教師あり学習ノート」として前のシリーズ（同じ魚で種を当てた教師あり学習）と今学んでいることを並べて示します。すべての図と表は、ページ上で実データを使って直接計算します。

- サイト：https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html
- リポジトリ：https://github.com/adminmrobo/unsupervised_fish_lab
- 前のシリーズ（教師あり学習）：[Fish Market Dataで手軽に学ぶ機械学習](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- 分野：人工知能（教師なし学習 · クラスタリング · 次元削減 · 自己教師あり学習）

執筆 · アン・サンソン（www.ahnboat.xyz） · (株)M-Robo 代表

## 言語

このシリーズは韓国語の原本と、外国語版6つで読めます。

- 選び方：画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ったとき、ブラウザの言語が対応言語なら、その言語版に移動します。翻訳版のURLから入ったときはそのまま開きます。
- URLの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 目次

| 章 | ファイル | 段階 | 対決 |
|---|---|---|---|
| 目次 | `index.html` | 3行案内 · 研究室のメンバー · 教師あり学習と教師なし学習の比較 · 目次 · 対決の戦績 · データ | — |
| 1 答えの表なしで学ぶ | `01_no_answer_key.html` | 1-1 三つの学び方 · 1-2 距離 · 1-3 標準化 | 標準化をするか、しないか → F ショウジョウバエの勝ち |
| 2 まとめる | `02_grouping.html` | 2-1 k平均 · 2-2 エルボー · 2-3 シルエット · 2-4 階層クラスタリング · 2-5 体型の三つの枝と名札 | かごの数 3個 vs 7個 → F ショウジョウバエの勝ち |
| 3 折りたたむ | `03_folding.html` | 3-1 重なった情報 · 3-2 最も長く伸びた方向 · 3-3 PCA四つのステップ · 3-4 魚の地図 · 3-5 復元 | 二軸 vs 六軸 → R アバボットの勝ち |
| 4 当てる | `04_guessing.html` | 4-1 隠れた重さを当てる · 4-2 オートエンコーダー · 4-3 地図上の隣人探し · 4-4 学んだ範囲外の警告 | PCA vs オートエンコーダー → R アバボットの勝ち |
| 最終章 · 実践演習場 | `practice/index.html` | 魚市場運営シミュレーター：売り場の整理 · 魚の地図 · 検収台（ミッション9つ） | — |

## 主要な数字（code/analysis.py で再現）

| 何を | 値 |
|---|---|
| 最も近い隣人が同じ種である割合（元の単位 → 標準化） | 78.9% → 92.3% |
| 体型の比率 k-平均 k=3 のシルエット / 名札照合の点（ARI） | 0.680 / 0.609（元の単位6つで分けると ARI 0.109） |
| PCA 説明された分散 PC1 / PC1+PC2 | 87.6% / 96.1% |
| 隠れた重さを当てるテストの平均のずれ（平均で当てた場合） | 48.7g (318.8g) |
| テストの復元誤差 オートエンコーダー 6-16-2-16-6 / PCA 二軸 | 0.0102 / 0.0581 |
| 名札なしで描いた地図の上の隣人5匹の正答率（名札7枚だけの場合） | 83.1% (45.9%) |
| 教師あり学習の比較：KNN（隣人1） / ロジスティック回帰、魚単位5分割交差検証 | 92.0% / 89.8% |

## 元の資料と違えた箇所

- 元資料のスライドにあった PC1 の説明された分散 87.8% を、同じデータで計算し直した **87.6%** に変えました（3章 3-3）。
- 元資料の「魚のデータのように大抵は直線で折り畳めるならPCAで十分」を、計算し直した結果（オートエンコーダーの復元誤差はPCAの約1/6）に合わせて、**「重さのように曲がった関係があるなら、曲線で折りたたむ（オートエンコーダー）方が復元に有利」**に変えました（4章 4-2）。
- 元資料の「舞台」（クラスタ）を、このシリーズでは**「かご」**と呼びます。
- 元資料の顔写真の例（固有の顔、正面・横顔）は絵なしで言葉だけで説明し、同じ原理を魚の地図と「学んだ範囲外」の警告に移しました。

## フォルダ

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## データ

元のデータは Kaggle "Fish market"（Aung Pyae、魚7種159匹）です。教師あり学習シリーズで、種ごとの平均・分散を保って正規分布で増やした1,590行を作り、重さ0の1行と同じ35行を除いた1,554匹を使います。同じ元データから増やした魚は同じ `seed_id` を持ち、学習・テストに分けるときはこのまとまりを分けません。

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## 数字表示の原則

- 「実際のデータ」と表示したグラフは1,554匹をそのまま描いています。「scikit-learn の値」は `code/analysis.py` の結果で、残りの実験はページがブラウザ上で直接計算します（k-平均の開始点の違いで小数第3位が異なることがあります）。
- 種の名札は学習には使わず、採点と照合にだけ使います。
- 実践演習場の測定誤差、変わった魚、検収時間は説明用の例の値です。教育用であり、経営・投資の助言ではありません。

## 著作権

キャラクター（博士・助手のハル・ショウジョウバエ研究員・アバボット・インターンのシア・インターンのモア）の名前・設定・絵の著作権はアン・サンソンにあり、許可なく使用できません。データは元の出典の条件に従います。ページ本文とコードのライセンスは作者が定めます。

---

<a id="uz"></a>

# Nazoratsiz o‘rganish baliq tadqiqot xonasi — yorliqsiz topadigan AI (unsupervised_fish_lab)

> Javob kaliti bo‘lmasa ham ma’lumot ichidagi yashirin shaklni topa olamizmi?

Baliq bozorida oʻlchangan 1,554 ta baliqning **tur belgilarini yopib**, oltita oʻlchov qiymati (vazn, uch xil uzunlik, boʻyi, eni) bilan nazoratsiz oʻrganishni asosdan oʻrgatadigan laboratoriya sharhlari seriyasi. Doktor, yordamchi Haru, meva pashshasi tadqiqotchisi va AbaBot olib boradi, stajyor Moa har bobda «Nazoratli oʻrganish daftari» orqali oldingi seriya (xuddi shu baliqlar bilan turni taxmin qilgan nazoratli oʻrganish) va hozir oʻrganilayotgan narsani yonma-yon koʻrsatadi. Barcha grafik va jadvallar sahifada haqiqiy maʼlumotdan toʻgʻridan-toʻgʻri hisoblanadi.

- Sayt: https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html
- Repozitoriy: https://github.com/adminmrobo/unsupervised_fish_lab
- Oldingi seriya (nazoratli o‘rganish): [Fish Market Data bilan oson mashina o‘rganishi](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- Soha: sun’iy intellekt (nazoratsiz o‘rganish · klasterlash · o‘lchamni kamaytirish · o‘z-o‘zini nazorat qilish)

Muallif · Ahn Sangsun (www.ahnboat.xyz) · (MChJ) M-Robo rahbari

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi variantda o‘qilishi mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxati yoki o‘ng pastki 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi kirganda brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, shu tildagi variantga o‘tiladi. Tarjima manziliga kirilsa, o‘sha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Til variantining fayl nomi `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija

| Bob | Fayllar | Bosqich | Bellashuv |
|---|---|---|---|
| Mundarija | `index.html` | 3 qadam yo‘riqnomasi · tadqiqot xonasi a’zolari · nazoratli va nazoratsiz o‘rganishni solishtirish · mundarija · bellashuv hisobi · ma’lumot | — |
| 1 Javob kalitisiz o‘rganish | `01_no_answer_key.html` | 1-1 uch xil o‘rganish usuli · 1-2 masofa · 1-3 standartlashtirish | Standartlashtirish qilishmi, yo‘qmi? → F Pashsha gʻolib |
| 2 Guruhlash | `02_grouping.html` | 2-1 k-평균 · 2-2 엘보 · 2-3 실루엣 · 2-4 계층 군집 · 2-5 체형 세 갈래와 이름표 | 3 ta yoki 7 ta xalta → F Pashsha gʻolib |
| 3 Yassilash | `03_folding.html` | 3-1 takrorlangan ma’lumot · 3-2 eng uzun yo‘nalish · 3-3 PCA to‘rt qadam · 3-4 baliq xaritasi · 3-5 tiklash | Ikki o‘q va olti o‘q → R AbaBot gʻolib |
| 4 Taxmin | `04_guessing.html` | 4-1 yashirilgan og‘irlikni topish · 4-2 avtokoder · 4-3 xaritada qo‘shnini topish · 4-4 o‘rganilgan diapazondan tashqari signal | PCA yoki avtokoder → R AbaBot gʻolib |
| Oxirgi bob · Amaliy mashq | `practice/index.html` | Baliq bozori operatsion simulyatori: tokchalarga ajratish · baliq xaritasi · tekshiruv stoli (9 ta vazifa) | — |

## Asosiy raqamlar (code/analysis.py takrori)

| Nima | Qiymat |
|---|---|
| Eng yaqin qo‘shni bir xil tur bo‘lish ulushi (birlik → standartlashtirish) | 78.9% → 92.3% |
| Tana nisbati k-o‘rtacha k=3 siluet / yorliq solishtirish (ARI) | 0.680 / 0.609 (asl 6 o'lchov bilan bo'lsak, ARI 0.109) |
| PCA tushuntirilgan dispersiya PC1 / PC1+PC2 | 87.6% / 96.1% |
| Yashirilgan og‘irlikni taxmin testi o‘rtacha xato (o‘rtacha bilan taxmin qilsak) | 48.7g (318.8g) |
| Sinov tiklash xatosi avtokoder 6-16-2-16-6 / PCA ikki o‘q | 0.0102 / 0.0581 |
| Yorliqsiz chizilgan xaritada 5 qo‘shni to‘g‘riligi (faqat 7 yorliq bo‘lsa) | 83.1% (45.9%) |
| Nazoratli o‘rganish solishtiruvi: KNN (1 qo‘shni) / logistik regressiya, baliq darajasida 5 qatlamli kesishgan tekshiruv | 92.0% / 89.8% |

## Asl manbadan farq qilgan joylar

- Asl slaydda PC1 tushuntirilgan dispersiya 87,8% edi, xuddi shu ma’lumotda qayta hisoblangan **87,6%** bilan almashtirildi (3-bob 3-3).
- Asldagi «baliq ma’lumotidek odatda to‘g‘ri chiziq bo‘ylab egilsa PCA yetarli» gapi, qayta hisoblash natijasiga (avtokoder tiklash xatosi PCA dan taxminan 1/6 ga teng) mos ravishda **«og‘irlik kabi egri bog‘liqlik bo‘lsa, egri yassilash (avtokoder) tiklash uchun foydali»** deb o‘zgartirildi (4-bob 4-2).
- Asldagi «sahna» (klaster) bu seriyada **«xalta»** deb ataladi.
- Asldagi yuz rasmi misoli (xos yuzlar, old va yon ko‘rinish) rasmsiz og‘zaki tushuntirildi, xuddi shu printsip baliq xaritasi va «o‘rganilgan diapazondan tashqari» signaliga ko‘chirildi.

## Papka

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Maʼlumot

Asl maʼlumot Kaggle "Fish market" (Aung Pyae, 7 tur, 159 ta baliq). Nazoratli oʻrganish seriyasida har tur oʻrtacha va dispersiyasini saqlab normal taqsimot bilan koʻpaytirilgan 1,590 qator yaratilgan, vazni 0 boʻlgan 1 qator va unga teng 35 qator olib tashlanib 1,554 ta ishlatiladi. Bir asl maʼlumotdan koʻpaytirilgan baliqlar bir xil `seed_id` ga ega va oʻquv-sinovga boʻlinganda bu guruh boʻlinmaydi.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## Raqamlarni ko‘rsatish qoidasi

- "Haqiqiy maʼlumot" deb belgilangan grafiklar 1,554 ta toʻgʻridan-toʻgʻri chizilgan. "scikit-learn qiymati" — `code/analysis.py` natijasi, qolgan tajribalarni sahifa brauzerda oʻzi hisoblaydi (k-oʻrtacha boshlangʻich nuqta usuli farqi sababli oʻnlik kasrning uchinchi xonasi farq qilishi mumkin).
- Tur yorlig‘i o‘rganishda ishlatilmaydi, faqat baholash va solishtirishda ishlatiladi.
- Amaliy mashqdagi o‘lchov xatosi, g‘alati baliqlar va tekshiruv vaqti o‘quv uchun misol qiymatlar. O‘quv maqsadida, tijorat yoki investitsiya bo‘yicha tavsiya emas.

## Mualliflik huquqi

Personajlar (doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi, AbaBot, stajyor Sia, stajyor Moa) nomi, sozlamasi va rasmlarining mualliflik huquqi Ahn Sangsun’ga tegishli, ruxsatsiz ishlatib bo‘lmaydi. Ma’lumot asl manba shartlariga bo‘ysunadi. Sahifa matni va koddagi litsenziyani muallif belgilaydi.

---

<a id="ru"></a>

# Unsupervised learning fish lab — learning to predict without labels (unsupervised_fish_lab)

> Even without an answer key, can we find hidden shapes in the data?

Это лабораторная серия разборов обучения без учителя с нуля, в которой **скрыты метки видов** 1 554 рыб с рыбного рынка, а используются только шесть измерений (вес, три длины, высота, ширина). Ведут доктор, ассистентка Хару, исследователь-дрозофила и АбаБот, а стажёрка Моа в каждой главе показывает «заметки к обучению с учителем» — что было в предыдущей серии (там те же рыбы, виды угадывались) и что изучаем сейчас. Все графики и таблицы считаются прямо на странице по реальным данным.

- Site: https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html
- Repository: https://github.com/adminmrobo/unsupervised_fish_lab
- Previous series (supervised learning): [Machine learning easily followed with Fish Market Data](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- Field: Artificial intelligence (unsupervised learning · clustering · dimensionality reduction · self-supervised learning)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo

## Language

This series is available in the original Korean and six foreign-language editions.

- How to choose: Pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. The chosen language is remembered in the browser.
- Automatic switching: When you first visit a Korean page, if your browser language is supported, you are moved to that language edition. If you enter through a translated address, it opens as is.
- Add something like `?lang=en` to the end of the address to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Chapter | Файлы | Step | Head-to-head |
|---|---|---|---|
| Contents | `index.html` | 3-line guide · lab members · comparing supervised and unsupervised learning · contents · head-to-head record · data | — |
| 1 Learning without an answer key | `01_no_answer_key.html` | 1-1 Three ways to learn · 1-2 Distance · 1-3 Standardization | Should we standardize or not? → F Fruit fly wins |
| 2 Grouping | `02_grouping.html` | 2-1 k-평균 · 2-2 엘보 · 2-3 실루엣 · 2-4 계층 군집 · 2-5 체형 세 갈래와 이름표 | 3 bins vs 7 bins → F Fruit fly wins |
| 3 Folding | `03_folding.html` | 3-1 Overlapping information · 3-2 Direction of greatest stretch · 3-3 Four steps of PCA · 3-4 Fish map · 3-5 Reconstruction | Two axes vs six axes → R AbaBot wins |
| 4 Guessing | `04_guessing.html` | 4-1 Guessing hidden weight · 4-2 Autoencoder · 4-3 Finding neighbors on the map · 4-4 Alerts outside the learned range | PCA vs autoencoder → R AbaBot wins |
| Final chapter · Practice room | `practice/index.html` | Fish market operation simulator: shelf sorting · fish map · inspection desk (9 missions) | — |

## Key numbers (reproduced with code/analysis.py)

| What | Value |
|---|---|
| Share of nearest neighbors from the same species (raw units → standardized) | 78.9% → 92.3% |
| Body-shape ratio k-means k=3 silhouette / name-tag comparison score (ARI) | 0.680 / 0.609 (dividing by six raw-unit measurements gives ARI 0.109) |
| PCA explained variance PC1 / PC1+PC2 | 87.6% / 96.1% |
| Average miss in hidden-weight test (when guessing with the mean) | 48.7g (318.8g) |
| Test reconstruction error autoencoder 6-16-2-16-6 / PCA two axes | 0.0102 / 0.0581 |
| Accuracy of 5 neighbors on the map without name tags (with only 7 name-tag fish) | 83.1% (45.9%) |
| Supervised comparison: KNN (1 neighbor) / logistic regression, fish-level 5-fold cross-validation | 92.0% / 89.8% |

## Where this differs from the original material

- The PC1 explained variance of 87.8% on the original slide was replaced with **87.6%**, recalculated on the same data (Chapter 3, section 3-3).
- The original statement "like fish data, if it bends straight, PCA is usually enough" was replaced with **"if there is a curved relationship like weight, curved folding (autoencoder) is better for reconstruction"**, to match the recalculated result (autoencoder reconstruction error about 1/6 of PCA's) (Chapter 4, section 4-2).
- The original "stage" (cluster) is called **"bag"** in this series.
- The original face-photo example (eigenfaces, front and side views) is explained only in words without pictures, and the same principle was carried over to the fish map and the "outside the learned range" alert.

## Folder

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## данные

Исходные данные — Kaggle «Fish market» (Aung Pyae, 159 рыб 7 видов). В серии по обучению с учителем мы увеличили данные до 1 590 строк нормальным распределением с сохранением средних и дисперсий по видам, затем удалили 1 строку с весом 0 и 35 её точных дубликатов, получилось 1 554 рыбы. Рыбы, увеличенные из одной исходной, имеют одинаковый `seed_id`, и при разбиении на обучающие и проверочные данные эта группа не разрывается.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## Principles for displaying numbers

- Графики с пометкой «реальные данные» нарисованы по всем 1 554 рыбам без изменений. «Значения scikit-learn» — результаты `code/analysis.py`, остальные эксперименты страница считает прямо в браузере (из-за разного выбора начальных точек k-средних в третьем знаке после запятой возможны отличия).
- Species name tags are not used for training, only for grading and comparison.
- The measurement error, unusual fish, and inspection time in the practice room are illustrative example values. They are for education and are not management or investment advice.

## Copyright

The names, settings, and illustrations of the characters (Doctor, assistant Haru, the fruit fly researcher, AbaBot, intern Sia, intern Moa) are copyrighted by Ahn Sangsun and may not be used without permission. The data follows the conditions of its original source. The license for the page text and code is determined by the author.

---

<a id="vi"></a>

# Phòng thí nghiệm cá không nhãn — AI khớp mẫu không cần nhãn (unsupervised_fish_lab)

> Không có bảng đáp án, liệu có tìm được hình mẫu ẩn trong dữ liệu không?

Chuỗi bài giải thích phòng thí nghiệm này dạy học không giám sát từ đầu, với 1.554 con cá đo ở chợ cá, **đã che nhãn loài**, chỉ dùng sáu số đo (trọng lượng, ba chiều dài, chiều cao, chiều rộng). Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt; thực tập sinh Moa, ở mỗi chương, đưa ra "Ghi chú học có giám sát" để so sánh chuỗi trước (học có giám sát dùng cùng loài cá) với chủ đề hiện tại. Mọi đồ thị và bảng đều được tính trực tiếp trên trang bằng dữ liệu thật.

- Trang web: https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html
- Kho mã: https://github.com/adminmrobo/unsupervised_fish_lab
- Chuỗi trước (học có giám sát): [Machine learning dễ theo với Fish Market Data](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- Lĩnh vực: Trí tuệ nhân tạo (học không giám sát · phân cụm · giảm chiều · tự học có giám sát)

Tác giả · An Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo

## Ngôn ngữ

Chuỗi bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: Dùng hộp 🌐 chọn ngôn ngữ ở đầu menu hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu mở địa chỉ bản dịch thì giữ nguyên.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tên file bản dịch có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem |
|---|---|---|
| 한국어 | `index.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Mục lục

| Chương | Tệp | Bước | Đối đầu |
|---|---|---|---|
| Mục lục | `index.html` | Hướng dẫn 3 dòng · Thành viên phòng thí nghiệm · So sánh học có giám sát và không giám sát · Mục lục · Thành tích đối đầu · Dữ liệu | — |
| 1 Học không cần đáp án | `01_no_answer_key.html` | 1-1 Ba cách học · 1-2 Khoảng cách · 1-3 Chuẩn hóa | Có nên chuẩn hóa không? → F Ruồi giấm thắng |
| 2 Gom nhóm | `02_grouping.html` | 2-1 k-평균 · 2-2 엘보 · 2-3 실루엣 · 2-4 계층 군집 · 2-5 체형 세 갈래와 이름표 | 3 túi vs 7 túi → F Ruồi giấm thắng |
| 3 Gấp | `03_folding.html` | 3-1 Thông tin trùng lặp · 3-2 Hướng kéo dài nhất · 3-3 PCA bốn bước · 3-4 Bản đồ cá · 3-5 Tái tạo | Hai trục vs sáu trục → R AbaBot thắng |
| 4 Đoán | `04_guessing.html` | 4-1 Đoán trọng lượng bị che · 4-2 Autoencoder · 4-3 Tìm láng giềng trên bản đồ · 4-4 Cảnh báo ngoài phạm vi đã học | PCA vs autoencoder → R AbaBot thắng |
| Chương cuối · Phòng luyện tập | `practice/index.html` | Mô phỏng vận hành chợ cá: sắp xếp kệ · bản đồ cá · bàn kiểm tra (9 nhiệm vụ) | — |

## Số liệu chính (tái tạo từ code/analysis.py)

| Cái gì | Giá trị |
|---|---|
| Tỉ lệ láng giềng gần nhất cùng loài (đơn vị gốc → chuẩn hóa) | 78.9% → 92.3% |
| Silhouette k-means k=3 tỉ lệ hình thể / điểm đối chiếu nhãn (ARI) | 0.680 / 0.609 (chia bằng 6 giá trị ở đơn vị gốc thì ARI 0.109) |
| Phương sai giải thích PCA PC1 / PC1+PC2 | 87.6% / 96.1% |
| Sai số trung bình khi đoán trọng lượng bị che (nếu đoán bằng trung bình) | 48.7g (318.8g) |
| Sai số tái tạo khi kiểm tra autoencoder 6-16-2-16-6 / PCA hai trục | 0.0102 / 0.0581 |
| Tỉ lệ đúng khi tìm 5 láng giềng trên bản đồ không nhãn (chỉ với 7 nhãn) | 83.1% (45.9%) |
| So sánh học có giám sát: KNN (1 láng giềng) / hồi quy logistic, kiểm định chéo 5 gấp theo từng con cá | 92.0% / 89.8% |

## Chỗ khác so với bản gốc

- Đã đổi phương sai giải thích PC1 87,8% trên slide gốc thành **87,6%** do tính lại trên cùng dữ liệu (chương 3, mục 3-3).
- Đã đổi câu gốc "như dữ liệu cá, nếu thường gập theo đường thẳng thì PCA là đủ" thành **"nếu quan hệ cong như trọng lượng, gấp theo đường cong (autoencoder) tái tạo tốt hơn"** cho khớp với kết quả tính lại (sai số tái tạo autoencoder khoảng 1/6 PCA) (chương 4, mục 4-2).
- "Mâm" trong bản gốc (cụm) được gọi trong chuỗi này là **"túi"**.
- Ví dụ khuôn mặt (khuôn mặt riêng, chính diện và nghiêng) trong bản gốc chỉ mô tả bằng lời, không có hình; cùng nguyên lý được chuyển sang bản đồ cá và cảnh báo "ngoài phạm vi đã học".

## Thư mục

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Dữ liệu

Dữ liệu gốc là Kaggle "Fish market" (Aung Pyae, 159 con thuộc 7 loài). Trong chuỗi học có giám sát, chúng tôi nhân lên thành 1.590 hàng bằng phân phối chuẩn giữ trung bình và phương sai theo loài, rồi bỏ 1 hàng trọng lượng 0 và 35 hàng trùng lặp để còn 1.554 con. Cá nhân bản từ cùng một gốc có cùng `seed_id`, và khi chia học·kiểm tra không tách nhóm này ra.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## Nguyên tắc ghi số

- Đồ thị ghi "dữ liệu thật" vẽ đủ 1.554 con. "Giá trị scikit-learn" là kết quả của `code/analysis.py`; các thí nghiệm khác do trang tự tính trên trình duyệt (chữ số thập phân thứ ba có thể khác do điểm khởi đầu của k-means).
- Nhãn loài không dùng để học, chỉ dùng để chấm điểm và đối chiếu.
- Sai số đo, cá lạ và thời gian kiểm tra trong phòng luyện tập là giá trị minh họa. Chỉ dùng cho giáo dục, không phải khuyến nghị kinh doanh hay đầu tư.

## Bản quyền

Tên, thiết lập và hình vẽ của nhân vật (Tiến sĩ · Trợ lý Haru · Nhà nghiên cứu Ruồi giấm · AbaBot · Thực tập sinh Sia · Thực tập sinh Moa) thuộc bản quyền An Sangsun và không được sử dụng khi chưa có phép. Dữ liệu tuân theo điều kiện của nguồn gốc. Giấy phép cho nội dung trang và mã do tác giả quyết định.

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Unsupervised learning fish lab — learning to predict without labels (unsupervised_fish_lab)

> Even without an answer key, can we find hidden shapes in the data?

Это лабораторная серия разборов обучения без учителя с нуля, в которой **скрыты метки видов** 1 554 рыб с рыбного рынка, а используются только шесть измерений (вес, три длины, высота, ширина). Ведут доктор, ассистентка Хару, исследователь-дрозофила и АбаБот, а стажёрка Моа в каждой главе показывает «заметки к обучению с учителем» — что было в предыдущей серии (там те же рыбы, виды угадывались) и что изучаем сейчас. Все графики и таблицы считаются прямо на странице по реальным данным.

- Site: https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html
- Repository: https://github.com/adminmrobo/unsupervised_fish_lab
- Previous series (supervised learning): [Machine learning easily followed with Fish Market Data](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- Field: Artificial intelligence (unsupervised learning · clustering · dimensionality reduction · self-supervised learning)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo

## Language

This series is available in the original Korean and six foreign-language editions.

- How to choose: Pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. The chosen language is remembered in the browser.
- Automatic switching: When you first visit a Korean page, if your browser language is supported, you are moved to that language edition. If you enter through a translated address, it opens as is.
- Add something like `?lang=en` to the end of the address to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Chapter | Файлы | Step | Head-to-head |
|---|---|---|---|
| Contents | `index.html` | 3-line guide · lab members · comparing supervised and unsupervised learning · contents · head-to-head record · data | — |
| 1 Learning without an answer key | `01_no_answer_key.html` | 1-1 Three ways to learn · 1-2 Distance · 1-3 Standardization | Should we standardize or not? → F Fruit fly wins |
| 2 Grouping | `02_grouping.html` | 2-1 k-평균 · 2-2 엘보 · 2-3 실루엣 · 2-4 계층 군집 · 2-5 체형 세 갈래와 이름표 | 3 bins vs 7 bins → F Fruit fly wins |
| 3 Folding | `03_folding.html` | 3-1 Overlapping information · 3-2 Direction of greatest stretch · 3-3 Four steps of PCA · 3-4 Fish map · 3-5 Reconstruction | Two axes vs six axes → R AbaBot wins |
| 4 Guessing | `04_guessing.html` | 4-1 Guessing hidden weight · 4-2 Autoencoder · 4-3 Finding neighbors on the map · 4-4 Alerts outside the learned range | PCA vs autoencoder → R AbaBot wins |
| Final chapter · Practice room | `practice/index.html` | Fish market operation simulator: shelf sorting · fish map · inspection desk (9 missions) | — |

## Key numbers (reproduced with code/analysis.py)

| What | Value |
|---|---|
| Share of nearest neighbors from the same species (raw units → standardized) | 78.9% → 92.3% |
| Body-shape ratio k-means k=3 silhouette / name-tag comparison score (ARI) | 0.680 / 0.609 (dividing by six raw-unit measurements gives ARI 0.109) |
| PCA explained variance PC1 / PC1+PC2 | 87.6% / 96.1% |
| Average miss in hidden-weight test (when guessing with the mean) | 48.7g (318.8g) |
| Test reconstruction error autoencoder 6-16-2-16-6 / PCA two axes | 0.0102 / 0.0581 |
| Accuracy of 5 neighbors on the map without name tags (with only 7 name-tag fish) | 83.1% (45.9%) |
| Supervised comparison: KNN (1 neighbor) / logistic regression, fish-level 5-fold cross-validation | 92.0% / 89.8% |

## Where this differs from the original material

- The PC1 explained variance of 87.8% on the original slide was replaced with **87.6%**, recalculated on the same data (Chapter 3, section 3-3).
- The original statement "like fish data, if it bends straight, PCA is usually enough" was replaced with **"if there is a curved relationship like weight, curved folding (autoencoder) is better for reconstruction"**, to match the recalculated result (autoencoder reconstruction error about 1/6 of PCA's) (Chapter 4, section 4-2).
- The original "stage" (cluster) is called **"bag"** in this series.
- The original face-photo example (eigenfaces, front and side views) is explained only in words without pictures, and the same principle was carried over to the fish map and the "outside the learned range" alert.

## Folder

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## данные

Исходные данные — Kaggle «Fish market» (Aung Pyae, 159 рыб 7 видов). В серии по обучению с учителем мы увеличили данные до 1 590 строк нормальным распределением с сохранением средних и дисперсий по видам, затем удалили 1 строку с весом 0 и 35 её точных дубликатов, получилось 1 554 рыбы. Рыбы, увеличенные из одной исходной, имеют одинаковый `seed_id`, и при разбиении на обучающие и проверочные данные эта группа не разрывается.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## Principles for displaying numbers

- Графики с пометкой «реальные данные» нарисованы по всем 1 554 рыбам без изменений. «Значения scikit-learn» — результаты `code/analysis.py`, остальные эксперименты страница считает прямо в браузере (из-за разного выбора начальных точек k-средних в третьем знаке после запятой возможны отличия).
- Species name tags are not used for training, only for grading and comparison.
- The measurement error, unusual fish, and inspection time in the practice room are illustrative example values. They are for education and are not management or investment advice.

## Copyright

The names, settings, and illustrations of the characters (Doctor, assistant Haru, the fruit fly researcher, AbaBot, intern Sia, intern Moa) are copyrighted by Ahn Sangsun and may not be used without permission. The data follows the conditions of its original source. The license for the page text and code is determined by the author.

---

<a id="en"></a>

# Unsupervised Learning Fish Lab — AI That Finds Patterns Without Labels (unsupervised_fish_lab)

> Without an answer key, can we still find hidden shapes in the data?

This is a lab commentary series that teaches unsupervised learning from the ground up, using 1,554 fish weighed at the fish market with **their species labels covered**, and only six measurements (weight, three lengths, height, width). The Doctor, assistant Haru, the Fruit Fly Researcher, and AbaBot guide the series, and intern Moa shows in each chapter's "Supervised learning note" how the previous series (predicting species from the same fish) compares with what we're learning now. Every graph and table is computed directly from real data on the page.

- Site: https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html
- Repository: https://github.com/adminmrobo/unsupervised_fish_lab
- Previous series (supervised learning): [Machine Learning Made Easy with Fish Market Data](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- Field: Artificial intelligence (unsupervised learning · clustering · dimensionality reduction · self-supervised learning)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc.

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector at the top of the menu, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switch: when you first open the Korean page, if your browser language is a supported language, the page moves to that language's version. Opening a translated address opens it as is.
- Adding `?lang=en` (for example) to the end of the URL opens that language directly.
- Translated files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Chapter | Files | Stage | Showdown |
|---|---|---|---|
| Contents | `index.html` | Three-line guide · Lab members · Comparing supervised and unsupervised learning · Contents · Showdown record · Data | — |
| 1 Learning without an answer key | `01_no_answer_key.html` | 1-1 Three ways to learn · 1-2 Distance · 1-3 Standardization | Should we standardize or not? → F Fruit Fly wins |
| 2 Grouping | `02_grouping.html` | 2-1 k-평균 · 2-2 엘보 · 2-3 실루엣 · 2-4 계층 군집 · 2-5 체형 세 갈래와 이름표 | 3 pockets vs 7 pockets → F Fruit Fly wins |
| 3 Folding | `03_folding.html` | 3-1 Overlapping information · 3-2 The direction of greatest spread · 3-3 Four steps of PCA · 3-4 Fish map · 3-5 Reconstruction | Two axes vs six axes → R AbaBot wins |
| 4 Predicting | `04_guessing.html` | 4-1 Predicting hidden weight · 4-2 Autoencoder · 4-3 Finding neighbors on the map · 4-4 Alerts for beyond what was learned | PCA vs autoencoder → R AbaBot wins |
| Final chapter · Practice Lab | `practice/index.html` | Fish Market Operations Simulator: organize shelves · fish map · inspection desk (9 missions) | — |

## Key numbers (reproduced by code/analysis.py)

| Item | Value |
|---|---|
| Share of nearest neighbors in the same species (raw units → standardized) | 78.9% → 92.3% |
| Body-shape ratio k-means k=3 silhouette / name-tag agreement (ARI) | 0.680 / 0.609 (splitting into 6 raw-unit measurements gives an ARI of 0.109) |
| PCA variance explained PC1 / PC1+PC2 | 87.6% / 96.1% |
| Mean error when predicting hidden weight on the test set (guessing the average) | 48.7g (318.8g) |
| Held-out reconstruction error: autoencoder 6-16-2-16-6 / PCA two axes | 0.0102 / 0.0581 |
| Accuracy of 5 nearest neighbors on the map without name tags (with 7 name-tagged fish only) | 83.1% (45.9%) |
| Supervised comparison: KNN (1 neighbor) / logistic regression, 5-fold cross-validation by fish | 92.0% / 89.8% |

## Where this differs from the original

- We changed the PC1 explained variance of 87.8% on the original slides to **87.6%**, the value recomputed on the same data (Chapter 3, section 3-3).
- We changed the original's "if data bends mostly in a straight line, as with fish, PCA is enough" to **"if the relationship curves, as weight does, folding along a curve (an autoencoder) is better for reconstruction"** (Chapter 4, section 4-2), to match the recomputed result (the autoencoder's reconstruction error is about 1/6 of PCA's).
- In this series the original's "stage" (cluster) is called a **"pocket."**
- The original's face-photo example (eigenfaces, frontal and side views) is explained in words without pictures, and the same principle is carried over to the fish map and the "beyond what was learned" alert.

## Folder

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Data

The source data is the Kaggle "Fish market" dataset (Aung Pyae, 159 fish, 7 species). In the supervised series we made 1,590 rows by augmenting with normal distributions that keep each species' mean and variance; we then removed 1 row with weight 0 and 35 rows identical to it, using 1,554 fish. Fish augmented from the same original share a `seed_id`, and when we split into training and test sets we never separate that group.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## Principles for displaying numbers

- Graphs marked "Real data" plot all 1,554 fish as they are. "scikit-learn values" come from the results of `code/analysis.py`; the other experiments are computed in the browser on the page (the third decimal may differ due to differences in k-means starting points).
- The species name tags are not used for training; they are used only for grading and checking.
- The measurement error, odd fish, and inspection times in the practice lab are illustrative example values. This is for education and not management or investment advice.

## Copyright

The names, settings, and illustrations of the characters (Doctor, Assistant Haru, Fruit Fly Researcher, AbaBot, Intern Sia, Intern Moa) belong to Ahn Sangsun and may not be used without permission. The data follows the conditions of its original source. The license for the page text and code is set by the author.

---

<a id="zh"></a>

# 无监督学习鱼类研究室 — 不靠标签也能分类的AI（unsupervised_fish_lab）

> 没有答案表，能否找到数据中隐藏的形状？

这是一个连载讲解系列，把在鱼市场测量的1,554条鱼的**物种标签盖住**，只用六个测量值（体重、三种长度、高度、宽度）从零学习无监督学习。博士、助手Haru、果蝇研究员、算盘宝主持，实习生茉雅在每章以「监督学习笔记」对比前一系列（用同样的鱼进行物种预测的监督学习）和本次要学的内容。所有图表和表格都在页面中用真实数据直接计算。

- 网站：https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html
- 代码仓库：https://github.com/adminmrobo/unsupervised_fish_lab
- 前一系列（监督学习）：[用Fish Market Data轻松学机器学习](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- 领域：人工智能（无监督学习 · 聚类 · 降维 · 自监督学习）

作者：安相善（www.ahnboat.xyz）· M-Robo 公司 CEO

## 语言

本系列有韩语原版和6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩语页面时，如果浏览器语言是支持的语言，会跳转到对应语言版本。通过翻译版网址访问时则直接打开。
- 在网址末尾加上 `?lang=en` 之类可直接打开该语言。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 目录

| 章 | 文件 | 步骤 | 对决 |
|---|---|---|---|
| 目录 | `index.html` | 三句话说明 · 研究室成员 · 监督与无监督对比 · 目录 · 对决战绩 · 数据 | — |
| 1 没有答案表也能学 | `01_no_answer_key.html` | 1-1 三种学习方法 · 1-2 距离 · 1-3 标准化 | 要不要做标准化？ → F 果蝇胜 |
| 2 分组 | `02_grouping.html` | 2-1 k-평균 · 2-2 엘보 · 2-3 실루엣 · 2-4 계층 군집 · 2-5 체형 세 갈래와 이름표 | 3个口袋 vs 7个口袋 → F 果蝇胜 |
| 3 压缩 | `03_folding.html` | 3-1 重叠的信息 · 3-2 延伸最远的方向 · 3-3 PCA四步 · 3-4 鱼类地图 · 3-5 还原 | 两轴 vs 六轴全部 → R 算盘宝胜 |
| 4 猜测 | `04_guessing.html` | 4-1 遮住体重猜测 · 4-2 自编码器 · 4-3 地图上找邻居 · 4-4 学过范围外的警报 | PCA vs 自编码器 → R 算盘宝胜 |
| 最后一章 · 实战练习场 | `practice/index.html` | 鱼市场运营模拟器：货架整理 · 鱼类地图 · 验收台（共9个任务） | — |

## 关键数字（code/analysis.py 复现）

| 内容 | 数值 |
|---|---|
| 最近邻属于同一物种的比例（原始单位 → 标准化） | 78.9% → 92.3% |
| 体形比例 k-均值 k=3 轮廓系数 / 对照分数（ARI） | 0.680 / 0.609（用原始单位6个则 ARI 为0.109） |
| PCA 解释方差 PC1 / PC1+PC2 | 87.6% / 96.1% |
| 遮住体重猜测测试的平均误差（用平均值猜时） | 48.7g (318.8g) |
| 测试还原误差 自编码器6-16-2-16-6 / PCA两轴 | 0.0102 / 0.0581 |
| 无标签地图上5个邻居的正确率（仅7张标签时） | 83.1% (45.9%) |
| 监督学习对比：KNN（邻居1）/ 逻辑回归，按鱼的5折交叉验证 | 92.0% / 89.8% |

## 与原始资料不同的地方

- 原始讲义幻灯片中的PC1解释方差87.8%，已按同一数据重新计算为**87.6%**（第3章3-3）。
- 原始资料中“像鱼类数据这样通常沿直线弯曲，用PCA就够了”的说法，根据重新计算结果（自编码器的还原误差约为PCA的1/6），改为**“有像体重那样弯曲的关系时，曲线压缩（自编码器）更利于还原”**（第4章4-2）。
- 原始资料中的“舞台”（聚类）在本系列中称为**“口袋”**。
- 原始资料中的人脸照片例子（特征脸、正面与侧面）只用文字说明，没有配图，同样的原理转移到了鱼类地图和“学过范围外”警报上。

## 文件夹

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 数据

原始数据是Kaggle “Fish market”（Aung Pyae，7种159条鱼）。在监督学习系列中，保持各物种均值与方差并按正态分布扩增，得到1,590行，去掉体重为0的1行和与之相同的35行，共使用1,554条。从同一原始数据扩增出的鱼拥有相同的 `seed_id`，划分训练与测试时不会把这一组拆开。

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## 数字标注原则

- 标为“实际数据”的图表使用全部1,554条鱼绘制。“scikit-learn值”来自 `code/analysis.py` 的结果，其余实验由页面在浏览器中直接计算（因k-均值起始点方式不同，小数点第三位可能略有差异）。
- 物种标签不用于学习，只用于评分和对照。
- 实战练习场中的测量误差、异常鱼和验收时间为说明用的示例值。仅供教学，不是经营·投资建议。

## 版权

角色（博士、助手Haru、果蝇研究员、算盘宝、实习生西娅、实习生茉雅）的名称、设定和插画版权归安相善所有，未经许可不得使用。数据遵循原始来源的条件。页面正文与代码的许可由作者决定。

---

<a id="ja"></a>

# 教師なし学習 魚の研究室 — 名札なしで当てるAI（unsupervised_fish_lab）

> 答えの表がなくても、データの中に隠れた形を見つけられるだろうか？

魚市場で測った魚1,554匹の**種の名札を隠し**、測定値六つ（重さ・長さ三種・高さ・幅）だけで教師なし学習を基礎から学ぶ研究室の解説シリーズです。博士・助手のハル・ショウジョウバエ研究員・アバボットが進行し、インターンのモアが各章で「教師あり学習ノート」として前のシリーズ（同じ魚で種を当てた教師あり学習）と今学んでいることを並べて示します。すべての図と表は、ページ上で実データを使って直接計算します。

- サイト：https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html
- リポジトリ：https://github.com/adminmrobo/unsupervised_fish_lab
- 前のシリーズ（教師あり学習）：[Fish Market Dataで手軽に学ぶ機械学習](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- 分野：人工知能（教師なし学習 · クラスタリング · 次元削減 · 自己教師あり学習）

執筆 · アン・サンソン（www.ahnboat.xyz） · (株)M-Robo 代表

## 言語

このシリーズは韓国語の原本と、外国語版6つで読めます。

- 選び方：画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ったとき、ブラウザの言語が対応言語なら、その言語版に移動します。翻訳版のURLから入ったときはそのまま開きます。
- URLの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 目次

| 章 | ファイル | 段階 | 対決 |
|---|---|---|---|
| 目次 | `index.html` | 3行案内 · 研究室のメンバー · 教師あり学習と教師なし学習の比較 · 目次 · 対決の戦績 · データ | — |
| 1 答えの表なしで学ぶ | `01_no_answer_key.html` | 1-1 三つの学び方 · 1-2 距離 · 1-3 標準化 | 標準化をするか、しないか → F ショウジョウバエの勝ち |
| 2 まとめる | `02_grouping.html` | 2-1 k平均 · 2-2 エルボー · 2-3 シルエット · 2-4 階層クラスタリング · 2-5 体型の三つの枝と名札 | かごの数 3個 vs 7個 → F ショウジョウバエの勝ち |
| 3 折りたたむ | `03_folding.html` | 3-1 重なった情報 · 3-2 最も長く伸びた方向 · 3-3 PCA四つのステップ · 3-4 魚の地図 · 3-5 復元 | 二軸 vs 六軸 → R アバボットの勝ち |
| 4 当てる | `04_guessing.html` | 4-1 隠れた重さを当てる · 4-2 オートエンコーダー · 4-3 地図上の隣人探し · 4-4 学んだ範囲外の警告 | PCA vs オートエンコーダー → R アバボットの勝ち |
| 最終章 · 実践演習場 | `practice/index.html` | 魚市場運営シミュレーター：売り場の整理 · 魚の地図 · 検収台（ミッション9つ） | — |

## 主要な数字（code/analysis.py で再現）

| 何を | 値 |
|---|---|
| 最も近い隣人が同じ種である割合（元の単位 → 標準化） | 78.9% → 92.3% |
| 体型の比率 k-平均 k=3 のシルエット / 名札照合の点（ARI） | 0.680 / 0.609（元の単位6つで分けると ARI 0.109） |
| PCA 説明された分散 PC1 / PC1+PC2 | 87.6% / 96.1% |
| 隠れた重さを当てるテストの平均のずれ（平均で当てた場合） | 48.7g (318.8g) |
| テストの復元誤差 オートエンコーダー 6-16-2-16-6 / PCA 二軸 | 0.0102 / 0.0581 |
| 名札なしで描いた地図の上の隣人5匹の正答率（名札7枚だけの場合） | 83.1% (45.9%) |
| 教師あり学習の比較：KNN（隣人1） / ロジスティック回帰、魚単位5分割交差検証 | 92.0% / 89.8% |

## 元の資料と違えた箇所

- 元資料のスライドにあった PC1 の説明された分散 87.8% を、同じデータで計算し直した **87.6%** に変えました（3章 3-3）。
- 元資料の「魚のデータのように大抵は直線で折り畳めるならPCAで十分」を、計算し直した結果（オートエンコーダーの復元誤差はPCAの約1/6）に合わせて、**「重さのように曲がった関係があるなら、曲線で折りたたむ（オートエンコーダー）方が復元に有利」**に変えました（4章 4-2）。
- 元資料の「舞台」（クラスタ）を、このシリーズでは**「かご」**と呼びます。
- 元資料の顔写真の例（固有の顔、正面・横顔）は絵なしで言葉だけで説明し、同じ原理を魚の地図と「学んだ範囲外」の警告に移しました。

## フォルダ

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## データ

元のデータは Kaggle "Fish market"（Aung Pyae、魚7種159匹）です。教師あり学習シリーズで、種ごとの平均・分散を保って正規分布で増やした1,590行を作り、重さ0の1行と同じ35行を除いた1,554匹を使います。同じ元データから増やした魚は同じ `seed_id` を持ち、学習・テストに分けるときはこのまとまりを分けません。

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## 数字表示の原則

- 「実際のデータ」と表示したグラフは1,554匹をそのまま描いています。「scikit-learn の値」は `code/analysis.py` の結果で、残りの実験はページがブラウザ上で直接計算します（k-平均の開始点の違いで小数第3位が異なることがあります）。
- 種の名札は学習には使わず、採点と照合にだけ使います。
- 実践演習場の測定誤差、変わった魚、検収時間は説明用の例の値です。教育用であり、経営・投資の助言ではありません。

## 著作権

キャラクター（博士・助手のハル・ショウジョウバエ研究員・アバボット・インターンのシア・インターンのモア）の名前・設定・絵の著作権はアン・サンソンにあり、許可なく使用できません。データは元の出典の条件に従います。ページ本文とコードのライセンスは作者が定めます。

---

<a id="uz"></a>

# Nazoratsiz o‘rganish baliq tadqiqot xonasi — yorliqsiz topadigan AI (unsupervised_fish_lab)

> Javob kaliti bo‘lmasa ham ma’lumot ichidagi yashirin shaklni topa olamizmi?

Baliq bozorida oʻlchangan 1,554 ta baliqning **tur belgilarini yopib**, oltita oʻlchov qiymati (vazn, uch xil uzunlik, boʻyi, eni) bilan nazoratsiz oʻrganishni asosdan oʻrgatadigan laboratoriya sharhlari seriyasi. Doktor, yordamchi Haru, meva pashshasi tadqiqotchisi va AbaBot olib boradi, stajyor Moa har bobda «Nazoratli oʻrganish daftari» orqali oldingi seriya (xuddi shu baliqlar bilan turni taxmin qilgan nazoratli oʻrganish) va hozir oʻrganilayotgan narsani yonma-yon koʻrsatadi. Barcha grafik va jadvallar sahifada haqiqiy maʼlumotdan toʻgʻridan-toʻgʻri hisoblanadi.

- Sayt: https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html
- Repozitoriy: https://github.com/adminmrobo/unsupervised_fish_lab
- Oldingi seriya (nazoratli o‘rganish): [Fish Market Data bilan oson mashina o‘rganishi](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- Soha: sun’iy intellekt (nazoratsiz o‘rganish · klasterlash · o‘lchamni kamaytirish · o‘z-o‘zini nazorat qilish)

Muallif · Ahn Sangsun (www.ahnboat.xyz) · (MChJ) M-Robo rahbari

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi variantda o‘qilishi mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxati yoki o‘ng pastki 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi kirganda brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, shu tildagi variantga o‘tiladi. Tarjima manziliga kirilsa, o‘sha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Til variantining fayl nomi `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija

| Bob | Fayllar | Bosqich | Bellashuv |
|---|---|---|---|
| Mundarija | `index.html` | 3 qadam yo‘riqnomasi · tadqiqot xonasi a’zolari · nazoratli va nazoratsiz o‘rganishni solishtirish · mundarija · bellashuv hisobi · ma’lumot | — |
| 1 Javob kalitisiz o‘rganish | `01_no_answer_key.html` | 1-1 uch xil o‘rganish usuli · 1-2 masofa · 1-3 standartlashtirish | Standartlashtirish qilishmi, yo‘qmi? → F Pashsha gʻolib |
| 2 Guruhlash | `02_grouping.html` | 2-1 k-평균 · 2-2 엘보 · 2-3 실루엣 · 2-4 계층 군집 · 2-5 체형 세 갈래와 이름표 | 3 ta yoki 7 ta xalta → F Pashsha gʻolib |
| 3 Yassilash | `03_folding.html` | 3-1 takrorlangan ma’lumot · 3-2 eng uzun yo‘nalish · 3-3 PCA to‘rt qadam · 3-4 baliq xaritasi · 3-5 tiklash | Ikki o‘q va olti o‘q → R AbaBot gʻolib |
| 4 Taxmin | `04_guessing.html` | 4-1 yashirilgan og‘irlikni topish · 4-2 avtokoder · 4-3 xaritada qo‘shnini topish · 4-4 o‘rganilgan diapazondan tashqari signal | PCA yoki avtokoder → R AbaBot gʻolib |
| Oxirgi bob · Amaliy mashq | `practice/index.html` | Baliq bozori operatsion simulyatori: tokchalarga ajratish · baliq xaritasi · tekshiruv stoli (9 ta vazifa) | — |

## Asosiy raqamlar (code/analysis.py takrori)

| Nima | Qiymat |
|---|---|
| Eng yaqin qo‘shni bir xil tur bo‘lish ulushi (birlik → standartlashtirish) | 78.9% → 92.3% |
| Tana nisbati k-o‘rtacha k=3 siluet / yorliq solishtirish (ARI) | 0.680 / 0.609 (asl 6 o'lchov bilan bo'lsak, ARI 0.109) |
| PCA tushuntirilgan dispersiya PC1 / PC1+PC2 | 87.6% / 96.1% |
| Yashirilgan og‘irlikni taxmin testi o‘rtacha xato (o‘rtacha bilan taxmin qilsak) | 48.7g (318.8g) |
| Sinov tiklash xatosi avtokoder 6-16-2-16-6 / PCA ikki o‘q | 0.0102 / 0.0581 |
| Yorliqsiz chizilgan xaritada 5 qo‘shni to‘g‘riligi (faqat 7 yorliq bo‘lsa) | 83.1% (45.9%) |
| Nazoratli o‘rganish solishtiruvi: KNN (1 qo‘shni) / logistik regressiya, baliq darajasida 5 qatlamli kesishgan tekshiruv | 92.0% / 89.8% |

## Asl manbadan farq qilgan joylar

- Asl slaydda PC1 tushuntirilgan dispersiya 87,8% edi, xuddi shu ma’lumotda qayta hisoblangan **87,6%** bilan almashtirildi (3-bob 3-3).
- Asldagi «baliq ma’lumotidek odatda to‘g‘ri chiziq bo‘ylab egilsa PCA yetarli» gapi, qayta hisoblash natijasiga (avtokoder tiklash xatosi PCA dan taxminan 1/6 ga teng) mos ravishda **«og‘irlik kabi egri bog‘liqlik bo‘lsa, egri yassilash (avtokoder) tiklash uchun foydali»** deb o‘zgartirildi (4-bob 4-2).
- Asldagi «sahna» (klaster) bu seriyada **«xalta»** deb ataladi.
- Asldagi yuz rasmi misoli (xos yuzlar, old va yon ko‘rinish) rasmsiz og‘zaki tushuntirildi, xuddi shu printsip baliq xaritasi va «o‘rganilgan diapazondan tashqari» signaliga ko‘chirildi.

## Papka

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Maʼlumot

Asl maʼlumot Kaggle "Fish market" (Aung Pyae, 7 tur, 159 ta baliq). Nazoratli oʻrganish seriyasida har tur oʻrtacha va dispersiyasini saqlab normal taqsimot bilan koʻpaytirilgan 1,590 qator yaratilgan, vazni 0 boʻlgan 1 qator va unga teng 35 qator olib tashlanib 1,554 ta ishlatiladi. Bir asl maʼlumotdan koʻpaytirilgan baliqlar bir xil `seed_id` ga ega va oʻquv-sinovga boʻlinganda bu guruh boʻlinmaydi.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## Raqamlarni ko‘rsatish qoidasi

- "Haqiqiy maʼlumot" deb belgilangan grafiklar 1,554 ta toʻgʻridan-toʻgʻri chizilgan. "scikit-learn qiymati" — `code/analysis.py` natijasi, qolgan tajribalarni sahifa brauzerda oʻzi hisoblaydi (k-oʻrtacha boshlangʻich nuqta usuli farqi sababli oʻnlik kasrning uchinchi xonasi farq qilishi mumkin).
- Tur yorlig‘i o‘rganishda ishlatilmaydi, faqat baholash va solishtirishda ishlatiladi.
- Amaliy mashqdagi o‘lchov xatosi, g‘alati baliqlar va tekshiruv vaqti o‘quv uchun misol qiymatlar. O‘quv maqsadida, tijorat yoki investitsiya bo‘yicha tavsiya emas.

## Mualliflik huquqi

Personajlar (doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi, AbaBot, stajyor Sia, stajyor Moa) nomi, sozlamasi va rasmlarining mualliflik huquqi Ahn Sangsun’ga tegishli, ruxsatsiz ishlatib bo‘lmaydi. Ma’lumot asl manba shartlariga bo‘ysunadi. Sahifa matni va koddagi litsenziyani muallif belgilaydi.

---

<a id="ru"></a>

# Unsupervised learning fish lab — learning to predict without labels (unsupervised_fish_lab)

> Even without an answer key, can we find hidden shapes in the data?

Это лабораторная серия разборов обучения без учителя с нуля, в которой **скрыты метки видов** 1 554 рыб с рыбного рынка, а используются только шесть измерений (вес, три длины, высота, ширина). Ведут доктор, ассистентка Хару, исследователь-дрозофила и АбаБот, а стажёрка Моа в каждой главе показывает «заметки к обучению с учителем» — что было в предыдущей серии (там те же рыбы, виды угадывались) и что изучаем сейчас. Все графики и таблицы считаются прямо на странице по реальным данным.

- Site: https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html
- Repository: https://github.com/adminmrobo/unsupervised_fish_lab
- Previous series (supervised learning): [Machine learning easily followed with Fish Market Data](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- Field: Artificial intelligence (unsupervised learning · clustering · dimensionality reduction · self-supervised learning)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo

## Language

This series is available in the original Korean and six foreign-language editions.

- How to choose: Pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. The chosen language is remembered in the browser.
- Automatic switching: When you first visit a Korean page, if your browser language is supported, you are moved to that language edition. If you enter through a translated address, it opens as is.
- Add something like `?lang=en` to the end of the address to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Chapter | Файлы | Step | Head-to-head |
|---|---|---|---|
| Contents | `index.html` | 3-line guide · lab members · comparing supervised and unsupervised learning · contents · head-to-head record · data | — |
| 1 Learning without an answer key | `01_no_answer_key.html` | 1-1 Three ways to learn · 1-2 Distance · 1-3 Standardization | Should we standardize or not? → F Fruit fly wins |
| 2 Grouping | `02_grouping.html` | 2-1 k-평균 · 2-2 엘보 · 2-3 실루엣 · 2-4 계층 군집 · 2-5 체형 세 갈래와 이름표 | 3 bins vs 7 bins → F Fruit fly wins |
| 3 Folding | `03_folding.html` | 3-1 Overlapping information · 3-2 Direction of greatest stretch · 3-3 Four steps of PCA · 3-4 Fish map · 3-5 Reconstruction | Two axes vs six axes → R AbaBot wins |
| 4 Guessing | `04_guessing.html` | 4-1 Guessing hidden weight · 4-2 Autoencoder · 4-3 Finding neighbors on the map · 4-4 Alerts outside the learned range | PCA vs autoencoder → R AbaBot wins |
| Final chapter · Practice room | `practice/index.html` | Fish market operation simulator: shelf sorting · fish map · inspection desk (9 missions) | — |

## Key numbers (reproduced with code/analysis.py)

| What | Value |
|---|---|
| Share of nearest neighbors from the same species (raw units → standardized) | 78.9% → 92.3% |
| Body-shape ratio k-means k=3 silhouette / name-tag comparison score (ARI) | 0.680 / 0.609 (dividing by six raw-unit measurements gives ARI 0.109) |
| PCA explained variance PC1 / PC1+PC2 | 87.6% / 96.1% |
| Average miss in hidden-weight test (when guessing with the mean) | 48.7g (318.8g) |
| Test reconstruction error autoencoder 6-16-2-16-6 / PCA two axes | 0.0102 / 0.0581 |
| Accuracy of 5 neighbors on the map without name tags (with only 7 name-tag fish) | 83.1% (45.9%) |
| Supervised comparison: KNN (1 neighbor) / logistic regression, fish-level 5-fold cross-validation | 92.0% / 89.8% |

## Where this differs from the original material

- The PC1 explained variance of 87.8% on the original slide was replaced with **87.6%**, recalculated on the same data (Chapter 3, section 3-3).
- The original statement "like fish data, if it bends straight, PCA is usually enough" was replaced with **"if there is a curved relationship like weight, curved folding (autoencoder) is better for reconstruction"**, to match the recalculated result (autoencoder reconstruction error about 1/6 of PCA's) (Chapter 4, section 4-2).
- The original "stage" (cluster) is called **"bag"** in this series.
- The original face-photo example (eigenfaces, front and side views) is explained only in words without pictures, and the same principle was carried over to the fish map and the "outside the learned range" alert.

## Folder

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## данные

Исходные данные — Kaggle «Fish market» (Aung Pyae, 159 рыб 7 видов). В серии по обучению с учителем мы увеличили данные до 1 590 строк нормальным распределением с сохранением средних и дисперсий по видам, затем удалили 1 строку с весом 0 и 35 её точных дубликатов, получилось 1 554 рыбы. Рыбы, увеличенные из одной исходной, имеют одинаковый `seed_id`, и при разбиении на обучающие и проверочные данные эта группа не разрывается.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## Principles for displaying numbers

- Графики с пометкой «реальные данные» нарисованы по всем 1 554 рыбам без изменений. «Значения scikit-learn» — результаты `code/analysis.py`, остальные эксперименты страница считает прямо в браузере (из-за разного выбора начальных точек k-средних в третьем знаке после запятой возможны отличия).
- Species name tags are not used for training, only for grading and comparison.
- The measurement error, unusual fish, and inspection time in the practice room are illustrative example values. They are for education and are not management or investment advice.

## Copyright

The names, settings, and illustrations of the characters (Doctor, assistant Haru, the fruit fly researcher, AbaBot, intern Sia, intern Moa) are copyrighted by Ahn Sangsun and may not be used without permission. The data follows the conditions of its original source. The license for the page text and code is determined by the author.

---

<a id="vi"></a>

# Phòng thí nghiệm cá không nhãn — AI khớp mẫu không cần nhãn (unsupervised_fish_lab)

> Không có bảng đáp án, liệu có tìm được hình mẫu ẩn trong dữ liệu không?

Chuỗi bài giải thích phòng thí nghiệm này dạy học không giám sát từ đầu, với 1.554 con cá đo ở chợ cá, **đã che nhãn loài**, chỉ dùng sáu số đo (trọng lượng, ba chiều dài, chiều cao, chiều rộng). Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt; thực tập sinh Moa, ở mỗi chương, đưa ra "Ghi chú học có giám sát" để so sánh chuỗi trước (học có giám sát dùng cùng loài cá) với chủ đề hiện tại. Mọi đồ thị và bảng đều được tính trực tiếp trên trang bằng dữ liệu thật.

- Trang web: https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html
- Kho mã: https://github.com/adminmrobo/unsupervised_fish_lab
- Chuỗi trước (học có giám sát): [Machine learning dễ theo với Fish Market Data](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- Lĩnh vực: Trí tuệ nhân tạo (học không giám sát · phân cụm · giảm chiều · tự học có giám sát)

Tác giả · An Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo

## Ngôn ngữ

Chuỗi bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: Dùng hộp 🌐 chọn ngôn ngữ ở đầu menu hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu mở địa chỉ bản dịch thì giữ nguyên.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tên file bản dịch có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem |
|---|---|---|
| 한국어 | `index.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Mục lục

| Chương | Tệp | Bước | Đối đầu |
|---|---|---|---|
| Mục lục | `index.html` | Hướng dẫn 3 dòng · Thành viên phòng thí nghiệm · So sánh học có giám sát và không giám sát · Mục lục · Thành tích đối đầu · Dữ liệu | — |
| 1 Học không cần đáp án | `01_no_answer_key.html` | 1-1 Ba cách học · 1-2 Khoảng cách · 1-3 Chuẩn hóa | Có nên chuẩn hóa không? → F Ruồi giấm thắng |
| 2 Gom nhóm | `02_grouping.html` | 2-1 k-평균 · 2-2 엘보 · 2-3 실루엣 · 2-4 계층 군집 · 2-5 체형 세 갈래와 이름표 | 3 túi vs 7 túi → F Ruồi giấm thắng |
| 3 Gấp | `03_folding.html` | 3-1 Thông tin trùng lặp · 3-2 Hướng kéo dài nhất · 3-3 PCA bốn bước · 3-4 Bản đồ cá · 3-5 Tái tạo | Hai trục vs sáu trục → R AbaBot thắng |
| 4 Đoán | `04_guessing.html` | 4-1 Đoán trọng lượng bị che · 4-2 Autoencoder · 4-3 Tìm láng giềng trên bản đồ · 4-4 Cảnh báo ngoài phạm vi đã học | PCA vs autoencoder → R AbaBot thắng |
| Chương cuối · Phòng luyện tập | `practice/index.html` | Mô phỏng vận hành chợ cá: sắp xếp kệ · bản đồ cá · bàn kiểm tra (9 nhiệm vụ) | — |

## Số liệu chính (tái tạo từ code/analysis.py)

| Cái gì | Giá trị |
|---|---|
| Tỉ lệ láng giềng gần nhất cùng loài (đơn vị gốc → chuẩn hóa) | 78.9% → 92.3% |
| Silhouette k-means k=3 tỉ lệ hình thể / điểm đối chiếu nhãn (ARI) | 0.680 / 0.609 (chia bằng 6 giá trị ở đơn vị gốc thì ARI 0.109) |
| Phương sai giải thích PCA PC1 / PC1+PC2 | 87.6% / 96.1% |
| Sai số trung bình khi đoán trọng lượng bị che (nếu đoán bằng trung bình) | 48.7g (318.8g) |
| Sai số tái tạo khi kiểm tra autoencoder 6-16-2-16-6 / PCA hai trục | 0.0102 / 0.0581 |
| Tỉ lệ đúng khi tìm 5 láng giềng trên bản đồ không nhãn (chỉ với 7 nhãn) | 83.1% (45.9%) |
| So sánh học có giám sát: KNN (1 láng giềng) / hồi quy logistic, kiểm định chéo 5 gấp theo từng con cá | 92.0% / 89.8% |

## Chỗ khác so với bản gốc

- Đã đổi phương sai giải thích PC1 87,8% trên slide gốc thành **87,6%** do tính lại trên cùng dữ liệu (chương 3, mục 3-3).
- Đã đổi câu gốc "như dữ liệu cá, nếu thường gập theo đường thẳng thì PCA là đủ" thành **"nếu quan hệ cong như trọng lượng, gấp theo đường cong (autoencoder) tái tạo tốt hơn"** cho khớp với kết quả tính lại (sai số tái tạo autoencoder khoảng 1/6 PCA) (chương 4, mục 4-2).
- "Mâm" trong bản gốc (cụm) được gọi trong chuỗi này là **"túi"**.
- Ví dụ khuôn mặt (khuôn mặt riêng, chính diện và nghiêng) trong bản gốc chỉ mô tả bằng lời, không có hình; cùng nguyên lý được chuyển sang bản đồ cá và cảnh báo "ngoài phạm vi đã học".

## Thư mục

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Dữ liệu

Dữ liệu gốc là Kaggle "Fish market" (Aung Pyae, 159 con thuộc 7 loài). Trong chuỗi học có giám sát, chúng tôi nhân lên thành 1.590 hàng bằng phân phối chuẩn giữ trung bình và phương sai theo loài, rồi bỏ 1 hàng trọng lượng 0 và 35 hàng trùng lặp để còn 1.554 con. Cá nhân bản từ cùng một gốc có cùng `seed_id`, và khi chia học·kiểm tra không tách nhóm này ra.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## Nguyên tắc ghi số

- Đồ thị ghi "dữ liệu thật" vẽ đủ 1.554 con. "Giá trị scikit-learn" là kết quả của `code/analysis.py`; các thí nghiệm khác do trang tự tính trên trình duyệt (chữ số thập phân thứ ba có thể khác do điểm khởi đầu của k-means).
- Nhãn loài không dùng để học, chỉ dùng để chấm điểm và đối chiếu.
- Sai số đo, cá lạ và thời gian kiểm tra trong phòng luyện tập là giá trị minh họa. Chỉ dùng cho giáo dục, không phải khuyến nghị kinh doanh hay đầu tư.

## Bản quyền

Tên, thiết lập và hình vẽ của nhân vật (Tiến sĩ · Trợ lý Haru · Nhà nghiên cứu Ruồi giấm · AbaBot · Thực tập sinh Sia · Thực tập sinh Moa) thuộc bản quyền An Sangsun và không được sử dụng khi chưa có phép. Dữ liệu tuân theo điều kiện của nguồn gốc. Giấy phép cho nội dung trang và mã do tác giả quyết định.

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Phòng thí nghiệm cá không nhãn — AI khớp mẫu không cần nhãn (unsupervised_fish_lab)

> Không có bảng đáp án, liệu có tìm được hình mẫu ẩn trong dữ liệu không?

Chuỗi bài giải thích phòng thí nghiệm này dạy học không giám sát từ đầu, với 1.554 con cá đo ở chợ cá, **đã che nhãn loài**, chỉ dùng sáu số đo (trọng lượng, ba chiều dài, chiều cao, chiều rộng). Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt; thực tập sinh Moa, ở mỗi chương, đưa ra "Ghi chú học có giám sát" để so sánh chuỗi trước (học có giám sát dùng cùng loài cá) với chủ đề hiện tại. Mọi đồ thị và bảng đều được tính trực tiếp trên trang bằng dữ liệu thật.

- Trang web: https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html
- Kho mã: https://github.com/adminmrobo/unsupervised_fish_lab
- Chuỗi trước (học có giám sát): [Machine learning dễ theo với Fish Market Data](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- Lĩnh vực: Trí tuệ nhân tạo (học không giám sát · phân cụm · giảm chiều · tự học có giám sát)

Tác giả · An Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo

## Ngôn ngữ

Chuỗi bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: Dùng hộp 🌐 chọn ngôn ngữ ở đầu menu hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu mở địa chỉ bản dịch thì giữ nguyên.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tên file bản dịch có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem |
|---|---|---|
| 한국어 | `index.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Mục lục

| Chương | Tệp | Bước | Đối đầu |
|---|---|---|---|
| Mục lục | `index.html` | Hướng dẫn 3 dòng · Thành viên phòng thí nghiệm · So sánh học có giám sát và không giám sát · Mục lục · Thành tích đối đầu · Dữ liệu | — |
| 1 Học không cần đáp án | `01_no_answer_key.html` | 1-1 Ba cách học · 1-2 Khoảng cách · 1-3 Chuẩn hóa | Có nên chuẩn hóa không? → F Ruồi giấm thắng |
| 2 Gom nhóm | `02_grouping.html` | 2-1 k-평균 · 2-2 엘보 · 2-3 실루엣 · 2-4 계층 군집 · 2-5 체형 세 갈래와 이름표 | 3 túi vs 7 túi → F Ruồi giấm thắng |
| 3 Gấp | `03_folding.html` | 3-1 Thông tin trùng lặp · 3-2 Hướng kéo dài nhất · 3-3 PCA bốn bước · 3-4 Bản đồ cá · 3-5 Tái tạo | Hai trục vs sáu trục → R AbaBot thắng |
| 4 Đoán | `04_guessing.html` | 4-1 Đoán trọng lượng bị che · 4-2 Autoencoder · 4-3 Tìm láng giềng trên bản đồ · 4-4 Cảnh báo ngoài phạm vi đã học | PCA vs autoencoder → R AbaBot thắng |
| Chương cuối · Phòng luyện tập | `practice/index.html` | Mô phỏng vận hành chợ cá: sắp xếp kệ · bản đồ cá · bàn kiểm tra (9 nhiệm vụ) | — |

## Số liệu chính (tái tạo từ code/analysis.py)

| Cái gì | Giá trị |
|---|---|
| Tỉ lệ láng giềng gần nhất cùng loài (đơn vị gốc → chuẩn hóa) | 78.9% → 92.3% |
| Silhouette k-means k=3 tỉ lệ hình thể / điểm đối chiếu nhãn (ARI) | 0.680 / 0.609 (chia bằng 6 giá trị ở đơn vị gốc thì ARI 0.109) |
| Phương sai giải thích PCA PC1 / PC1+PC2 | 87.6% / 96.1% |
| Sai số trung bình khi đoán trọng lượng bị che (nếu đoán bằng trung bình) | 48.7g (318.8g) |
| Sai số tái tạo khi kiểm tra autoencoder 6-16-2-16-6 / PCA hai trục | 0.0102 / 0.0581 |
| Tỉ lệ đúng khi tìm 5 láng giềng trên bản đồ không nhãn (chỉ với 7 nhãn) | 83.1% (45.9%) |
| So sánh học có giám sát: KNN (1 láng giềng) / hồi quy logistic, kiểm định chéo 5 gấp theo từng con cá | 92.0% / 89.8% |

## Chỗ khác so với bản gốc

- Đã đổi phương sai giải thích PC1 87,8% trên slide gốc thành **87,6%** do tính lại trên cùng dữ liệu (chương 3, mục 3-3).
- Đã đổi câu gốc "như dữ liệu cá, nếu thường gập theo đường thẳng thì PCA là đủ" thành **"nếu quan hệ cong như trọng lượng, gấp theo đường cong (autoencoder) tái tạo tốt hơn"** cho khớp với kết quả tính lại (sai số tái tạo autoencoder khoảng 1/6 PCA) (chương 4, mục 4-2).
- "Mâm" trong bản gốc (cụm) được gọi trong chuỗi này là **"túi"**.
- Ví dụ khuôn mặt (khuôn mặt riêng, chính diện và nghiêng) trong bản gốc chỉ mô tả bằng lời, không có hình; cùng nguyên lý được chuyển sang bản đồ cá và cảnh báo "ngoài phạm vi đã học".

## Thư mục

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Dữ liệu

Dữ liệu gốc là Kaggle "Fish market" (Aung Pyae, 159 con thuộc 7 loài). Trong chuỗi học có giám sát, chúng tôi nhân lên thành 1.590 hàng bằng phân phối chuẩn giữ trung bình và phương sai theo loài, rồi bỏ 1 hàng trọng lượng 0 và 35 hàng trùng lặp để còn 1.554 con. Cá nhân bản từ cùng một gốc có cùng `seed_id`, và khi chia học·kiểm tra không tách nhóm này ra.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## Nguyên tắc ghi số

- Đồ thị ghi "dữ liệu thật" vẽ đủ 1.554 con. "Giá trị scikit-learn" là kết quả của `code/analysis.py`; các thí nghiệm khác do trang tự tính trên trình duyệt (chữ số thập phân thứ ba có thể khác do điểm khởi đầu của k-means).
- Nhãn loài không dùng để học, chỉ dùng để chấm điểm và đối chiếu.
- Sai số đo, cá lạ và thời gian kiểm tra trong phòng luyện tập là giá trị minh họa. Chỉ dùng cho giáo dục, không phải khuyến nghị kinh doanh hay đầu tư.

## Bản quyền

Tên, thiết lập và hình vẽ của nhân vật (Tiến sĩ · Trợ lý Haru · Nhà nghiên cứu Ruồi giấm · AbaBot · Thực tập sinh Sia · Thực tập sinh Moa) thuộc bản quyền An Sangsun và không được sử dụng khi chưa có phép. Dữ liệu tuân theo điều kiện của nguồn gốc. Giấy phép cho nội dung trang và mã do tác giả quyết định.

---

<a id="en"></a>

# Unsupervised Learning Fish Lab — AI That Finds Patterns Without Labels (unsupervised_fish_lab)

> Without an answer key, can we still find hidden shapes in the data?

This is a lab commentary series that teaches unsupervised learning from the ground up, using 1,554 fish weighed at the fish market with **their species labels covered**, and only six measurements (weight, three lengths, height, width). The Doctor, assistant Haru, the Fruit Fly Researcher, and AbaBot guide the series, and intern Moa shows in each chapter's "Supervised learning note" how the previous series (predicting species from the same fish) compares with what we're learning now. Every graph and table is computed directly from real data on the page.

- Site: https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html
- Repository: https://github.com/adminmrobo/unsupervised_fish_lab
- Previous series (supervised learning): [Machine Learning Made Easy with Fish Market Data](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- Field: Artificial intelligence (unsupervised learning · clustering · dimensionality reduction · self-supervised learning)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc.

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector at the top of the menu, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switch: when you first open the Korean page, if your browser language is a supported language, the page moves to that language's version. Opening a translated address opens it as is.
- Adding `?lang=en` (for example) to the end of the URL opens that language directly.
- Translated files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Chapter | Files | Stage | Showdown |
|---|---|---|---|
| Contents | `index.html` | Three-line guide · Lab members · Comparing supervised and unsupervised learning · Contents · Showdown record · Data | — |
| 1 Learning without an answer key | `01_no_answer_key.html` | 1-1 Three ways to learn · 1-2 Distance · 1-3 Standardization | Should we standardize or not? → F Fruit Fly wins |
| 2 Grouping | `02_grouping.html` | 2-1 k-평균 · 2-2 엘보 · 2-3 실루엣 · 2-4 계층 군집 · 2-5 체형 세 갈래와 이름표 | 3 pockets vs 7 pockets → F Fruit Fly wins |
| 3 Folding | `03_folding.html` | 3-1 Overlapping information · 3-2 The direction of greatest spread · 3-3 Four steps of PCA · 3-4 Fish map · 3-5 Reconstruction | Two axes vs six axes → R AbaBot wins |
| 4 Predicting | `04_guessing.html` | 4-1 Predicting hidden weight · 4-2 Autoencoder · 4-3 Finding neighbors on the map · 4-4 Alerts for beyond what was learned | PCA vs autoencoder → R AbaBot wins |
| Final chapter · Practice Lab | `practice/index.html` | Fish Market Operations Simulator: organize shelves · fish map · inspection desk (9 missions) | — |

## Key numbers (reproduced by code/analysis.py)

| Item | Value |
|---|---|
| Share of nearest neighbors in the same species (raw units → standardized) | 78.9% → 92.3% |
| Body-shape ratio k-means k=3 silhouette / name-tag agreement (ARI) | 0.680 / 0.609 (splitting into 6 raw-unit measurements gives an ARI of 0.109) |
| PCA variance explained PC1 / PC1+PC2 | 87.6% / 96.1% |
| Mean error when predicting hidden weight on the test set (guessing the average) | 48.7g (318.8g) |
| Held-out reconstruction error: autoencoder 6-16-2-16-6 / PCA two axes | 0.0102 / 0.0581 |
| Accuracy of 5 nearest neighbors on the map without name tags (with 7 name-tagged fish only) | 83.1% (45.9%) |
| Supervised comparison: KNN (1 neighbor) / logistic regression, 5-fold cross-validation by fish | 92.0% / 89.8% |

## Where this differs from the original

- We changed the PC1 explained variance of 87.8% on the original slides to **87.6%**, the value recomputed on the same data (Chapter 3, section 3-3).
- We changed the original's "if data bends mostly in a straight line, as with fish, PCA is enough" to **"if the relationship curves, as weight does, folding along a curve (an autoencoder) is better for reconstruction"** (Chapter 4, section 4-2), to match the recomputed result (the autoencoder's reconstruction error is about 1/6 of PCA's).
- In this series the original's "stage" (cluster) is called a **"pocket."**
- The original's face-photo example (eigenfaces, frontal and side views) is explained in words without pictures, and the same principle is carried over to the fish map and the "beyond what was learned" alert.

## Folder

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Data

The source data is the Kaggle "Fish market" dataset (Aung Pyae, 159 fish, 7 species). In the supervised series we made 1,590 rows by augmenting with normal distributions that keep each species' mean and variance; we then removed 1 row with weight 0 and 35 rows identical to it, using 1,554 fish. Fish augmented from the same original share a `seed_id`, and when we split into training and test sets we never separate that group.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## Principles for displaying numbers

- Graphs marked "Real data" plot all 1,554 fish as they are. "scikit-learn values" come from the results of `code/analysis.py`; the other experiments are computed in the browser on the page (the third decimal may differ due to differences in k-means starting points).
- The species name tags are not used for training; they are used only for grading and checking.
- The measurement error, odd fish, and inspection times in the practice lab are illustrative example values. This is for education and not management or investment advice.

## Copyright

The names, settings, and illustrations of the characters (Doctor, Assistant Haru, Fruit Fly Researcher, AbaBot, Intern Sia, Intern Moa) belong to Ahn Sangsun and may not be used without permission. The data follows the conditions of its original source. The license for the page text and code is set by the author.

---

<a id="zh"></a>

# 无监督学习鱼类研究室 — 不靠标签也能分类的AI（unsupervised_fish_lab）

> 没有答案表，能否找到数据中隐藏的形状？

这是一个连载讲解系列，把在鱼市场测量的1,554条鱼的**物种标签盖住**，只用六个测量值（体重、三种长度、高度、宽度）从零学习无监督学习。博士、助手Haru、果蝇研究员、算盘宝主持，实习生茉雅在每章以「监督学习笔记」对比前一系列（用同样的鱼进行物种预测的监督学习）和本次要学的内容。所有图表和表格都在页面中用真实数据直接计算。

- 网站：https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html
- 代码仓库：https://github.com/adminmrobo/unsupervised_fish_lab
- 前一系列（监督学习）：[用Fish Market Data轻松学机器学习](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- 领域：人工智能（无监督学习 · 聚类 · 降维 · 自监督学习）

作者：安相善（www.ahnboat.xyz）· M-Robo 公司 CEO

## 语言

本系列有韩语原版和6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩语页面时，如果浏览器语言是支持的语言，会跳转到对应语言版本。通过翻译版网址访问时则直接打开。
- 在网址末尾加上 `?lang=en` 之类可直接打开该语言。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 目录

| 章 | 文件 | 步骤 | 对决 |
|---|---|---|---|
| 目录 | `index.html` | 三句话说明 · 研究室成员 · 监督与无监督对比 · 目录 · 对决战绩 · 数据 | — |
| 1 没有答案表也能学 | `01_no_answer_key.html` | 1-1 三种学习方法 · 1-2 距离 · 1-3 标准化 | 要不要做标准化？ → F 果蝇胜 |
| 2 分组 | `02_grouping.html` | 2-1 k-평균 · 2-2 엘보 · 2-3 실루엣 · 2-4 계층 군집 · 2-5 체형 세 갈래와 이름표 | 3个口袋 vs 7个口袋 → F 果蝇胜 |
| 3 压缩 | `03_folding.html` | 3-1 重叠的信息 · 3-2 延伸最远的方向 · 3-3 PCA四步 · 3-4 鱼类地图 · 3-5 还原 | 两轴 vs 六轴全部 → R 算盘宝胜 |
| 4 猜测 | `04_guessing.html` | 4-1 遮住体重猜测 · 4-2 自编码器 · 4-3 地图上找邻居 · 4-4 学过范围外的警报 | PCA vs 自编码器 → R 算盘宝胜 |
| 最后一章 · 实战练习场 | `practice/index.html` | 鱼市场运营模拟器：货架整理 · 鱼类地图 · 验收台（共9个任务） | — |

## 关键数字（code/analysis.py 复现）

| 内容 | 数值 |
|---|---|
| 最近邻属于同一物种的比例（原始单位 → 标准化） | 78.9% → 92.3% |
| 体形比例 k-均值 k=3 轮廓系数 / 对照分数（ARI） | 0.680 / 0.609（用原始单位6个则 ARI 为0.109） |
| PCA 解释方差 PC1 / PC1+PC2 | 87.6% / 96.1% |
| 遮住体重猜测测试的平均误差（用平均值猜时） | 48.7g (318.8g) |
| 测试还原误差 自编码器6-16-2-16-6 / PCA两轴 | 0.0102 / 0.0581 |
| 无标签地图上5个邻居的正确率（仅7张标签时） | 83.1% (45.9%) |
| 监督学习对比：KNN（邻居1）/ 逻辑回归，按鱼的5折交叉验证 | 92.0% / 89.8% |

## 与原始资料不同的地方

- 原始讲义幻灯片中的PC1解释方差87.8%，已按同一数据重新计算为**87.6%**（第3章3-3）。
- 原始资料中“像鱼类数据这样通常沿直线弯曲，用PCA就够了”的说法，根据重新计算结果（自编码器的还原误差约为PCA的1/6），改为**“有像体重那样弯曲的关系时，曲线压缩（自编码器）更利于还原”**（第4章4-2）。
- 原始资料中的“舞台”（聚类）在本系列中称为**“口袋”**。
- 原始资料中的人脸照片例子（特征脸、正面与侧面）只用文字说明，没有配图，同样的原理转移到了鱼类地图和“学过范围外”警报上。

## 文件夹

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 数据

原始数据是Kaggle “Fish market”（Aung Pyae，7种159条鱼）。在监督学习系列中，保持各物种均值与方差并按正态分布扩增，得到1,590行，去掉体重为0的1行和与之相同的35行，共使用1,554条。从同一原始数据扩增出的鱼拥有相同的 `seed_id`，划分训练与测试时不会把这一组拆开。

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## 数字标注原则

- 标为“实际数据”的图表使用全部1,554条鱼绘制。“scikit-learn值”来自 `code/analysis.py` 的结果，其余实验由页面在浏览器中直接计算（因k-均值起始点方式不同，小数点第三位可能略有差异）。
- 物种标签不用于学习，只用于评分和对照。
- 实战练习场中的测量误差、异常鱼和验收时间为说明用的示例值。仅供教学，不是经营·投资建议。

## 版权

角色（博士、助手Haru、果蝇研究员、算盘宝、实习生西娅、实习生茉雅）的名称、设定和插画版权归安相善所有，未经许可不得使用。数据遵循原始来源的条件。页面正文与代码的许可由作者决定。

---

<a id="ja"></a>

# 教師なし学習 魚の研究室 — 名札なしで当てるAI（unsupervised_fish_lab）

> 答えの表がなくても、データの中に隠れた形を見つけられるだろうか？

魚市場で測った魚1,554匹の**種の名札を隠し**、測定値六つ（重さ・長さ三種・高さ・幅）だけで教師なし学習を基礎から学ぶ研究室の解説シリーズです。博士・助手のハル・ショウジョウバエ研究員・アバボットが進行し、インターンのモアが各章で「教師あり学習ノート」として前のシリーズ（同じ魚で種を当てた教師あり学習）と今学んでいることを並べて示します。すべての図と表は、ページ上で実データを使って直接計算します。

- サイト：https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html
- リポジトリ：https://github.com/adminmrobo/unsupervised_fish_lab
- 前のシリーズ（教師あり学習）：[Fish Market Dataで手軽に学ぶ機械学習](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- 分野：人工知能（教師なし学習 · クラスタリング · 次元削減 · 自己教師あり学習）

執筆 · アン・サンソン（www.ahnboat.xyz） · (株)M-Robo 代表

## 言語

このシリーズは韓国語の原本と、外国語版6つで読めます。

- 選び方：画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ったとき、ブラウザの言語が対応言語なら、その言語版に移動します。翻訳版のURLから入ったときはそのまま開きます。
- URLの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 目次

| 章 | ファイル | 段階 | 対決 |
|---|---|---|---|
| 目次 | `index.html` | 3行案内 · 研究室のメンバー · 教師あり学習と教師なし学習の比較 · 目次 · 対決の戦績 · データ | — |
| 1 答えの表なしで学ぶ | `01_no_answer_key.html` | 1-1 三つの学び方 · 1-2 距離 · 1-3 標準化 | 標準化をするか、しないか → F ショウジョウバエの勝ち |
| 2 まとめる | `02_grouping.html` | 2-1 k平均 · 2-2 エルボー · 2-3 シルエット · 2-4 階層クラスタリング · 2-5 体型の三つの枝と名札 | かごの数 3個 vs 7個 → F ショウジョウバエの勝ち |
| 3 折りたたむ | `03_folding.html` | 3-1 重なった情報 · 3-2 最も長く伸びた方向 · 3-3 PCA四つのステップ · 3-4 魚の地図 · 3-5 復元 | 二軸 vs 六軸 → R アバボットの勝ち |
| 4 当てる | `04_guessing.html` | 4-1 隠れた重さを当てる · 4-2 オートエンコーダー · 4-3 地図上の隣人探し · 4-4 学んだ範囲外の警告 | PCA vs オートエンコーダー → R アバボットの勝ち |
| 最終章 · 実践演習場 | `practice/index.html` | 魚市場運営シミュレーター：売り場の整理 · 魚の地図 · 検収台（ミッション9つ） | — |

## 主要な数字（code/analysis.py で再現）

| 何を | 値 |
|---|---|
| 最も近い隣人が同じ種である割合（元の単位 → 標準化） | 78.9% → 92.3% |
| 体型の比率 k-平均 k=3 のシルエット / 名札照合の点（ARI） | 0.680 / 0.609（元の単位6つで分けると ARI 0.109） |
| PCA 説明された分散 PC1 / PC1+PC2 | 87.6% / 96.1% |
| 隠れた重さを当てるテストの平均のずれ（平均で当てた場合） | 48.7g (318.8g) |
| テストの復元誤差 オートエンコーダー 6-16-2-16-6 / PCA 二軸 | 0.0102 / 0.0581 |
| 名札なしで描いた地図の上の隣人5匹の正答率（名札7枚だけの場合） | 83.1% (45.9%) |
| 教師あり学習の比較：KNN（隣人1） / ロジスティック回帰、魚単位5分割交差検証 | 92.0% / 89.8% |

## 元の資料と違えた箇所

- 元資料のスライドにあった PC1 の説明された分散 87.8% を、同じデータで計算し直した **87.6%** に変えました（3章 3-3）。
- 元資料の「魚のデータのように大抵は直線で折り畳めるならPCAで十分」を、計算し直した結果（オートエンコーダーの復元誤差はPCAの約1/6）に合わせて、**「重さのように曲がった関係があるなら、曲線で折りたたむ（オートエンコーダー）方が復元に有利」**に変えました（4章 4-2）。
- 元資料の「舞台」（クラスタ）を、このシリーズでは**「かご」**と呼びます。
- 元資料の顔写真の例（固有の顔、正面・横顔）は絵なしで言葉だけで説明し、同じ原理を魚の地図と「学んだ範囲外」の警告に移しました。

## フォルダ

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## データ

元のデータは Kaggle "Fish market"（Aung Pyae、魚7種159匹）です。教師あり学習シリーズで、種ごとの平均・分散を保って正規分布で増やした1,590行を作り、重さ0の1行と同じ35行を除いた1,554匹を使います。同じ元データから増やした魚は同じ `seed_id` を持ち、学習・テストに分けるときはこのまとまりを分けません。

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## 数字表示の原則

- 「実際のデータ」と表示したグラフは1,554匹をそのまま描いています。「scikit-learn の値」は `code/analysis.py` の結果で、残りの実験はページがブラウザ上で直接計算します（k-平均の開始点の違いで小数第3位が異なることがあります）。
- 種の名札は学習には使わず、採点と照合にだけ使います。
- 実践演習場の測定誤差、変わった魚、検収時間は説明用の例の値です。教育用であり、経営・投資の助言ではありません。

## 著作権

キャラクター（博士・助手のハル・ショウジョウバエ研究員・アバボット・インターンのシア・インターンのモア）の名前・設定・絵の著作権はアン・サンソンにあり、許可なく使用できません。データは元の出典の条件に従います。ページ本文とコードのライセンスは作者が定めます。

---

<a id="uz"></a>

# Nazoratsiz o‘rganish baliq tadqiqot xonasi — yorliqsiz topadigan AI (unsupervised_fish_lab)

> Javob kaliti bo‘lmasa ham ma’lumot ichidagi yashirin shaklni topa olamizmi?

Baliq bozorida oʻlchangan 1,554 ta baliqning **tur belgilarini yopib**, oltita oʻlchov qiymati (vazn, uch xil uzunlik, boʻyi, eni) bilan nazoratsiz oʻrganishni asosdan oʻrgatadigan laboratoriya sharhlari seriyasi. Doktor, yordamchi Haru, meva pashshasi tadqiqotchisi va AbaBot olib boradi, stajyor Moa har bobda «Nazoratli oʻrganish daftari» orqali oldingi seriya (xuddi shu baliqlar bilan turni taxmin qilgan nazoratli oʻrganish) va hozir oʻrganilayotgan narsani yonma-yon koʻrsatadi. Barcha grafik va jadvallar sahifada haqiqiy maʼlumotdan toʻgʻridan-toʻgʻri hisoblanadi.

- Sayt: https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html
- Repozitoriy: https://github.com/adminmrobo/unsupervised_fish_lab
- Oldingi seriya (nazoratli o‘rganish): [Fish Market Data bilan oson mashina o‘rganishi](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- Soha: sun’iy intellekt (nazoratsiz o‘rganish · klasterlash · o‘lchamni kamaytirish · o‘z-o‘zini nazorat qilish)

Muallif · Ahn Sangsun (www.ahnboat.xyz) · (MChJ) M-Robo rahbari

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi variantda o‘qilishi mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxati yoki o‘ng pastki 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi kirganda brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, shu tildagi variantga o‘tiladi. Tarjima manziliga kirilsa, o‘sha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Til variantining fayl nomi `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija

| Bob | Fayllar | Bosqich | Bellashuv |
|---|---|---|---|
| Mundarija | `index.html` | 3 qadam yo‘riqnomasi · tadqiqot xonasi a’zolari · nazoratli va nazoratsiz o‘rganishni solishtirish · mundarija · bellashuv hisobi · ma’lumot | — |
| 1 Javob kalitisiz o‘rganish | `01_no_answer_key.html` | 1-1 uch xil o‘rganish usuli · 1-2 masofa · 1-3 standartlashtirish | Standartlashtirish qilishmi, yo‘qmi? → F Pashsha gʻolib |
| 2 Guruhlash | `02_grouping.html` | 2-1 k-평균 · 2-2 엘보 · 2-3 실루엣 · 2-4 계층 군집 · 2-5 체형 세 갈래와 이름표 | 3 ta yoki 7 ta xalta → F Pashsha gʻolib |
| 3 Yassilash | `03_folding.html` | 3-1 takrorlangan ma’lumot · 3-2 eng uzun yo‘nalish · 3-3 PCA to‘rt qadam · 3-4 baliq xaritasi · 3-5 tiklash | Ikki o‘q va olti o‘q → R AbaBot gʻolib |
| 4 Taxmin | `04_guessing.html` | 4-1 yashirilgan og‘irlikni topish · 4-2 avtokoder · 4-3 xaritada qo‘shnini topish · 4-4 o‘rganilgan diapazondan tashqari signal | PCA yoki avtokoder → R AbaBot gʻolib |
| Oxirgi bob · Amaliy mashq | `practice/index.html` | Baliq bozori operatsion simulyatori: tokchalarga ajratish · baliq xaritasi · tekshiruv stoli (9 ta vazifa) | — |

## Asosiy raqamlar (code/analysis.py takrori)

| Nima | Qiymat |
|---|---|
| Eng yaqin qo‘shni bir xil tur bo‘lish ulushi (birlik → standartlashtirish) | 78.9% → 92.3% |
| Tana nisbati k-o‘rtacha k=3 siluet / yorliq solishtirish (ARI) | 0.680 / 0.609 (asl 6 o'lchov bilan bo'lsak, ARI 0.109) |
| PCA tushuntirilgan dispersiya PC1 / PC1+PC2 | 87.6% / 96.1% |
| Yashirilgan og‘irlikni taxmin testi o‘rtacha xato (o‘rtacha bilan taxmin qilsak) | 48.7g (318.8g) |
| Sinov tiklash xatosi avtokoder 6-16-2-16-6 / PCA ikki o‘q | 0.0102 / 0.0581 |
| Yorliqsiz chizilgan xaritada 5 qo‘shni to‘g‘riligi (faqat 7 yorliq bo‘lsa) | 83.1% (45.9%) |
| Nazoratli o‘rganish solishtiruvi: KNN (1 qo‘shni) / logistik regressiya, baliq darajasida 5 qatlamli kesishgan tekshiruv | 92.0% / 89.8% |

## Asl manbadan farq qilgan joylar

- Asl slaydda PC1 tushuntirilgan dispersiya 87,8% edi, xuddi shu ma’lumotda qayta hisoblangan **87,6%** bilan almashtirildi (3-bob 3-3).
- Asldagi «baliq ma’lumotidek odatda to‘g‘ri chiziq bo‘ylab egilsa PCA yetarli» gapi, qayta hisoblash natijasiga (avtokoder tiklash xatosi PCA dan taxminan 1/6 ga teng) mos ravishda **«og‘irlik kabi egri bog‘liqlik bo‘lsa, egri yassilash (avtokoder) tiklash uchun foydali»** deb o‘zgartirildi (4-bob 4-2).
- Asldagi «sahna» (klaster) bu seriyada **«xalta»** deb ataladi.
- Asldagi yuz rasmi misoli (xos yuzlar, old va yon ko‘rinish) rasmsiz og‘zaki tushuntirildi, xuddi shu printsip baliq xaritasi va «o‘rganilgan diapazondan tashqari» signaliga ko‘chirildi.

## Papka

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Maʼlumot

Asl maʼlumot Kaggle "Fish market" (Aung Pyae, 7 tur, 159 ta baliq). Nazoratli oʻrganish seriyasida har tur oʻrtacha va dispersiyasini saqlab normal taqsimot bilan koʻpaytirilgan 1,590 qator yaratilgan, vazni 0 boʻlgan 1 qator va unga teng 35 qator olib tashlanib 1,554 ta ishlatiladi. Bir asl maʼlumotdan koʻpaytirilgan baliqlar bir xil `seed_id` ga ega va oʻquv-sinovga boʻlinganda bu guruh boʻlinmaydi.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## Raqamlarni ko‘rsatish qoidasi

- "Haqiqiy maʼlumot" deb belgilangan grafiklar 1,554 ta toʻgʻridan-toʻgʻri chizilgan. "scikit-learn qiymati" — `code/analysis.py` natijasi, qolgan tajribalarni sahifa brauzerda oʻzi hisoblaydi (k-oʻrtacha boshlangʻich nuqta usuli farqi sababli oʻnlik kasrning uchinchi xonasi farq qilishi mumkin).
- Tur yorlig‘i o‘rganishda ishlatilmaydi, faqat baholash va solishtirishda ishlatiladi.
- Amaliy mashqdagi o‘lchov xatosi, g‘alati baliqlar va tekshiruv vaqti o‘quv uchun misol qiymatlar. O‘quv maqsadida, tijorat yoki investitsiya bo‘yicha tavsiya emas.

## Mualliflik huquqi

Personajlar (doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi, AbaBot, stajyor Sia, stajyor Moa) nomi, sozlamasi va rasmlarining mualliflik huquqi Ahn Sangsun’ga tegishli, ruxsatsiz ishlatib bo‘lmaydi. Ma’lumot asl manba shartlariga bo‘ysunadi. Sahifa matni va koddagi litsenziyani muallif belgilaydi.

---

<a id="ru"></a>

# Unsupervised learning fish lab — learning to predict without labels (unsupervised_fish_lab)

> Even without an answer key, can we find hidden shapes in the data?

Это лабораторная серия разборов обучения без учителя с нуля, в которой **скрыты метки видов** 1 554 рыб с рыбного рынка, а используются только шесть измерений (вес, три длины, высота, ширина). Ведут доктор, ассистентка Хару, исследователь-дрозофила и АбаБот, а стажёрка Моа в каждой главе показывает «заметки к обучению с учителем» — что было в предыдущей серии (там те же рыбы, виды угадывались) и что изучаем сейчас. Все графики и таблицы считаются прямо на странице по реальным данным.

- Site: https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html
- Repository: https://github.com/adminmrobo/unsupervised_fish_lab
- Previous series (supervised learning): [Machine learning easily followed with Fish Market Data](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- Field: Artificial intelligence (unsupervised learning · clustering · dimensionality reduction · self-supervised learning)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo

## Language

This series is available in the original Korean and six foreign-language editions.

- How to choose: Pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. The chosen language is remembered in the browser.
- Automatic switching: When you first visit a Korean page, if your browser language is supported, you are moved to that language edition. If you enter through a translated address, it opens as is.
- Add something like `?lang=en` to the end of the address to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Chapter | Файлы | Step | Head-to-head |
|---|---|---|---|
| Contents | `index.html` | 3-line guide · lab members · comparing supervised and unsupervised learning · contents · head-to-head record · data | — |
| 1 Learning without an answer key | `01_no_answer_key.html` | 1-1 Three ways to learn · 1-2 Distance · 1-3 Standardization | Should we standardize or not? → F Fruit fly wins |
| 2 Grouping | `02_grouping.html` | 2-1 k-평균 · 2-2 엘보 · 2-3 실루엣 · 2-4 계층 군집 · 2-5 체형 세 갈래와 이름표 | 3 bins vs 7 bins → F Fruit fly wins |
| 3 Folding | `03_folding.html` | 3-1 Overlapping information · 3-2 Direction of greatest stretch · 3-3 Four steps of PCA · 3-4 Fish map · 3-5 Reconstruction | Two axes vs six axes → R AbaBot wins |
| 4 Guessing | `04_guessing.html` | 4-1 Guessing hidden weight · 4-2 Autoencoder · 4-3 Finding neighbors on the map · 4-4 Alerts outside the learned range | PCA vs autoencoder → R AbaBot wins |
| Final chapter · Practice room | `practice/index.html` | Fish market operation simulator: shelf sorting · fish map · inspection desk (9 missions) | — |

## Key numbers (reproduced with code/analysis.py)

| What | Value |
|---|---|
| Share of nearest neighbors from the same species (raw units → standardized) | 78.9% → 92.3% |
| Body-shape ratio k-means k=3 silhouette / name-tag comparison score (ARI) | 0.680 / 0.609 (dividing by six raw-unit measurements gives ARI 0.109) |
| PCA explained variance PC1 / PC1+PC2 | 87.6% / 96.1% |
| Average miss in hidden-weight test (when guessing with the mean) | 48.7g (318.8g) |
| Test reconstruction error autoencoder 6-16-2-16-6 / PCA two axes | 0.0102 / 0.0581 |
| Accuracy of 5 neighbors on the map without name tags (with only 7 name-tag fish) | 83.1% (45.9%) |
| Supervised comparison: KNN (1 neighbor) / logistic regression, fish-level 5-fold cross-validation | 92.0% / 89.8% |

## Where this differs from the original material

- The PC1 explained variance of 87.8% on the original slide was replaced with **87.6%**, recalculated on the same data (Chapter 3, section 3-3).
- The original statement "like fish data, if it bends straight, PCA is usually enough" was replaced with **"if there is a curved relationship like weight, curved folding (autoencoder) is better for reconstruction"**, to match the recalculated result (autoencoder reconstruction error about 1/6 of PCA's) (Chapter 4, section 4-2).
- The original "stage" (cluster) is called **"bag"** in this series.
- The original face-photo example (eigenfaces, front and side views) is explained only in words without pictures, and the same principle was carried over to the fish map and the "outside the learned range" alert.

## Folder

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## данные

Исходные данные — Kaggle «Fish market» (Aung Pyae, 159 рыб 7 видов). В серии по обучению с учителем мы увеличили данные до 1 590 строк нормальным распределением с сохранением средних и дисперсий по видам, затем удалили 1 строку с весом 0 и 35 её точных дубликатов, получилось 1 554 рыбы. Рыбы, увеличенные из одной исходной, имеют одинаковый `seed_id`, и при разбиении на обучающие и проверочные данные эта группа не разрывается.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## Principles for displaying numbers

- Графики с пометкой «реальные данные» нарисованы по всем 1 554 рыбам без изменений. «Значения scikit-learn» — результаты `code/analysis.py`, остальные эксперименты страница считает прямо в браузере (из-за разного выбора начальных точек k-средних в третьем знаке после запятой возможны отличия).
- Species name tags are not used for training, only for grading and comparison.
- The measurement error, unusual fish, and inspection time in the practice room are illustrative example values. They are for education and are not management or investment advice.

## Copyright

The names, settings, and illustrations of the characters (Doctor, assistant Haru, the fruit fly researcher, AbaBot, intern Sia, intern Moa) are copyrighted by Ahn Sangsun and may not be used without permission. The data follows the conditions of its original source. The license for the page text and code is determined by the author.

---

<a id="vi"></a>

# Phòng thí nghiệm cá không nhãn — AI khớp mẫu không cần nhãn (unsupervised_fish_lab)

> Không có bảng đáp án, liệu có tìm được hình mẫu ẩn trong dữ liệu không?

Chuỗi bài giải thích phòng thí nghiệm này dạy học không giám sát từ đầu, với 1.554 con cá đo ở chợ cá, **đã che nhãn loài**, chỉ dùng sáu số đo (trọng lượng, ba chiều dài, chiều cao, chiều rộng). Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt; thực tập sinh Moa, ở mỗi chương, đưa ra "Ghi chú học có giám sát" để so sánh chuỗi trước (học có giám sát dùng cùng loài cá) với chủ đề hiện tại. Mọi đồ thị và bảng đều được tính trực tiếp trên trang bằng dữ liệu thật.

- Trang web: https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html
- Kho mã: https://github.com/adminmrobo/unsupervised_fish_lab
- Chuỗi trước (học có giám sát): [Machine learning dễ theo với Fish Market Data](https://github.com/adminmrobo/Fish_Market_Data_Machine_Learning)
- Lĩnh vực: Trí tuệ nhân tạo (học không giám sát · phân cụm · giảm chiều · tự học có giám sát)

Tác giả · An Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo

## Ngôn ngữ

Chuỗi bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: Dùng hộp 🌐 chọn ngôn ngữ ở đầu menu hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu mở địa chỉ bản dịch thì giữ nguyên.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tên file bản dịch có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem |
|---|---|---|
| 한국어 | `index.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.html) |
| English | `index.en.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem](https://adminmrobo.github.io/unsupervised_fish_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Mục lục

| Chương | Tệp | Bước | Đối đầu |
|---|---|---|---|
| Mục lục | `index.html` | Hướng dẫn 3 dòng · Thành viên phòng thí nghiệm · So sánh học có giám sát và không giám sát · Mục lục · Thành tích đối đầu · Dữ liệu | — |
| 1 Học không cần đáp án | `01_no_answer_key.html` | 1-1 Ba cách học · 1-2 Khoảng cách · 1-3 Chuẩn hóa | Có nên chuẩn hóa không? → F Ruồi giấm thắng |
| 2 Gom nhóm | `02_grouping.html` | 2-1 k-평균 · 2-2 엘보 · 2-3 실루엣 · 2-4 계층 군집 · 2-5 체형 세 갈래와 이름표 | 3 túi vs 7 túi → F Ruồi giấm thắng |
| 3 Gấp | `03_folding.html` | 3-1 Thông tin trùng lặp · 3-2 Hướng kéo dài nhất · 3-3 PCA bốn bước · 3-4 Bản đồ cá · 3-5 Tái tạo | Hai trục vs sáu trục → R AbaBot thắng |
| 4 Đoán | `04_guessing.html` | 4-1 Đoán trọng lượng bị che · 4-2 Autoencoder · 4-3 Tìm láng giềng trên bản đồ · 4-4 Cảnh báo ngoài phạm vi đã học | PCA vs autoencoder → R AbaBot thắng |
| Chương cuối · Phòng luyện tập | `practice/index.html` | Mô phỏng vận hành chợ cá: sắp xếp kệ · bản đồ cá · bàn kiểm tra (9 nhiệm vụ) | — |

## Số liệu chính (tái tạo từ code/analysis.py)

| Cái gì | Giá trị |
|---|---|
| Tỉ lệ láng giềng gần nhất cùng loài (đơn vị gốc → chuẩn hóa) | 78.9% → 92.3% |
| Silhouette k-means k=3 tỉ lệ hình thể / điểm đối chiếu nhãn (ARI) | 0.680 / 0.609 (chia bằng 6 giá trị ở đơn vị gốc thì ARI 0.109) |
| Phương sai giải thích PCA PC1 / PC1+PC2 | 87.6% / 96.1% |
| Sai số trung bình khi đoán trọng lượng bị che (nếu đoán bằng trung bình) | 48.7g (318.8g) |
| Sai số tái tạo khi kiểm tra autoencoder 6-16-2-16-6 / PCA hai trục | 0.0102 / 0.0581 |
| Tỉ lệ đúng khi tìm 5 láng giềng trên bản đồ không nhãn (chỉ với 7 nhãn) | 83.1% (45.9%) |
| So sánh học có giám sát: KNN (1 láng giềng) / hồi quy logistic, kiểm định chéo 5 gấp theo từng con cá | 92.0% / 89.8% |

## Chỗ khác so với bản gốc

- Đã đổi phương sai giải thích PC1 87,8% trên slide gốc thành **87,6%** do tính lại trên cùng dữ liệu (chương 3, mục 3-3).
- Đã đổi câu gốc "như dữ liệu cá, nếu thường gập theo đường thẳng thì PCA là đủ" thành **"nếu quan hệ cong như trọng lượng, gấp theo đường cong (autoencoder) tái tạo tốt hơn"** cho khớp với kết quả tính lại (sai số tái tạo autoencoder khoảng 1/6 PCA) (chương 4, mục 4-2).
- "Mâm" trong bản gốc (cụm) được gọi trong chuỗi này là **"túi"**.
- Ví dụ khuôn mặt (khuôn mặt riêng, chính diện và nghiêng) trong bản gốc chỉ mô tả bằng lời, không có hình; cùng nguyên lý được chuyển sang bản đồ cá và cảnh báo "ngoài phạm vi đã học".

## Thư mục

```
index.html, 01~04 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (어시장 운영 시뮬레이터)
data/fish_market_x10.csv     데이터 (지도학습 시리즈와 같은 파일, 1,590행 → 무게 0·중복 제외 1,554마리)
data/results.json            code/analysis.py 결과 (모든 페이지 숫자의 원본)
code/analysis.py             재현 코드 (scikit-learn 1.9.1) · requirements.txt
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서
img/                         표지 그림 자리 (cover_00~05.webp를 넣으면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Dữ liệu

Dữ liệu gốc là Kaggle "Fish market" (Aung Pyae, 159 con thuộc 7 loài). Trong chuỗi học có giám sát, chúng tôi nhân lên thành 1.590 hàng bằng phân phối chuẩn giữ trung bình và phương sai theo loài, rồi bỏ 1 hàng trọng lượng 0 và 35 hàng trùng lặp để còn 1.554 con. Cá nhân bản từ cùng một gốc có cùng `seed_id`, và khi chia học·kiểm tra không tách nhóm này ra.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/unsupervised_fish_lab/main/data/fish_market_x10.csv'
df = pd.read_csv(url)
df = df[df['weight_g'] > 0].drop_duplicates().reset_index(drop=True)   # (1554, 9)
```

## Nguyên tắc ghi số

- Đồ thị ghi "dữ liệu thật" vẽ đủ 1.554 con. "Giá trị scikit-learn" là kết quả của `code/analysis.py`; các thí nghiệm khác do trang tự tính trên trình duyệt (chữ số thập phân thứ ba có thể khác do điểm khởi đầu của k-means).
- Nhãn loài không dùng để học, chỉ dùng để chấm điểm và đối chiếu.
- Sai số đo, cá lạ và thời gian kiểm tra trong phòng luyện tập là giá trị minh họa. Chỉ dùng cho giáo dục, không phải khuyến nghị kinh doanh hay đầu tư.

## Bản quyền

Tên, thiết lập và hình vẽ của nhân vật (Tiến sĩ · Trợ lý Haru · Nhà nghiên cứu Ruồi giấm · AbaBot · Thực tập sinh Sia · Thực tập sinh Moa) thuộc bản quyền An Sangsun và không được sử dụng khi chưa có phép. Dữ liệu tuân theo điều kiện của nguồn gốc. Giấy phép cho nội dung trang và mã do tác giả quyết định.
