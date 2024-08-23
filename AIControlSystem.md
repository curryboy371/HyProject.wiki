# AIControlSystem

## 요약

- AI 컨트롤을 위한 모듈
- FSM 모듈 ActionsSystem을 참조하여 FSM과 BT를 함께 사용함

## 소개

정리중...

BT는 고수준의 의사 결정을 내리고 상태를 변경시킴
FSM은 저수준의 의사를 결정하여 이것을 처리하고, BT의 blackboard를 업데이트함

이게 맞나? BT AI에서 필요한 동작은 플레이어 상태와는 상관없ㅇ어
그럼 상태와 분리한다면 애니메이션도 따로 만들어줘야함? 

음.. 그럼 ai action은 애니메이션만 재생해주고 상태만 판별하게 구분한다?
그리고 나머지는 aicontrpoll에서 처리하고?
이게 맞는 것 같은데?

그럼 결국 태그가 필요함.
ai도 태그가 필요하고 action 모듈도 필요한 상황.
태그 시스템 기반 프레임워크이니 core에 서브시스템으로 옮기도록 하자.



## 기능


### Base Class



### Category Logging





<br>
