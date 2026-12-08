# 문예은 | AI · NLP · RAG

부모님이 보내 주신 단백질 섭취 기사에서 “이 연구는 어느 연령대를 대상으로 했을까?”라는 질문이 생겼습니다. 국립순천대학교 컴퓨터공학과에서 한국어 건강뉴스의 주장을 의학 문헌과 연결하고, **찾은 근거가 주장을 어디까지 뒷받침하는지** 평가하는 방법을 연구하고 있습니다.

## 대표 연구 · MediFact / KoMed-RAG

한국어 건강뉴스에서 검증할 주장을 뽑고, PubMed 문헌의 근거와 판단 이유를 보여 주는 졸업작품입니다. 연구 기획과 한국어 의학 용어 검색을 맡았고, 춘계·추계 학술대회에서 제1저자로 발표했습니다.

- **[춘계 · 시스템 설계 PDF](https://drive.google.com/file/d/1izYy3t1spWtMrHpyKaJM4lwoPCw7mkHF/view)**: KPF-BERT로 기사 표현을 분석하고, PubMed 문헌으로 의학적 주장을 검토하는 두 경로를 설계했습니다.
- **[추계 · 한국어 MeSH 매핑 PDF](https://drive.google.com/file/d/1ezfLgdZddld0mYnsJPBeUWx9oW_gAh1c/view)**: 검색할 때마다 번역하는 대신 한국어 표현을 MeSH 개념에 직접 연결하고, 확신하기 어려운 용어는 매핑을 보류하도록 설계했습니다. XL-BEL 한국어 벤치마크에서 전체 표본과 MeSH 대응 가능 표본을 나눠 평가했습니다.
- **웹 시연 · 후속 연구**: 프런트엔드와 백엔드 구현에 참여해 졸업작품을 시연했습니다. KCI 투고를 준비하며, 같은 근거를 줬을 때 LLM 직접 판정과 근거를 구조화한 뒤 판정하는 방식의 차이를 비교하고 있습니다.

## 프로젝트

- **[모아 · 장학금 공고 검색 및 조건 확인](https://app.notion.com/p/417bc08793e280f98e05cda45e122da9)**  
  RAG, SQL 데이터 처리, 백엔드 LLM 연동을 맡았습니다. 임베딩 요청이 실패하면 BM25로 전환하고, 답변에 표시된 인용문이 공고 원문 조각에 실제로 있는지 대조했습니다. [SUMTECH 2026 우수상 · 구황작물 팀](https://ax.chosun.ac.kr/main/menu?bwrite_id=VZyTlz6nV1W4&do=view&gc=934NPWN)
- **[TMTI · 팀 협업 패턴과 퀘스트 추천](https://app.notion.com/p/417bc08793e2807599fac01c6883598d)**  
  팀 패턴 검색과 퀘스트 로직을 구현했습니다. 18개 질의에서 TF-IDF와 KURE-v1을 비교했고, 최종 서비스에서는 규칙 엔진이 이미 계산한 패턴 ID로 설명을 직접 조회했습니다. [코드](https://github.com/03OhI/TMTI)
- **[지식그래프 임베딩](https://app.notion.com/p/356bc08793e28047a6e0d10c54a07d77)** · PyKEEN으로 TransE·RotatE·ComplEx를 학습하고 MRR과 Hits@10으로 링크 예측을 비교했습니다. [실험 코드](https://github.com/03OhI/knowledge-graph-embedding)
- **[산불 영상 탐지](https://app.notion.com/p/418bc08793e280b5acb6ff021de1012c)** · YOLO 기반 모델을 학습하고, 같은 영상 프레임의 전체 화면과 확대 영역에서 먼 연기가 검출되는지 비교했습니다. [시연 코드와 가중치](https://github.com/03OhI/wildfire-detection)

## 관심 분야 및 도구

- **연구:** 의료 NLP, 근거 검색·재정렬, RAG 평가, 근거가 부족할 때의 판단 보류
- **구현:** Python, SQL, FastAPI, PyTorch, Hugging Face Transformers
- **검색·평가:** PubMed, MeSH, BM25, MedCPT, XL-BEL

**학력:** 국립순천대학교 컴퓨터공학과 (2022.03–2027.02 졸업 예정)  
**연락:** [이메일](mailto:20224319@s.scnu.ac.kr)

## 라이선스

이 저장소의 자체 저작물에는 [GNU Affero General Public License v3.0](LICENSE) (`AGPL-3.0-only`)가 적용됩니다.
