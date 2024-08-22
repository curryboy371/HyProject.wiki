# 프로젝트 소개

<br>

## 주요 기능

- Unreal5.4

- 프레임워크 - 플러그인, 모듈화

- Animation - AnimLocomotion, AnimLayer

- Collision - Detail Check

- FSM - FGameplayTag를 활용하여 상태 계층적 구분

<br>

## 메인 모듈 정보

### GameModule | HyProject
- 게임 모듈
- Framework Plugin 기능을 Game Content로 컨텐츠 추가하여 사용

<br>

### Plugin | HyFramework
- 플러그인 - 프레임워크
- 게임 제작에 필요한 기능 FSM, CharacterControl, AI, Collision, 등을 담당
- 게임 모듈에서 사용 & 확장 되어질 목적으로 만들어짐

<br>

### Plugin | HyTable
- 테이블 관리 플러그인
- 게임에 필요한 Unreal Data Table을 생성, 로드

<br>

### Plugin | HyNetwork
- 네트워크 기능 플러그인, ProtoBuf 사용
- 게임 서버와의 통신에 필요한 기능을 담당

<br>
<br>

## 모듈 설명

### Game 

### HyProject (Game-MainModule)
- 클래스 접두어 Hy
- 게임 모듈

###

<br>
### Plugin 

### HyFramework (Plugin)

### HyFramework (Plugin-MainModule)

- 클래스 접두어 Hy
- HyFramework Plugin 메인 모듈
- 게임의 프레임워크를 구현한 것으로 gamemode, gameinstance 등의 base가 존재


### HyCore (Plugin-SubModule)
- 클래스 접두어 HyCore
- HyFramework plugin의 core 기능

- 로깅 클래스를 가지고 있어 모든 모듈 ( 게임 모듈, 플러그인 모듈)에서 이 모듈을 참조하여 로깅에 활용할 것
- 로그를 남기는 시간을 줄이기 위해 매크로, variadic template 함수를 활용하였음.


### ActionsSystem (Plugin-SubModule)
- 클래스 접두어 Actions, Hy
- 캐릭터 상태를 관리할 FSM과 유사하게 사용할 시스템, State = Action
- GameplayTags로 Action을 구분하여 각 Action을 계층별로 관리할 수 있게 함

### HyUISystem (Plugin-SubModule)

- 클래스 접두어 HyUI
- UI 시스템 모듈을 분리하기 위해 사용.
- UI Base가 되는 추상 클래스들만 넣어두고, 실제 사용하는 UI는 Game or HyFramework 모듈에 넣어 사용할 것
- UI는 Game과 상호작용하는 부분이 많다보니 단순히 UI의 추상 클래스만 넣어둔다고 보면 됨.


### HyFXSystem (Plugin-SubModule)

- 클래스 접두어 HyFX, Hy
- 이펙트, 사운드 등을 한 모듈에서만 관리하기 위해 생성함.


### CharacterControlSystem (Plugin-SubModule)

- 클래스 접두어 CControl, Hy
- 캐릭터 컨트롤과 관련된 시스템을 관리
- 애니메이션인스턴스, 애님 레이어, 무브먼트 등 
- Input 기능 포함, CharacterBase단에서 상속할 Input Interface 제공



<br>

### Plugins | HyTable

### HyTableSystem (Plugin-MainModule)
- 클래스 접두어 HyTable
- Unreal Data를 csv로 관리하기 위한 테이블

<br>

### Plugins | HyNetwork

### HyNetworkSystem (Plugin-MainModule)
- 클래스 접두어 HyNetwork

### ProtobufCore (Plugin-SubModule)

