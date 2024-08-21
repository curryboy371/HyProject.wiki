# HyCore

## 요약

- Core 모듈
- 플러그인 서브 모듈

## 소개

HyFramework Plugin의 Sub Module입니다.
Framework의 Core 역할의 모듈으로 플러그인의 다른 모든 모듈이 PrivateDependency으로 참조하여 이 모듈의 기능을 사용합니다.

## 기능


### Base Class

여러 모듈에서 동일한 class를 상속받아 사용하는경우 하나의 Custom Class로 랩핑하여 관리하기 위해 Core에서 Base class를 생성하여 다른 모듈에서 이를 상속받아 사용합니다.
프레임워크의 모든 모듈이 Core를 한방향 참조하기 때문에 모듈의 Circle dependency 없이 모든 모듈에서 동일한 Base class를 사용할 수 있게 됩니다.

대표적인 예로 UAnimNotifyState를 상속하는 BaseClass UHyBaseAnimNotifyState, UHyAnimNotifyState_InOutRatio 가 있습니다.
AnimNotify(State)가 필요한 상황으로 Collision 처리, Character 상태 처리 등이 있습니다. 
두 기능을 수행하는 모듈은 각각 CollisionSystem, ActionsSystem으로 서로 다른 모듈입니다. 
HyCore에 UHyBaseAnimNotifyState를 생성한 후 다른 모듈에서는 이 Class를 상속하게 되므로 
1. 다른 모듈이더라도 동일한 Class로 관리
2. 동일한 기능의 중복 구현 방지  ( State time에 따른 ratio 계산 처리 )
두 가지 장점을 얻을 수 있었습니다. 


### Category Logging

언리얼 로그 시스템을 이용시 다음과 같은 불편함이 있었습니다.
1. UE_LOG(LogTemp, Log, TEXT(...), ...)를 입력하는게 너무 길어서 불편함
2. 기능이 확장될 수록 로그가 많아져 출력창을 모니터링하는게 불편함




한번의 include로 로그 기능을 사용할 수 있어야함.
모듈이 추가될 때 로그 카테고리를 수정하는 일을 최소화 해야함.


```
#define LOG_V(Fmt, ...) if (IS_ENABLE_LOG(LOG_CATEGORY_NAME)) UE_LOG(LOG_CATEGORY, Log,		TEXT("[LOG] " Fmt "  ...[%s::%s(%d)]"), ##__VA_ARGS__, *__FILENAME__, __FUNCNAME__, __LINE__)


```

Macro
Variadic Template Function
Category
Subsystem





<br>
