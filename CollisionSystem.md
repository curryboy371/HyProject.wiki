# CollisionSystem

## 요약

- Attack과 관련된 Collision 기능을 담당하는 모듈


## 소개

HyFramework Plugin의 Sub Module입니다.
Attack, Hit와 관련된 충돌 처리를 담당하고, Damage Event를 캐릭터에 호출하는 기능을 수행합니다.

## 기능

### Component화

캐릭터 단위로 Attack Collision을 관리해야하므로 Collision System을 Actor Component화 하여 캐릭터에 추가하여 사용했습니다.


```
// character.h
UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Hy | Component")
TObjectPtr<class UHyCollisionSystemComponent> CollisionSystemComp;


// character.cpp
CollisionSystemComp = CreateDefaultSubobject<UHyCollisionSystemComponent>(TEXT("CollisionSystemComp"));
if (!CollisionSystemComp)
{
	ERR_V("CollisionSystemComp is not set.");
}
```

### Sweep 충돌

주 충돌은 UE Sweep충돌을 사용했습니다. 

최초에는 Collider를 소켓에 달아두고 Overlapped Event로 충돌체크 하였으나, 

추가한 collider 계속 가지고 있으면서 collider의 enable on off가 계속 일어나고, 중복 충돌을 처리해야하는 경우 overlapp되고 있는 중에는 발생하지 않아 다시 off, on 을 해야하는 비효율적인 문제가 있어 sweep 으로 변경하였습니다. 

sweep 충돌에서는 Collision Channel으로 충돌 객체 종류를 지정하고, Param에서 AddIgnoredActor으로 중복 충돌을 쉽게 처리할 수 있었습니다.

```
// CollisionSystemComponent.cpp
// Attack State가 On인 경우 Tick Component에서 공격 구간동안 Attack Collision 실행
for (const FGameplayTag& ColliderTag : CurAttackCollisionSet.AttackColliderTags)
{
	// 공격 가능한 유닛 초과
	if (RemainAttackableCount <= 0)
	{
		break;
	}

	// 이미 공격이 완료된 Collider Tag 체크
	if(AttackCompletionTags.Contains(ColliderTag))
	{
		continue;
	}

	if (FColliderTraceInfo* ColliderTraceInfo = AttackColliderTraceInsts.FindByKey(ColliderTag))
	{
		const FVector StartLocation = MeshComp->GetSocketLocation(ColliderTraceInfo->StartSocket);
		const FVector EndLocation = MeshComp->GetSocketLocation(ColliderTraceInfo->EndSocket);

		FTraceData TraceData(StartLocation, EndLocation, ColliderTraceInfo->Radius, ColliderTraceInfo->Height);

		FHitResult HitResult;
		bool bRes = SweepSingle(TraceData, CollisionMainParams, false, HitResult);
		if (bRes)
		{
			CollisionMainParams.AddIgnoredActor(HitResult.GetActor()); // 이미 충돌 시도한 객체는 더이상 충돌하지 않도록
		
			if (TakeDamage(ColliderTag, CurAttackCollisionSet.TagName, HitResult))
			{
				ApplyAttackImpact(HitResult, CurAttackCollisionSet);
				AttackCompletionTags.Add(ColliderTag);
				--RemainAttackableCount;
				bSucessHit = true;
			}
		}
	 
	}
}

```

### Animation Noti 기반 체크

애니메이션 특정 프레임, 혹은 프레임 구간에서 충돌 처리가 필요하므로 

Animation Notify, NotiState에서 충돌을 실행 or On Off 하도록 구현하였습니다.

```
// Notify State로 Attack Collision On&Off
void UHyAnimNotifyState_Attack::NotifyBegin()
{
        ...
	if (ICollisionCharacterInterface* CollisionInterface = Cast<ICollisionCharacterInterface>(MeshComp->GetOwner()))
	{
		CollisionInterface->EnableAttackCollider(AttackCollisionSet);
	}
}
void UHyAnimNotifyState_Attack::NotifyEnd()
{
	if (ICollisionCharacterInterface* CollisionInterface = Cast<ICollisionCharacterInterface>(MeshComp->GetOwner()))
	{
		CollisionInterface->DisableAttackCollider();
	}
}


// Notify로 Frame Attack Collider 충돌 실행
// 주로 타겟을 강제 Attack 하는데 사용
void UHyAnimNotify_Attack::Notify()
{
	if (ICollisionCharacterInterface* CollisionInterface = Cast<ICollisionCharacterInterface>(MeshComp->GetOwner()))
	{
		CollisionInterface->NotifyAttackCollider(AttackCollisionSet);
	}
}

```


### TODO 

1. 프레임 드랍시 Collision Passing

애니메이션 프레임 기반으로 동작하기 때문에 빠르게 공격을 휘두를 때 프레임이 떨어진다면 적 캐릭터의 캡슐을 공겨 콜라이더가 통과해버리는 버그가 발생하게 됩니다.

이전 프레임과 이후 프레임을 보간하여 충돌이 부족한 부분을 채워보려고 하였으나 공격 스윙의 각도가 커질 수록 보간이 무의미해진다는 결과를 확인했습니다.

![image](https://github.com/user-attachments/assets/30b77c9f-c53c-4309-ab0e-ba163af5503f)






<br>
