# 課程目錄

## 🎯 課程目標

#### 🧠 1.核心知識建構

- 建立人工智慧的基礎理論與概念

#### 🔍 2.問題分析與建模

- 培養抽象化與建模能力，將實際問題轉化為 AI 可解模型
- 學習選擇合適演算法與方法

#### 💻 3.演算法與系統實作

- 熟悉 Python 及主流 AI 工具（TensorFlow、PyTorch、scikit-learn）
- 掌握開發環境（Google Colaboratory、VSCode、A-100、AnaConda）與各類模型（YOLO、U-Net）
- 能設計、訓練與評估 AI 模型

#### 🌐 4.應用與跨域整合

- 理解 AI 在醫療、金融、製造、教育等領域的應用
- 能評估技術可行性與效益
- **觀察, 冥想, 發想, 創新;不是(也不要)只守著老師教的, 也要自己去找資料, 自己去思考, 自己去發想, 自己去創新**

#### 📝 5.批判思維與研究能力

- 閱讀、分析國際期刊與會議論文
- 掌握最新 AI 發展，具備提出研究問題與設計實驗的能力

## 正式上課前

- 評量標準、課程方向及課堂規定 [Link-評量標準](第一週_AI.課堂規定及評量標準.pptx)

## 模組 1: AI 清楚的概念釐清-人工智慧、機器學習、深度學習 (第 1 章)

1. CH-01 人工智慧、機器學習、深度學習介紹 [Chatper-01](副本-資料夾/類神經網路/林大貴_大神回歸課本內容/CH01-人工智慧、機器學習、深度學習介紹.pdf) , [Chat-01 Supplementary Material](1.人工智慧概論.pptx)人工智慧的應用 [Link-應用](2.人工智慧應用.pptx), [AI_ML_DL三者內容及關係](AI_ML_DL三者內容及關係.md)
2. [影像辨識_4大功能說明](與GPT非常有用對話的說明/影像辨識_4大功能/影像辨識_4大功能Image_Recognition_Computer_Vision_Tasks.md)
3. 分群 & 分類

> a. 分群以 K-Mean 為例
>
> 1.課程內容: [K-Mean-PPT](副本-資料夾/第5章_聚類分析-均值(K-means)聚類分析.pptx)
>
> 2.Excel 範例: [5 筆樣本-手寫範例](副本-資料夾/K-Mean/練習題1-答案B.五個樣本K-means分群_學生手寫拍照的.docx)
>
> [
> 20 筆樣本-使用 Excel](副本-資料夾/K-Mean/上課範例2.使用Excel計算分群-20筆.xlsx)[20 筆樣本-資料採標準化](副本-資料夾/K-Mean/上課範例3.20筆_但樣本變數採用標準化變換.xlsx)
>
> b. 分類以 KNN 為例
>
> 1.課程內容: [KNN-PPT](副本-資料夾/第7章_分類Classification_最近鄰居.ppt)
>
> 2.Excel 範例:
> [範例 1_距離_考慮權重_距離轉換成相似度](副本-資料夾/KNN/範例1-最近鄰居_歐幾里得距離_考慮權重_距離轉換成相似度(分類-陽光旅行社-).xls)
> [範例2_100筆_加距離轉相似度的說明](副本-資料夾/KNN/範例2-最近鄰居_100筆加_距離轉換成相似值說明.xls)
>
> 3.從距離轉成相似度(如何將線性的模型轉成非線性的模型?) [說明 PDF-使用自然常數的倒指數轉換成非線性](副本-資料夾/KNN/KNN加權距離解釋.pdf)

作業 1: 貓狗辨識程式, 執行/DEMO/說明 (包括程式要完全看懂) [使用 keras 來訓練](Python_Program_Practice/貓狗辨識/ch11.7z)

期中考: 第八週時請弘翔說明如何安裝 YOLO, 依序作好6類麵包的分類/預測, 同學上台執行/DEMO/說明, 第十週依序上台報告

## 模組 2: 深度學習原理 (第 2 章~第 3 章)

**PART I. CH02-深度學習的原理介紹**

1.**課本 PPT : CH02-深度學習的原理介紹 [CH02-深度學習的原理介紹](副本-資料夾/類神經網路/林大貴_大神回歸課本內容/CH02-深度學習的原理介紹.pdf) **

補充1:  [Loss與權重2次曲線的關係如何來的_什麼是梯度呢](與GPT非常有用對話的說明/Loss與權重2次曲線的關係如何來的_什麼是梯度呢.pdf)

補充2: 請 GPT說明梯度下降法  [請 GPT說明梯度下降法](與GPT非常有用對話的說明/GPT說明梯度下降法流程.pdf)

補充3: 小批次梯度下降法_與原本的梯度下降法有什麼不同  [小批次梯度下降法_與原本的梯度下降法有什麼不同](與GPT非常有用對話的說明/小批次梯度下降法_與原本的梯度下降法有什麼不同.pdf)

2.老師濃縮整理教材內容 [深度學習-濃縮整理教材內容](深度學習-濃縮整理教材內容.ppt)

- 向前傳播 Forward Propagation [向前傳播](反向傳播演算法與梯度下降法-關係/向前傳播Forward_Propagation_AI課程說明.pdf)
- 倒傳遞*Backward_Propagation* [倒傳遞](反向傳播演算法與梯度下降法-關係/倒傳遞_Backward_Propagation_AI課程內容.pdf)
- 期末考類神經網路計算及梯度下降法申論
- [111-1 期末考_題目](副本-資料夾/類神經網路/111-1-類神經網路-期末考/111上_期末考(正式)_類神經網路計算_及梯度下降法申論_題目.xlsx)
- [111-1 期末考_答案](副本-資料夾/類神經網路/111-1-類神經網路-期末考/111上_期末考(正式)_類神經網路_計算及梯度下降法申論-答案.xlsx)
- 
- 請 GPT 協助說明: 反向傳播演算法與梯度下降法闔係/差異 [差異說明-1](反向傳播演算法與梯度下降法-關係/反向傳播演算法與梯度下降法-AI-1.pdf) [差異說明-2](反向傳播演算法與梯度下降法-關係/反向傳播演算法與梯度下降法-AI-2.pdf)
- AI 訓練在反向傳播後有了梯度之後的優化器除了:梯度下降還有那些重要的⽅法? [優化器](反向傳播演算法與梯度下降法-關係/AI優化器方法比較1梯度下降2Adam.pdf)

補充4: 激活函數
- 第二章那6個激活函數公式那幾個是錯的呢_X又代表什麼意義呢.pdf [激活函數](副本-資料夾/類神經網路/林大貴_大神回歸課本內容/第二章那6個激活函數公式那幾個是錯的呢_X又代表什麼意義呢.pdf)

- Softmax激活函數,有表示的圖形嗎.pdf [激活函數](副本-資料夾\類神經網路\林大貴_大神回歸課本內容\Softmax激活函數,有表示的圖形嗎.pdf)

**思考:**

A. 已經有很多機器學習的演算法了為什麼還需要深度學習? 深度學習有何特別/不同?
B. 瞭解 Tensor 張量是什麼? Why? https://reurl.cc/vKnKoj

**PART II. CH03 玩 TensorFlow Playground 理解深度學習神經網路** [Link-3](副本-資料夾/類神經網路/林大貴_大神回歸課本內容/CH03玩TensorFlowPlayground理解深度學習神經網.pdf)

- [更正課本內容-判斷訓練是Appropriate_under_over_是在訓練時看訓練及驗證的數據(loss)_不是訓練-測試loss](副本-資料夾/類神經網路/林大貴_大神回歸課本內容/更正課本內容-判斷訓練是Appropriate_under_over_是在訓練時看訓練及驗證的數據(loss)_不是訓練-測試loss.pdf)
- [TensorFlowPlayground核心觀念解析-GoogleGemini](副本-資料夾/類神經網路/林大貴_大神回歸課本內容/TensorFlowPlayground核心觀念解析-GoogleGemini.pdf)
- 作業: 卷積神經網路(CNN)提取特徵, 同學自選一個影像乘上 3 個 Filter, 分別提取(直線,橫線, 及斜線)特徵
  原理說明請參照下方的 : CH13-卷積神經網路(CNN)原理介紹.pd 的第 1~2 節
- 第 17~18 週可報告的論文如左側-期末可以報告的 paper, 同學不可選同一篇, 報告 50 分鐘, 提問/回答 10 分鐘
  登記 : https://reurl.cc/0avdNM
- [跟資料正規化不同的懲罰項Regularization](請chatGPT協助說明的主題/跟資料正規化不同的懲罰項Regularization.pdf)
- 註: 請自行尋找以下問題的答案

1. 為何在在損失函數中加入懲罰項如 (L1、L2 正則化Regularization），可以限制模型複雜度並防止過擬合?
2. 進一步說明 L1 與 L2 正則化Regularization 的差異

## 模組 3: 使用感知器實作及解說-手寫數字辨識 (第 9 章~第 12 章)

- Perceptron: 是一種機器學習模型, 它可以被視為最簡單的人工神經網路。

5. 第九章: tf.keras MNIST 手寫數字資料集介紹   [CH09-tf.kerasMNIST手寫數字資料集介紹.pdf](副本-資料夾/類神經網路/林大貴_大神回歸課本內容/CH09-tf.kerasMNIST手寫數字資料集介紹.pdf)       [P9_188_TF_Keras_Mnist_Introduce.ipynb](副本-資料夾/類神經網路/林大貴_大神回歸課本內容/P9_188_TF_Keras_Mnist_Introduce.ipynb)
6. 第十章: 多層感知器模型 如何辨識手寫數字?  [CH10多層感知器模型如何辨識手寫數字.pdf](副本-資料夾/類神經網路/林大貴_大神回歸課本內容/CH10多層感知器模型如何辨識手寫數字.pdf)  	[P10_213_TF_Keras_Mnist_Preprocess.ipynb](副本-資料夾/類神經網路/林大貴_大神回歸課本內容/P10_213_TF_Keras_Mnist_Preprocess.ipynb)

8. 第十一章: tf.keras 多層感知器 (MLP) 辨識手寫數字  [CH11-tf.keras多層感知器(MLP)辨識手寫數字.pdf](副本-資料夾/類神經網路/林大貴_大神回歸課本內容/CH11-tf.keras多層感知器(MLP)辨識手寫數字.pdf)            [P11_218_TF_Keras_Mnist_MLP_h256.ipynb](副本-資料夾/類神經網路/林大貴_大神回歸課本內容/P11_218_TF_Keras_Mnist_MLP_h256.ipynb)  

10. 第十二章: 執行 Google Colab 筆記本程式碼 & VS-Code

---

## 模組 4: 卷積神經網路原理介紹 (第 13 章~第 17 章)

10. 第十三章: 卷積神經網路 (CNN) 原理介紹 [卷積神經網路](副本-資料夾/類神經網路/林大貴_大神回歸課本內容/CH13-卷積神經網路(CNN)原理介紹.pdf)    [P309-卷積層_多輸入多輸出_計算](請chatGPT協助說明的主題/P309-卷積層_多輸入多輸出_範例_CNN神經元計算.pdf)
11. 第十四章: 使用 tf.keras 程式碼建立 Mnist CNN 模型   [CH14-使用tf.keras程式碼建立Mnist CNN模型](副本-資料夾/類神經網路/林大貴_大神回歸課本內容/CH14-使用tf.keras程式碼建立MnistCNN模型.pdf)
12. 第十五章: 建立 Mnist CNN 模型使用 GPU 進行訓練   [CH15-建立MnistCNN模型使用GPU進行訓練](副本-資料夾/類神經網路/林大貴_大神回歸課本內容/CH15-建立MnistCNN模型使用GPU進行訓練.pdf)
    [ch15-程式](副本-資料夾/P15-332-TF_Keras_Mnist_CNN.ipynb)
13. 第十六章: 介紹 Colab 使用 GPU、TPU 進行訓練   [CH16使用GPU_TPU進行訓練](副本-資料夾/類神經網路/林大貴_大神回歸課本內容/CH16使用GPU_TPU進行訓練.pdf)
    [CH16-程式](副本-資料夾/類神經網路/林大貴_大神回歸課本內容/P16-348-TF_check_accelerator.ipynb)[ch16-程式-2](副本-資料夾/類神經網路/林大貴_大神回歸課本內容/P16-353-TF_Keras_Mnist_CNN_TPU.ipynb)
14. 註 1:課本其餘的章節 - 視情況提及/討論
    註 2:增加模型訓練後的評估指標

---

## 實作 5: Yolo 介紹

1. 實際案例: 執行、說明、討論、使用 YOLO 模型
2. 各類麵包辨識練習
3. 期中 Yolo 實作/報告

---

## 評估6: Evaluation Model Tools ( 此單元目前放在以下目錄:【全英】人工智慧 Artificial Intelligence)

1. [ConfusionMatrix_LiftChart_ROC](EvaluationModelTools/1.ConfusionMatrix_LiftChart_ROC.pptx)
2. 左側EvaluationModelTools目錄下有2個ROC的範例作業
3. [ConfusionMatrix_PRcurve](EvaluationModelTools/2.ConfusionMatrix_PRcurve.ppt)
4. [3.Confidence-And-Decision_Threshold-Relation](EvaluationModelTools/3.Confidence-And-Decision_Threshold-Relation.ppt)

註: 在資料夾 (與GPT非常有用對話的說明) 下有許多需知道/閱讀的pdf及md

---

## 讀期刊 7:Paper Study & 報告

[期末報告題目登記處](https://docs.google.com/spreadsheets/d/1fRgMgtdcyxcLe5Gjri_vCPIJ7RiFoFUvAZHeHCGXy4I/edit?gid=0#gid=0)

17. 期末報告 (1/2)
18. 期末報告 (2/2)
