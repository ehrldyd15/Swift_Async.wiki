# 핵심내용

## 4교시 (1:24:00 ~ 1:38:00)

### Stream의 분리 및 병합

### Merge

<img width="505" alt="스크린샷 2022-06-02 오전 11 05 35" src="https://user-images.githubusercontent.com/46097621/171533001-e474ef1b-e8eb-434c-a992-688e2e477eb3.png">

여러개의 Observable을 단순하게 하나로 합치는 기능이다.

중요한점은 어떤 Observable이든 데이터 타입은 같아야 Merge가 가능하다.

### Zip 

<img width="542" alt="스크린샷 2022-06-02 오전 11 10 10" src="https://user-images.githubusercontent.com/46097621/171534468-4be10ebd-f7d3-45ba-9492-05ead162688a.png">

위의 두개의 Observable에서 생성된 데이터가 순서대로 쌍을 이루어서 방출한다.

짝지을 쌍이 없으면 방출되지 않는다.

### CombineLatest

<img width="516" alt="스크린샷 2022-06-02 오전 11 16 02" src="https://user-images.githubusercontent.com/46097621/171536033-81fd5d97-b017-4844-b476-11e40db6b935.png">

Zip과 비슷하지만 차이점이 있다

Zip은 짝이 없으면 방출이 안되지만

CombineLatest는 짝이 없으면 가장 최근에 들어온 데이터와 쌍을 이루어 방출한다. 

(중복이어도 상관없는듯.....)

예제를 살펴보자 

![스크린샷 2022-06-02 오후 12 57 38](https://user-images.githubusercontent.com/46097621/171550224-6bd4c061-7f54-4d53-8468-02d7d13b069a.png)

$1인 "Hello World"와 &0인 json String들이 합쳐져서 출력되는 것을 볼 수 있다.

하지만 이러한 동작들을 원하는 시점에 취소해줄때는 어떻게 해야할까?

    var disposable: Disposable? ✅  // 전역변수에 옵셔널로 값을 가지고 있다가.
    
    override func viewDidDisappear(_ animated: Bool) {
        super.viewDidDisappear(animated)
        disposable?.dispose() ✅  // json데이터가 다운로드중이어도 화면을 나가면 중단시킬 수 있다.
    }
    
    @IBAction func onLoad() {
        self.editView.text = ""
        self.setVisibleWithAnimation(self.activityIndicator, true)
        
        let jsonObservable = downloadJson(MEMBER_LIST_URL)
        let helloObservable = Observable.just("Hello World")
        
        disposable = Observable.zip(jsonObservable, helloObservable) { $1 + "\n" + $0 } ✅  //disposable에 값을 넣어줌
            .observeOn(MainScheduler.instance)
            .subscribe(onNext: { json in
                self.editView.text = json
                self.setVisibleWithAnimation(self.activityIndicator, false)
            })
    }

만약 disposable을 해야하는 작업이 여러개 있을떄는 

    var disposable: [Disposable] = [] ✅  // 전역변수에 배열로 생성하여
    
    override func viewDidDisappear(_ animated: Bool) {
        super.viewDidDisappear(animated)
        disposable.forEach { $0.dispose() } ✅  // forEach 를 돌면서 취소시켜줌
    }
    
    @IBAction func onLoad() {
        self.editView.text = ""
        self.setVisibleWithAnimation(self.activityIndicator, true)
        
        let jsonObservable = downloadJson(MEMBER_LIST_URL)
        let helloObservable = Observable.just("Hello World")
        
        let d = Observable.zip(jsonObservable, helloObservable) { $1 + "\n" + $0 } 
            .observeOn(MainScheduler.instance)
            .subscribe(onNext: { json in
                self.editView.text = json
                self.setVisibleWithAnimation(self.activityIndicator, false)
            })
        
        disposable.append(d) ✅  // append를 시켜준다.
    }

하지만 매번 disposable에 값을 넣어주고 append해주기가 매우 번거롭다. 

    var disposable = DisposeBag() ✅ // disposaBag 가방을 하나 만들어준다.
                                  ✅ // 어차피 이것도 클래스의 멤버변수이기 때문에 클래스가 deinit되면 같이 사라진다.
    
    override func viewDidDisappear(_ animated: Bool) {
        super.viewDidDisappear(animated)
        //disposable.forEach { $0.dispose() } ✅ // 이제 더이상 이런 dispoose()코드는 필요치 않다.
    }
    
    @IBAction func onLoad() {
        self.editView.text = ""
        self.setVisibleWithAnimation(self.activityIndicator, true)
        
        let jsonObservable = downloadJson(MEMBER_LIST_URL)
        let helloObservable = Observable.just("Hello World")
        
        Observable.zip(jsonObservable, helloObservable) { $1 + "\n" + $0 } ✅ // 변수에 값을 넣어주는 작업도 필요치 않다.
            .observeOn(MainScheduler.instance)
            .subscribe(onNext: { json in
                self.editView.text = json
                self.setVisibleWithAnimation(self.activityIndicator, false)
            })
            .disposed(by: disposable) ✅ // Sugar Operator로 제공된것을 사용하면 된다.
    }

다시 한번 정리하자면

RxSwift는 비동기데이터를 리턴값으로 처리하기위한 유틸리티이고 그런용도로 사용하는 것이다.


**참고자료**

git: https://github.com/iamchiwon/RxSwift_In_4_Hours

youtube: https://www.youtube.com/watch?v=iHKBNYMWd5I