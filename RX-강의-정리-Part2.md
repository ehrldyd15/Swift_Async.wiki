# 핵심내용

## 3교시 (1:07:46 ~ 1:24:00)

### Marvel을 보면서 Operator를 이해해 보자

### Just

<img width="502" alt="스크린샷 2022-06-02 오전 9 30 00" src="https://user-images.githubusercontent.com/46097621/171523276-3c893f3a-6123-482c-99af-948597e6e2ec.png">

Data를 Just라는 Operator에 넣으면 Observable이 생성되고 Complete(세로짝대기)된다.

### From

<img width="527" alt="스크린샷 2022-06-02 오전 9 34 10" src="https://user-images.githubusercontent.com/46097621/171523491-147e8c8d-4bb4-4db5-8caa-bc9a98f60305.png">

배열 Data를 From에 넣으면 배열안에 있는 오브젝트들이 하나씩 순서대로 나오고나서 Complete된다.

### Map

<img width="517" alt="스크린샷 2022-06-02 오전 9 50 06" src="https://user-images.githubusercontent.com/46097621/171524762-1e609e37-a9d8-4773-8abf-9d6c3143fd2a.png">

Map은 위 아래 다 Observable이다

Map은 처음부터 쓸 수 있는게 아니라 기존 Observable이 있어야 다음 Observable과 연결해서 쓸 수 있다.

### Filter

<img width="515" alt="스크린샷 2022-06-02 오전 9 55 54" src="https://user-images.githubusercontent.com/46097621/171525228-0998587b-2e95-440b-b0ed-e5b5f9b53dea.png">

### ObserveOn

<img width="509" alt="스크린샷 2022-06-02 오전 10 00 11" src="https://user-images.githubusercontent.com/46097621/171525965-ac98cdf6-e9ed-430d-9489-ab9cee8d08af.png">

마찬가지로 위 아래가 Observable인데 

검은색 스레드를 ObserveOn을 이용해서 주황색 스레드로 바꾸면 

ObserveOn 밑에 줄 부터 주황색 스레드가 적용된다.

<img width="510" alt="스크린샷 2022-06-02 오전 10 00 33" src="https://user-images.githubusercontent.com/46097621/171526290-df2c2740-d8ca-4fe0-af3e-545f79647639.png">

ObserveOn을 이용해서 주황색으로 스레드 변경 후 

SubscribeOn으로 스레드를 파란색으로 변경해도 그 밑으로는 적용이 안된다.

맨위의 파란색 스레드 부터 적용되기 때문이다.

ObserveOn은 다음줄부터 영향을, SubscribeOn은 첫째줄에 영향을 준다라고 이해하면 좋겠다.

        _ = downloadJson(MEMBER_LIST_URL)
            .subscribeOn(ConcurrentDispatchQueueScheduler(qos: .default)) ✅  //위치 상관없음
            .map { json in json?.count ?? 0 }
            .filter { cnt in cnt > 0 }
            .map { "\($0)" }
            .observeOn(MainScheduler.instance)
            .//subscribeOn(ConcurrentDispatchQueueScheduler(qos: .default)) ✅  //위치 상관없음
            .subscribe(onNext: { json in
                self.editView.text = json
                self.setVisibleWithAnimation(self.activityIndicator, false)
            })

default qos를 갖는 DispatchQueue 스레드에서 코드가 처음부터 실행이 된다.

map, filter 들도 마찬가지로 Concurrent 스레드에서 실행이 된다.

observeOn으로 메인스레드로 바꾸고 나서는 subscribe가 메인스레드에서 실행이 된다.

여기서 중요한 점은 subscribeOn은 위치와 상관이 없다. 

어디에 있든 첫번쨰 어떤 스레드에서 동작할거냐를 지정해주기 때문이다.

### Last

<img width="510" alt="스크린샷 2022-06-02 오전 10 40 39" src="https://user-images.githubusercontent.com/46097621/171529470-3f19e129-aa94-4666-ae6b-74b86c76df5c.png">

위의 Observable에서 Complete가 되어야 마지막 데이터를 전달해준다.

### Buffer

<img width="527" alt="스크린샷 2022-06-02 오전 10 45 47" src="https://user-images.githubusercontent.com/46097621/171529861-b5311305-72d5-466a-ac60-e9306c370bec.png">

Buffer에 3을 주면 데이터들이 3개씩 묶여서 나온다.

### Scan

<img width="523" alt="스크린샷 2022-06-02 오전 10 49 23" src="https://user-images.githubusercontent.com/46097621/171530137-102350d2-f411-4adc-816c-e8f13f8d1737.png">

x = 방금 내려 보낸 데이터

y = 새로들어온 데이터

즉, 

0(방금 방출된 데이터 없음) + 1 = 1(방출)

1(방금 방출된 데이터) + 2(새로들어온 데이터) = 3(방출) 

3(방금 방출된 데이터) + 3(새로들어온 데이터) = 6(방출)

6(방금 방출된 데이터) + 4(새로들어온 데이터) = 10(방출)

10(방금 방출된 데이터) + 5(새로들어온 데이터) = 15(방출) 

Complete


**참고자료**

git: https://github.com/iamchiwon/RxSwift_In_4_Hours

youtube: https://www.youtube.com/watch?v=iHKBNYMWd5I