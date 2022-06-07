# Combine [Publisher, Subscriber]

## Publisher

타입이 시간에 따라 일련의 값을 전송(transmit)할 수 있음을 선언한다.

Publisher는 하나 이상의 Subscriber인스턴스에게 element를 제공한다.

Publisher는 receive(subscriber:)메소드를 구현해 subscriber를  accept한다. 

## Subscriber

Publisher로부터 input을 받을 수 있는 타입을 선언하는 프로토콜

Subscriber 인스턴스는 Publisher의 element stream의 

relationship의 변경사항을 설명하는 life cycle 이벤트를 받는다.

## 활용

<img width="744" alt="스크린샷 2022-06-07 오전 11 10 08" src="https://user-images.githubusercontent.com/46097621/172280994-9a178b2d-93cb-47b6-9e03-a0798b586c63.png">

Publisher는 위 처럼 여러 종류가 있다.

그 중 Just를 알아보자

        let publisher = Just("TEST")

        let subscriber = publisher.sink { (value) in
            print(value) // "TEST"
        }

publisher가 발행한 "TEST"를 받을 수 있는 Subscriber가 필요한데 sink라는 메소드를 이용하면 된다.

<img width="995" alt="스크린샷 2022-06-07 오전 11 22 29" src="https://user-images.githubusercontent.com/46097621/172282122-3b1b4c0c-8973-41f3-873d-9a4a7b73e64e.png">

위에 보이는것 처럼 sink는 receiveCompletion라는 인터페이스도 있다.

        let publisher = Just("TEST")
        
        let subscriber = publisher.sink(receiveCompletion: { (result) in
            switch result {
            case .finished:
                print("완료") // 2. "완료"
            case .failure(let error):
                print(error.localizedDescription)
            }
        }, receiveValue: { (value) in
            print(value) // 1. "TEST"
        })

출력하면 "TEST"가 먼저 출력되고 나서 "완료"가 출력된다. 

Receive를 완료했다는 의미이다.

<img width="1000" alt="스크린샷 2022-06-07 오전 11 30 40" src="https://user-images.githubusercontent.com/46097621/172283059-0339375b-021a-41d1-a9d9-c7c65572cc30.png">

위의 공식문서를 보면 Publisher를 subscribe하는 방법이 3가지가 있는 것을 볼 수 있다.

### subscribe 메소드를 이용해보자

        class TESTSubscriber: Subscriber {
            typealias Input = String // Input은 subscriber가 받을 값의 종류
            typealias Failure = Never // Failure는 subcriber가 받을 수 있는 error의 종류
                                      // subscriber가 error을 받을 수 없는 경우, Never를 쓴다.

            // 1. subscriber에게 publisher를 성공적으로 구독했음을 알리고 item을 요청할 수 있음
            func receive(subscription: Subscription) {
                print("여기서 구독 시작")
                subscription.request(.unlimited)
            }

            // 2. subscriber에게 publisher가 element를 생성했음을 알림
            func receive(_ input: String) -> Subscribers.Demand {
                print("\(input)")
                return .none
            }

            // 3. subscriber에게 publisher가 정상적으로 또는 오류로 publish를 완료했음을 알림
            func receive(completion: Subscribers.Completion<Never>) {
                print("완료", completion)
            }
        }

Subscriber는 프로토콜이다. 고로 Input, Failure등의 요구하는 프로퍼티와 메소드가 있다.

위의 예제를 하나씩 살펴보자

### 1. subscriber에게 publisher를 성공적으로 구독했음을 알리고 item을 요청할 수 있음

        let publisher = Just("TEST")
        publisher.subscribe(TESTSubscriber())

위 처럼 subscribe가 됐다고 가정하면 1번이 가장먼저 호출될 것이다.

<img width="1017" alt="스크린샷 2022-06-07 오전 11 50 11" src="https://user-images.githubusercontent.com/46097621/172285339-40074d09-2d8e-43d4-8c2f-ba4b4f9e0310.png">

이 메소드의 파라메터의 타입은 Subscription라는 프로토콜인데 

이 subscription은 publisher와 subscriber간의 연결을 나타내는 말그대로 "구독"이다.

이 subscription을 사용해서 publisher에게 item을 요청해야한다.

Subscription프로토콜에는 request라는 메소드가 있는데

이를 통해 subscriber로 부터 publisher에게 요청 할 item의 수를 지정 할 수 있다.

Subscribers.Demand타입이다. 

<img width="987" alt="스크린샷 2022-06-07 오전 11 51 16" src="https://user-images.githubusercontent.com/46097621/172285676-187c3e14-4155-4d4c-94e8-c25a1b7c3399.png">

Subscribers.Demand에는

unlimited, max, none(no elements. max(0)과 같음)가 있다.

        class TESTSubscriber: Subscriber {
            typealias Input = String
            typealias Failure = Never
            
            func receive(subscription: Subscription) {
                print("구독 시작")
                subscription.request(.max(2)) // 2개 까지. ✅
            }
            
            func receive(_ input: String) -> Subscribers.Demand {
                print("\(input)")
                
                return .none
            }
            
            func receive(completion: Subscribers.Completion<Never>) {
                print("완료", completion) ✅ // 출력이 안된다.
            }
        }
        
        let publisher = ["TEST", "TEST2", "TEST3", "TEST4"].publisher
        publisher.subscribe(TESTSubscriber())
        
        // 구독 시작
        // TEST
        // TEST2

TEST와 TEST2 까지만 출력이 된다.

그러나 완료는 출력이 되지 않는다. 왜냐하면 그 뒤로 TEST3, TEST4가 발행되지 않았기 때문이다.

        let publisher = ["TEST", "TEST2",].publisher
        publisher.subscribe(TESTSubscriber())
        
        // 구독 시작
        // TEST
        // TEST2
        // 완료

만약 위 처럼 출력을 하게된다면 완료까지 출력이 가능하다.

### 2. subscriber에게 publisher가 element를 생성했음을 알림








### 참고 자료

https://www.youtube.com/watch?v=StU9EpsvWyM

https://zeddios.tistory.com/925