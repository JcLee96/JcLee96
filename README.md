# JuCheon Lee
### AI Engineer · Document AI / VLM / RAG

문서 파싱 VLM과 RAG를 개발해 고객 환경에 납품하는 AI 엔지니어입니다.
산업 현장 비전 AI(스마트팜·모빌리티)와 의료 영상 연구(Vision Transformer, 순서 학습)를 거쳐 왔습니다.

* **Document AI** : Layout Detection, Text/Table Recognition, RAG
* **VLM** : LoRA·GRPO Fine-tuning, vLLM Serving (Qwen, Gemma, VLM2Vec)
* **Computer Vision** : Vision Transformer, Ordinal Classification, Medical & Industrial Imaging

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/주천-이-ba0741377)
[![GitHub Issues](https://img.shields.io/badge/Contact-GitHub_Issues-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/JcLee96/JcLee96/issues)
[![Naver](https://img.shields.io/badge/Naver-03C75A?style=flat-square&logo=naver&logoColor=white)](mailto:jucheon0618@naver.com)

<br/>

## 💼 Experience

#### **AI Solution Team @ Korea Deep Learning** | *AI Engineer* | 2026.08.31 ~ 
* 다국어 재무 문서 검색을 위한 RAG 검색 시스템 고도화
* 자사 지식베이스 제품의 문서 기반 질의응답 RAG API 설계 및 구축
* 행정기관 폐쇄망 환경 문서 파서(Document Parser) 구축 및 납품
* 문서 파싱(Layout Detection, Text/Table Recognition) 모델 고도화 및 학습 데이터 자동 라벨링 도구 개발

#### **Grow AI Team @ Daedong AI Lab** | *Researcher* | 2024.09.23 ~ 2026.06.30
* **스마트팜 작물 생육 계측 자동화** : RGB-D 카메라 기반 데이터 수집부터 라벨 생성·학습·평가까지 자동화, 생육 지표 10종 계측, 수작업 계측 시간 90% 절감, 특허 출원
* **전기 이륜차 전력 소모 예측** : 약 3,000km 실주행 시계열 데이터 기반 예측 모델(R² 0.91), 서버·차량 제어까지 연결한 방법으로 특허 출원
* **가정용 재배기 발아·작물 인식** : 실사용 환경 기준 분류 정확도 99%, 탑재 제품 CES 2025 'Food & AgTech' 혁신상 수상
* **드론 영상 기반 농경지 이용 판독** : 11종 분류 기준 수립, 판별 모델 개발 및 실무자용 GUI 배포
* **작물 수분 스트레스 예측** : 분광 데이터와 토양 수분 센서를 결합한 멀티모달 모델 개발

#### **QUIIL Lab @ Korea University** | *M.S.* | 2022.03 ~ 2024.02
* **병리 이미지 암 등급 분류** (강북삼성병원 공동 연구) : 순서 학습 기반 ViT 설계, DIOR-ViT(MedIA)·Order-ViT(ICCVW 2023) 1저자, 특허 출원
* **이미지 디블러링** (삼성전자 DS부문 LSI사업부 협업) : 장노출·단노출 이중 입력 융합 구조 설계, DELECA(ICT Express) 게재
* **EEG 기반 뇌졸중 환자 분류 연구**

#### **QUIIL Lab @ Korea University** | *Research Intern* | 2021.09 ~ 2022.02
* CS231n 수강, CNN·ViT 논문 리뷰 및 발표
* 병리 이미지·뇌파(EEG) 분류 연구 탐색

#### **CodeState AI 부트캠프 2기** | *Student* | 2021.03 ~ 2021.09
* Machine Learning, Deep Learning, SQL, 모델 서빙 기초 및 뇌 MRI Segmentation 개인 프로젝트

<br/>

## 🚀 Personal Projects

#### **[SteelDefectX](https://github.com/JcLee96/SteelDefectX)** : 철강 표면 결함 VLM 전환 및 추론 서빙 최적화 | 2026.07 ~ 2026.08
* 논문([arXiv:2603.21824](https://arxiv.org/abs/2603.21824))의 분류·속성 ablation·검색 실험을 재현하고 Long-CLIP을 VLM2Vec-V2(Qwen2-VL-2B)로 교체
* 검색 i2t R@1 **5.77 → 28.06** (논문 Long-CLIP 대비 4.9배), 결함 유형 분류 정확도 **90.23 → 97.58%** (LoRA + Hard Negative)
* vLLM 서빙으로 추론 지연 p99 **225.63 → 61.66ms** (3.7배), 처리량 **3.979 → 26.787 img/s** (6.7배)
* 생성형 디코더(Gemma-4-12B)를 분류에 쓸 때 생기는 우도 랭킹의 한계를 점수 행렬로 분석

#### **[TechMB](https://github.com/JcLee96/techMB)** : 기술도면 VQA 재현 및 GRPO 학습 | 2026.07 ~ 2026.08
* 논문([DFX2025](https://doi.org/10.35199/dfx2025.19))의 평가를 프롬프트·채점 규칙까지 재구성해 재현 (947 QA / 도면 180장)
* 학습 데이터를 평가 형식으로 재라벨하고 Qwen3.5-4B를 GRPO로 학습 : 전체 정확도 **60.72 → 67.10%** (+6.38%p)
* 오답을 판독·해석·공학 판단 3계층으로 나눠 계층별 정확도 측정
* vLLM 적용으로 도면 1장당 처리 시간 **47.6 → 4.91초** (9.7배)

<br/>

## 🛠 Tech Stack
| Category | Tools & Technologies |
| :--- | :--- |
| **Languages** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) |
| **Frameworks** | ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black) ![vLLM](https://img.shields.io/badge/vLLM-4B44CE?style=flat-square&logo=vllm&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) |
| **Infrastructure & Cloud** | ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![RunPod](https://img.shields.io/badge/RunPod-7B2CBF?style=flat-square&logo=runpod&logoColor=white) |
| **AI Assistants & Tools** | ![ChatGPT](https://img.shields.io/badge/ChatGPT-74AA9C?style=flat-square&logo=openai&logoColor=white) ![Claude](https://img.shields.io/badge/Claude-D97706?style=flat-square&logo=anthropic&logoColor=white) ![Gemini](https://img.shields.io/badge/Gemini-8E75B5?style=flat-square&logo=google-gemini&logoColor=white) |
| **IDE** | ![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=flat-square&logo=visual-studio-code&logoColor=white) ![PyCharm](https://img.shields.io/badge/PyCharm-000000?style=flat-square&logo=pycharm&logoColor=white) |

<br/>

## 📖 Publications & Projects
### 🔬 Peer-Reviewed Publications
* **[DIOR-ViT]** [DIOR-ViT: Dual-branch implicit ordinal relationship vision transformer for ordinal classification](https://www.sciencedirect.com/science/article/pii/S1361841525002555)
  * ***Medical Image Analysis (MedIA)***, 2025 (**IF: 14.0**) | [Code](https://github.com/JcLee96/DIOR-ViT)
* **[DELECA]** [DELECA: Dual-exposure learning via cross-attention for high dynamic range image enhancement](https://www.sciencedirect.com/science/article/pii/S2405959525000785)
  * ***ICT Express***, 2025 (**IF: 4.6**) | [Code](https://github.com/JcLee96/LJC_Stripformer)
  * **Core Contribution**: Model architecture design & Extensive experimental validation
* **[Order-ViT]** [Order-ViT: Order-Learning Vision Transformer for Cancer Classification in Pathology Images](https://openaccess.thecvf.com/content/ICCV2023W/CVAMD/html/Lee_Order-ViT_Order_Learning_Vision_Transformer_for_Cancer_Classification_in_Pathology_ICCVW_2023_paper.html)
  * *Computer Vision for Automated Medical Diagnosis (CVAMD), **ICCV Workshop 2023*** | [Code](https://github.com/JcLee96/Order-ViT)
    
<br/>

## 🏆 Challenges & Awards
* **[Samsung AI Challenge 2023]** [Image Quality Assessment & Image Captioning](https://dacon.io/competitions/official/236134/overview/description)
    * **Final Winner (Ranked 3rd)** | Team: *Quiil Lab* | [Leaderboard](https://dacon.io/competitions/official/236134/leaderboard) · [Solution](https://dacon.io/competitions/official/236134/talkboard/409957) · [Winner Interview](https://dacon.io/forum/410484) · [Code](https://github.com/JcLee96/2023-Samsung-AI-Challenge-IQA)
* **[Samsung AI Challenge 2022]** [3D Metrology — SEM Depth Estimation](https://dacon.io/competitions/official/235954/overview/description)
    * **Final Winner (Ranked 8th)** | Team: *웅싸* | [Leaderboard](https://dacon.io/competitions/official/235954/leaderboard) · [Solution](https://dacon.io/competitions/official/235954/talkboard/406931) · [Code](https://github.com/JcLee96/2022-Samsung-AI-Challenge-3D-Metrology)

<br/>

## 💡 Patents
* **차량의 전력 소모량을 관리하기 위한 원격 차량 관리 서버 및 이를 이용한 차량 제어 방법**
  * *Patent Application No. 10-2025-0177389* (2025.11.20)
* **AI 기반의 작물 생육 계측 방법 및 컴퓨팅 장치**
  * *Patent Application No. 10-2025-0167351* (2025.11.07)
* **차등순서학습 기반 딥러닝 모델 학습 방법 및 그 장치**
  * *Patent Application No. 10-2023-0091585* (2023.07.14) | *Publication No. 10-2025-0011328* (2025.01.21)

<br/>

## 🎯 Research Interests
- **Document AI**: Document Parsing, Multilingual Retrieval, RAG
- **VLM**: Post-training (LoRA, GRPO), Inference Optimization
- **Vision**: Vision Transformer, Ordinal Classification, Image Restoration
