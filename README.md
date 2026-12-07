# UE5-P38-FlightShooter
 
언리얼 엔진 5.6에서 P-38 전투기를 조종해 과녁을 맞히는 비행 슈팅 실습입니다.
처음에는 블루프린트로 만들고, 같은 기능을 C++로 다시 구현하면서 언리얼 C++ 기초를 익혔습니다.
 
## 조작
 
| 입력 | 동작 |
| --- | --- |
| W / S | 기수 올리기 / 내리기 (Pitch) |
| A / D | 좌우 기울이기 (Roll) |
| Space | 로켓 발사 |
 
비행기는 항상 앞으로 날아가고, 방향만 조종합니다.
 
## 구현 내용 (C++)
 
### AMyPawn — 전투기
- 생성자에서 Box, 몸체, 좌우 프로펠러, SpringArm, Camera, Arrow, FloatingPawnMovement를 `CreateDefaultSubobject`로 구성
- 메시와 Input Action은 `ConstructorHelpers::FObjectFinder`로 불러옴
- Tick마다 전방으로 이동하고 양쪽 프로펠러를 회전
- SpringArm의 카메라 지연(Lag)으로 따라오는 카메라
- Enhanced Input으로 이동(`IA_Movement`, 2D 축)과 발사(`IA_Fire`)를 바인딩
  - 처음에는 예전 방식(`BindAxis`, `BindAction`)으로 만들었다가 Enhanced Input으로 바꿈
 
### AMyActor — 로켓
- `ProjectileMovementComponent`로 중력 없이 직선 비행
- 발사 후 1초가 지나면 스스로 사라짐 (`UKismetSystemLibrary::Delay`를 C++에서 Latent Action으로 호출)
- `OnActorBeginOverlap` 델리게이트에 함수를 바인딩하고, 겹친 액터에 `ApplyDamage`로 데미지 전달
 
### AMyTarget — 과녁
- `AStaticMeshActor`를 상속
- `OnTakeAnyDamage` 델리게이트로 데미지를 받으면 파괴
 
### AMyGameModeBase / AMyPlayerController
- GameMode에서 기본 Pawn과 PlayerController 클래스를 C++로 지정
- PlayerController의 BeginPlay에서 Enhanced Input Subsystem에 매핑 컨텍스트(`IMC_P38`) 등록
 
## 블루프린트 버전
 
C++로 옮기기 전에 같은 기능을 블루프린트로 먼저 만들었습니다. (`Content/Blueprints`)
 
- `BP_P38`: 전투기, 프로펠러 회전, 이동
- `BP_Rocket`, `BP_Target`: 로켓과 과녁
- `BP_StageNAme`: 레벨 이동 (Level01 → Level02 → Level03)
 
## 개발 환경
 
| 항목 | 내용 |
| --- | --- |
| 엔진 | Unreal Engine 5.6 |
| 언어 | C++, Blueprint |
| IDE | Visual Studio 2022 |
 
## 실행 방법
 
1. 언리얼 엔진 5.6과 Visual Studio 2022(C++ 게임 개발 워크로드) 설치
2. `PlayGround.uproject` 오른쪽 클릭 → **Generate Visual Studio project files**
3. `PlayGround.uproject` 실행 (처음 실행할 때 C++ 모듈을 빌드함)
4. `Content/Maps/Level01` 맵에서 플레이
 
