# 도메인 모델 요약

- **담당:** 개발 총괄.
- **이 문서에 두는 것:** 앱·웹·백엔드가 API로 주고받는 상태 값(enum)만 모아 둔 표입니다. 파트끼리 같은 값을 쓰기 위한 약속입니다(12/3 줄임).
- **다른 내용은 아래에 있습니다.**
  - 개념·규칙·화면에서 부르는 이름: [GLOSSARY.md](GLOSSARY.md)
  - 개인정보 규칙(보관·삭제·동의·열람): [PRIVACY_RULES.md](PRIVACY_RULES.md)
  - 표·관계와 가칭 표·칸 이름: liaison-back `docs/erd/`(DBML, 가칭은 `NAMES.md`). 그림은 개발 서버 `/docs/`에서 봅니다.
  - 서버 구현(패키지, 학원 격리, 시간): liaison-back `docs/BACKEND.md`
- 개발 서버에 API 문서가 생기면 이 표의 값도 그 문서가 기준이 됩니다. 다르면 용어집을 따릅니다.

## 상태 값

| 대상 | enum | 값 |
|---|---|---|
| 역할 | `MembershipRole` | `DIRECTOR`, `TEACHER`, `STUDENT`, `GUARDIAN` (소속당 여러 개) |
| 소속 상태 | `MembershipStatus` | `INVITED` → `PENDING_APPROVAL` → `ACTIVE` / `SUSPENDED`(정지 세 경우는 용어집 '소속 상태', 사유는 따로 남김) / `ENDED` |
| 종료 사유 | `MembershipEndReason` | `CONSENT_WITHDRAWN`, `LEFT`, `ACADEMY_TERMINATED`(파일럿을 그만 쓰는 학원 포함), `RECONSENT_EXPIRED`(재동의 기한 지남: 14세 도달·동의서 변경·14세 미만 학생의 보호자 서면 동의 다시 받기), `UNDER_14`(정정으로 만 14세 미만: 스위치가 꺼져 있으면 바로, 켜져 있으면 14일 안에 법정대리인 동의가 없을 때) |
| 숙제 형태 | `HomeworkKind` | `TEXTBOOK`, `FREE` |
| 수행 기록 값 | `PerformanceResult` | `COMPLETE`, `PARTIAL`, `INCOMPLETE`, `EXEMPT` |
| 수행 기록 상태 | `RecordState` | `PROPOSED`(시스템이 미리 채움), `CONFIRMED`(선생님 확정). "미기록" = 확정되지 않음 |
| 제출(API용) | `SubmissionStatus` | `NOT_SUBMITTED`, `SUBMITTED` |
| 동의 종류 | `ConsentType` | `REQUIRED`, `GUARDIAN_VIEW`, `EXAM_SCORE`, `GUARDIAN_CONSENT` |
| 동의 방식 / 입력 주체 | `ConsentMethod` / `ConsentActor` | `ELECTRONIC`, `WRITTEN` / `SELF`, `DIRECTOR`, `OPERATOR` |
| 승인 요청 종류 / 상태 | `AuthApprovalReason` / `AuthApprovalStatus` | `NEW_DEVICE`, `RECOVERY`, `UNLOCK` / `PENDING`, `APPROVED`, `REJECTED`, `EXPIRED` |
| 본인 확인 방법 | `VerificationMethod` | `RECORD_CHECK`, `PHONE`, `IN_PERSON`. 사용처별 허용 목록을 서버에서 검사: 새 기기·복구·잠금 해제·학생 승인은 `PHONE`·`IN_PERSON`만, 보호자 연결(v1.3)은 셋 다 |
| 개인정보 요청 기록 상태 | `privacy_requests.status`(가칭) | `PENDING`, `COMPLETED`, `REJECTED`, `CANCELED`. 원장 계정 삭제 요청(`ACCOUNT_DELETION`)에는 `REJECTED`가 없습니다(liaison-back `docs/erd/NAMES.md`, 1.0.32 설계 때 확정) |
| 학생과의 관계 | `GuardianRelation` | `FATHER`, `MOTHER`, `GRANDPARENT`, `LEGAL_GUARDIAN`, `OTHER` |
| 과목 | `Subject` | `KOREAN`, `ENGLISH`, `MATH`, `SCIENCE`, `SOCIAL`, `ETC` (교재·담당 배정·숙제에 씀, 같은 과목 열람의 기준) |
| 교재 공개 범위 / 검수 상태 | `TextbookVisibility` / `TextbookReviewStatus` | `ACADEMY`, `PUBLIC` / `PENDING`, `APPROVED`, `REJECTED` (1.0.7 설계 때 확정) |
| 학원 종류 | `OrganizationType` | `ACADEMY`, `TUTOR` |
| 요금제 | `Plan` | `BASIC`, `PREMIUM`(유료 2단계, 11/19. 무료 요금제는 없음) |
| 알림 채널 | `NotificationChannel` | `DEFAULT`, `SILENT`(iOS passive, Android 중요도 낮음) |
| 알림 종류 | `NotificationType` | 1.0.8 설계 때 확정(종류마다 고정 문구) |
