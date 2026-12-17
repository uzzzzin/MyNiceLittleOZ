# MyNiceLittleOZ

동료 펫의 **자성**과 **반사** 능력으로 퍼즐을 풀고 보스와 싸우는 쿼터뷰 액션 게임입니다.

<!-- TODO: 대표 스크린샷 또는 GIF. 예) ![플레이 화면](링크) -->
<!-- TODO: 시연 영상 링크. 예) [▶ 시연 영상](링크) -->

| | |
|---|---|
| **개발 기간** | 2026.10.08 ~ 2026.11.21 <!-- TODO: 커밋 날짜 기준. 실제 기간과 다르면 수정 --> |
| **개발 인원** | 4명 <!-- TODO: 커밋 작성자 기준. 기획·아트 인원이 있으면 수정 --> |
| **개발 환경** | Unreal Engine 5.8, C++, Blueprint |
| **주요 기술** | Gameplay Ability System, StateTree, Enhanced Input, NavMesh, UMG |
| **소속** | 디벨로켓 언리얼 10기 팀 스파클, 기업협약 프로젝트 |
| **원본 저장소** | [DevelRocket10th-Sparkle/MyNiceLittleCat](https://github.com/DevelRocket10th-Sparkle/MyNiceLittleCat) |

> 이 저장소는 팀 프로젝트를 커밋 기록과 함께 옮겨 온 포트폴리오용 사본입니다. 이슈와 PR은 원본 저장소에서 볼 수 있습니다.

## 참고 문서

- [프로젝트 매뉴얼 (PDF)](https://drive.google.com/file/d/1K7RpvyBP38pySmwGhW9CO3mQhbIH2ipu/view?usp=sharing)
- [기술문서 (PDF)](https://drive.google.com/file/d/1WALmNVtSysvBcPSFYfaFWI0uCjbTS966/view?usp=sharing)

## 담당 역할

펫 시스템 전체와 튜토리얼을 맡았고, BGM 시스템을 추가했습니다.

| 영역 | 구현 내용 | 코드 |
|---|---|---|
| **펫 AI** | StateTree 기반 추종·이동·비행 복귀 | [Pet/StateTree](Source/MyNiceLittleCat/Private/Pet/StateTree) |
| **펫 능력** | GAS 기반 자성·반사 모드 | [Pet/GAS](Source/MyNiceLittleCat/Private/Pet/GAS) |
| **레이저 반사** | 다중 반사 경로 계산과 설치 전 경로 프리뷰 | [ReflectionMath.cpp](Source/MyNiceLittleCat/Private/Gimmicks/Reflection/ReflectionMath.cpp) |
| **펫 조작·UI** | 모드 선택 다이얼, HUD 모드 배지, 펫 입력 처리 | [PlayerMainController.cpp](Source/MyNiceLittleCat/Private/Characters/PlayerMainController.cpp) |
| **튜토리얼** | 기본 조작·자성·반사 튜토리얼의 진행과 연출 | [Tutorial](Source/MyNiceLittleCat/Private/Tutorial) |
| **BGM** | 우선순위 기반 재생과 크로스페이드 | [BGMSubSystem.cpp](Source/MyNiceLittleCat/Private/Frameworks/Sound/BGMSubSystem.cpp) |

레이저 본체와 자성 컴포넌트는 팀원이 만들었습니다. 저는 레이저에 반사 경로 계산을 추가하고, 펫 능력을 자성 컴포넌트와 연동했습니다.

## 핵심 구현

### 1. 펫 AI와 능력 구조

이동 같은 **행동**은 StateTree가, 자성·반사 같은 **능력**은 GAS가 담당하도록 나눴습니다. StateTree Task가 선택된 모드를 확인하다가, 모드가 바뀌면 이전 능력을 취소하고 새 능력을 실행합니다.

```mermaid
flowchart LR
    Input[모드 다이얼 입력] --> Pet[PetCharacter<br/>현재 모드]
    Pet --> Task[StateTree Task<br/>모드 변경 감지]
    Task -->|이전 능력 취소 후 실행| ASC[Ability System]
    ASC --> Magnet[자성 능력]
    ASC --> Reflect[반사 능력]
    Reflect -->|설치 위치로 이동 요청| Move[StateTree<br/>이동 Task]
    Move -->|도착 결과 전달| Reflect
```

### 2. 자성 모드

- 펫이 커서 방향에 자리를 잡고 부채꼴 자기장을 펼칩니다. **다른 극은 끌어당겨 운반하고, 같은 극은 밀어냅니다.**
- 펫과 대상 사이에 벽이 있으면 자기장이 닿지 않습니다.
- 부채꼴을 여러 방향의 광선으로 나눠 검사하고, **벽에 막힌 모양 그대로 메시를 생성**해 자기장이 닿는 범위를 보여줍니다.

### 3. 반사 모드와 레이저 경로 프리뷰

- 우클릭 드래그로 위치와 방향을 정하면 펫이 이동해 반사판을 설치합니다.
- 드래그하는 동안 반사판을 놓았을 때의 **레이저 경로를 미리 보여줍니다.**
- 실제 반사판과 프리뷰용 가상 반사판이 같은 반사 계산 함수를 쓰므로, 두 경로의 계산 기준이 같습니다.

### 4. 튜토리얼 진행 시스템

각 구간을 "실행할 동작 + 다음으로 넘어갈 조건"의 목록으로 구성했습니다. 시간 경과, 플레이어 진입, 펫 도착, 임의 조건을 기다릴 수 있어 대사·카메라·펫 이동이 섞인 연출을 순서대로 작성할 수 있습니다.

### 5. BGM 시스템

`레벨 기본곡 < 구역 < 이벤트(보스전 등)` 순서로 재생할 곡을 정하고, 곡이 달라질 때만 크로스페이드합니다. GameInstanceSubsystem으로 만들어 레벨이 바뀌어도 같은 곡이면 끊기지 않습니다.

## 조작법

| 구분 | 입력 | 동작 |
|---|---|---|
| **플레이어** | W A S D | 이동 |
| | 좌클릭 | 공격 |
| | 좌 Shift 짧게 누르기 | 구르기 |
| | 좌 Shift 길게 누르기 | 달리기 (쉬움 난이도에서는 구르기만 가능) |
| | 휠 클릭 | 락온 / 해제 |
| | 휠 굴리기 | 락온 대상 바꾸기 |
| | R | 포션 마시기 |
| | E | 상호작용 |
| **펫** | 좌 Ctrl 누른 채 마우스 이동 | 다이얼에서 펫 모드 선택 (떼면 확정) |
| | 우클릭 유지 | 자성 모드: 자기장 사용 |
| | 우클릭 드래그 | 반사 모드: 반사판 설치 |
| | Q | 자성 모드: 극 전환 / 반사 모드: 커서로 가리킨 반사판 철거 |
| **기타** | E 길게 누르기 | 컷신 건너뛰기 |
| | Esc | 일시정지 메뉴 |

## 실행 방법

1. Unreal Engine 5.8과 C++ 빌드 환경을 설치합니다.
2. 저장소를 clone한 뒤 `MyNiceLittleCat.uproject`를 실행합니다.

<!-- TODO: 새로 clone한 상태에서 빌드되는지 확인. 패키징 빌드가 있으면 다운로드 링크 추가 -->

## 라이선스

[MIT License](LICENSE)
