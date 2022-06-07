# Combine [Subject]

![스크린샷 2022-06-07 오후 2 10 41](https://user-images.githubusercontent.com/46097621/172300640-ae92ec73-e025-4139-b642-ca058a7f4455.png)

위의 정보에 의하면 Subject는 Publisher를 채택하고 있다.

Combine에는 미리 만들어진 Subject가 두개가 있다. (CurrentValueSubject, PassthroughSubject)

## 1. CurrentValueSubject

single value를 래핑하고 값이 변경될 때마다 새 element를 publish하는 subject.

PassthroughSubject와 달리 CurrentValueSubject는 가장 최근에 publish된 element의 버퍼를 유지한다.

CurrentValueSubject에서 send를 호출하면, 현재 값도 업데이트 되므로, 

값을 직접 업데이트 하는 것과 같다.

    let currentValueSubject = CurrentValueSubject<String, Never>("TEST") ✅
    let subscriber = currentValueSubject.sink(receiveValue: {
        print($0)
    })

    currentValueSubject.value = "TEST2"
    currentValueSubject.send("TEST3")

    // TEST
    // TEST2
    // TEST3

위 예제에서 알 수 있듯이 생성 초기부터 초기값을 입력해야한다. (안하면 오류)

## 2. PassthroughSubject

downstream subscribers에게 element를 broadcasts하는 subject.

CurrentValueSubject와 달리, PassthroughSubject에는 가장 최근에 publish된 element의 초기값 또는 버퍼가 없다.

PassthroughSubject는 subscribers가 없거나 현재 demand가 0이면 value를 삭제(drop)한다.

    let passthroughSubject = PassthroughSubject<String, Never>() ✅
    let subscriber = passthroughSubject.sink(receiveValue: {
        print($0)
    })
    
    passthroughSubject.send("TEST")
    passthroughSubject.send("TEST2")

    // "TEST"
    // "TEST2"

CurrentValueSubject와 달리 초기값이 없어도 된다.

Subject는 send(_:)라는 메소드를 통해 값을 스트림에 "주입"할 수 있는 Publisher이다.

![스크린샷 2022-06-07 오후 2 26 16](https://user-images.githubusercontent.com/46097621/172302583-f9733ea3-593f-497e-b030-b03cb6563b28.png)

위 처럼 send는 3개의 메소드가 존재한다.

send(completion:)을 살펴보면

![스크린샷 2022-06-07 오후 2 29 35](https://user-images.githubusercontent.com/46097621/172303018-f32f083a-1695-4119-8d5c-13d4284339db.png)

Subscriber에게 completion signal을 보내는 메소드라고 볼 수 있다.

    enum TESTError: Error {
        case unknown
    }

    let passthroughSubject = PassthroughSubject<String, Error>() ✅

    let subscriber = passthroughSubject.sink(receiveCompletion: { (result) in
        switch result {
        case .finished:
            print("완료")
        case .failure(let error):
            print(error.localizedDescription)
        }
    }, receiveValue: { (value) in
        print(value)
    })

    passthroughSubject.send("TEST")
    passthroughSubject.send("TEST2")

    //passthroughSubject.send(completion: .failure(TESTError.unknown)) ✅

    passthroughSubject.send(completion: .finished) ✅
    passthroughSubject.send("TEST3") // 끝나서 출력 안됨 ✅

    // "TEST"
    // "TEST2"

Never대신 Error을 사용했다. Never는 error가 발생할 일이 없다고 보기 때문에

Never로 지정을 하면 .failure를 호출할 수 없다.

![스크린샷 2022-06-07 오후 2 37 56](https://user-images.githubusercontent.com/46097621/172304383-f0ccd229-cf0d-4847-83c2-64fcf6138715.png)

만약 Error를 낼 수 있으면 receiveCompletion을 가지는 메소드밖에 호출 못한다.

### 참고자료

https://www.youtube.com/watch?v=StU9EpsvWyM

https://zeddios.tistory.com/965?category=842493