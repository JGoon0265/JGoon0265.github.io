# 정대영 | DaeYoung Jeong

**Junior AI Solution & Agent Engineer** · AI 서비스 기획 및 구현 · 백엔드 · 클라우드

경영학을 전공하고, 비즈니스 문제를 기술적 요구사항으로 구체화하는 데 관심을 가지고 AI 및 클라우드 개발을 학습해 왔습니다. LLM 기반 보안 자동화 연구와 구독 관리 서비스 팀 프로젝트를 통해 시스템 설계, API 연동, 테스트 및 배포를 경험했습니다.

[GitHub](https://github.com/JGoon0265)

## Projects

### 01. ZipSentinel — LLM 기반 암호화 압축파일 보안 분석 API

| 구분 | 내용 |
| :--- | :--- |
| 프로젝트 유형 | 네이버 클라우드 캠프 팀 프로젝트 (2025) |
| 담당 | 시스템 기획·설계, 백엔드 API 설계, 외부 분석 API 연동, 결과 처리·시각화, 논문 작성 |
| 기술 | Python, FastAPI, Docker, LLM API, VirusTotal, ELK Stack |
| 결과물 | [프로젝트 코드 및 문서](https://github.com/JGoon0265/Zip_Sentinel_v4) |

**문제 정의**

비밀번호가 설정된 압축파일은 일반적인 파일 분석 과정에서 내부 파일을 바로 확인하기 어렵습니다. 게시글 문맥을 활용해 분석에 필요한 정보를 추론하고, 파일 검증 과정을 자동화하는 API를 설계했습니다.

**팀 시스템 구조**

웹 콘텐츠 수집 → LLM 문맥 분석 → 격리 환경에서 압축 해제 및 파일 분석 → VirusTotal 조회·위험도 판별 → JSON 결과 전달 및 시각화

**개인 기여**

- 백엔드 API의 입력·출력 구조 및 모듈 간 데이터 흐름 설계
- VirusTotal 연동과 분석 결과 JSON 처리
- ELK Stack을 활용한 분석 결과 시각화
- 서비스 요구사항, 시스템 설계 및 공동 연구 문서 작성

**연구 성과**

동일한 연구 주제를 발전시켜 국내 학술대회에 공동저자로 참여했습니다. 관련 논문 및 수상은 아래 Research & Awards에 정리했습니다.

### 02. LIFE:ON — 개인 구독 통합 관리 서비스

| 구분 | 내용 |
| :--- | :--- |
| 프로젝트 유형 | 교육 과정 팀 MVP (2026.12) |
| 담당 | 요구사항 정의, 제품 기획, AI 에이전트 기반 개발 관리, 통합 검증 및 배포 |
| 기술 | React, Vite, TypeScript, FastAPI, Supabase, Azure, GitHub Actions |
| 배포 구조 | Azure Static Web Apps (FE) / Azure App Service (BE) / Supabase (Auth·DB) |

**문제 정의**

여러 구독 서비스의 결제 일정과 지출, 사용 현황을 개별적으로 관리하는 번거로움을 줄이고 구독 선택과 비용 절감을 돕는 웹 서비스입니다.

**팀 구현 범위**

구독 등록·관리, 지출 대시보드, 사용량 분석, 구독 플랜 검색·비교, 스마트 알림 및 시연 모드.

**개인 기여 및 기술적 고민**

- MVP 범위 및 기능 요구사항 정의, 데이터 사전·API 계약·테스트 기준 정리
- main/dev 브랜치 기반 협업, PR 검토 및 CI 통과 후 릴리스하는 흐름 운영
- FE와 BE의 클라우드 배포 및 인증·DB 연동 장애 대응 과정 참여
- AI 에이전트에 작업 목표·변경 범위·검증 기준을 전달하고 결과를 검토하는 개발 방식 적용
- 불필요한 프롬프트와 출력 축소, 모델 역할 분리, 사용량 한도에 따른 작업 우선순위 관리

**개발 방식**

AI 에이전트를 구현·검증에 활용했으며, 요구사항 결정·작업 범위 관리·결과 검토에 집중했습니다. 서비스 자체의 기능과 개발 과정에 적용한 AI 도구는 구분합니다.

## Research & Awards

학술대회 연구 실적:

| 학술대회 | 논문 | 역할 |
| :--- | :--- | :--- |
| 한국정보보호학회 2025 영남지부 정보보호학술논문발표회 | LLM 기반 웹 콘텐츠 분석을 통한 악성 암호화 압축파일 자동 분석 API 서버 개발 | **제1저자 · 한국정보보호학회장상 수상** |
| 한국통신학회 2025 하계종합학술발표회 | [LLM 기반 웹 콘텐츠 분석을 통한 암호화 압축파일의 악성코드 차단 자동화 기술 개발](https://conf.kics.or.kr/2025s/downloadProgram?type=program#page=129) | **제1저자** · 공동 연구 및 논문 작성 |
| 한국정보보호학회 CISC-S'25 | [AI 기반 웹 콘텐츠 분석을 통한 암호화 압축파일 악성코드 탐지 및 차단 기술 개발](https://di0zxmb8pwajl.cloudfront.net/kiisc/conference/ciscw2025/programBook_v12.pdf#page=10) | 공동 연구 |
| 한국정보보호학회 CISC-S'25 | [클라우드 오브젝트 스토리지 기반 개인정보 및 악성 파일 자동 탐지 시스템 개발](https://di0zxmb8pwajl.cloudfront.net/kiisc/conference/ciscw2025/programBook_v12.pdf#page=18) | 연구 아이디어 및 요구사항 기획, 공동저자 |

**수상**

- **한국정보보호학회장상** (2025.06.13) — [2025년 영남지부 정보보호학술논문발표회](https://manuscriptlink.com/society/kiisc/homepage/bbs/nn/article/4151), 제1저자

## Skills & Learning

| 분야 | 프로젝트·학습 경험 |
| :--- | :--- |
| AI 및 자동화 | LLM API 연동, 프롬프트 설계, AI 에이전트 기반 작업 분해·검토 |
| 백엔드·데이터 | Python, FastAPI, REST API, JSON, SQL, PostgreSQL/Supabase |
| 클라우드·DevOps | Azure App Service, Static Web Apps, Docker, Git/GitHub, GitHub Actions |
| 프론트엔드 | React, Vite, TypeScript 기반 팀 개발 |
| 데이터 분석 | Power BI, DAX, 데이터 탐색 및 시각화 |
| 기획 및 협업 | 요구사항 정의, MVP 범위 설정, API 계약, PR·테스트·릴리스 관리 |

## Education

- 경영학 학사
- 네이버 클라우드 캠프 교육 과정 (7개월)

## Contact

- [GitHub — JGoon0265](https://github.com/JGoon0265)
