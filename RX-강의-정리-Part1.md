# 핵심내용

## 1교시 (00:00 ~ 54:00)

### Observable의 생명주기

1. Create
2. Subscribe
3. onNext

------끝------

4. onCompleted / on Error
5. Disposed

**코드 예시 **

    func downloadJson(_ url: String) -> Observable<String?> {
        return Observable.create() { emitter in
            let url = URL(string: url)!
            let task = URLSession.shared.dataTask(with: url) { (data, _, err) in
                guard err == nil else {
                    emitter.onError(err!)
                    return
                }
                
                if let dat = data, let json = String(data: dat, encoding: .utf8) {
                    emitter.onNext(json)
                }
                
                emitter.onCompleted()
            }
            
            task.resume()
            
            return Disposables.create() {
                task.cancel()
            }
        }
    }

    @IBAction func onLoad() {
        self.editView.text = ""
        self.setVisibleWithAnimation(self.activityIndicator, true)
        
        _ = downloadJson(MEMBER_LIST_URL)
            .subscribe { event in  ✅ 이 시점에서 Observable의 dataTask가 동작한다.
                switch event {
                case .next:
                    break
                case .error:
                    break
                case .completed:
                    break
                }
            } ✅ 이 클로저 안에서는 작업이 끝나면 dispose()가 실행되기 때문에 순환참조가 발생하지 않음
    }

비동기적으로 생기는 데이터를 리턴값으로 전달하기 위해서 

나중에생기는 데이터 즉, Observable이라는 클래스로 감싸서 전달하는 것

## 2교시 (54:00 ~ 1:07:46)

1교시에서 배운 내용들을 보면 코드가 너무 조잡하고 길다... 

이것들을 좀더 간결하고 세련되게 바꿔보는 시간을 가져보자

### Sugar API

**예제1**

    func downloadJson(_ url: String) -> Observable<String?> {
        return Observable.create() { emitter in
            emitter.onNext("Hello World")
            emitter.onCompleted()
            return Disposables.create()
        }
        
        // 위의 코드를 아래처럼 간결하게 바꿀 수 있다
        // 다만 just를 이용하면 Hello World 한개의 데이터만 보낼 수 있다.
        return Observable.just("Hello World")
        
        // 배열로 보낸다고 하더라도 배열 자체 하나의 값만 보내진다.
        return Observable.just(["Hello, World"])
        
        // 배열의 데이터를 하나씩 보내고 싶을때
        // from을 사용하면 배열의 객체가 순차적으로 보내진다.
        return Observable.from(["Hello, World"])
    }

    @IBAction func onLoad() {
        self.editView.text = ""
        self.setVisibleWithAnimation(self.activityIndicator, true)
        
        _ = downloadJson(MEMBER_LIST_URL)
            .subscribe { event in
                switch event {
                case .next(t):
                    print(t)
                    break
                case .error:
                    break
                case .completed:
                    break
                }
            }
        
        // subscribe 또한 위의 코드를 아래처럼 간결하게 onNext 만 처리 가능하다
        _ = downloadJson(MEMBER_LIST_URL)
            .subscribe(onNext: { print($0) })
        
        // 경우에 따라 onNext와 onError만 처리해도 된다
        _ = downloadJson(MEMBER_LIST_URL)
            .subscribe(onNext: { print($0) },
                       onError: { err in print(err) })
        
        // 경우에 따라 onNext와 onCompleted만 처리해도 된다
            .subscribe(onNext: { print($0) },
                       onCompleted: { print("Com") })
    }

**예제2**

        _ = downloadJson(MEMBER_LIST_URL)
            .subscribe(onNext: { json in
             ✅  DispatchQueue.main.async { ✅
                    self.editView.text = json
                    self.setVisibleWithAnimation(self.activityIndicator, false)
                }
            })
        
        _ = downloadJson(MEMBER_LIST_URL)
         ✅ .observeOn(MainScheduler.instance) ✅
            .subscribe(onNext: { json in
                self.editView.text = json
                self.setVisibleWithAnimation(self.activityIndicator, false)
            })

위 코드에서 View의 변경을 DispatchQueue 메인스레드에서 처리해줬다면

아래에서는 DispatchQueue를 없애고 observeOn의 메인스케줄러 한줄 추가 한다.

observeOn도 역시 Sugar API에 속하며 이렇게 중간에서 데이터를 바꿔주는 것들을 operator라고 한다.

 
**예제3**

        _ = downloadJson(MEMBER_LIST_URL)
            .map { json in json?.count ?? 0 } ✅
            .filter { cnt in cnt > 0 } ✅
            .map { "\($0)" } ✅
            .observeOn(MainScheduler.instance)
            .subscribe(onNext: { json in
                self.editView.text = json
                self.setVisibleWithAnimation(self.activityIndicator, false)
            })

이런식으로 map, filter, map등으로 데이터를 다양하게 바꿀 수 있다.

역시 이러한 것들도 operator라고 부른다.

더 많은 operator는 https://reactivex.io/documentation/operators.html 여기에서 확인 가능하다.


### 참고자료

git: https://github.com/iamchiwon/RxSwift_In_4_Hours

youtube: https://www.youtube.com/watch?v=iHKBNYMWd5I