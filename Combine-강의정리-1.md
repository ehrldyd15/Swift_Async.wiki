# Combine 강의정리 1

## 실전예제 

    var myIntArrayPublisher: Publishers.Sequence<[Int], Never> = [1, 2, 3].publisher

    myIntArrayPublisher.sink(receiveCompletion: { completion in
        switch completion {
        case .finished:
            print("완료") ✅
        case .failure(let err): ✅ // Never형태일때는 에러가 들어오지 않는다.
            print("실패: error: \(err)")
        }
    }, receiveValue: { receivedValue in
        print("값을 받았다: \(receivedValue)")
    })

    // 값을 받았다: 1
    // 값을 받았다: 2
    // 값을 받았다: 3
    // 완료

완료가 되었을떄는 데이터의 흐름이 아예 끊겨버린다.

![스크린샷 2022-06-07 오후 5 03 51](https://user-images.githubusercontent.com/46097621/172328731-d4199e9a-b8f3-4efd-b677-5225610955db.png)

Publisher를 definition해보면 output과 failure 두가지만 내보낸 다는 것을 확인할 수 있다.

## 기본적으로 쓸 수 있는 Publisher(NotificationCenter)

    var mySubscription: AnyCancellable? ✅

    var mySubscriptionSet = Set<AnyCancellable>()

    var myNotification = Notification.Name("com.aaa.www")

    var myDefaultPublisher = NotificationCenter.default.publisher(for: myNotification)

    mySubscription = myDefaultPublisher.sink(receiveCompletion: { completion in ✅
        switch completion {
        case .finished:
            print("완료")
        case .failure(let err):
            print("실패: error: \(err)")
        }
    }, receiveValue: { receiveValue in
        print("받은 값: \(receiveValue)")
    })

    mySubscription?.store(in: &mySubscriptionSet) ✅

    NotificationCenter.default.post(Notification(name: myNotification))

    // 받은 값: name = com.aaa.www, object = nil, userInfo = nil

위의 코드를 다르게 표현할 수 있다.

    var mySubscriptionSet = Set<AnyCancellable>()

    var myNotification = Notification.Name("com.aaa.www")

    var myDefaultPublisher = NotificationCenter.default.publisher(for: myNotification)

    myDefaultPublisher.sink(receiveCompletion: { completion in
        switch completion {
        case .finished:
            print("완료")
        case .failure(let err):
            print("실패: error: \(err)")
        }
    }, receiveValue: { receiveValue in
        print("받은 값: \(receiveValue)")
    }).store(in: &mySubscriptionSet)

    NotificationCenter.default.post(Notification(name: myNotification))

    // 받은 값: name = com.aaa.www, object = nil, userInfo = nil

## KVO를 활용한 Publisher

    class MyFriend {
        var name = "철수" {
            didSet {
                print("name - didSer(): ", name)
            }
        }
    }

    var myFriend = MyFriend()

    var myFriendSubscription: AnyCancellable = ["영수"].publisher.assign(to: \.name, on: myFriend)

    // name - didSet(): 영수

### 참고자료

https://www.youtube.com/watch?v=StU9EpsvWyM&t=1049s