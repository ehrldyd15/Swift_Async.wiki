# Debounce

search바에 텍스트를 입력하면 테이블뷰가 갱신되는 프로젝트가 있다고 가정해보자

여기서 search바에 입력된 텍스트가 하나씩 입력될때마다 API를 콜한다면 낭비가 심할 것이다.

텍스트가 모두 입력되고나서 1초 후 결과를 출력하는 기능을 UIKit Combine을 통하여 구현해보자

    import UIKit
    import Combine

    class ViewController: UIViewController {
        
        private lazy var searchController: UISearchController = {
            let searchController = UISearchController()

            searchController.obscuresBackgroundDuringPresentation = false
            searchController.searchBar.tintColor = .black
            searchController.searchBar.searchTextField.accessibilityIdentifier = "mySearvhBarTextField"

            return searchController
        }()
        
        var mySubscription = Set<AnyCancellable>() ✅

        override func viewDidLoad() {
            super.viewDidLoad()
            
            self.navigationItem.searchController = searchController
            searchController.isActive = true
            
            searchController.searchBar.searchTextField ✅
                .myDebounceSearchPublisher 
                .sink(receiveValue: { (receivedValue) in
                    print("receivedValue: \(receivedValue)")
                }).store(in: &mySubscription) ✅
            
        }

    }

class에서는 extension으로 만들어준 Publisher를 구독한다.

여기서는 메모리 관리를 위해여 Set을 활용한 .store (RXSwift의 disposeBag과 같음)

    extension UISearchTextField {
        
        var myDebounceSearchPublisher: AnyPublisher<String, Never> {
            NotificationCenter.default.publisher(for: UISearchTextField.textDidChangeNotification, object: self)
            // 노티피케이션 센터에서 UISearchTextField 가져옴
                .compactMap {$0.object as? UISearchTextField }
            // UISearchTextField에서 String 가져옴
                .map { $0.text ?? "" }
            // 디바운스 ✅
            // 텍스트를 입력할때마다 출력하는게 아닌... (입력할떄마다 API콜할 이유가 없으니...) ✅
            // 최종적으로 텍스트가 모두 입력되어야 출력... 마지막값 입력 1초 후 출력 ✅
                .debounce(for: .milliseconds(1000), scheduler: RunLoop.main) ✅
            // 텍스트가 있을떄만 이벤트 전달한다.
                .filter { $0.count > 0 }
                .print()
                .eraseToAnyPublisher() ✅
        }
        
    }

debounce를 활용하여 지연시간과 스레드를 지정할 수 있다. 

eraseToAnyPublisher를 활용하여 방출되는 데이터의 타입을 AnyPublisher로 일괄 지정 가능함 (저거없으면 오류남 ㅡㅡ;)


### 참고자료

https://www.youtube.com/watch?v=X8bg9ZLgKBQ