# Combine[Scheduler]

Scheduler는 closure의 실행시기와 방법을 정의하는 프로토콜이다.

이 Scheduler를 이용해서 가능한 빨리 코드를 실행시킬 수도 있고, 특정 시간 이후에 코드를 실행시킬 수도 있다.
 
개별 Scheduler 구현은 시간 관리 시스템(time-keeping system)에 적합한 것을 사용해야한다.

Scheduler는 이를 SchedulerTimeType으로 표시한다. 

이 타입은 SchedulerTimeIntervalConvertible을 준수하므로 .milliseconds(500)와 같은 편리한 함수를 사용해서 시간을 표현할 수 있다.

Scheduler에 옵션을 줄 수도 있는데, 이러한 옵션은 작업을 실행하는 스레드 또는 디스패치 큐와 같은 요소를 제어할 수 있다.

    let subject = PassthroughSubject<Int, Never>()
    
    let token = subject.sink(receiveValue: { value in 
        print(Thread.isMainThread) // true ✅
    })
    
    subject.send(1)

기본적으로 main thread에서 일어날거니까? sink에서 true가 찍히는 것을 볼 수 있다.

    let subject = PassthroughSubject<Int, Never>()
    
    // 1
    let token = subject.sink(receiveValue: { value in
        print(Thread.isMainThread) ✅
    })
    
    // 2
    subject.send(1)
    
    // 3
    DispatchQueue.global().async { ✅
        subject.send(2) 
    }
    
    // true
    // false ✅

위 예시를 보면 Scheduler는 element가 생성된 스레드와 동일한 스레드를 사용한다.

Combine의 기본 Scheduler를 확인했으니 Scheduler를 명시적으로 지정해주는? 그러니까 Scheduler를 switching해주는 걸 공부해보자 

Combine의 receive(on: )과 subscribe(on:)으로 할 수 있다.

## 1. receive(on:)

receive(on: )은 publisher로 부터 element를 수신할 scheduler를 지정하는 역할을 한다.

정확히 말하면 downstream의 실행 컨텍스트를 변경하는 역할을 한다.
 
(subscribe(on:)은 upstream에 영향.)

    let publisher = ["TEST"].publisher
    
    publisher
        .map { _ in print(Thread.isMainThread) } // true
        .receive(on: DispatchQueue.global()) ✅
        .map { print(Thread.isMainThread) } // false
        .sink { print(Thread.isMainThread) } // false

receive(on: )이 "publisher로 부터 element를 수신할 scheduler를 지정하는 역할을 한다.

기본적으로 element가 생성된 스레드가 MainThread여서 처음에는 true가 나왔지만, 

receive(on: )을 사용하여 scheduler를 DispatchQueue.global()로 바꿔주니 이제 isMainThread가 false로 나오는 것을 볼 수 있다.

## 2. subscribe(on:)

subscribe, cancel, request operation을 수행 할 scheduler를 지정하는 역할을 한다.

upstream의 실행 컨텍스트를 변경하며 파라메터 타입은 Scheduler이다.

![스크린샷 2022-06-07 오후 3 37 10](https://user-images.githubusercontent.com/46097621/172312410-269af81b-27f7-4f80-873b-ba08b26bf816.png)

subscribe(on:)의 위치는 상관이 없다.

    let publisher = CurrentValueSubject<String, Never>("TEST")
    
    publisher
        .sink { _ in print("Sink: \(Thread.isMainThread)") } // true

위에서 설명한 바와 같이 Scheduler는 element가 생성된 스레드와 동일한 스레드를 사용한다.

    let publisher = CurrentValueSubject<String, Never>("TEST")
    
    publisher
        .subscribe(on: DispatchQueue.global())
        .sink { _  in print("Sink: \(Thread.isMainThread)") } // false

분명 subscribe(on:)은 upstream에만 영향을 준다고 알고 있었는데 왜 false가 나올까?

![스크린샷 2022-06-07 오후 3 44 41](https://user-images.githubusercontent.com/46097621/172313652-c77bfd3b-671b-4713-8ab0-e3d6a1f67787.png)

그 이유는 

subscribe(on:)은 지정된 global queue에서 upstream을 subscribe하므로..

즉, 구독 자체가 global queue에서 일어났고, output downstream이 동일한 queue에서 전달되므로 sink에서도 false를 리턴하게 된다.

왜냐하면 Scheduler는 element가 생성된 스레드와 동일한 스레드를 사용하기때문...

### 참고자료

https://www.youtube.com/watch?v=StU9EpsvWyM

https://zeddios.tistory.com/972?category=842493

https://www.vadimbulavin.com/understanding-schedulers-in-swift-combine-framework/

http://trycombine.com/posts/subscribe-on-receive-on/