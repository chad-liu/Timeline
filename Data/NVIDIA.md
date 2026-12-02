---
title: 輝達公司大事記
category: 產經
tags: [國外公司]
see: [AMD, AIChips, AIHistory, TSMC, SemiconductorCompanies, SKHynix, Micron, Intel, AutonomousVehicles, TaiwanAISemiconductor]
related:
  - 輝達公司大事記: https://chad-liu.github.io/books/html/4-4.國外公司/輝達公司大事記.html
aliases: [輝達, 英偉達, NVIDIA, Nvidia]
cover: images/co-nvidia-cover.jpg
color: "#5c940d"
description: 1993年黃仁勳、馬拉科夫斯基與普里姆在加州的丹尼斯餐廳創立的圖形晶片公司；1999年推出GeForce 256並提出GPU的名稱，2006年發表CUDA，使GPU能用於一般運算，2012年GPU協助訓練出AlexNet，深度學習興起，2016年DGX-1、2017年Volta的Tensor Core把公司推向AI資料中心；2019年收購Mellanox，2020年宣布收購Arm失敗；ChatGPT之後，H100、Blackwell供不應求，2023年市值突破1兆美元，成為全球AI算力的核心，也是台積電與HBM供應鏈最重要的客戶
---

<!--
內容整理自 Books 網站〈輝達公司大事記〉所依據的筆記〈輝達公司大事記〉（D:\Books\md\歷史\公司\輝達公司大事記.md）與英文維基百科「Nvidia」條目（CC BY-SA 4.0），以台灣用語改寫摘要。中文維基百科條目沒有讀取。
時期依筆記的八個階段合併：創業與GPU誕生（1993–1999）、遊戲顯示卡與CUDA（2000–2009）、GPU運算與深度學習（2010–2015）、AI與自動駕駛（2016–2019）、資料中心擴張（2020–2022）、生成式AI革命（2023–2024）、AI工廠（2025–2026）。
兩份資料出入與處理方式：
- 創立：1993年4月，在加州聖荷西的丹尼斯餐廳商議（英文維基百科）；筆記寫1993年。
- 收購Arm：2020年9月宣布約400億美元，2022年2月因監管反對放棄，依兩份資料。
- 2024至2026年的市值與營收（FY2026約2,159億美元）、Rubin平台依筆記。
圖片來源（皆為 Wikimedia Commons 公有領域／CC0 作品，縮成最長邊 640px）：
- co-nvidia-cover.jpg：Nvidia GeForce GTX480 Fermi Core.jpg（輝達GeForce GTX 480的Fermi核心）
-->

# Periods
- 1993-04 ~ 1999-12 | 創業與GPU誕生 | #868e96
  NV1的失敗、RIVA 128與GeForce 256。
- 2000-01 ~ 2009-12 | 遊戲顯示卡與CUDA | #1971c2
  GeForce與ATI之爭，CUDA與Tesla。
- 2010-01 ~ 2015-12 | GPU運算與深度學習 | #2f9e44
  Fermi、Kepler，AlexNet與Tegra。
- 2016-01 ~ 2019-12 | AI與自動駕駛 | #e8590c
  Pascal、DGX-1、Volta與RTX。
- 2020-01 ~ 2022-12 | 資料中心擴張 | #0b7285
  Mellanox、A100、H100與Arm受阻。
- 2023-01 ~ 2026-12 | 生成式AI與AI工廠 | #5c940d
  兆元市值、Blackwell與Rubin。

# Events

## 1993-04 | 三位創辦人在丹尼斯餐廳
黃仁勳（曾任LSI Logic與AMD工程師）與昇陽出身的克里斯·馬拉科夫斯基、柯蒂斯·普里姆，在加州的丹尼斯連鎖餐廳決定創辦專注於3D繪圖晶片的公司，名稱取自拉丁文「invidia」（嫉妒）。

## 1995 | NV1 {label="1995–1996年"}
推出第一款產品NV1，整合2D、3D與音訊，卻與微軟的DirectX標準不合，銷售失敗，公司資金一度只剩下數月；1996年進行產品方向調整，黃仁勳裁掉大部分員工，放棄NV1的架構。

## 1997 | RIVA 128 {label="1997–1998年"}
推出支援Direct3D的RIVA 128，成功打進PC 3D繪圖市場；1998年的RIVA TNT進一步強化性能。

## 1999 | GeForce 256與上市 {label="1999年"}
推出GeForce 256，自稱「全球第一款GPU」，把轉換與光照運算放進晶片；1月在那斯達克上市，代號NVDA。

## 2000 | 收購3dfx，與ATI對手 {label="2000–2005年"}
收購競爭對手3dfx的部分資產，之後以GeForce 2、3、4、FX與6、7系列和ATI競爭，2005年起也為微軟Xbox等遊戲機供應晶片。

## 2006 | GeForce 8與CUDA {label="2006年"}
推出採用統一著色器架構的GeForce 8系列，並發表CUDA平行運算平台，讓程式設計師可以用GPU處理一般計算工作；後來大量科學與工程運算、深度學習都依賴CUDA生態系。

## 2007 | Tesla GPU運算 {label="2007–2009年"}
推出以資料中心為目標的Tesla GPU運算產品，開始進入高效能運算；2009年起GPU運算成為超級電腦與科學研究的重要工具。

## 2010 | Fermi {label="2010–2011年"}
推出專為GPU運算設計的Fermi架構，2011年推出行動處理器Tegra 3，嘗試進入手機與平板市場。

## 2012 | Kepler與AlexNet {label="2012年"}
推出Kepler架構；多倫多大學的研究團隊用兩張GeForce GTX 580顯示卡訓練出AlexNet，在影像辨識競賽中大幅領先，深度學習從此爆發，輝達的GPU成為AI研究的標準裝備。

## 2014 | Jetson與Drive PX {label="2014–2015年"}
推出Maxwell架構，發表嵌入式AI平台Jetson TK1，2015年推出Jetson TX1與自動駕駛運算平台Drive PX。

## 2016 | Pascal與DGX-1 {label="2016年"}
推出Pascal架構，並發表整合八顆GPU的AI超級電腦DGX-1，黃仁勳親手把第一台交給OpenAI；同年推出Drive PX 2，與汽車業合作自動駕駛。

## 2017 | Volta與Tensor Core {label="2017年"}
推出Volta架構與Tesla V100，首次加入專為深度學習設計的Tensor Core，並發表機器人平台Isaac。

## 2018 | Turing與RTX {label="2018年"}
推出Turing架構與GeForce RTX 20系列，首次把即時光線追蹤與AI降噪帶入消費性顯示卡。

## 2019 | 宣布收購Mellanox {label="2019–2020年"}
宣布以約69億美元收購以色列的高速網路公司Mellanox，2020年完成，使資料中心的GPU互連與網路成為輝達的一大優勢。

## 2020 | Ampere與A100 {label="2020年"}
推出Ampere架構與A100 Tensor Core GPU；9月宣布以約400億美元收購英國的Arm，但各國監管機構反對，2022年2月放棄。

## 2022 | Hopper與H100 {label="2021–2022年"}
2021年發表Grace CPU，2022年推出Hopper架構與H100 GPU，並發表Omniverse平台與Grace CPU Superchip；同年美國開始限制輝達向中國出口高階AI晶片，11月ChatGPT推出，AI伺服器需求暴增。

## 2023 | 市值突破1兆美元 {label="2023年"}
生成式AI熱潮使資料中心業務爆發，輝達在5月成為第一家市值突破1兆美元的晶片公司，並發表GH200 Grace Hopper超級晶片。

## 2024 | Blackwell {label="2024年"}
發表Blackwell架構與B200、GB200，市值先後突破2兆與3兆美元；並把AI技術擴展到機器人、工業數位孿生與NIM微服務。FY2025（2025年1月止）營收約1,305億美元，是兩年前的近五倍。

## 2025 | AI工廠 {label="2025年"}
Blackwell進入大規模部署，發表Blackwell Ultra與個人AI超級電腦DGX Spark，提出「AI工廠」概念，把資料中心視為生產智慧的工廠，並與各國政府、雲端服務商合作建置「主權AI」。

## 2026 | Rubin {label="2026年"}
據筆記，輝達持續擴大Blackwell平台並推進新一代Rubin AI運算平台，FY2026營收約2,159億美元，AI運算技術拓展到機器人與工業自動化。
