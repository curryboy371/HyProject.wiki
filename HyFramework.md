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

### 스타일

각 모듈마다 공통적으로 추가된 파일입니다.

_ModuleNameTypes.h_ 모듈에서 필요한 enum, struct, helper class 등을 정의합니다.

_ModuleNameFunctionLibrary.h_  모듈에 필요한 static Blueprint Function을 정의 합니다.



### 모듈화

프레임워크는 기능 단위로 구분하여 모듈화를 진행했습니다. 

코드 재사용, 유지보수, 빌드 시간 등에서 효율적이라는 이점과 Unreal Engine이 모듈화를 따르고 있다는 점,

기존 프로젝트에서 모듈이 잘 분리되지 않아 Blueprint 16비트 인덱스 제한이 발생했던 적이 있어 필요한 기능이라고 생각했습니다.


### Subsystem & Manager

전역적인 관리가 필요한 기능 중 모듈화 될 수 있는 기능은 라이프 타임에 따라 Subsystem으로 분리했습니다. ( Table, Tag, Log... )

간편한 접근을 위해 Macro 함수로 Subsystem에 접근하여 사용합니다. 

```
#define GET_TAG_SUBSYSTEM() (GEngine->GetEngineSubsystem<UHyTagSubsystem>())

```


모듈에 의존적인 기능은 프레임워크 내부 Gameinstance 안에서 Manager로 관리했습니다. ( SpawnManager... )

템플릿 함수를 사용하여 동일한 함수로 모든 매니저를 접근하게 하였습니다. 
```
template<typename T>
T* GetManager()
{
	static_assert(TIsDerivedFrom<T, UHyManagerBase>::Value, "T must be derived from UHyManagerBase");
		
	uint8 FindManagerID = T::StaticClass()->GetDefaultObject<T>()->GetManagerID();
	UHyManagerBase** FindManager = HyManagerMap.Find(FindManagerID);
	if (FindManager && *FindManager)
	{
		return Cast<T>(*FindManager);
	}
        return nullptr;
}

```






<br>
