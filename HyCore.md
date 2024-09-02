# HyCore

## 요약

- Core 모듈
- Logging System, Base Class 기능 수행

## 소개

HyFramework Plugin의 Sub Module입니다.

Framework의 Core 역할의 모듈으로 플러그인의 다른 모든 모듈이 PrivateDependency으로 참조하여 이 모듈의 기능을 사용합니다.

## 기능


### Base Class

여러 모듈에서 사용해야하는 base class는 core 모듈에 추가하여 사용했습니다.

프레임워크의 모든 모듈이 Core를 PrivateDependency 참조하기 때문에 모든 class에서 base class를 이용할 수 있습니다.

따라서 Circle dependency 없이 동일한 base class로 관리할 수 있게 되고, 동일한 기능을 중복 구현하는 일을 방지할 수 있습니다.


### Logging System

```
UE_LOG(LogTemp, Log, TEXT(...), ...)
```
언리얼 기본 매크로만을 사용하기에 기능이 적고, 로그 입력이 길다는 단점이 느껴져 Logging System을 만들어 사용했습니다.

Logging System은 다음과 같은 기능을 사용하여 제작했습니다. 



**1. Logging Category**

- Module 단위로 Log Category를 만들어 관리.

- 모든 로그 카테고리 DECLARE를 하나의 header에서 관리.

- 로그 출력시 카테고리별 on off 기능 사용.

- 로그 카테고리 추가에 따른 작업을 최소화하기 위해 On Off 기능은 Slate, Macro Function을 사용


**2. Logging Macro**

- 로그 입력을 간편하게 할 수 있도록 Macro를 사용

- 매크로를 입력한 모듈에서 카테고리 정보를 사용하기 위해서 매크로로 직접 모듈 class 코드에 입력하는 방식을 사용

- 모든 Log Macro를 하나의 header에 모아 관리

- Log에 기본 출력 정보 (ClassName::FunctionName(Line)를 항상 포함하도록 Macro 제작



**3. Variadic Macro**

- 로그 인자를 가변적으로 사용할 수 있도록 __VA_ARGS__으로 macro를 사용



**4. Subsystem**

- 에디터, 게임 모두에서 전역적으로 사용할 수 있도록 UEngineSubsystem화 하여 LogSubsystem 사용


<br>


## 사용

### Code

사용된 Code입니다

```
// build.cs
// 각 모듈의 build.cs에서 모듈 이름으로 define을 추가하여 로그 카테고리 구분 및 사용에 사용합니다.
public HyFramework(ReadOnlyTargetRules Target) : base(Target)
{
   PrivateDefinitions.Add($"LOG_CATEGORY_NAME=\"{Name}\"");
   PrivateDefinitions.Add($"LOG_CATEGORY={Name}");
}

```

```
// HyCoreMacro.h
// 로그 사용에 입력하는 Macro의 정의입니다.
DECLARE_LOG_CATEGORY_EXTERN(HyFramework, Log, All);

#define LOG_V(Fmt, ...) if (IS_ENABLE_LOG(LOG_CATEGORY_NAME)) UE_LOG(LOG_CATEGORY, Log,		TEXT("[LOG] " Fmt "  ...[%s::%s(%d)]"), ##__VA_ARGS__, *__FILENAME__, __FUNCNAME__, __LINE__)

#define ERR_V(Fmt, ...) if (IS_ENABLE_LOG(LOG_CATEGORY_NAME)) UE_LOG(LOG_CATEGORY, Error,	TEXT("[ERR] " Fmt "  ...[%s::%s(%d)]"), ##__VA_ARGS__, *__FILENAME__, __FUNCNAME__, __LINE__)

```

```
// Class.cpp 
// 로그 사용 예시입니다. 하나의 header include로 로그 시스템을 사용할 수 있습니다.

#include "HyCoreMacro.h"


// Function이 존재하는지 체크
UFunction* Function = CharacterClass->FindFunctionByName(InputActionData.ActionMethodName);
if (Function)
{
      ....
}
else
{
      ERR_V("Method %s not found in CharacterClass %s", *InputActionData.ActionMethodName.ToString(), *CharacterClass->GetName());
}

```



### 자료

인게임 스크린샷입니다.

![loggincatogory](https://github.com/user-attachments/assets/daaf9fd9-c2d3-45a5-a9ef-56f034c3b66d)

Slate UI로 로그 카테고리를 키고 끄는 HUD

<br>

![printlog](https://github.com/user-attachments/assets/1bb0b28c-0b30-4171-aec4-883b869da7d2)

실제 카테고리 별로 출력된 로그 ( 카테고리, 타입, 내용, 클래스::함수(라인) )


<br>
