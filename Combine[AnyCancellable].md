# Combine[AnyCancellable]

Cancellable은 프로토콜이다.

정의는 activity 또는 action이 취소(cancellation)를 지원함을 나타내는 프로토콜이라고 한다.

cancel()을 호출하면 할당 된 모든 리소스가 해제된다.
 
타이머, 네트워크 액세스, 디스크 IO와 같은 부작용을 막는다.

![스크린샷 2022-06-07 오후 4 03 32](https://user-images.githubusercontent.com/46097621/172317223-6e1822be-2941-4d10-8d3b-acea1c6a150a.png)

AnyCancellable은 프로토콜은 아니고 class다.

AnyCancellable은 취소 되었을 때, 제공된 closure를 실행하는 type-erasing cancellable object다.

Subscriber 구현에서는 이 타입을 사용해서 caller가 publisher를 취소할 수 있지만, 

Subscription 객체를 사용하여 item을 요청할 수 없는 "cancellation token"을 제공할 수 있다.
 
AnyCancellable 인스턴스는 deinitialized될 때 자동으로 cancel()을 호출한다.

cancel()을 명시적으로 호출해보자

    let subject = PassthroughSubject<Int, Never>()
    
    let subscriber = subject.sink(receiveValue: { value in
        print(value)
    })
    
    subscriber.cancel()
    subject.send(1) ✅

이때 cancel()을 했기 때문에 send(1)을해도 아무 반응이 없을 것이다.

AnyCancellable의 생성자는 cancel()이 호출될 때 실행할 closure를 받는데, sink에서...알아서 넣을까?

![스크린샷 2022-06-07 오후 4 10 05](https://user-images.githubusercontent.com/46097621/172318135-b2734f3d-b81e-40ba-86f2-033569f45dec.png)

실제로 subscriber를 dump해보면

![스크린샷 2022-06-07 오후 4 10 52](https://user-images.githubusercontent.com/46097621/172318252-f7be4311-6ad8-486c-880a-8ff5c4bb0965.png)

cancel 후에는 

![스크린샷 2022-06-07 오후 4 10 57](https://user-images.githubusercontent.com/46097621/172318320-983a87d5-984c-40ae-8551-61ef067c33a0.png)

위 처럼 nil이 나온다.

cancel되었을 때 내 closure를 실행시키는 방법은 후반부에서 다루도록 하자

먼저 Cancellable의 store(in: ) 메소드를 보도록 하자

![스크린샷 2022-06-07 오후 4 12 04](https://user-images.githubusercontent.com/46097621/172318723-c2ec3c9e-803d-4487-b986-a39f49e92251.png)

    var bag = Set<AnyCancellable>()
    
    let subject = PassthroughSubject<Int, Never>()
    
    subject
        .sink(receiveValue: { value in
            print(value)
        })
        .store(in: &bag)

store메소드안에 보면 파라미터의 타입이 Set<AnyCancellable>인걸 볼 수 있다.

간단히 말해 Set<AnyCancellable>을 생성해주고 그냥 store에 넘겨주면 된다.

그럼 Subscription객체를 이용해서 취소되었을 때 내가 실행하고 싶은 closure를 실행하는 방법을 알아보자

    class TESTSubscriber: Subscriber {
        
        typealias Input = String
        typealias Failure = Never
        
     ✅ var subscription: Subscription? ✅
        
        func receive(subscription: Subscription) {
            subscription.request(.unlimited)
        }
        
        func receive(_ input: String) -> Subscribers.Demand {
            return .unlimited
        }
        
        func receive(completion: Subscribers.Completion<Never>) {}
        
    }

위 예제에서 눈여겨 봐야할 것은 subscription 변수이다.

subscription 역시 프로토콜이고, subscription은 cancellable을 채택하고 있다.

그럼 custom Subscription 타입을 만들어보자

    final class TESTSubscription: Subscription {
        
        private let cancellable: Cancellable
        
        init(_ cancel: @escaping () -> Void) {
            self.cancellable = AnyCancellable(cancel)
        }
        
        func request(_ demand: Subscribers.Demand) {}
        
        func cancel() {
            self.cancellable.cancel()
        }
        
    }

그럼 TESTSubscription 인스턴스를 만들어서 TESTSubscriber의 subscription에 넣어보자

    let subject = PassthroughSubject<String, Never>()
    let subscriber = TESTSubscriber()
    
    subject.print("테스트").subscribe(subscriber)
    
    subscriber.subscription = TESTSubscription({
        print("취소")
    })
    
    subject.send("TEST1")
    subject.send("TEST2")
    
    subscriber.subscription?.cancel()

아래와 같은 결과를 얻을 수 있다.

![스크린샷 2022-06-07 오후 4 26 45](https://user-images.githubusercontent.com/46097621/172321157-096f33b6-61a9-43bf-8ea3-90e9b8577bed.png)

내가 넣은 클로져가 실행이 된다.

하지만 위와같은 과정은 너무 귀찮다....

Apple에서 제공해주는 subscriber를 만들어주는 sink..를 가지고 cancel이 여부를 어떻게 판별할 수 있을까?

## handleEvent라는게 있다!!

"Performs the specified closures when publisher events occur."

publisher 이벤트가 발생 할 때 지정한 closure를 수행한다.

    let subject = PassthroughSubject<String, Error>()
    
    let subscriber = subject.handleEvents(receiveSubscription: { (subscription) in
        print("Receive Subscription") // 2
    }, receiveOutput: { output in
        print("Receive Output : \(output)") // 3
    }, receiveCompletion: { (completion) in
        print("Receive Completion")
        switch completion {
        case .finished:
            print("finished")
        case .failure(let error):
            print(error)
        }
    }, receiveCancel: {
        print("Receive Cancel")
    }, receiveRequest: { demand in
        print("Receive Request: \(demand)") // 1
    }).sink(receiveCompletion: { (completion) in
        switch completion {
        case .finished:
            print("finished")
        case .failure(let error):
            print(error)
        }
    }, receiveValue: { (value) in
        print("Receive Value in sink : \(value)") // 4
    })
    
    subject.send("TEST")
    
    subscriber.cancel()

이렇게 사용하면 된다.

### 참고자료 

https://zeddios.tistory.com/981?category=842493