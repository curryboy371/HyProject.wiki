# ActionsSystem

## 요약

- FSM 기능 모듈
- State에 Montage를 묶어 애니메이션과 함께 동작하는 FSM
- FGameplayTag를 Key값으로 사용하여 상태를 계층적으로 관리하는 FSM

## 소개

HyFramework Plugin의 Sub Module입니다.

Framework에서 FSM 기능을 담당하는 모듈입니다. 


## 기능


### Component화

FSM에서 상태에 해당하는 Action을 관리하는 system component입니다.

캐릭터 별로 각각 상태를 관리해야하므로 ActorComponent를 상속, 캐릭터 하위의 Actor Component로 사용됩니다.

```
// character.h
UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Hy | Component")
TObjectPtr<class UActionsSystemComponent> ActionsSystemComp;


// character.cpp
// Actions System Com
ActionsSystemComp = CreateDefaultSubobject<UActionsSystemComponent>(TEXT("ActionsSystemComp"));
if (!ActionsSystemComp)
{
	ERR_V("ActionsSystemComp is not set.");
}
```

### FActionState ( ActionData 구성요소 )

FActionState는 FGameplayTag(태그), Montage(애니), ActionClass(기능)로 이루어집니다.



```
// ActionState
USTRUCT(BlueprintType)
struct FActionState : public FTagBase 
{
    GENERATED_BODY()

    FActionState()
    {
        ActionMontage = nullptr;
        Action = nullptr;
    };


    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Hy | Actions")
    TObjectPtr<class UAnimMontage> ActionMontage;

    UPROPERTY(EditAnywhere, BlueprintReadWrite, Instanced, Category = "Hy | Actions")
    TObjectPtr<class UActionsBaseAction> Action;
};

```

<br>

**1. FGameplayTag**

UE의 FGameplayTag로 State를 구분하여 각 상태를 계층적으로 관리할 수 있습니다.

Action의 계층은 다음과 같은 계층으로 나눴습니다.

```
A.Root-Action
B.위치-Stand(서있음), InAir(공중에 있음), Down(누워있음)
C.동작-Normal(기본동작중), Doing(행동중), Attack(공격중), Skill(스킬사용중), Damaged(맞는중)
D.세부-Idle, Jump, Dash, Attacking....

// 상태 예시 Action.Stand.Normal.Move 
// 상태 태그 하나로 서있음, 기본동작중, 이동중 이라는 사실을 알 수 있음.

```
상태를 계층화 했을때 장점은 Tag 하나로 상태에 대한 여러 정보를 확인할 수 있다는 점입니다. 

계층화되지 않았다면 bIsNormal, bIsStand와 같이 변수를 상태마다 추가해서 관리해야 할 수 있기 때문에 비교적 관리가 수월했습니다.

```

// TagSubsystem.cpp
// 태그 구분 함수


// Tag의 Parent와의 MatchesTag
// Tag Parent로 구분할 수 있는 Tag는 MatchesTag 함수로 구분
// A.B.C.D == A.B.C 
const bool UHyTagSubsystem::IsNormalAction(const FGameplayTag& InActionTag) const
{
    if (InActionTag.MatchesTag(ActionTagSet.NorActionParent))
    {
        return true;
    }

    if (InActionTag.MatchesTag(ActionTagSet.NorAirActionParent))
    {
        return true;
    }
    
    return false;
}


// Container 체크 함수
// Parent로 묶을 수 없는 공통된 태그는 Container에 담아 구분
const bool UHyTagSubsystem::IsDeadAction(const FGameplayTag& InActionTag) const
{
    return DeadContainer.HasTag(InActionTag);
}


```


<br>

**2. Montage**

Action의 애니메이션은 AnimMontage를 기반으로 재생합니다.

기본적으로 각 액션마다 AnimMontage를 매칭하고, Action의 LifeTime을 Montage End로 하여 관리합니다.

예외적으로 Montage없이 Anim Locomotion으로 Animatino을 사용하던가, 직접 Lifetime을 관리할 수도 있습니다. 


<br>

**3. ActionClass**

Action의 기능을 Code로 동작시키기 위한 기능 Class입니다.

Component에서 Action을 동작하며 Class의 주요 플로우 함수들을 실행시킵니다.

- OnActionStarted - Action이 시작될때 호출 (Action Init)

- OnActionTransition - Action이 교체될 때 호출 ( Action Transit )

- OnActionEnded - Action이 종료되면 호출 ( Action Release ) 

- OnTick ( Action이 진행되는 경우 호출 ( Action Update )

- IsStopConditional ( Action을 조건에 따라 멈출지 결정 ( Conditional Stop * call by AnimNoti )


<br>




### ActionState Manage

컴포넌트에서 Action State는 두 가지로 나누어 관리합니다.


**1. Common ActionData (CMActionsDataSet)**

장착 중인 EquipTag와 관계 없이 모든 EquipTag에서 동작하는 Action입니다. 

데미지를 입은 경우 발동되는 Hit Action, 기본 상태인 Idle Action 등이 있습니다.



<br>

**2. Eqiup ActionData ( Equipable Action Sets )**

Action의 태그와 별개로 EquipTag라는 태그로 구분되는 ActionData의 컨테이너입니다.

특정 Equip Tag를 장착 중인 경우에만 동작 가능한 Action 입니다.

무기를 장착했을때만 실행할 수 있는 Attack Action, 무기 장착을 해제하는 UnEquip Action 등이 있습니다.

![actions_system_equip](https://github.com/user-attachments/assets/d7092120-c50a-49df-9169-e8c6cdd31289)

```
/* Actions Set */
/* Equip Tag과 관계없이 공통으로 계속 사용하게될 Common ActionDataSet*/
UPROPERTY(BlueprintReadOnly, EditDefaultsOnly, Category = "Hy | Actions")
TSubclassOf<class UActionsDataAsset> CMActionsDataSet;

/* CMActionsDataSet을 Runtime에서 instance화 하여 사용함 */
UPROPERTY(BlueprintReadOnly, Category = "Hy | Actions")
TObjectPtr<UActionsDataAsset> CMActionsDataInst;

/* 교체 하여 사용하는 ActionDataSet
   CurEquipTag 과 일치하는 ActionSet만 사용 가능	
*/
UPROPERTY(BlueprintReadOnly, EditDefaultsOnly, meta = (TitleProperty = "TagName"), Category = "Hy | Actions")
TArray<FActionsSet> EquipableActionSets;

/* EquipableActionSets을 Runtime에서 instance화 하여 사용함 */
UPROPERTY(BlueprintReadOnly, Category = "Hy | Actions")
TMap<FGameplayTag, TObjectPtr<UActionsDataAsset>> EquipableActionsInstMap;


```
<br>

### Action 실행

컴포넌트는 Action Trigger 함수를 통해 Action을 실행합니다.

이때 Action Tag를 통해 유효한 액션인지 ( 공통 액션 or Equip Action이 맞는지 )

그리고 현재 진행중인 액션과 우선순위를 비교하여 액션의 실행 여부를 결정합니다. 

특정 상황에서는 다음 액션을 저장해둔 후, 현재 액션이 종료되면 저장된 액션이 실행됩니다. ( Combo 동작 ) 




```
// Action 실행에 필요한 데이터 구조체
USTRUCT(BlueprintType)
struct FActionExcuteData : public FTagBase
{
    ....
    UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = "Hy | Actions")
    EActionPriority ActionPriority;

    UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = "Hy | Actions")
    FString ActionContext;
};



// Action을 Trigger하는 함수
bool UActionsSystemComponent::TriggerAction(const FActionExcuteData& InActionExcuteData, bool bCanBeStored/* = false*/)
{
    // InActionTag 태그로 Action을 트리거하려고 시도하는 함수
    // Priority를 비교하여 Action이 실행될지, 무시될지, 
    // bCanBeStored가 true이고 진행중인 action이 있다면 다음 Action을 위해 저장될지 ( Priority도 비교)
    // InContext은 `OnActionStarted에서 받아 Flag 처럼 사용함

    FActionState ActionState;
    if (GetActionByTag(InActionExcuteData.TagName, ActionState) && ActionState.Action && CanExecuteAction(InActionExcuteData.TagName))
    {
        if (((InActionExcuteData.ActionPriority > CurActionExcuteData.ActionPriority)) || InActionExcuteData.ActionPriority == EActionPriority::EHighest)
        {
            // 현재 액션보다 우선순위가 크거나, 가장 높은 우선순위이면 액션 실행
            LaunchAction(InActionExcuteData);
            bSuccessAction = true;
        }
        else if (CurActionExcuteData != FGameplayTag::EmptyTag && bCanBeStored)
        {
            // 우선순위가 떨어지고, 저장 가능한 액션이라면 Store
            StoreAction(InActionExcuteData);
        }
    }
    else
    {
        ERR_V("Invalid Action");
    }

    return bSuccessAction;
}

```

<br>





## 사용

### Code

<br>


### 자료

<br>
