# Problem Set 1

## Financial Data Analytics Course Syllabus and Modern Framework, and Its Future-Ready

**Course:** DS2303-425 Financial Data Analytics

**Related course:** DS2303-420 Machine Learning

## Problem Set Overview

A problem set (pset) is a structured collection of practice exercises or challenging problems designed to test and strengthen understanding of the concepts taught in a course.

This document provides the course syllabus, expanded learning topics, a 16-week study plan, and recommendations for a modern, future-ready Financial Data Analytics framework. It serves as the course framework for developing weekly problem sets.

---



## 1. บทนำและกรอบแนวคิดการบริหารจัดการรายวิชา


การศึกษาวิทยาการข้อมูลและการวิเคราะห์ในปัจจุบันจำเป็นต้องอาศัยการบูรณาการระหว่างองค์ความรู้เชิงทฤษฎีทางสถิติ อัลกอริทึมการเรียนรู้ของเครื่อง (Machine Learning) และการประยุกต์ใช้งานจริงในโดเมนเฉพาะทาง โดยเฉพาะอย่างยิ่งการวิเคราะห์ข้อมูลทางการเงิน (Financial Data Analytics) รายวิชา DS2303-420 การเรียนรู้ของเครื่อง (Machine Learning) ขนาด 3 (2-2-5) หน่วยกิต และ DS2303-425 การวิเคราะห์ข้อมูลทางการเงิน (Financial Data Analytics) ขนาด 3 (3-0-6) หน่วยกิต ในหลักสูตรสาขาวิชาวิทยาการข้อมูลและการวิเคราะห์ (หลักสูตรนานาชาติ) คณะวิทยาศาสตร์และเทคโนโลยี มหาวิทยาลัยฟาฏอนี ถือเป็นรายวิชาหลักที่มุ่งเน้นการสร้างทักษะระดับปฏิบัติตามผลลัพธ์การเรียนรู้ของรายวิชา (Course Learning Outcomes: CLOs) ที่ระบุให้ผู้เรียนสามารถประยุกต์ใช้วิธีการเรียนรู้ของเครื่องกับข้อมูลจริง และสามารถวิเคราะห์ข้อมูลอนุกรมเวลาตลอดจนวัดประสิทธิภาพการพยากรณ์ทางการเงินได้อย่างแม่นยำ

เอกสารฉบับนี้จัดทำขึ้นเพื่อนำคำอธิบายรายวิชาดั้งเดิมมาทำการขยายความอย่างเป็นระบบ แจกแจงหัวข้อความรู้ที่จำเป็นต้องศึกษา สร้างโครงสร้างแผนการเรียนรู้รายสัปดาห์ตลอด 16 สัปดาห์ และเสนอแนวทางการปรับปรุงเนื้อหาให้มีความทันสมัย สอดคล้องกับเทคโนโลยีปัญญาประดิษฐ์และนวัตกรรมทางการเงินในยุคปัจจุบันและอนาคต


## 2. การขยายความรายละเอียดเนื้อหารายวิชา (Course Content Decomposition)


ตามคำอธิบายรายวิชาดั้งเดิม หัวข้อหลักของทั้งสองรายวิชาสามารถนำมาขยายความเชิงลึก เพื่อให้ผู้เรียนมองเห็นขอบเขตทักษะ ทฤษฎี และเครื่องมือปฏิบัติดังรายละเอียดต่อไปนี้


### 2.1 รายวิชา DS2303-420 การเรียนรู้ของเครื่อง (Machine Learning)


คำอธิบายรายวิชากำหนดครอบคลุมความรู้พื้นฐาน การเรียนรู้แบบมีผู้สอน การเรียนรู้แบบไม่มีผู้สอน การประเมินโมเดล และการประยุกต์ใช้งาน สามารถขยายความรายละเอียดการเรียนรู้ได้ดังนี้

สรุปเป้าหมายหลัก: เปลี่ยนผ่านผู้เรียนจากการเข้าใจคณิตศาสตร์พื้นฐานเบื้องหลังอัลกอริทึม สู่การเขียนโค้ดปรับแต่งไฮเปอร์พารามิเตอร์และการประเมินประสิทธิภาพโมเดลด้วยข้อมูลจริง

| หัวข้อหลักตามคำอธิบายรายวิชา | รายละเอียดองค์ความรู้และการขยายความทักษะที่ต้องศึกษา |
|---|---|
| ความรู้พื้นฐาน ML และแนวคิดการเรียนรู้ | - มโนทัศน์เบื้องต้นของการเรียนรู้ของเครื่อง ประเภทของปัญหา (Classification, Regression, Clustering) |

- กระบวนการเตรียมข้อมูล (Data Preprocessing), การจัดการค่าสูญหาย, และ Feature Scaling
การเรียนรู้แบบมีผู้สอน (Supervised Learning)	- Linear Regression & OLS: ทฤษฎีสมการถดถอยเชิงเส้น การประมาณค่าพารามิเตอร์ด้วยวิธีกำลังสองน้อยที่สุด (Ordinary Least Squares: OLS) การทดสอบสมมติฐานทางสถิติ และภาวะพหุสัมพันธ์ (Multicollinearity)
- Logistic Regression: ฟังก์ชันซิกมอยด์ (Sigmoid Function), Decision Boundary และการทำนายความน่าจะเป็นสำหรับปัญหาการจำแนกประเภท
- KNN (K-Nearest Neighbors): ระยะทางยูคลิด (Euclidean Distance), การเลือกค่า K ที่เหมาะสม และความไวต่อสเกลของข้อมูล
- SVM (Support Vector Machines): การหา Hyperplane ที่กว้างที่สุด (Maximum Margin), Soft Margin, และ Kernel Trick
โครงข่ายประสาทเทียม (Artificial Neural Networks: ANN)	- โครงสร้างเพอร์เซปตรอน (Perceptron), Feedforward Architecture, Activation Functions (ReLU, Sigmoid, Tanh)
- กระบวนการส่งผ่านย้อนกลับ (Backpropagation) และ Optimization Algorithms (Gradient Descent, Adam)
การเรียนรู้แบบไม่มีผู้สอน (Unsupervised Learning)	- K-Means Clustering: การหาจุดศูนย์กลาง (Centroids), อัลกอริทึมการปรับกลุ่ม, การเลือกค่า K ด้วย Elbow Method และ Silhouette Score
- Expectation-Maximization (EM): แนวคิดความน่าจะเป็นแบบ Mixture Models (เช่น Gaussian Mixture Models: GMM) การคำนวณ E-step และ M-step
การลดมิติข้อมูล (Dimensionality Reduction)	- PCA (Principal Component Analysis): เมทริกซ์ความแปรปรวนร่วมเกี่ยว (Covariance Matrix), Eigenvalues, Eigenvectors และ Variance Explained Ratio
การประเมินและการตรวจสอบโมเดล	- Cross-Validation: K-Fold Cross-Validation, Stratified K-Fold เพื่อป้องกัน Overfitting
- Model Evaluation Metrics: Confusion Matrix, Precision, Recall, F1-Score, ROC-AUC สำหรับ Classification และ MSE, RMSE, MAE, R^2 สำหรับ Regression
การประยุกต์ใช้งานจริง (Applied ML)	- การนำโมเดลไปใช้แก้ปัญหาจริงในอุตสาหกรรม การจัดการกับ Imbalanced Data และ Pipeline Building


### 2.2 รายวิชา DS2303-425 การวิเคราะห์ข้อมูลทางการเงิน (Financial Data Analytics)


คำอธิบายรายวิชากำหนดเน้นภาพรวมการวิเคราะห์ทางการเงิน ข้อมูลอนุกรมเวลา โมเดล ARIMA ทฤษฎีพอร์ตโฟลิโอ และการวิเคราะห์หุ้น ขยายความรายละเอียดได้ดังนี้

สรุปเป้าหมายหลัก: เชื่อมโยงทฤษฎีการเงินการลงทุนมาตรฐาน เข้ากับเทคนิคทางคณิตศาสตร์และอนุกรมเวลาเพื่อสร้างโมเดลทำนายและบริหารความเสี่ยงเชิงปริมาณ

| หัวข้อหลักตามคำอธิบายรายวิชา | รายละเอียดองค์ความรู้และการขยายความทักษะที่ต้องศึกษา |
|---|---|
| ภาพรวมการวิเคราะห์ทางการเงินและบริบทจริง | - ลักษณะเฉพาะของข้อมูลทางการเงิน (High Frequency, Non-stationarity, Heavy Tails) |

- การดึงและเตรียมข้อมูลราคาหุ้น ดัชนีตลาด และอัตราแลกเปลี่ยน
การวิเคราะห์ข้อมูลอนุกรมเวลา (Time Series Analysis)	- องค์ประกอบอนุกรมเวลา: Trend, Seasonality, Cyclical, Irregular
- การทดสอบความนิ่งของข้อมูล (Stationarity Testing) ด้วย Augmented Dickey-Fuller (ADF) Test และ Autocorrelation / Partial Autocorrelation (ACF/PACF)
การพัฒนาโมเดลพยากรณ์ ARIMA	- โครงสร้าง AutoRegressive (AR), Integrated (I), Moving Average (MA)
- ขั้นตอน Box-Jenkins Methodology: Model Identification, Parameter Estimation, Diagnostic Checking
การวัดประสิทธิภาพการพยากรณ์	- ตัววัดความแม่นยำ: MAPE (Mean Absolute Percentage Error), RMSE, Diebold-Mariano Test
- การทดสอบ Out-of-Sample Forecasting และ Backtesting
ทฤษฎีพอร์ตโฟลิโอสมัยใหม่ (Modern Portfolio Theory)	- แบบจำลอง Markowitz Mean-Variance Optimization
- การคำนวณผลตอบแทนที่คาดหวัง (Expected Return), ความแปรปรวนร่วมเกี่ยว (Covariance Matrix) และเส้นขอบประสิทธิภาพ (Efficient Frontier)
- การประเมินอัตราส่วน Sharpe Ratio และความสมดุลระหว่างความเสี่ยงกับผลตอบแทน
การวิเคราะห์ราคา ผลตอบแทน และความเสี่ยงของหุ้น	- การคำนวณ Log Returns และ Simple Returns
- การวัดความเสี่ยงด้วยความผันผวน (Volatility), Value at Risk (VaR) และ Expected Shortfall (ES)


## 3. แผนการเรียนรู้รายสัปดาห์ (16-Week Integrated Study Plan)


เพื่อให้การจัดการเรียนการสอนและการศึกษารายวิชา DS2303-420 และ DS2303-425 เป็นไปอย่างมีลำดับขั้นตอนและสอดรับกัน แผนการเรียนรายสัปดาห์ต่อไปนี้ได้ถูกออกแบบสำหรับระยะเวลา 16 สัปดาห์ (รวมการสอบกลางภาคและสอบปลายภาค)

สัปดาห์ที่ 1-4  : พื้นฐาน ML การเตรียมข้อมูลทางการเงิน และตัวแบบการถดถอย
สัปดาห์ที่ 5-7  : อัลกอริทึม Supervised Learning เชิงลึก และอนุกรมเวลาเบื้องต้น
สัปดาห์ที่ 8    : สอบกลางภาค (Midterm Assessment)
สัปดาห์ที่ 9-11 : อนุกรมเวลา ARIMA, Unsupervised Learning และการลดมิติข้อมูล
สัปดาห์ที่ 12-14: โครงข่ายประสาทเทียม ทฤษฎีพอร์ตโฟลิโอ และโมเดลการพยากรณ์ความเสี่ยง
สัปดาห์ที่ 15   : การบูรณาการโครงงานจริง (Capstone Project & Model Evaluation)
สัปดาห์ที่ 16   : สอบปลายภาค (Final Examination)


ตารางกำหนดการเรียนรู้รายสัปดาห์


## 1. สัปดาห์ที่ 1: ภาพรวมปัญญาประดิษฐ์ การเรียนรู้ของเครื่อง และข้อมูลทางการเงิน

- DS2303-420: ปรัชญาพื้นฐานของ ML, ความแตกต่างระหว่าง Rule-based และ Data-driven, ประเภทของ ML
- DS2303-425: บทนำ Financial Data Analytics, โครงสร้างข้อมูลตลาดทุน, การดึงข้อมูลด้วย Python/R
- กิจกรรม/ปฏิบัติการ: สภาพแวดล้อมการพัฒนาระบบ (Jupyter Notebooks, Pandas, Scikit-learn)

## 2. สัปดาห์ที่ 2: การเตรียมข้อมูล (Data Preprocessing) และแนวคิด OLS

- DS2303-420: Linear Regression, การประมาณค่าด้วย Ordinary Least Squares (OLS), Cost Function
- DS2303-425: การคำนวณราคาปิดปรับปรุง, การหาผลตอบแทน (Simple Return vs Log Return)
- กิจกรรม/ปฏิบัติการ: สร้างโมเดล OLS ทำนายปัจจัยเศรษฐกิจและคำนวณ Return ของหุ้น

## 3. สัปดาห์ที่ 3: การจำแนกประเภทข้อมูลเชิงเส้นและการถดถอยโลจิสติก

- DS2303-420: Logistic Regression, Sigmoid Function, Log-Loss Function, Binary vs Multiclass
- DS2303-425: การวิเคราะห์ความเสี่ยงและอัตราผลตอบแทนเบื้องต้น, การวัดความผันผวน (Volatility)
- กิจกรรม/ปฏิบัติการ: จำแนกทิศทางราคาหุ้น (ขึ้น/ลง) ด้วย Logistic Regression

## 4. สัปดาห์ที่ 4: อัลกอริทึมเพื่อนบ้านใกล้ที่สุดและการวัดประสิทธิภาพอนุกรมเวลา

- DS2303-420: K-Nearest Neighbors (KNN), Distance Metrics, Feature Scaling (MinMax, Standard)
- DS2303-425: ภาพรวมอนุกรมเวลา, ความนิ่งของข้อมูล (Stationarity), ADF Test
- กิจกรรม/ปฏิบัติการ: ทดสอบการแปลงข้อมูลอนุกรมเวลาให้นิ่งและการสร้างโมเดล KNN

## 5. สัปดาห์ที่ 5: ซัพพอร์ทเวกเตอร์แมชชีน (SVM) และองค์ประกอบอนุกรมเวลา

- DS2303-420: Support Vector Machines (SVM), Hyperplane, Margin Maximization, Kernel Trick
- DS2303-425: การแยกองค์ประกอบอนุกรมเวลา (Decomposition: Trend, Seasonality, Noise)
- กิจกรรม/ปฏิบัติการ: ปรับแต่ง SVM สำหรับการพยากรณ์ภาวะตลาด

#### 6. สัปดาห์ที่ 6: การตรวจสอบไขว้ (Cross-Validation) และเกณฑ์ประเมินการพยากรณ์

- DS2303-420: K-Fold Cross-Validation, Overfitting/Underfitting, Bias-Variance Tradeoff
- DS2303-425: Forecasting Performance Metrics (MAE, RMSE, MAPE), Out-of-Sample Testing
- กิจกรรม/ปฏิบัติการ: ประเมินความแม่นยำของการพยากรณ์ด้วย TimeSeriesSplit

#### 7. สัปดาห์ที่ 7: การวัดผลโมเดลขั้นสูง (Model Evaluation Metrics)

- DS2303-420: Confusion Matrix, Precision, Recall, F1-score, ROC Curve, AUC
- DS2303-425: การประยุกต์วัดผลการพยากรณ์ในบริบททางการเงินจริง
- กิจกรรม/ปฏิบัติการ: สรุปและทบทวนเตรียมสอบกลางภาค

#### 8. สัปดาห์ที่ 8: การประเมินผลกลางภาค (Midterm Examination & Project Review)

- วัดความรู้เชิงทฤษฎีและการปฏิบัติการเขียนโค้ดสำหรับสัปดาห์ที่ 1-7

#### 9. สัปดาห์ที่ 9: อัลกอริทึมอนุกรมเวลา ARIMA เชิงลึก

- DS2303-420: เชื่อมโยงเทคนิคการประมาณค่าพารามิเตอร์
- DS2303-425: การพัฒนาโมเดล ARIMA (p, d, q), การวิเคราะห์ ACF/PACF plots, Box-Jenkins Model
- กิจกรรม/ปฏิบัติการ: พัฒนาโมเดล Auto-ARIMA เพื่อพยากรณ์ราคาดัชนีตลาดหลักทรัพย์

#### 10. สัปดาห์ที่ 10: การเรียนรู้แบบไม่มีผู้สอน (Unsupervised Learning) - K-Means Clustering

- DS2303-420: K-Means Clustering, Centroid Update Rules, Elbow Method, Silhouette Analysis
- DS2303-425: การจัดกลุ่มประเภทกลุ่มหุ้นตามพฤติกรรมความเสี่ยงและผลตอบแทน
- กิจกรรม/ปฏิบัติการ: ทำการแบ่งกลุ่มหุ้นในตลาดด้วย K-Means

#### 11. สัปดาห์ที่ 11: อัลกอริทึม EM และการลดมิติข้อมูลด้วย PCA

- DS2303-420: Expectation-Maximization (EM) Algorithm, Gaussian Mixture Models, PCA (Eigenvalues/Vectors)
- DS2303-425: การใช้ PCA ในการดึงปัจจัยความเสี่ยงร่วมของตลาด (Factor Risk Models)
- กิจกรรม/ปฏิบัติการ: ลดมิติข้อมูลตัวแปรทางการเงินจำนวนมากด้วย PCA

#### 12. สัปดาห์ที่ 12: โครงข่ายประสาทเทียม (ANN) เบื้องต้น

- DS2303-420: Artificial Neural Networks (ANN), Perceptron, Activation Functions, Backpropagation
- DS2303-425: การประยุกต์ ANN กับข้อมูลอนุกรมเวลาทางการเงิน
- กิจกรรม/ปฏิบัติการ: เขียนโครงสร้าง ANN ง่ายๆ สำหรับการทำนายทิศทางราคา

#### 13. สัปดาห์ที่ 13: ทฤษฎีพอร์ตโฟลิโอสมัยใหม่ (Modern Portfolio Theory)

- DS2303-420: Optimization Techniques ในการหากลุ่มน้ำหนักที่เหมาะสม
- DS2303-425: Markowitz Efficient Frontier, Maximize Sharpe Ratio, Minimum Variance Portfolio
- กิจกรรม/ปฏิบัติการ: คำนวณหาพอร์ตโฟลิโอที่เหมาะสมที่สุด (Optimal Portfolio Weights)

#### 14. สัปดาห์ที่ 14: การประยุกต์ใช้งานเชิงบูรณาการและการวิเคราะห์ความเสี่ยงขั้นสูง

- DS2303-420: การสร้าง Machine Learning Pipeline การปรับปรุงไฮเปอร์พารามิเตอร์ (GridSearch)
- DS2303-425: การวิเคราะห์ Value at Risk (VaR), Stress Testing, การประยุกต์ในบริบทอื่นๆ
- กิจกรรม/ปฏิบัติการ: พัฒนา Pipeline การวิเคราะห์ความเสี่ยงครบวงจร

#### 15. สัปดาห์ที่ 15: นำเสนอโครงงานประยุกต์ (Applied Capstone Project Presentation)

- นำเสนอผลงานการประยุกต์ใช้ ML และ Financial Data Analytics บนชุดข้อมูลจริง
- การอภิปรายผลและการวิพากษ์โมเดล (Model Criticism & Limitations)

#### 16. สัปดาห์ที่ 16: การประเมินผลปลายภาค (Final Examination)

- การสอบวัดผลรวบยอดเชิงทฤษฎีและการประยุกต์ใช้งาน


## 4. แนวทางการปรับปรุงเนื้อหาให้ทันสมัยและรองรับอนาคต (Modernization & Future-Proofing Recommendations)


เพื่อให้รายวิชา DS2303-420 และ DS2303-425 ก้าวทันการเปลี่ยนแปลงทางเทคโนโลยีในยุคปัจจุบันและอนาคต ขอเสนอแนะแนวทางการเสริมสร้างโครงสร้างวิชาเดิมด้วย 4 เสาหลักทางเทคโนโลยี ดังนี้

[1. Deep Time-Series & Sequential AI]  --->  (แทนที่/เสริม ARIMA ดั้งเดิม)
[2. Generative AI & Financial LLMs]   --->  (วิเคราะห์ข่าวสารและ Textual Sentiment)
[3. MLOps & Real-Time Data Pipeline] --->  (การนำโมเดลสู่ Production จริง)
[4. Responsible AI & Explainability] --->  (SHAP, LIME เพื่อความโปร่งใสทางการเงิน)



### 4.1 การเสริมสร้าง Deep Learning สำหรับข้อมูลอนุกรมเวลา (Deep Time-Series)


- ประเด็นเดิม: รายวิชาเดิมเน้น ARIMA ซึ่งเป็นโมเดลเชิงเส้น (Linear Model) ที่มีข้อจำกัดในการดึงความสัมพันธ์แบบซับซ้อน (Non-linear Dynamics)
- สิ่งที่ควรเพิ่ม:
- Recurrent Neural Networks (RNN) & LSTM / GRU: สำหรับเรียนรู้ความสัมพันธ์ของอนุกรมเวลายาวนาน
- Temporal Convolutional Networks (TCN) และ Time-Series Transformers: การนำสถาปัตยกรรม Transformer (เช่น PatchTST, Informer) มาใช้พยากรณ์อนุกรมเวลาความถี่สูง


### 4.2 ปัญญาประดิษฐ์เชิงสร้างสรรค์และการประมวลผลภาษาธรรมชาติทางการเงิน (Generative AI & Financial NLP)


- ประเด็นเดิม: เน้นข้อมูลเชิงตัวเลข (Structured Numerical Data) เป็นหลัก
- สิ่งที่ควรเพิ่ม:
- Financial Sentiment Analysis: การใช้ Large Language Models (LLMs) เช่น FinBERT หรือ Llama มาวิเคราะห์ข่าวสารทางการเงิน รายงานงบการเงิน (10-K filings) และข้อความในสื่อสังคมออนไลน์ เพื่อวัดความรู้สึกของตลาด (Market Sentiment)
- Retrieval-Augmented Generation (RAG) for Finance: การสร้างระบบตอบคำถามและค้นหารายงานวิเคราะห์การลงทุนอัตโนมัติ


### 4.3 วิศวกรรมระบบเรียนรู้ของเครื่องและการปฏิบัติการ (MLOps & Pipeline Engineering)


- ประเด็นเดิม: โฟกัสการสร้างโมเดลใน Jupyter Notebook สำหรับงานวิจัยหรือการทดลอง
- สิ่งที่ควรเพิ่ม:
- ML Model Lifecycle Management: การใช้เครื่องมือ เช่น MLflow หรือ DVC ในการติดตาม Version ของข้อมูลและโมเดล
- Automated Deployment & Monitoring: การปรับใช้โมเดลผ่าน REST API (FastAPI) การตรวจสอบ Data Drift และ Concept Drift ในข้อมูลการเงินที่มีความผันผวนสูง


### 4.4 ปัญญาประดิษฐ์ที่อธิบายได้และจริยธรรมทางการเงิน (Explainable AI & Financial Ethics)


- ประเด็นเดิม: เน้นประสิทธิภาพการพยากรณ์เป็นหลัก
- สิ่งที่ควรเพิ่ม:
- Explainable AI (XAI): การนำ SHAP (SHapley Additive exPlanations) และ LIME มาใช้อธิบายเหตุผลเบื้องหลังคำทำนายของโมเดลซับซ้อน เช่น การอนุมัติสินเชื่อ หรือการเตือนภัยทุจริต (Fraud Detection) ซึ่งเป็นข้อบังคับทางกฎหมายสถาบันการเงิน
- AI Governance & Algorithmic Bias: การประเมินความลำเอียงของอัลกอริทึมในการตัดสินใจทางการเงิน


## 5. สรุปและข้อเสนอแนะเชิงนโยบายการจัดทำหลักสูตร


การขยายความและวางโครงสร้างแผนการเรียนรู้ 16 สัปดาห์สำหรับรายวิชา DS2303-420 และ DS2303-425 ช่วยให้เห็นภาพการสะพานเชื่อมโยงทฤษฎีจากฝั่ง Machine Learning เข้ากับการประยุกต์ใช้งานจริงใน Financial Data Analytics ได้อย่างเป็นรูปธรรม การบูรณาการแผนการเรียนดังกล่าวร่วมกับการอัปเดตหัวข้อทันสมัย (LLMs, MLOps, XAI, Deep Time-Series) จะช่วยยกระดับศักยภาพของผู้เรียนหลักสูตรสาขาวิชาวิทยาการข้อมูลและการวิเคราะห์ มหาวิทยาลัยฟาฏอนี ให้มีความพร้อมสำหรับการทำงานในอุตสาหกรรมเทคโนโลยีทางการเงิน (FinTech) และองค์กรขับเคลื่อนด้วยข้อมูลยุคใหม่อย่างแท้จริง
