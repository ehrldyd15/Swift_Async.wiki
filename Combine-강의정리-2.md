## 실전예제

ID, PASS 입력과 일치여부를 viewModel과 연계하여 연습해보자

![스크린샷 2022-06-08 오전 11 37 03](https://user-images.githubusercontent.com/46097621/172519197-45753410-10b5-44a1-a87b-fd47cb2da8e7.png) 

우선 텍스트필드의 입력값을 감지하여 publisher를 생성하여 값을 보내준다

![스크린샷 2022-06-08 오전 11 40 20](https://user-images.githubusercontent.com/46097621/172519574-6ae59d1b-5145-40a6-b928-21e9dcb20280.png)

각 텍스트 필드에서 extension으로 만들어둔 퍼블리셔가 내보내는 이벤트를 뷰모델의 프로퍼티가 구독신청을 한다.

![스크린샷 2022-06-08 오전 11 40 20](https://user-images.githubusercontent.com/46097621/172520180-7e5acf68-bf3d-499a-a94b-449c882d692e.png)

메모리 관리를 위하여 Set<AnyCancellable>을 활용하여 .store 해준다.

![스크린샷 2022-06-08 오전 11 45 27](https://user-images.githubusercontent.com/46097621/172520622-cb34a321-db97-419c-9505-56b23ace5fab.png)

나중에 생성되는 프로퍼티이므로 lazy를 붙여준다.

passwordInput이나 passwordConfirmInput의 값변경이 생길때마다 퍼블리셔로 값을 Bool타입으로 보내준다.

![스크린샷 2022-06-08 오전 11 45 27](https://user-images.githubusercontent.com/46097621/172520838-f1a52aec-f134-4feb-a445-4c16463e5330.png)

뷰모델에서 생성된 퍼블레셔가 보내준 값을 버튼이 구독을 하고 있다가 extension으로 만들어 둔 로직에 의하여 색갈 변경을 한다.

![스크린샷 2022-06-08 오전 11 50 59](https://user-images.githubusercontent.com/46097621/172521219-93cf3941-7737-4a85-b078-11aa0f73085c.png)

![스크린샷 2022-06-08 오전 11 50 07](https://user-images.githubusercontent.com/46097621/172521228-06d0d6e1-89e8-4e75-91df-edde34df2114.png)


### 참고자료 

https://www.youtube.com/watch?v=wkTIgWFmYQ4&t=414s