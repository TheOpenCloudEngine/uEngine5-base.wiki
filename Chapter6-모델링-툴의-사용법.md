## 1. 프로세스 정의 만들기
-----------------------------------
프로세스 관리자는 프로세스 정의를 작성하기 전에

해당 정의가 포함 될 폴더를 새롭게 생성해야 한다.
<br><br><br><br>
![1](https://user-images.githubusercontent.com/24219480/38348122-f47f48c8-38da-11e8-9b99-17c12e5f612d.png)<br>
**그림 6-1) 새로운 폴더 생성**
<br><br><br><br>
새 폴더를 생성하기 위해 **<그림 6-1>** 에서와 같이
* 우측 상단 +에 마우스를 올린 후 New Folder를 클릭한다
* “패키지 명”란에 패키지 명을 입력하면 새로운 폴더가 생성된다
* 폴더 이름을 (여기서는 Test로 생성하였음) 입력한다.
<br><br><br><br>
![6-2](https://user-images.githubusercontent.com/24219480/38348313-04afe08a-38dc-11e8-9382-3c851f22454a.png)<br>
**그림 6-2) 폴더 생성 확인**
<br><br><br><br>
**<그림 6-2>** 에서와 같이 Test 폴더가 생성된 것을 확인 할 수 있다.

폴더를 생성하였으면 그 안에 새로운 프로세스 정의를 작성하기 위해

다시 Test폴더를 더블 클릭한 뒤 [+버튼] > [New Process]를 클릭하면

**<그림 6-3>** 과 같은 프로세스 디자이너가 실행된다.
<br><br><br><br>
![6-3](https://user-images.githubusercontent.com/24219480/38348885-677e4eba-38df-11e8-89c9-62936c113f7d.png)<br>
**그림 6-3) 프로세스 디자이너**
<br><br><br><br>
프로세스 디자이너의 왼쪽 영역에는 여러 종류의 Activity Type들로 구성되어 있고

이 영역을 액티비티 타입 팔레트라고 한다. 이 타입들을 프로세스 플로우 차트 영역으로

Drag & Drop 하면 그림 6-5처럼 추가되는 모습을 볼 수 있다.
<br><br><br><br>
![6-4](https://user-images.githubusercontent.com/24219480/38349098-6a8fc894-38e0-11e8-83f9-9b0dadde81d7.png)<br>
**그림 6-4) Activity Type**
<br><br><br><br>
**[그림 6-5]** 와 같이 선택한 Activity가 프로세스 디자이너의 중앙의 프로세스 플로우 챠트영역에 추가된다.
<br><br><br><br>
![6-5](https://user-images.githubusercontent.com/24219480/38349138-9bdf01b2-38e0-11e8-94d8-23c8b01fe407.png)<br>
**그림 6-5)일반사람업무 추가**
<br><br><br><br>
추가된 액티비티를 삭제할 때는 삭제하고자 하는 액티비티가 선택된 상태에서

[Delete] 키를 누르거나 마우스 좌클릭하여 나오는 휴지통 버튼을 눌러 삭제 할 수 있다.

선택된 액티비티에 속성을 설정하기 위해선 프로세스 플로우 차트에 추가된 User Task업무

액티비티를 더블클릭하면 프로세스 디자이너의 오른쪽 영역에 업무에 관련된 속성을 설정 할 수 있다.

User Task 액티비티 명을 장애입력이라고 적어준다.

역할 설정을 위해 role을 하나 올려준다. 롤 명은 Initiator로 설정하고 어두운 화면을 클릭하면

자동 저장된다. 그 후 만들었던 액티비티들을 모두 role 위로 올려주면 적용이 완료된다.
<br><br><br><br>
![6-6](https://user-images.githubusercontent.com/24219480/38350839-20d38cb0-38e8-11e8-8ea6-f8ef453727e9.png)
![6-6](https://user-images.githubusercontent.com/24219480/38350857-314ec51e-38e8-11e8-9c35-142d84f3d3f6.png)<br>
**그림 6-6) 업무 속성**
<br><br><br><br>

## 2. 프로세스 실행시키기
***
Process Name을 subTest로 입력해준 뒤 우측 상단 저장을 클릭해준다.
<br><br><br><br>
![6-8](https://user-images.githubusercontent.com/24219480/38351040-e1ec9798-38e8-11e8-8854-5089a7af2033.png)
![6-8](https://user-images.githubusercontent.com/24219480/38351052-ed09ad78-38e8-11e8-8467-7e23bac5beaf.png)<br>
**그림 6-8) 프로세스 정의 생성 확인**
<br><br><br><br>
이렇게 생성한 프로세스가 저장되었는지 확인한 뒤 실행시켜보기 위해 **<그림 6-9>** 와 같이 시작을 눌러주거나

수정에 들어가 실행버튼을 클릭해준다.
<br><br><br><br>
![6-9](https://user-images.githubusercontent.com/24219480/38352315-bc4f28f2-38ed-11e8-8292-b1d583feb695.png)
![6-9](https://user-images.githubusercontent.com/24219480/38352322-c393f23c-38ed-11e8-98b4-dccad4f1c21b.png)<br>
**그림 6-9) 프로세스 시작**
<br><br><br><br>
**<그림 6-10>** 은 진행중인 업무의 화면을 보여주고 있다.

[확인]버튼을 누르면 해당 워크아이템을 마치게 됩니다. 

지금까지 만든 프로세스는 하나의 액티비티만을 가지고 있으므로

해당 워크아이템을 마치게 되면 전체 프로세스가 종료 됩니다.
<br><br><br><br>
![6-10](https://user-images.githubusercontent.com/24219480/38352461-3ce5d934-38ee-11e8-8c57-cadd48795d3a.png)
![6-10](https://user-images.githubusercontent.com/24219480/38352470-45c9fe4a-38ee-11e8-9304-842414e2d382.png)
<br>**그림 6-10) 진행중인 워크아이템 화면**
<br><br><br><br>
**<그림 6-11>** 은 종료된 워크아이템의 결과화면이다.

종료된 프로세스나 진행 중인 프로세스의 실행정보를 확인하기 위해서는

프로세스 매니저를 다시 선택하면<그림 6-12>처럼 확인할 수 있다.

(이렇게 실행된 형태의 프로세스를 “프로세스 인스턴스”라 부른다.)
<br><br><br><br>
![6-11](https://user-images.githubusercontent.com/24219480/38352531-78eca836-38ee-11e8-8069-e055e151ac39.png)
<br>**그림 6-11) 완료된 워크아이템의 화면**
<br><br><br><br>
**<그림 6-12>** 는 현재 실행되고 있거나 종료된 프로세스 인스턴스의 정보를 보여주고 있다. 앞서 종료한 장애입력 인스턴스의 실행내역을 확인 하기 위해서 박스로 표시한 해당 인스턴스를 클릭한다.
<br><br><br><br>
![6-12](https://user-images.githubusercontent.com/24219480/38352582-a9c725d0-38ee-11e8-8957-9a9b1cc37c64.png)
<br>**그림 6-12) 프로세스 인스턴스 목록**
<br><br><br><br>
**<그림 6-13>** 은 완료된 장애처리 프로세스의 실행내역을 보여주고 있다. 인스턴스의 실행한 단계를 플로우차트로 모니터링 할 수 있으며 탭 메뉴 별로 프로세스 변수, 프로세스 참여자 정보들을 확인 할 수 있다.