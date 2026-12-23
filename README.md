## 박요찬 · Park Yochan

**AI Agent · M365 · Power Platform 개발자.** 자동화·개발 약 5년.
Teams와 LLM을 업무 시스템에 붙여 사람이 하던 보고·요청 처리를 에이전트로 옮긴다. 그 에이전트가 돌아갈 Power Platform 업무 시스템과 인증·보안 인프라(Entra ID · Intune MAM)까지 직접 만든다.

- **AI Agent** — Teams + GPT LLM 업무 자동화 에이전트(보고 시간 60%+ 단축), 근태·자원 예약·법인카드 요청을 규칙형 프롬프트로 RPA 입력 JSON화
- **Power Platform** — Power Apps · Dataverse · Power Automate 사내 업무 시스템(전자결재 · Teams 승인), Power Pages 외부 포털
- **보안 인프라** — iOS 앱 Intune MAM Wrapping, Entra ID 앱 등록·권한, 조건부 액세스 기술 검증
- **자동화 기반** — RPA 과제 200여 개 PL 운영, COE 전략·운영 정책 표준화
- 요건정의부터 게시 검증까지 — "저장했다"가 아니라 "게시본에서 확인했다"로 끝낸다

📫 x9vsyo@gmail.com

---

### 프로젝트

| 프로젝트 | 무엇을 했나 | 기술 |
|---|---|---|
| [**Teams 업무 에이전트**](https://github.com/yochanpark/teams-work-agent) | 제약사 과제로 만든 Teams 근태·자원 예약 에이전트를 개인 프로젝트로 재구현. 의도 분류 → strict JSON 스키마 추출 → 날짜·자원 규칙은 코드로 확정 → 확인 카드 → RPA 실행. 원본 프롬프트 규칙을 테스트로 고정하고, 실제 모델 평가 41문장(구어체·공휴일·프롬프트 주입 포함)에서 찾은 결함을 고쳐 41/41 | Node.js · Bot Framework · OpenAI·Gemini API · Adaptive Cards · Automation Anywhere |
| [**사내 규정 RAG**](https://github.com/yochanpark/policy-rag) | 규정을 조항 단위로 검색해 근거 조항만으로 답하고 출처를 인용, 근거가 없으면 거절. 인용 가능 조항을 스키마 enum으로 제한, "○○ 규정에 따라" 참조를 따라가 다른 규정까지 검색. 평가 37문항 37/37 | Python · Chroma · Gemini API · pytest |
| [**환불·위약금 도우미**](https://github.com/yochanpark/refund-helper) | 헬스장·학원·숙박·예식 등을 취소할 때 공식 기준으로 환불 금액을 계산하는 웹 페이지. 글 읽기는 AI, 계산은 코드로 나누고 상담 글 40건으로 비교 평가 ([써 보기](https://yochanpark.github.io/refund-helper/site/)) | HTML · CSS · JavaScript · Node.js |
| [**사내 자산관리 시스템**](https://github.com/yochanpark/powerapps-asset-management) | 검수 피드백 14장·40건 반영. Power Fx Code128 라벨 PDF, CSV 일괄 업로드, 사업부 위치 기반 조직 권한, Teams 전자결재 | Power Apps · Dataverse · Power Automate |
| [**사내 전자결재 앱**](https://github.com/yochanpark/powerapps-electronic-approval) | 공수 산정부터 구축·운영까지 단독. 결재 상태를 결재선에서 계산해 흐름 무한 트리거 제거, Teams 순차 결재 카드, D-1 리마인드, 승인 카드 중복 원인 추적 | Power Apps · Dataverse · Power Automate · Teams |
| [**iOS 앱 Intune MAM Wrapping**](https://github.com/yochanpark/ios-intune-mam-wrapping) | App Extension 6개를 유지한 채 재서명 → Wrapping → MAM 정책 적용까지 실기기로 실증. 커스텀 앱이 조건부 액세스를 통과 못 하는 구조적 제약 규명 | iOS 코드 서명 · Intune · Entra ID |
| [**Power Pages 주문 접수 포털**](https://github.com/yochanpark/powerpages-order-portal) | 외부 거래처 주문 포털. 채번 규칙을 설정 테이블로 분리, 채번 완료 시점 트리거, managed 솔루션 배포 | Power Pages · Dataverse · Power Automate |
| [**인재통합관리포탈 기능 확장**](https://github.com/yochanpark/powerapps-hr-portal) | 모델 기반 앱에 급여명세서 관리(계약×월, SharePoint 저장·메일 발송), 근로계약서 Word 자동 작성, Web API 자동 채움 웹 리소스 | Model-driven · JavaScript · Power Automate · SharePoint |
| [**Kintone 전자결재 커스터마이징**](https://github.com/yochanpark/kintone-approval-customization) | 결재 완료 후에도 금액이 수정되던 내부통제 결함을 3중 차단(버튼·화면·저장), 결재선 매트릭스를 기안자별 조건부 레코드 권한으로 옮겨 열람 범위 통제 | JavaScript · Kintone API |
| [**UiPath 셀렉터 일괄 수정**](https://github.com/yochanpark/uipath-selector-bulk-update) | `.xaml`의 이스케이프된 셀렉터 저장 구조를 분석해 특정 버튼 셀렉터만 PowerShell 리터럴 매칭으로 일괄 교체, Orchestrator 패키지로 복구·재배포 | UiPath · PowerShell |
| [**ERP 업무 RPA 요건정의**](https://github.com/yochanpark/rpa-process-requirements) | D365 업무 7건을 입력 경로 기준으로 분해. 화면 녹화로 프로세스 복원, 미확정 항목은 요청으로 되돌림 | RPA · Dynamics 365 |

### 학습 기록

업무 밖에서 따로 익힌 것들은 [**dev-study-log**](https://github.com/yochanpark/dev-study-log)에 작은 프로젝트로 모았다 — Node.js + MSSQL 회원관리 웹앱, LLM API 웹 채팅(429·503 재시도), 웹 서버에서 RPA 봇 실행·결과 수신, Puppeteer 브라우저 자동화, Google Apps Script.

---

### 경력

**FUJIFILM Business Innovation Korea** · SD(Solution Developer)팀 · 2025.11 ~ 재직 중
Power Platform · UiPath · Kintone 기반 자동화·플랫폼 개발, 고객사 대응 단독 담당
- 자산관리 Canvas 앱 — KPI 대시보드, 자산 검색·상세, 바코드 출력, 바코드 스캔 기반 재고실사
- 전자결재 시스템 — Power Apps 화면 + Power Automate 순차 결재 라우팅 + Teams Adaptive Card 알림
- 의료기기 제조사 모바일 보안 PoC — Intune MAM 기반 iOS 앱 래핑, Entra 앱 등록·프로비저닝
- 인력 채용·파견사 인재통합관리포탈 — 급여명세서 관리·근로계약서 자동 작성 흐름, JavaScript 웹 리소스 자동 채움
- 디자인사 회원·주문 포털 — Power Pages 단독 구축·운영 이관, 운영 전용 Web API 403을 Liquid 서버 렌더링으로 우회, CSP 장애 복구·보안 점검
- UiPath 자동화 — 수백 개 `.xaml`의 셀렉터를 PowerShell로 일괄 수정 (XML 이스케이프 구조 분석)

**레인보우브레인** · 기술본부 PS팀 선임 · 2024.06 ~ 2025.10
AI Agent 및 RPA 기반 업무 자동화 시스템 설계·개발
- 제약사 — MS Teams와 GPT LLM을 연동한 업무자동화 에이전트, 수작업 보고 시간 **60% 이상 단축**
- 바이오 기업 — 내부 DB와 AWS API를 연동한 전사형 자동화, 정확도 **99%**
- Teams GPT 업무 에이전트 — 근태·자원 예약·법인카드 요청을 규칙형 프롬프트로 RPA 입력 JSON화

**에코아이티** · RPA사업본부 대리 · 2021.06 ~ 2024.01
전사 RPA 과제 개발·컨설팅, BrityRPA 인프라 구축
- 화학 제조사 — 자동화 과제 **200여 개**를 RPA PL로 운영·유지보수, COE 조직 전략 수립·운영 정책 표준화
- 공공기관 3곳 — 시스템 연계 및 성능 최적화

**스타일링단단** · VMD디자인팀 대리 · 2018.09 ~ 2020.06
VMD 디스플레이 디자인 기획, 브랜드 프로모션 컨설팅 — 디자인에서 개발로 전환하기 전 경력

---

### 학력 · 교육

- **자바(JAVA) 스프링 응용SW 개발자 양성과정 (파이썬 활용)** — 한국정보교육원 · 2020.11 ~ 2021.05 · 1,440시간
- **신구대학교 그래픽아츠미디어과** — 학사 · 2019.02 졸업

---

### 기술

| 구분 | 내용 |
|---|---|
| Power Platform | Power Apps (Canvas · Model-driven · Power Fx), Power Automate, Power Pages, Dataverse (Web API) |
| Microsoft 365 · 보안 | Entra ID 앱 등록·권한, Intune MAM, 조건부 액세스, SharePoint, Teams (Adaptive Cards) |
| 모바일 | iOS 코드 서명, App ID·프로비저닝 프로파일, Intune App Wrapping |
| AI · 자동화 | GPT API, Gemini API, Teams AI Agent, RAG(Chroma), LLM 평가 세트, UiPath, Automation Anywhere, BrityRPA |
| 개발 · 데이터 | PowerShell, JavaScript, Node.js (Express), Python, MySQL, MSSQL, `pac` CLI |
| 협업 플랫폼 | Kintone, Dynamics 365 |
