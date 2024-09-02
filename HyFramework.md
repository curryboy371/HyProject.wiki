# HyFramework

## 요약

- 프레임워크 메인 모듈
- 서브 모듈을 추가, 확장하여 게임 프레임 워크를 구성

## 소개

HyFramework Plugin의 Main Module입니다.
플러그인의 다른 모듈을 PrivateDependency으로 참조하여 해당 플러그인의 함수를 사용, Base class를 상속받아 확장하여 사용합니다. 

Game Module( 프로젝트 메인 모듈 )은 Plugin HyFramework를 추가한 후 HyFramework Module을 Framework처럼 사용할 수 있습니다.
모듈에 있는 기능을 그대로 사용하고 Contents만 추가하여 사용하거나, Game Module에서 확장하여 사용합니다.


## 기능

### 모듈화

플러그인은 기능 단위로 구분하여 모듈화를 진행했습니다. 

코드 재사용, 유지보수, 빌드 시간 등에서 효율적이라는 이점과 Unreal Engine이 모듈화를 따르고 있다는 점,

또한 기존 프로젝트에서 모듈이 잘 분리되지 않아 Blueprint 16비트 인덱스 제한이 발생했던 적이 있어 필요한 기능이라고 생각했습니다.




<br>
