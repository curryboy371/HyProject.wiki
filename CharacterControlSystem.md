# CharacterControlSystem

## 요약

- 캐릭터 애님, 무브먼트 기능 모듈
- 애니메이션 레이어화

## 소개

HyFramework Plugin의 Sub Module입니다.

Framework에서 애니메이션 로코모션, 캐릭터 무브먼트 기능을 담당하는 모듈입니다. 


## 기능


### 애니메이션 레이어화

무기 종류, Equip 상태에 따라 달라지는 같은 동작의 애니메이션들을 Layer화 하여 교체하며 사용할 수 있도록 애니메이션 레이어를 적용했습니다.

레이어 인터페이스는 다음과 같이 정의했습니다. 

![anim_layer_interface](https://github.com/user-attachments/assets/bf552300-ab3b-4ea4-9fa9-2b9c1024ebba)



Character에서 설정할 AnimationInstace의 Locomotion Anim Graph는 Layer Interface를 상속받아 만들었습니다.

![image](https://github.com/user-attachments/assets/be6d423c-c471-421b-b448-26c9ff040c40)



레이어 별로 Class를 만들어 레이어에 맞는 애니메이션을 세팅했습니다.

![image](https://github.com/user-attachments/assets/dff7e20f-9c31-422b-bc09-4764ac12dac6)






캐릭터의 AnimInstance에서 Layer를 Tag와 함께 설정하여 인게임에서 캐릭터의 상태에 따라 Anim Layer를 교체합니다.

![image](https://github.com/user-attachments/assets/b0f052da-aa76-468a-99ff-19d3efa01138)


```
// AnimInstance.h
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Hy | CControl | Layer")
TArray<FHyAnimEquipLayerSet> EquipLayers;

// Instances
UPROPERTY(BlueprintReadOnly, Category = "Hy | CControl | Layer")
TObjectPtr<class UHyAnimEquipLayer> CurEquipLayerInst;


// Animinstance.cpp
// Equip Layer를 변경하는 함수
void UHyAnimInstance::SetEquipLayer(const FGameplayTag& InEquipTag)
{
    if (FHyAnimEquipLayerSet* FindEquipLayer = EquipLayers.FindByKey(InEquipTag))
    {
        if (FindEquipLayer->EquipLayer)
        {
            if (CurEquipLayerInst)
            {
                CurEquipLayerInst->OnDeactivated(); // Layer Deactive
            }

            CharacterStateData.TagName = InEquipTag;
            CharacterStateData.SetCombatMode(CharacterDefaultTagSet.CombatEquipTag == CharacterStateData.TagName);

            LinkAnimClassLayers(FindEquipLayer->EquipLayer);

            CurEquipLayerInst = Cast<UHyAnimEquipLayer>(GetLinkedAnimLayerInstanceByClass(FindEquipLayer->EquipLayer));
            if (CurEquipLayerInst)
            {
                CurEquipLayerInst->OnActivated(); // Layer Active
            }
        }
    }
    else
    {
        ERR_V("EquipLayer is not found");
    }
}
```


### 애니메이션 기타 기능

Animation Modifier


Start, Stop 모션에서는 애니메이션에 Distance 값을 추가하고, 

Animation Sequnce Evaluator, Distance Match로 Movement에서 미끄러지는 현상이 자연스럽게 일어나도록 수정했습니다.

![image](https://github.com/user-attachments/assets/04aad9d7-69dd-4e0b-99e0-d0539ef3f77b)


FootSyncMarker값을 추가하여 Animation State 변경간 발 동작이 동기화 되도록 했습니다 
![image](https://github.com/user-attachments/assets/b1ab2e72-519b-4a8c-9556-3f55db5d4962)


![image](https://github.com/user-attachments/assets/5b6d043c-c2f2-4f6e-8745-208170590da0)
<br>

