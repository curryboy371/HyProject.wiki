# CollisionSystem

## 요약

- Attack과 관련된 Collision 기능을 담당하는 모듈


## 소개

HyFramework Plugin의 Sub Module입니다.
Attack, Hit와 관련된 충돌 처리를 담당하고, Damage Event를 캐릭터에 호출하는 기능을 수행합니다.

## 기능




### 충돌 처리

고민하는게..

weapon 마다 크기가 다른데 어떻게 처리할지

일단 콜라이더를 가지고 있지 않아.
충돌 시점에 콜라이더를 생성하는 거라고 봐야함.
음 무기 특성상 start end 잡아주는게 깔끔하긴한데.

collisionsystem에서 스스로 알 수 있는 정보는 
캐릭터 mesh의 소켓 정보이고
기본적으로 weapon에 대해서는 알 수 없음.

그럼 캐릭터에서 component tick이 돌기 전에 update를 해줌?
소켓이 정보가 아닌 vector3를 들고 직접 tick에서 update 해주는 방식?

웬만하면 소켓 정보를 사용하고파. 
그러면 start end 지정해서 direction 방향 받아서 
start 좌표 가지고 더해야지

그럼 망치같은 충돌체는?
별도 처리가 필요하겠네.


start 소켓은 잡아주는게 맞고
end를 지정해서 무기 길이만 가지고 처리함?


기본적인 충돌 처리 방식

NotifyState를 통해 구간

프레임 딜레이에 따른 충돌 패스 현상



### Base Class



### Category Logging





<br>
