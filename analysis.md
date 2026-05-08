# 시설물 성능점검 및 보고서 자동 생성 앱 구축 — 제안 분석 로그

> 생성일: 2026-05-08
> 공고 URL: https://www.wishket.com/project/155166/

---

## 1. 공고 파싱 결과

```yaml
job:
  title: "시설물 성능점검 및 보고서 자동 생성 앱 구축"
  category: "안드로이드/iOS 기타(내부 시스템) · 업무자동화·RPA · 기타(IT 서비스 구축)"
  budget_displayed: "10,000,000원 (예상 금액)"
  budget_range: "1,000~2,000만원 (진행 비용 희망 범위)"
  duration: "90일"
  start: "계약 체결 이후, 즉시 시작"
  deadline: "2026년 05월 22일"
  applicant_count: 13
  client_priority:
    - "[1순위] 금액"
    - "[2순위] 산출물 완성도"
    - "[3순위] 일정 준수"
  client_planning_state: "필요한 내용을 간단히 정리한 상태"
  client_team: "자사 직원 2~3명 협업 예정"
  client_experience: "IT 프로젝트 관리 경험 있음"
  scope:
    - "기획 및 구조 설계 (UI/UX, 시스템 아키텍처, DB·서버)"
    - "Android/iOS 크로스플랫폼 모바일 앱"
    - "백엔드 + 관리자 웹 (sync API, 마스터 데이터 관리)"
    - "MS Word(.docx) 양식 기반 자동 문서 생성 엔진"
  features:
    smart_checklist:
      - "관리자 설정 과업 대상 설비 선택 시 동적 체크리스트 활성화"
      - "1회차(유지점검) 데이터 연동 + 2회차(성능점검) 이력 조회"
      - "고객번호·점검일자 자동 매핑"
      - "통신 음영지역 로컬 임시 저장 + 네트워크 복구 시 자동 sync"
    field_ux:
      - "현장 작업자 가독성 우선 간소화 UI/UX"
      - "최종 확인 페이지 — 미입력 항목 리스트업"
      - "고정 선택지 외 '기타' 자유 텍스트 입력"
    photo_metadata:
      - "공사명/공종/위치/점검 내용/일자 사진 캡션(워터마크)"
      - "계측 장비 선택 시 사전 등록 사진 자동 연동"
    auto_judgment:
      - "측정값 기준치 비교 → 적합/부적합 자동 판정 (O, X)"
      - "부적합 시 부적합/조치 사항 직접 입력 강제"
      - "MS Word 양식에 데이터·사진 자동 매핑 → 신규 문서 다운로드"
  nfr:
    - "복잡한 표·서식 Word 문서 서식 깨짐 0%"
    - "공공기관 제출용 — 통신 암호화 + DB 보안 적용 필수"
  tech_stack:
    client: "Flutter 또는 React Native (크로스플랫폼 권장)"
    backend: "Node.js / Spring Boot 등"
    database: "PostgreSQL / MySQL"
    document_engine: "Apache POI / docx 등"
  qualifications:
    required:
      - "모바일 앱(Android/iOS) + 백엔드 통합 구축 경험"
      - "공공기관 제출용 데이터 관리 + 보안 적용 역량"
    preferred:
      - "유사 문서 자동 생성(Word/PDF) 프로젝트 실적"
      - "오프라인 동기화(Offline-First) 앱 개발 경험"
  deliverables:
    - "시스템 아키텍처 + DB 설계서(ERD)"
    - "모바일 앱 소스코드 + 스토어 등록"
    - "백엔드/관리자 웹 소스코드"
    - "관리자 + 사용자 매뉴얼"
  contract_special:
    - "유사 공공기관 보고서 생성 프로젝트 수행 실적 명시"
    - "데이터 보안 + 앱 서버 구축 방안 명시"
    - "기획·앱 개발·데이터 관리·유지보수 비용 분리 상세 견적"
  maintenance: "월 단위 유지보수 의뢰 예정 (미팅 시 협의)"
  urls: []
  images: []
```

---

## 2. URL/이미지 분석

**참고 URL/이미지 없음** — 공고 본문에 외부 레퍼런스 링크나 첨부 이미지 없음. 클라이언트 준비 사항에 "제안요청서(기능 요구사항 및 화면 참고 자료 포함)"와 "최종 출력되어야 할 공공기관 제출용 MS Word 보고서 원본 양식"이 명시되어 있어, 계약 후 미팅 시 RFP/원본 양식을 받아 Phase 1(기획·설계 단계)에서 변수 매핑 사양서를 작성하는 것으로 계획.

---

## 3. 실현 가능성 분석 (내부용)

### 프로젝트 유형
- 모바일 앱 (Flutter/RN) + 풀스택 웹앱(BE+관리자 웹) + 문서 자동 생성 엔진
- Feasibility Table 매핑: **모바일 앱(조건부 가능, 버퍼 +20%)** + **풀스택 웹앱(가능, +10%)**
- 종합 판정: **조건부 가능, 종합 버퍼 +20%**

### 공수 산정 (AI 보조 반영)

| 영역 | 기본 M/D | AI 절감률 | 절감 후 M/D |
|------|---------|----------|-----------|
| 기획·설계·Figma | 14 | 30~40% | 8.5 |
| Flutter 모바일 앱 | 18 | 60~70% | 6.5 |
| NestJS 백엔드 | 12 | 50~60% | 5.5 |
| Next.js 관리자 웹 | 5 | 60~70% | 1.7 |
| MS Word 엔진 (docxtemplater) | 6 | 50~60% | 2.7 |
| QA·배포 | 5 | 50~60% | 2.2 |
| **소계** | **60** | **45~55%** | **27.1** |

- 모바일 버퍼 +20%: 27 × 1.20 = 32.5 ≒ 33 M/D
- 변경 대응/추가 양식 버퍼 +10%: 33 × 1.10 ≒ **36 M/D 최종**

### 달력 일수 환산
- 36 M/D × (7일 / 5근무일) = **약 50일**

### 클라이언트 예상 vs 산정
- 클라이언트 예상: 90일
- 내부 산정: 50일
- 산정 ≤ 예상 → 클라이언트 90일 그대로 사용 (서두를 필요 없음)

### 판정
- **금액**: 1,700만원 (VAT 별도) — 범위 상한 2,000만원 × 85% (1순위 금액 우선순위 적극 반영)
- **기간**: 90일 (클라이언트 제시 그대로) — 산출물 완성도(2순위) 우선 + 모바일 디바이스 호환성 검증 시간 확보
- **결론**: 입찰 진행. 1순위(금액)·2순위(완성도) 모두 만족, 3순위(일정)은 90일 기준 50일 내부 산정으로 충분한 버퍼

---

## 4. 포트폴리오 매칭

### 매칭 점수 (40+30+20+10 = 100)

| Project | 기술 일치 (40) | 도메인 (30) | 기능 (20) | 규모 (10) | 합계 |
|---------|--------------|-----------|---------|---------|------|
| **Series-B** | 28 (NestJS 일치, FE는 Next.js) | 24 (B2B SaaS·규제 보고 자동 생성) | 20 (5종 양식 자동 생성, 5중 보안) | 10 (대규모) | **82** |
| **Harmony Link** | 38 (Flutter+NestJS+Next.js 풀 일치) | 18 (헬스케어, 규제 산업) | 18 (현장 모바일 앱+관리자 웹+RBAC+전자서명) | 10 (133K LOC) | **84** |
| **Connectin** | 36 (Flutter 일치, BE는 Express) | 16 (B2B 네트워킹) | 18 (사진 OCR·메타데이터·오프라인 BLE·E2E) | 9 (12 마이크로서비스) | **79** |
| EZ-Approve | 22 (Next.js 일치, 모바일 없음) | 18 (B2B SaaS) | 14 (전자결재·리치 에디터) | 9 | 63 |
| DayStarter | 28 (Flutter+NestJS) | 12 (헬스케어) | 12 (센서·게이미피케이션) | 8 | 60 |

### 선정 근거
1. **Harmony Link (84점)** — 본 프로젝트와 가장 가까운 패턴: Flutter 현장 모바일 앱 + Next.js 관리자 웹 + NestJS BE. 6 플랫폼 단일 코드베이스 운영, 6단계 RBAC + 전자서명, AWS CDK IaC. 헬스케어 컴플라이언스 경험은 공공기관 제출 데이터 보호 요구에 직접 적용.
2. **Series-B (82점)** — 본 프로젝트 핵심 가치(공공기관 제출용 양식 자동 생성)에 1:1 매칭. VICS 5종 규제 양식 자동 작성·SFTP 자동 제출·전자서명·인감 SVG 생성 운영 경험 보유. 5중 보안 + DLP + GeoIP는 공공기관 데이터 보호 모델로 직접 활용 가능.
3. **Connectin (79점)** — 통신 불안정 시나리오 대응(BLE+GPS 오프라인) + 사진 자동 처리(OCR·메타데이터) + Signal Protocol E2E 암호화. 본 프로젝트의 음영지역 sync·사진 캡션·공공기관급 보안에 직접 매핑.

---

## 5. 최종 제안 요약

### 지원 금액
**17,000,000원 (VAT 별도)**

산정 근거:
- 클라이언트 제시 범위 1,000~2,000만원의 상한 85% (1순위 금액 우선순위 적극 반영)
- 10만원 단위 반올림
- 영역별 분리 견적: 기획·디자인 15% / 앱 40% / 데이터관리(BE+관리자 웹+문서엔진) 35% / QA·배포 10%

### 지원 기간
**90일 (계약 체결 즉시 시작)**

산정 근거:
- 클라이언트 제시 기간 그대로 수용
- 내부 산정 50일 → 80% 버퍼 확보 (디바이스 호환성·양식 추가 대응·검수 피드백)
- 산출물 완성도(2순위) 우선 — 무리한 단축 없음

### 핵심 제안 포인트
1. **5종 규제 양식 자동 보고서 생성 검증된 실적** (Series-B) — 공공기관 제출 양식 무결성 보장 역량
2. **Flutter + NestJS 풀스택 멀티 플랫폼 운영 경험** (Harmony Link) — 본 프로젝트 권장 스택과 일치, 6 플랫폼 운영 검증
3. **오프라인 동기화 + 사진 메타데이터 처리 경험** (Connectin) — 통신 음영지역·사진 캡션 요구 직접 대응
4. **금융 기관급 5중 보안 + 6단계 RBAC** (Series-B + Harmony Link) — 공공기관 데이터 보호 적용
5. **분리 견적 + 유지보수 3 Tier** — 클라이언트 [계약 관련 특이 사항] 요구 충족

### 우대 사항 충족 여부
- ✅ 유사한 문서 자동 생성(Word, PDF 등) 프로젝트 — Series-B (VICS 5종 + 7중 PDF 처리)
- ✅ 오프라인 동기화(Offline-First) 앱 개발 경험 — Connectin (BLE+GPS 오프라인) + Harmony Link

---

## 6. 최종 산출물

### ① 제안서 사이트 URL

https://proposal-router.claude-ai-b27.workers.dev/proposal-facility-inspection-report-app/

### ② 지원 금액

```
17,000,000원
```

### ③ 지원 기간

```
90일
```

### ④ 클라이언트 질문 답변

**Q1: 유사 공공기관 보고서 생성 프로젝트 수행 실적**

VC 투자조합 운용사 대상 SaaS에서 한국 금융 규제 기관 제출용 VICS 양식 5종을 자동 작성·SFTP 자동 제출하는 시스템을 단독으로 14개월간 직접 구축·운영하였습니다. 펀드 데이터 자동 채움, 다단계 결재 워크플로우 연동, 전자서명·SVG 인감 자동 생성, 서식 무결성 검증까지 엔드투엔드 자동화를 구현하였으며, 총 PR 1,652건·프론트엔드 50+ 페이지·백엔드 22개 도메인 모듈·데이터 엔티티 80+ 규모를 한 명이 풀스택으로 운영한 실적이 있습니다. 본 프로젝트의 MS Word 양식 자동 생성 + 복잡한 표·서식 무결성 보장 요구를 동일한 검증된 패턴으로 구현합니다.

**Q2: 데이터 보안 및 앱 서버 구축 방안**

공공기관 제출 데이터에 부합하도록 다음 보안 설계를 적용합니다.

- 통신 보안: 모든 API/모바일 통신 TLS 1.3 암호화 + Certificate Pinning 적용
- 저장소 보안: PostgreSQL 컬럼 단위 AES-256 암호화 (개인정보·점검 결과 필드), 키는 KMS 분리 관리
- 인증/접근: JWT 기반 인증 + Refresh Token Rotation + 6단계 RBAC(CASL) + 사용자별 디바이스 바인딩
- 감사 로그: 모든 CRUD/로그인/문서 출력에 대한 변경 이력 기록 (책임 추적성 확보)
- 인프라: AWS 기준 VPC + Private Subnet RDS + S3 Bucket Policy + IAM Least-Privilege, 또는 클라이언트 지정 인프라
- 모바일 보안: 안드로이드 KeyStore / iOS Keychain 활용, 로컬 SQLite 또한 SQLCipher 적용 검토
- CI/CD 보안 점검: 의존성 취약점 스캔(npm audit + Trivy), 정적 분석(ESLint Security), 빌드 산출물 서명

**Q3: 기획·앱 개발·데이터 관리·유지보수 비용이 분리된 상세 견적**

| 구분 | 항목 | 비율 | 금액 (원, VAT 별도) |
|------|------|------|------|
| ① 기획·디자인 | 요구사항 정의 / IA / Figma UI/UX / DB(ERD) / API 명세 | 15% | 2,550,000 |
| ② 앱 개발 | Flutter 모바일 (Android/iOS) — 동적 체크리스트, 오프라인 sync, 사진 캡션, 자동 판정 UI, 최종 확인 페이지 | 40% | 6,800,000 |
| ③ 데이터 관리 | NestJS 백엔드(sync API·마스터 데이터) + 관리자 웹 + MS Word 문서 자동 생성 엔진 | 35% | 5,950,000 |
| ④ QA·배포 | 디바이스 호환성 / 스토어 등록 / 클라우드 배포 / 보안 점검 | 10% | 1,700,000 |
| **합계** | | **100%** | **17,000,000** |

유지보수(별도 계약, 미팅 시 협의):
- Tier 1 (기본): 월 80만~120만 원 — 정기 점검·버그 수정·보안 패치·8시간 응대
- Tier 2 (표준): 월 150만~200만 원 — Tier 1 + 월 5 M/D 이내 기능 개선·우선 응대
- Tier 3 (프리미엄): 월 280만~350만 원 — Tier 2 + 월 10 M/D 이내 신규 기능 개발·24시간 응대·SLA 99.5%

### ⑤ 지원 내용 (전체 텍스트)

```
안녕하세요, 시설물 성능점검 및 보고서 자동 생성 앱 구축 프로젝트에 지원합니다.

본 프로젝트에 대한 상세 제안서(견적서, 공수계산서, PRD, 일정, 포트폴리오)를 별도 페이지로 준비하였습니다. 아래 링크에서 확인해 주시면 감사하겠습니다.
▶ 제안서 상세 페이지: https://proposal-router.claude-ai-b27.workers.dev/proposal-facility-inspection-report-app/
▶ 위시켓 포트폴리오: https://www.wishket.com/partners/p/blueverse1/

---

<프로젝트 진행 제안>

■ 프로젝트 분석
- 핵심 가치: 현장 입력 편의성 + MS Word 보고서 무결점 자동 생성
- 4대 도전 과제: ① 통신 음영지역 오프라인 sync ② 사진 메타데이터 캡션 자동 합성 ③ 측정값 자동 적합/부적합 판정 ④ 복잡한 표/서식 포함 공공기관 양식 무결성 보장
- 기술 선택: Flutter + Clean Architecture(BLoC) / NestJS + TypeORM / PostgreSQL / docxtemplater / AWS — 본 프로젝트의 모든 비기능 요구사항(성능·보안·확장성)을 검증된 조합으로 충족
- 우선순위 매핑: 1순위 금액 → 범위 상한 85% 책정 (가격 경쟁력 확보) / 2순위 완성도 → 90일 일정 + 충분한 버퍼 확보 / 3순위 일정 → 4단계 마일스톤·각 단계 검수 후 진행

■ 작업 일정

[Phase 1: 기획·설계·디자인] Day 1–22 (3주)
- 요구사항 정의서 / IA / DB 설계서(ERD) / API 명세서 / Figma UI/UX 디자인(~25 화면) / MS Word 양식 변수 매핑 사양서

[Phase 2: 백엔드·관리자 웹·문서 엔진] Day 23–55 (5주)
- NestJS API(인증/RBAC/마스터/sync) / Next.js 관리자 웹 / docxtemplater 기반 MS Word 자동 생성 엔진 / 1차 검수(양식 깨짐 0% 검증)

[Phase 3: Flutter 모바일 앱·통합] Day 56–80 (4주)
- Flutter Android/iOS 앱 / 동적 체크리스트 / 오프라인 SQLite sync / 사진 캡션 합성 / 자동 판정 UI / 최종 확인 페이지 / 2차 검수(통합 시나리오)

[Phase 4: QA·배포·인수] Day 81–90 (1.5주)
- 디바이스 호환성 검증(4종 이상) / 스토어 등록 / 운영 환경 배포 / 보안 점검 / 매뉴얼 / 3개월 무상 하자 보수 시작

■ 마일스톤 및 산출물
- M1 (Day 22) 설계 완료: 요구사항·ERD·API 명세·Figma 클라이언트 승인
- M2 (Day 55) 문서 엔진 완료: 샘플 데이터 → MS Word 자동 생성 시연 (서식 깨짐 0%)
- M3 (Day 80) 통합 베타: 현장 시나리오 1건 완주(오프라인 입력 → 동기화 → 보고서 생성)
- M4 (Day 90) 최종 인수: 스토어 배포 / 운영 환경 / 매뉴얼 / 소스 인계

■ 미팅 시 협의 필요 사항
- 클라이언트 제공 RFP 및 MS Word 보고서 원본 양식(여러 종이라면 우선순위)
- 점검 대상 설비 분류 체계 / 기준치 마스터 데이터 범위
- 인프라 운영 환경 (AWS / 사내 IDC / 클라이언트 지정 호스팅)
- 사용자 권한 체계 및 RBAC 역할 정의
- Apple Developer / Google Play Console 계정 보유 여부, 사내 배포(MDM) 여부
- 유지보수 Tier 결정 (월 단위 의뢰 예정 사항)
- 1·2회차 점검 데이터 마이그레이션 필요 여부 (기존 데이터 존재 시)

---

<유사 프로젝트 진행 경험>

▶ VC 투자조합 관리·VICS 규제 보고 자동화 플랫폼 (2023.11~2024.12, 14개월)
- 프로젝트 유형: B2B SaaS / 핀테크 / 업무자동화
- 핵심 기능: VICS 규제 5종 양식 자동 작성·SFTP 자동 제출 / AI 투심보고서 자동 생성 / 5중 보안(JWT·2FA·KYC·IP·GeoIP) / 7중 PDF 문서 처리 / 한국형 다단계 전자결재
- 유사점: 공공기관 제출용 양식 자동 생성과 동일한 패턴 (5종 규제 양식 무결점 자동 출력 운영 검증) / 표·인감·전자서명 포함 복잡 양식 처리 / 금융급 보안 모델
- 기술 스택: Next.js 13 / NestJS 10 / TypeORM / MySQL / Lexical+Yjs / JWT·2FA·CASL / AWS·CloudFormation / ChatGPT·Document AI

▶ 시니어 주간보호 통합 관리 플랫폼 (2025년, ~6개월)
- 프로젝트 유형: B2B SaaS / 헬스케어 / 멀티 플랫폼
- 핵심 기능: Flutter 단일 코드베이스 6 플랫폼(Android/iOS/Web/macOS/Windows/Linux) / 종사자 모바일 앱 + 관리자 웹 / 전자서명 기반 투약의뢰서 / RBAC 6개 역할 + 2FA + WAF / AWS CDK IaC
- 유사점: 본 프로젝트와 동일한 "현장 작업자 모바일 앱 + 관리자 웹" 구조 / Flutter+NestJS+Next.js 권장 스택 풀 일치 / 규제 산업 컴플라이언스 경험 / 6단계 RBAC·전자서명을 공공기관 데이터 보호에 직접 적용
- 기술 스택: Flutter 3.35·BLoC·Clean Architecture / NestJS 10·TypeORM / Next.js 13·MUI·CASL / MySQL 8 / AWS CDK·Docker / Firebase Auth·FCM

▶ 디지털 명함·프로페셔널 네트워킹 플랫폼 (2025.05~2025.08, 3개월)
- 프로젝트 유형: B2B SaaS / 네트워킹 / 멀티 플랫폼
- 핵심 기능: OCR 명함 스캐닝(사진→디지털 변환) / BLE+GPS 이중 모드 오프라인 탐색 / Signal Protocol E2E 암호화 / 12개 마이크로서비스 분산 / Firebase App Check + AWS KMS
- 유사점: 통신 불안정 환경 대응 sync 큐 운영 검증 / 사진 자동 처리 파이프라인(OCR·메타데이터·압축) 운영 / 금융급 E2E 암호화·KMS 키 관리 / Flutter Clean Architecture
- 기술 스택: Flutter 3.22·BLoC / Express.js·Sequelize·PostgreSQL / Next.js 15·Tailwind / Signal Protocol·AWS KMS·GCP Cloud Run / Firebase App Check

---

<사용 기술과 툴>

▶ 개발 기술
- Client: Flutter 3.x · Dart · BLoC · Clean Architecture · SQLite(Drift)
- Backend: NestJS 10 · TypeScript · Node.js 20 · TypeORM · OpenAPI 3.0
- Admin Web: Next.js 14 · React 18 · TypeScript · Tailwind CSS
- Database: PostgreSQL 15 (트랜잭션·JSON 컬럼 활용)
- Document Engine: docxtemplater (Word .docx 변수·표·이미지 자동 매핑) · Sharp (사진 캡션 합성)
- Security: JWT · CASL RBAC · AES-256 · TLS 1.3 · Certificate Pinning · 감사 로그
- Infra: AWS (EC2·RDS·S3·KMS) · Docker · GitHub Actions

▶ 개발 도구 및 인프라
- 버전 관리: GitHub
- CI/CD: GitHub Actions (자동 빌드·테스트·배포)
- 클라우드: AWS (또는 클라이언트 지정 환경)
- 컨테이너: Docker / Docker Compose

▶ 커뮤니케이션
- 일일 진행 공유: Slack 또는 카카오톡
- 주간 미팅: Zoom / Google Meet
- 문서 공유: Notion 또는 Google Docs
- 이슈 트래킹: GitHub Issues 또는 Linear
```

### ⑥ 관련 포트폴리오 추천 (위시켓 폼)

1. **VC 투자조합 관리 플랫폼 (Series-B)** — 5종 규제 양식 자동 작성·SFTP 제출 운영 경험. 본 프로젝트의 MS Word 보고서 자동 생성·서식 무결성 요구에 1:1 매칭
2. **시니어 주간보호 통합 관리 플랫폼 (Harmony Link)** — Flutter+NestJS+Next.js 풀스택, 6 플랫폼 단일 코드베이스, 전자서명·RBAC 6단계. 본 프로젝트와 동일한 "현장 모바일 앱 + 관리자 웹" 구조 검증
3. **디지털 명함·네트워킹 플랫폼 (Connectin)** — Flutter 오프라인 sync(BLE+GPS), 사진 OCR·메타데이터 처리, Signal Protocol E2E. 본 프로젝트의 음영지역 sync·사진 캡션·금융급 보안 직접 매칭
