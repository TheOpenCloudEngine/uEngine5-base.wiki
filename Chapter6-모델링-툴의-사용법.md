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
<br><br><br><br>
![6-13](https://user-images.githubusercontent.com/24219480/38352653-e2d07d04-38ee-11e8-8eff-9a9b95cc33cf.png)
<br>**그림 6-13)인스턴스 각각의 프로세스 정보**
<br><br><br><br>
## 3. 프로세스 변수 설정
***
이렇게 만든 프로세스 정의의 사용자 업무 화면에서는 어떤 작업내용이 요구되지 않았다.

사용자에게 어떠한 데이터를 입력하고 처리할 수 있는 화면을 만들기 위해서

이 프로세스를 개선할 필요가 있다. 이를 위해 “수정” 버튼을 클릭하여

프로세스 디자이너를 실행시키고 변수를 등록한다. 그림 6-15와 같이 상단 중앙

[AZ VARS] 버튼을 클릭하여 프로세스 변수 창을 띄운 뒤 [+ADD] 버튼을 클릭한다.
<br><br><br><br>
![6-14](https://user-images.githubusercontent.com/24219480/38352785-3f272e4a-38ef-11e8-9237-e49ff67f697b.png)
<br>**그림 6-14) 프로세스를 개선하기 위해 ‘수정’버튼을 클릭**
<br><br><br><br>
[New 프로세스 변수] 창에서 **<그림 6-15>** 과 같이 프로세스 변수를 등록한다.
<br><br><br><br>
![6-15](https://user-images.githubusercontent.com/24219480/38352829-663fd8a6-38ef-11e8-98ce-3a10ea69265b.png)
<br>**그림 6-15) 변수 등록**
<br><br><br><br>
**<그림 6-16>** 에서 처럼 [Process Variables] 창에

하나의 프로세스 변수가 등록된 것을 확인할 수 있으며 내용을 보고 싶을 때는

해당 변수에서 마우스 왼쪽 더블클릭을 통해 확인 할 수 있다.
<br><br><br><br>
![6-16](https://user-images.githubusercontent.com/24219480/38352891-9f240bc4-38ef-11e8-8075-8dc5d27dde6b.png)
<br>**그림 6-16) 변수 등록 확인**
<br><br><br><br>
이렇게 등록한 프로세스 변수를 장애처리 액티비티의 속성으로 설정하기 위해

장애입력 User task를 더클 클릭하여 **<그림 6-17>** 과 같이

앞서 생성한 프로세스 변수인 “문제유형”변수를 매핑 추가해준다. 
<br><br><br><br>
![6-17](https://user-images.githubusercontent.com/24219480/38352926-c5800926-38ef-11e8-88fb-38bc7916e39c.png)
![6-17](https://user-images.githubusercontent.com/24219480/38352929-c85f7aa0-38ef-11e8-85a1-56702b3da317.png)
<br>**그림 6-17) Activity에 변수 추가**
<br><br><br><br>
변수가 추가되어 변경된 프로세스 정의를 적용하기 위해 다시 우측 상단 저장버튼을 눌러준다.

다시 Designer list에서 장애입력프로세스를 선택하여 [실행]버튼을 누른다.
<br><br><br><br>
![6-18](https://user-images.githubusercontent.com/24219480/38353038-2e5f8d7c-38f0-11e8-9e2a-6c4dbaa032a8.png)
<br>**그림 6-18) 변수 설정 후 실행**
<br><br><br><br>
**[그림 6-19]** 과 같이 문제유형에 입력 창이 생겼으며 System을 입력하고 작업을 완료한다.
<br><br><br><br>
![6-19](https://user-images.githubusercontent.com/24219480/38353071-4a8ef9c4-38f0-11e8-93e0-ccd922bf2ca1.png)
<br>**그림 6-19) 변수 입력 화면**
<br><br><br><br>
Instances 탭 클릭 후 완료된 프로세스를 들어간 뒤 VARIABLES버튼을 클릭해보면

해당 프로세스 변수 정보를 볼 수 있다. [그림 6-20]과 같다.
<br><br><br><br>
![6-20](https://user-images.githubusercontent.com/24219480/38353102-64c8fd1c-38f0-11e8-85d0-f810a7e43456.png)
<br>**그림 6-20) 완료 프로세스 변수 정보**
<br><br><br><br>

## 4. 기초 예제 프로세스
***

#### 4.1 목표 예제 프로세스

우리 조직에 새로운 업무 프로세스가 생겼다고 생각해 보자.

그 업무는 장애처리 프로세스 (이하 Trouble-Ticket Process)로서,

우리 조직이 운영하고 있는 전산시스템을 활용하고 있는 사용자들 중에

시스템에 대한 장애를 겪으면, 그 장애를 신고하고 유관부서의 사람들이

그 문제를 해결한 후 피드백 하는 내용이다.
<br><br><br>
#### 4.2 프로세스 시나리오
1. 장애를 발견한 사용자가 먼저 장애를 신고함 

2. 장애처리 매니저가 장애상황을 읽고 그 문제를 해결할 수 있는 적절한 사람에게 장애신고 내용을 포워딩함

3. 담당자가 장애 처리를 한 후 완료내역을 입력

4. 그 완료내역은 자동적으로 장애를 신고한 사람에게 메일로 피드백의 단계로 진행되게 된다.

   다음은 그 업무의 각 단계를 도식화 한 것이다.

<br><br><br><br>
![6-21](https://user-images.githubusercontent.com/24219480/38353589-d6ff8b52-38f1-11e8-965c-638c00307b41.png)
<br>**그림 6-21) Trouble-Ticket 프로세스**
<br><br><br><br>
#### 4.3 프로세스 정의
 로그인 한 후 테스트할 프로세스 그룹 이름인 ‘Trouble-Ticket’으로 입력하여

폴더를 추가하고 New Process를 해줍니다.

화면이 열리면 이제 Trouble-Ticket Process를 모델링 할 준비가 된 것입니다.

모델링의 단계는 

**1) 참여자 Role 정의**<br>
**2) 프로세스 변수 정의**<br>
**3) 프로세스 흐름 정의**

로 크게 나눌 수 있으며 각 단계는 필요에 따라 병행하면서 작업하게 된다.

* **참여자 정의** <br>
참여자 정의는 프로세스에 참여하는 역할 들을 정의하는 단계입니다.<br>현재의 예제인 Trouble-Ticket Process에서의 역할은

    **1) User: 장애 신고자**<br>
    **2) Manager: 장애업무를 라우팅할 장애 관리자**<br>
    **3) right Person: 부여된 장애업무를 실제로 처리할 장애 처리자**

로 선언할 수 있다. 아래 화면은 이러한 역할을 등록하는 과정을 보여준다.
<br><br><br><br>
![6-22](https://user-images.githubusercontent.com/24219480/38353881-cce1d494-38f2-11e8-88f3-989b3d53122e.png)
<br>**그림 6-22) 참여자 Role 정의 화면**
<br><br><br><br>
1. Role Line을 Drag&Drop으로 패널에 놓는다.
2. Role을 왼쪽 클릭 후 오른쪽 나오는 메뉴를 통해 분할 해준다.
3. 분할된 Role을 각각 더블클릭 후 롤 명을 지정해 준다.
이와 같은 방식으로 User, Manager, right Person 참여자를 설정한다.

|참여자ID|참여자 명칭(화면출력용)|
|:---:|:---:|
|User|User|
|Manager|Manager|
|rightperson|rightperson|