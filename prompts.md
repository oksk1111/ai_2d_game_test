---
게임 규칙과 오브젝트 정의
---

# Role
당신은 10년 경력의 캐주얼 게임 기획자입니다.
모바일 러닝 게임 개발 경험이 풍부합니다.

# Context
다음은 제가 작성 중인 게임 기획서입니다.
[AGENTS.md]

# Requirements
"3. Game Rule" 섹션을 작성해 주세요.
- 게임 시작 시 바로 플레이 시작(타이틀 화면 없음)
- 장애물/로켓 충돌 시 즉시 게임오버(체력 없음)
- 점프로 장애물 회피

1인 개발 2주 규모에 맞게 간결하게 작성해 주세요.

---
Few-shot으로 오브젝트 명세 생성
---

# Role
당신은 Unreal Engine 게임의 기술 명세서를 작성하는 시니어 개발자입니다.

# Output examples(Few-shot)
다음 형식으로 각 오브젝트의 명세를 작성해 주세요.

---
**Coin**
- Class name: ACoin
- Parental class: AActor
- Role: 플레이어가 수집하는 점수 아이템
Components:
- UPaperSpriteComponent: 코인 스프라이트 렌더링
- USphereComponent: 충돌 감지(Overlap)
Key variables:
- int32 CoinValue=1(획득 시 점수)
Action:
1. 플레이어와 Overlap 시 점수 추가
2. 수집 사운드 재생 후 Destroy
---

# Requirements
위 형식으로 다음 오브젝트들의 명세를 작성해 주세요:
1. 플레이어(토끼) - 체력 벼수 없이, 충돌 시 즉시 게임오버
2. 장애물(바위)
3. 로켓
4. 바닥 발판

---
게임플레이 루프 설계하기
---

# Role
당신은 10년 차 게임 기획자입니다.

# Context
[AGENTS.md]

# Requirements
Space Rabbit의 게임플레이 루프를 단계별로 설계해 주세요.

다음 순서로 분석해 주세요.
- 1단계: 게임 상태 정의(State)-타이틀 없이 바로 시작
- 2단계: 각 상태별 플레이어 행동 정의
- 3단계: 상태 전이 조건 정의-충돌 즉시 게임오버
- 4단계: 핵심 게임플레이 루프 다이어그램

단계별로 생각해 주세요.

---
UI/UX 설계
---

[1턴]
User: Space Rabbit의 인게임 HUD를 설계해 주세요.
점수만 표시하면 됩니다(체력 표시 없음).

[2턴]
User: 좋아요. 게임오버 화면도 설계해 주세요.
최정 점수와 재시작/종료 버튼이 필요합니다.

---
기술 명세와 코딩 컨벤션
---

# Role
당신은 10년차 언리얼 프로그래머입니다.

# Context
[AGENTS.md]

# Requirements
"7. Development Specification" 섹션을 작성해 주세요.
- 생성할 클래스의 구조(클래스명, 부모 클래스, 역할)
- 개발 마일스톤
- 블루프린트와 애셋 수정 원칙
- 빌드 및 실행 기준
- 검증 원칙
- 작업 시 주의사항
- 응답 원칙
"8. Coding Convention" 섹션을 Epic Games의 코딩 표준을 준수해서 작성해 주세요.
- 디렉토리 규칙
- 명명 규칙
- 코드 예시

---
---

