### 안녕하세요, 정한비(Hanbi Jeong)입니다 👋

<!--LLM 기반 서비스를 **빠르고, 싸고, 정확하고, 안 죽게** 만드는 AI Engineer를 준비하고 있습니다.
모델 API에 툴을 붙이고, 장애를 재현하고, 결과를 숫자로 확인하는 일을 좋아합니다.-->

LLM에 툴을 붙여서 실제로 일하는 서비스를 만드는 AI Engineer를 준비하고 있습니다.
# contact
📧 [e-mail](mailto:hb.jade00@gmail.com) · 📝 [Blog](https://velog.io/@drizzle_b/posts) · 🧩 [solved.ac](https://solved.ac/profile/bebee2020)

 
## 🔧 대표 프로젝트
 
### [ops-agent](https://github.com/bibisam06/ops-agent) · LLM 장애 진단 에이전트 `2026.11`
컨테이너에 장애가 나면 LLM이 Docker·Prometheus를 직접 조회해서 원인을 진단합니다.
- 프레임워크 없이 Claude API **tool-use 루프를 직접 구현** (툴 4개, 최대 10턴, 툴 에러는 `is_error`로 돌려줘 모델이 다시 시도)
- FastAPI demo-api + Prometheus + cAdvisor로 **장애 3종 재현** (CPU 과부하·메모리 누수·에러 급증)
- 진단 결과를 `장애 유형 · 원인 · 근거 · 권장 조치` 형식으로 고정하고, "툴로 확인한 근거로만 답하라"는 규칙을 둠
- 장애를 주입하고 결과를 자동 채점하는 **eval 파이프라인**을 만들어 4개 시나리오 × 5회 기준 **진단 정확도 95%** (평균 툴 호출 8.2회 · 21초)
- 틀린 1건은 이전 라운드의 에러가 30분 집계 창에 남아 있던 것이 원인임을 분석해 한계로 기록
 
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Claude API](https://img.shields.io/badge/Claude_API-D97757?style=flat-square&logo=claude&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
 
### [jobstream](https://github.com/bibisam06/jobstream) · 채용 공고 수집 파이프라인 `2026.07`
사람인·원티드 공고를 Playwright로 수집해 Kafka를 거쳐 PostgreSQL에 적재합니다.
- Producer는 `acks=all` + idempotence로 **유실·중복 방지**
- Consumer는 DB 저장에 성공한 메시지만 **수동 커밋**, 실패한 메시지는 **DLQ**로 보내 파이프라인이 멈추지 않음
- 원본은 JSONB로 보존해서 정제 로직이 바뀌어도 다시 처리할 수 있게 설계
 
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square) ![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)
 
### PawPrint · 반려견 건강 관리 앱 `2025.02 – 2025.10`
8명 팀에서 **백엔드 1인**으로 웹 배포부터 iOS·Android 출시까지 서버를 약 7개월 운영했습니다.
- AWS(EC2·RDS·S3) 구축, Docker + GitHub Actions 자동 배포, 이미지 태그를 커밋 해시로 관리
- FitBark OAuth 연동과 매일 자정 활동량 수집 배치 (반려견 단위로 실패 격리)
- 반려견 ID만 알면 남의 데이터를 수정할 수 있던 권한 버그를 소유자 검증으로 수정
- 앱 다운로드 50회 · 백엔드 커밋 375개
 
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-FF9900?style=flat-square) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) 
 
<br>
 
## 🏆 그 외
- **[블레이버스 MVP해커톤] 대상수상**: 헤어 상담 예약 서비스 ([레포](https://github.com/bibisam06/BE)) · ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![JPA](https://img.shields.io/badge/JPA-59666C?style=flat-square&logo=hibernate&logoColor=white)
- **라즈베리파이 자율주행 RC카**: 카메라 차선 인식, 초음파 장애물 회피 ([레포](https://github.com/bibisam06/tabby-autodrive-lab)) · ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
 
<br>
 
## 📚 지금 공부하는 것
- **Elasticsearch**: LLM 서비스에 붙일 검색(RAG) 쪽을 이해하려고 공부중입니다.
- **Java 알고리즘**: 코딩 테스트 준비
 
<br>
 
## 🛠 Tech Stack
**AI / Backend**
 
<img src="https://skillicons.dev/icons?i=py,fastapi,nodejs,java,spring&perline=10" />
 
![Claude API](https://img.shields.io/badge/Claude_API-D97757?style=flat-square&logo=claude&logoColor=white)
 
**Data / Infra**
 
<img src="https://skillicons.dev/icons?i=docker,prometheus,kafka,postgres,aws,githubactions&perline=10" />
 
![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)
 
