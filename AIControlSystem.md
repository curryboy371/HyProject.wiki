# AIControlSystem

## 요약

- AI 기능 모듈
- Behavior Tree와 FSM을 혼용하여 AI 구현

## 소개

HyFramework Plugin의 Sub Module입니다.

Framework에서 AI 기능을 담당하는 모듈입니다. 


## 기능


### Behavior Tree & FSM

AI의 전체 흐름은 Behavior Tree로, 세부 동작은 FSM으로 동작합니다.

Unreal Engine AIModule에 구현된 BT를 사용하여 분기문에 Select, Sequence, 업데이트에는 Service, 실행에는 Task 등을 사용했습니다.

전체적인 상태는 EAIState로 나누어 Behavior 로직에 의해 관리 되고, AIState 내부에서 세부적인 동작 ( Animation, Attack 등)은 플레이어 캐릭터에서 구현해둔 FSM ( ActionsSystem )에 의해 실행됩니다.

따라서 전체적인 흐름을 BT를 통해 눈으로 디버깅할 수 있었고, 세부적은 동작은 Action만 실행하여 구현하므로 BT Tree 내부 노드가 많이 늘어나지 않았다는 장점을 얻을 수 있었습니다. 


<br>


## 사용

### Code

사용된 Code입니다


전체 ai 흐름을 관리하는 ai state code

```
UENUM(BlueprintType)
enum class EAIState : uint8 
{
    EPatrol = 0 UMETA(DisplayName = "Patrol"),
    ECombat = 1 UMETA(DisplayName = "Combat"),
    EReturnHome = 3 UMETA(DisplayName = "Return Home"),
    EWait = 4 UMETA(DisplayName = "Wait"),
};


// aistate 변경시 blackboard를 update하는 함수
// 상태에 따라 ai의 target location 및 move state를 업데이트 해준 후
// ai state black board를 update하여 BT의 구간을 변경한다
void AHyAIController::SetAIStateBBK(EAIState InaiState)
{
        ....

	// ai 상태 변경시 이동중이면 action stop
	// 이동 move를 blackboard 추적하게 해둬서 해당 selector 탈출을 위한 수단
	if (GET_TAG_SUBSYSTEM()->IsMoveAction(CharacterOwner->GetCurAction()))
	{
		CharacterOwner->HandleAction(EActionHandleType::EActionHandle_Stop);
	}

	switch (InaiState)
	{
	case EAIState::EPatrol:
		CharacterMovement->SetLocomotionState(ELocomotionState::EWalk);
		break;
	case EAIState::ECombat:
		CharacterMovement->SetLocomotionState(ELocomotionState::EJog);

		if (AActor* Target = GetTargetActorBBK())
		{
			SetTargetLocationBBK(Target->GetActorLocation());
		}
		break;
	case EAIState::EReturnHome:
		CharacterMovement->SetLocomotionState(ELocomotionState::ESprint);
		SetTargetLocationBBK(HomeLocation);
		break;
	case EAIState::EWait:
		SetTargetLocationBBK(FVector::ZeroVector);
		break;
	default:
		break;
	}

	BlackboardComponent->SetValue<UBlackboardKeyType_Enum>(aiStateKey, static_cast<UBlackboardKeyType_Enum::FDataType>(InaiState));
}
```

<br>


세부 FSM을 실행하기 위한 코드
```
// BTTaskNode_ExcuteAction.h
UCLASS()
class AICONTROLSYSTEM_API UBTTaskNode_ExcuteAction : public UBTTask_BlackboardBase
{
	GENERATED_BODY()
public:
	UBTTaskNode_ExcuteAction();
	virtual EBTNodeResult::Type ExecuteTask(UBehaviorTreeComponent& OwnerComp, uint8* NodeMemory) override;

protected:
	UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = Action)
	FGameplayTag ActionTag;

	UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = Action)
	EActionPriority ActionPriority;

	UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = Action)
	FString ActionContext;

	UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = Action)
	bool bCanStore = false;
};



// BTTaskNode_ExcuteAction.cpp
// BTTask를 통해 AI Character의 Action을 변경합니다
EBTNodeResult::Type UBTTaskNode_ExcuteAction::ExecuteTask(UBehaviorTreeComponent& OwnerComp, uint8* NodeMemory)
{
	EBTNodeResult::Type ResultType = Super::ExecuteTask(OwnerComp, NodeMemory);
	bool IsAttackAction = GET_TAG_SUBSYSTEM()->IsAttackAction(ActionTag);

	// 공격 액션이라면 타겟 방향으로 회전
	if (IsAttackAction)
	{
		if (AActor* TargetActor = HyAIController->GetTargetActorBBK())
		{
			if (!CharacterBase->SetCharacterRotationIfInRange(TargetActor->GetActorLocation(), CharacterBase->EnableTargetRange))
			{
				return EBTNodeResult::Type::Failed;
			}
		}
	}

	if (CharacterBase->TriggerAction(ActionTag, ActionPriority, ActionContext, bCanStore))
	{
		return EBTNodeResult::Succeeded;
	}
}
```
<br>



### 자료

인게임 스크린샷입니다.


Monster BT 세부 내용
![bt_1](https://github.com/user-attachments/assets/04a33159-91e9-424b-8647-fdb9c92b6ef8)

![bt_2](https://github.com/user-attachments/assets/9277d70a-799d-4819-8fbb-1de85b2f8268)

![bt_3](https://github.com/user-attachments/assets/05bdf277-1a5f-44b6-b458-58c6c5d7f95a)




<br>
