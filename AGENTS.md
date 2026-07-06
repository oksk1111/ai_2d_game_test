# Project name: Space Rabbit

## 1. Overall of Project
- game name: Space Rabbit
- genre: 2d 횡스크롤 무한 러닝 게임
- engine: Unreal Engine(Paper2D)
- language: C++(Bluepring 최소화)
- range of development: 1인 개발, 2주 프로토타입
- target platform: PC

## 2. Cirical concept
### Summary
"우주복을 입은 귀여운 토끼가 끝없이 펼쳐진 우주 정거장을 달리며 장애물을 피하고 코인을 모으는 중독성 있는 러닝 게임"

### Key fun elements
1. 긴장감 있는 회피 액션 - 점프 타이밍의 쾌감
2. 수집의 재미 - 코인 획득 시 시간 피드백
3. 원터치 조작 - 간단하지만 타이밍이 중요

### Reference
- 쿠키런: 무한 러닝 + 수집 시스템
- 플래피 버드: 단순하지만 중독성 있는 조작

## 3. Game Rule
### 기본 규칙
- 게임 실행 시 타이틀 화면 없이 즉시 플레이 시작
- 플레이어 캐릭터는 자동 전진, 입력은 점프 1종만 사용
- 점프 타이밍으로 장애물과 위험 구간을 회피
- 코인은 지나가며 획득 가능하며, 미획득 시 별도 페널티 없음
- 난이도는 시간 경과에 따라 이동 속도만 소폭 증가 (프로토타입 2~3단계)

### 게임오버 조건
- 장애물 충돌 시 즉시 게임오버
- 로켓 충돌 시 즉시 게임오버
- 체력, 실드, 무적, 부활 시스템 없음
- 충돌 순간 캐릭터 동작 정지 후 결과 화면으로 전환

### 점수 시스템
- 생존 점수: 생존 시간 1초당 +10점
- 코인 점수: 코인 1개당 +100점
- 총점 계산식: 총점 = 생존 점수 + 코인 점수
- 최고 점수 1개를 로컬에 저장하여 갱신
- 결과 화면에 이번 점수, 최고 점수, 획득 코인 수 표시

### 게임 흐름
1. 게임 실행
2. 타이틀 없이 즉시 런 시작
3. 점프로 장애물 회피 및 코인 수집
4. 충돌 발생 시 즉시 게임오버
5. 결과 화면 표시 후 재시작 입력 시 즉시 새 런 시작

## 4. Object Specification

---
**Player Rabbit**
- Class name: ARunnerRabbitCharacter
- Parental class: APaperCharacter
- Role: 자동 전진하며 점프로 장애물을 회피하는 플레이어 캐릭터
Components:
- UCapsuleComponent: 플레이어 본체 충돌 처리
- UPaperFlipbookComponent: 달리기/점프/사망 애니메이션 렌더링
- USpringArmComponent: 횡스크롤 카메라 거리 유지
- UCameraComponent: 사이드뷰 카메라
Key variables:
- float RunSpeed = 600.0f (자동 전진 속도)
- float JumpImpulse = 420.0f (점프 강도)
- bool bIsDead = false (사망 상태)
- 체력 변수 없음
Action:
1. BeginPlay에서 자동 전진 시작
2. 점프 입력 시 캐릭터 점프 수행 (공중 중복 점프 금지)
3. 장애물/로켓과 충돌 시 즉시 사망 처리 및 게임오버 이벤트 호출
4. 사망 시 이동/입력 정지 후 결과 화면 전환
---

---
**Rock Obstacle**
- Class name: ARockObstacle
- Parental class: AActor
- Role: 지상 구간에서 점프로 회피해야 하는 기본 장애물
Components:
- UPaperSpriteComponent: 바위 스프라이트 렌더링
- UBoxComponent: 충돌 감지 (Overlap/Hit)
Key variables:
- bool bInstantGameOver = true (충돌 시 즉시 게임오버)
- float DespawnX = -1200.0f (화면 밖 제거 기준)
Action:
1. 스포너가 일정 간격으로 바위 생성
2. 좌측으로 이동하며 플레이어 접근
3. 플레이어와 충돌 시 즉시 게임오버 트리거
4. 화면 밖 이탈 시 Destroy 또는 오브젝트 풀 반환
---

---
**Rocket**
- Class name: ARocketHazard
- Parental class: AActor
- Role: 빠르게 접근해 회피 타이밍을 압박하는 고위험 장애물
Components:
- UPaperFlipbookComponent: 로켓 비행 애니메이션
- UBoxComponent: 충돌 감지
- UProjectileMovementComponent: 직선 비행 이동 처리
Key variables:
- float RocketSpeed = 900.0f (로켓 이동 속도)
- float LifeTime = 5.0f (자동 제거 시간)
- bool bInstantGameOver = true (충돌 시 즉시 게임오버)
Action:
1. 화면 우측 발사 지점에서 주기적으로 스폰
2. 고속 직선 이동으로 플레이어 접근
3. 플레이어 충돌 시 즉시 게임오버 트리거
4. 수명 만료 또는 화면 밖 이탈 시 제거
---

---
**Ground Platform**
- Class name: AGroundPlatform
- Parental class: AActor
- Role: 플레이어가 달리고 점프할 수 있는 지면 제공
Components:
- UPaperSpriteComponent: 바닥 비주얼 렌더링
- UBoxComponent: 보행 가능 충돌 표면
Key variables:
- float SegmentLength = 1024.0f (발판 1개 길이)
- bool bUseLoopRecycle = true (무한 러닝용 재배치)
Action:
1. 플레이어의 지면 판정과 이동 기반 제공
2. 세그먼트 방식으로 연속 배치해 무한 스테이지 구성
3. 화면 밖 이탈 발판을 전방으로 재배치해 반복 사용
4. 필요 시 발판 간 간격으로 점프 위험 구간 구성
---

## 5. Gameplay Loop Design

### 1단계: 게임 상태 정의(State)
- `Init`: 맵/오브젝트 초기화 상태 (타이틀 화면 없이 즉시 진행)
- `Run`: 실제 플레이 상태 (자동 전진 + 점프 회피)
- `GameOver`: 충돌 직후 사망 확정 상태
- `Result`: 점수 표시 및 재시작 대기 상태

프로토타입 범위(2주)에서는 `Pause`, `Skill`, `Revive` 상태를 제외해 상태 머신을 단순화한다.

### 2단계: 각 상태별 플레이어 행동 정의
- `Init`
1. 입력 비활성화
2. 캐릭터, 스포너, 점수 변수 초기화
3. 초기화 완료 즉시 `Run`으로 전환

- `Run`
1. 캐릭터 자동 전진 유지
2. 플레이어 입력은 점프 1종만 허용
3. 코인 획득 시 점수 증가
4. 장애물/로켓 회피에 실패하면 즉시 사망 처리

- `GameOver`
1. 이동 및 입력 즉시 차단
2. 사망 애니메이션 또는 정지 프레임 처리
3. 점수 집계 후 `Result`로 전환

- `Result`
1. 이번 점수/최고 점수/코인 수 표시
2. 재시작 입력 대기
3. 재시작 입력 시 새 런 초기화 (`Init`)

### 3단계: 상태 전이 조건 정의
- `Init` -> `Run`: 레벨 로딩 및 초기 스폰 완료 시
- `Run` -> `GameOver`: 플레이어가 장애물 또는 로켓과 충돌한 즉시
- `GameOver` -> `Result`: 사망 처리 및 점수 계산 완료 시
- `Result` -> `Init`: 재시작 입력(키/클릭) 감지 시

핵심 규칙: 충돌 판정 프레임에서 즉시 `GameOver`로 전이하며, 체력 차감/유예 시간은 없다.

### 4단계: 핵심 게임플레이 루프 다이어그램

```mermaid
stateDiagram-v2
	[*] --> Init
	Init --> Run: 초기화 완료

	Run --> Run: 점프 회피 성공 / 코인 획득
	Run --> GameOver: 장애물/로켓 충돌(즉시)

	GameOver --> Result: 사망 처리 + 점수 집계 완료
	Result --> Init: 재시작 입력
```

## 6. In-game HUD Design

### 목표
- 플레이 중 시선 분산을 줄이기 위해 HUD는 점수 1개만 표시
- 체력, 실드, 잔여 목숨, 미니맵 UI는 제공하지 않음

### 표시 항목
- `TotalScore`만 표시
- 표기 형식: `SCORE 01230` (5자리 0패딩)

### 배치 규칙
- 화면 좌상단 고정 앵커
- 안전 여백: 좌측 24px, 상단 20px
- 큰 숫자 폰트 사용(한눈에 읽히는 가독성 우선)

### 동작 규칙
1. 런 시작 시 점수 0으로 초기화
2. 생존 점수는 초당 누적(+10/초)
3. 코인 획득 시 즉시 가산(+100/개)
4. 점수 값 변경 시 HUD 텍스트 즉시 갱신
5. 게임오버 순간 HUD 점수 갱신 정지(최종 점수 고정)

### 구현 메모(UE/UMG)
- 위젯 클래스: `WBP_InGameHUD`
- 핵심 위젯: `TextBlock ScoreText` 1개
- 업데이트 소스: `GameState`의 `TotalScore` 바인딩 또는 이벤트 기반 갱신
- 프로토타입(2주)에서는 애니메이션/콤보/보너스 UI를 제외

## 7. Development Specification

### 생성할 클래스 구조 (클래스명 / 부모 클래스 / 역할)
- `ASpaceRabbitGameMode` / `AGameModeBase` / 게임 상태 전이(`Init`->`Run`->`GameOver`->`Result`)와 런 시작/종료 제어
- `ASpaceRabbitGameState` / `AGameStateBase` / `TotalScore`, `CoinCount`, `SurvivalTime`, `BestScore` 런타임 데이터 관리
- `ARunnerRabbitCharacter` / `APaperCharacter` / 자동 전진, 점프 입력 처리, 충돌 즉시 사망 처리
- `AObstacleSpawner` / `AActor` / 바위/로켓 스폰 주기, 난이도(속도/간격) 증가 규칙 적용
- `ARockObstacle` / `AActor` / 지상 장애물 충돌 처리 및 화면 이탈 정리
- `ARocketHazard` / `AActor` / 고속 위험체 이동 및 충돌 처리
- `AGroundPlatform` / `AActor` / 지면 충돌과 무한 세그먼트 재배치
- `UWBP_InGameHUD`(Widget Blueprint) / `UUserWidget` / 인게임 점수 1종 표시
- `UWBP_GameOver`(Widget Blueprint) / `UUserWidget` / 최종 점수, 재시작/종료 버튼 제공

### 개발 마일스톤 (2주 프로토타입)
1. Day 1-2: 플레이어 이동/점프/충돌 즉사 처리 완료
2. Day 3-4: 장애물(바위) 스폰, 지면 루프, 기본 게임오버 처리 완료
3. Day 5-6: 로켓 위험체 추가, 난이도 상승(속도/스폰 간격) 적용
4. Day 7-8: 점수 시스템(생존+코인), 최고 점수 저장 적용
5. Day 9-10: 인게임 HUD/결과 UI(재시작/종료) 연결
6. Day 11-12: 밸런싱 1차(점프 감각/스폰 밀도/속도 곡선)
7. Day 13-14: 버그 수정, 빌드 검증, 플레이 테스트 체크리스트 통과

### 블루프린트와 애셋 수정 원칙
- 핵심 게임 규칙(상태 전이, 점수 계산, 충돌 판정)은 C++ 우선 구현
- 블루프린트는 값 튜닝, UI 연결, 연출(사운드/이펙트) 중심으로 사용
- 공통 로직을 블루프린트에 중복 작성하지 않고 C++ 함수 재사용
- 원본 애셋 직접 수정보다 파생 애셋(Child BP, Material Instance) 사용
- 애셋 네이밍/폴더 규칙 위반 시 저장 전 즉시 정리

### 빌드 및 실행 기준
- 기본 실행 타겟: `Win64 Development Editor`
- 배포 전 확인 타겟: `Win64 Development`
- 기준 맵에서 PIE 3회 연속 실행 시 크래시/치명 오류 0건
- 컴파일 에러 0건, 신규 Warning은 사유 기록 후 처리
- 실행 성능 기준: 프로토타입 목표 60 FPS(평균), 급격한 프레임 저하 구간 원인 기록

### 검증 원칙
- 기능 검증은 "재현 절차 -> 기대 결과 -> 실제 결과" 형식으로 기록
- 상태 전이 검증: `Init`, `Run`, `GameOver`, `Result` 순환이 항상 성립해야 함
- 즉사 규칙 검증: 장애물/로켓 충돌 프레임에서 즉시 `GameOver` 진입
- 점수 검증: `총점 = 생존 점수 + 코인 점수` 식이 결과 UI와 일치
- 회귀 검증: 재시작 10회 반복 시 입력 잠김/점수 초기화 누락이 없어야 함

### 작업 시 주의사항
- Tick 기반 로직은 최소화하고 타이머/이벤트 기반 처리 우선
- 충돌 채널(`Pawn`, `WorldDynamic`)과 Overlap/Hit 설정을 명시적으로 고정
- 하드코딩 수치는 `UPROPERTY(EditDefaultsOnly)`로 노출해 데이터 튜닝 가능하게 유지
- 리팩터링 시 공개 API(클래스/함수명) 임의 변경 금지
- 2주 범위를 넘는 시스템(인벤토리, 스킬트리, 네트워크)은 범위 외로 분리

### 응답 원칙
- 작업 보고는 "무엇을 변경했는지 -> 왜 변경했는지 -> 어떻게 검증했는지" 순서로 작성
- 추측 표현 대신 근거(로그, 재현 절차, 수치)를 우선 제시
- 이슈 보고 시 "재현 조건/영향 범위/우선순위/임시 대응"을 함께 전달
- 코드 리뷰 응답은 수정 반영 여부를 항목별로 명확히 표시

## 8. Coding Convention

### 디렉토리 규칙
- 소스 코드는 `Source/SpaceRabbit/` 하위에 도메인별 폴더로 분리
- 권장 구조:
  - `Source/SpaceRabbit/Characters/`
  - `Source/SpaceRabbit/Gameplay/`
  - `Source/SpaceRabbit/UI/`
  - `Source/SpaceRabbit/Obstacles/`
  - `Source/SpaceRabbit/World/`
- 콘텐츠 애셋은 `Content/SpaceRabbit/` 기준으로 기능 단위 분리
- 임시 테스트 애셋은 `Content/SpaceRabbit/_Dev/`에 두고 릴리즈 전 정리

### 명명 규칙 (Epic 표준 준수)
- 클래스 접두사: `A`(Actor), `U`(UObject), `F`(Struct), `E`(Enum), `I`(Interface), `T`(Template)
- 클래스/함수/변수 이름은 PascalCase 사용
- Bool 변수는 `b` 접두사 사용: `bIsDead`, `bCanJump`
- UPROPERTY 카테고리는 기능 단위로 통일: `Category="Movement"`, `Category="Score"`
- 파일명은 클래스명과 동일하게 유지: `RunnerRabbitCharacter.h/.cpp`
- 블루프린트 애셋 접두사 권장: `BP_`, `WBP_`, `BPI_`, `DT_`, `MI_`, `T_`, `SFX_`

### 코드 예시
```cpp
// RunnerRabbitCharacter.h
#pragma once

#include "CoreMinimal.h"
#include "PaperCharacter.h"
#include "RunnerRabbitCharacter.generated.h"

UCLASS()
class SPACERABBIT_API ARunnerRabbitCharacter : public APaperCharacter
{
	GENERATED_BODY()

public:
	ARunnerRabbitCharacter();

	virtual void Tick(float DeltaSeconds) override;

protected:
	virtual void BeginPlay() override;

	UPROPERTY(EditDefaultsOnly, Category = "Movement")
	float RunSpeed = 600.0f;

	UPROPERTY(EditDefaultsOnly, Category = "Movement")
	float JumpImpulse = 420.0f;

	UPROPERTY(VisibleAnywhere, Category = "State")
	bool bIsDead = false;

	UFUNCTION()
	void HandleHazardOverlap(AActor* OverlappedActor, AActor* OtherActor);
};
```

```cpp
// RunnerRabbitCharacter.cpp
void ARunnerRabbitCharacter::Tick(float DeltaSeconds)
{
	Super::Tick(DeltaSeconds);

	if (bIsDead)
	{
		return;
	}

	AddMovementInput(FVector::ForwardVector, 1.0f);
}
```

## 9. Game Over Screen Design

### 목표
- 충돌 직후 결과를 짧고 명확하게 전달
- 핵심 정보는 최종 점수 1개만 노출
- 다음 행동(재시작/종료)을 즉시 선택 가능하게 구성

### 표시 항목
- 타이틀: `GAME OVER`
- 최종 점수: `FINAL SCORE 01230` (5자리 0패딩)
- 버튼 2개: `Restart`, `Quit`

### 레이아웃 규칙
- 화면 중앙 정렬 카드형 패널
- 구성 순서: 게임오버 타이틀 -> 최종 점수 -> 버튼 2개
- 버튼 배치: 세로 스택(상단 Restart, 하단 Quit)
- 프로토타입 기준 단색 배경 + 반투명 패널로 가독성 확보

### 버튼 동작 정의
1. `Restart`: 현재 런 상태와 점수 초기화 후 즉시 새 런 시작 (`Init` 상태 전환)
2. `Quit`: 애플리케이션 종료 또는 메인 메뉴 레벨로 이동(프로토타입은 종료 우선)

### 입력 규칙
- 키보드/패드 공통으로 버튼 포커스 이동 지원
- 엔터(또는 확인 버튼)로 선택 버튼 실행
- 기본 포커스는 `Restart`에 설정

### 구현 메모(UE/UMG)
- 위젯 클래스: `WBP_GameOver`
- 핵심 위젯: `TextBlock FinalScoreText`, `Button RestartButton`, `Button QuitButton`
- 점수 전달: 게임오버 시점의 `TotalScore`를 위젯 생성 시 바인딩
- 생성 타이밍: `GameOver` -> `Result` 전이 직후 `AddToViewport`
