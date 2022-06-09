# Combine을 활용하여 API를 연쇄적으로 호출하는 방법을 공부해 보자

##  기초 세팅

    enum API {
        case fetchTodos
        case fetchPosts
        case fetchUsers
        
        var url: URL {
            switch self {
            case .fetchTodos:
                return URL(string: "https://jsonplaceholder.typicode.com/todos")!
            case .fetchPosts:
                return URL(string: "https://jsonplaceholder.typicode.com/posts")!
            case .fetchUsers:
                return URL(string: "https://jsonplaceholder.typicode.com/users")!
            }
        }
    }

    // MARK: - Todo
    struct Todo: Codable {
        let userID, id: Int
        let title: String
        let completed: Bool

        enum CodingKeys: String, CodingKey {
            case userID = "userId"
            case id, title, completed
        }
    }
    
    // MARK: - Post
    struct Post: Codable {
        let userID, id: Int
        let title, body: String

        enum CodingKeys: String, CodingKey {
            case userID = "userId"
            case id, title, body
        }
    }
    
    // MARK: - User
    struct User: Codable {
        let id: Int
        let name, username, email: String
        let address: Address
        let phone, website: String
        let company: Company
    }

    // MARK: - Address
    struct Address: Codable {
        let street, suite, city, zipcode: String
        let geo: Geo
    }

    // MARK: - Geo
    struct Geo: Codable {
        let lat, lng: String
    }

    // MARK: - Company
    struct Company: Codable {
        let name, catchPhrase, bs: String
    }

## 단일 호출

### ApiService

    enum ApiService {
      
        static func fetchTodos() -> AnyPublisher<[Todo], Error> {
            return URLSession.shared.dataTaskPublisher(for: API.fetchTodos.url)
                .map { $0.data }
                .decode(type: [Todo].self, decoder: JSONDecoder())
                .eraseToAnyPublisher()
        }
        
    }

###  ViewModel

    class ViewModel: ObservableObject {
        
        var subscriptions = Set<AnyCancellable>() ✅
        
        func fetchTodos() {
            ApiService.fetchTodos()
                .sink { completion in ✅
                    switch completion {
                    case .failure(let err):
                        print("ViewModel - fetchTodos: error: \(err)")
                    case .finished:
                        print("ViewModel - fetchTodos: finished")
                    }
                } receiveValue: { (todos: [Todo]) in
                    print("ViewModel - fetchTodos / todos.count: \(todos.count)")
                }.store(in: &subscriptions) ✅
        }
        
    }

## 동시 호출

### ApiService

    enum ApiService {
        static func fetchTodos() -> AnyPublisher<[Todo], Error> {
            print("ApiService - fetchPosts ")
            return URLSession.shared.dataTaskPublisher(for: API.fetchTodos.url)
                .map { $0.data }
                .decode(type: [Todo].self, decoder: JSONDecoder())
                .eraseToAnyPublisher()
        }
        
        static func fetchPosts() -> AnyPublisher<[Post], Error> {
            return URLSession.shared.dataTaskPublisher(for: API.fetchPosts.url)
                .map { $0.data }
                .decode(type: [Post].self, decoder: JSONDecoder())
                .eraseToAnyPublisher()
        }

        static func fetchTodosAndPostsAtTheSameTime() -> AnyPublisher<([Todo], [Post]), Error> { ✅ 
            let fetchedTodos = fetchTodos()
            let fetchedPosts = fetchPosts()
            
            return Publishers.CombineLatest(fetchedTodos, fetchedPosts) ✅ 
                .eraseToAnyPublisher()
        }
    }

타입은 튜플로 두가지를 넣는다.

CombineLatest를 활용

###  ViewModel

    class ViewModel: ObservableObject {
        
        var subscriptions = Set<AnyCancellable>()
        
        func fetchTodosAndPostsAtTheSameTime() {
            ApiService.fetchTodosAndPostsAtTheSameTime()
                .sink { completion in
                    switch completion {
                    case .failure(let err):
                        print("ViewModel - fetchTodosAndPosts: error: \(err)")
                    case .finished:
                        print("ViewModel - fetchTodosAndPosts: finished")
                    }
                } receiveValue: { (todos: [Todo], posts: [Post]) in
                    print("ViewModel - fetchTodosAndPosts / todoss.count: \(todos.count) posts.count: \(posts.count)")
                }.store(in: &subscriptions)
        }
        
    }

## 조건 호출 1

Todos호출 뒤에 그 결과로 Posts 호출하기

### ApiService

    enum ApiService {
        static func fetchTodos() -> AnyPublisher<[Todo], Error> {
            return URLSession.shared.dataTaskPublisher(for: API.fetchTodos.url)
                .map { $0.data }
                .decode(type: [Todo].self, decoder: JSONDecoder())
                .eraseToAnyPublisher()
        }
        
        static func fetchPosts(_ todosCount: Int = 0) -> AnyPublisher<[Post], Error> { ✅
            return URLSession.shared.dataTaskPublisher(for: API.fetchPosts.url)
                .map { $0.data }
                .decode(type: [Post].self, decoder: JSONDecoder())
                .eraseToAnyPublisher()
        }
        
        static func fetchTodosAndThenPosts() -> AnyPublisher<[Post], Error> {
            return fetchTodos().flatMap { todos in ✅
                return fetchPosts(todos.count).eraseToAnyPublisher() ✅
            }.eraseToAnyPublisher()
        }
    }

###  ViewModel

    class ViewModel: ObservableObject {
        
        var subscriptions = Set<AnyCancellable>()
        
        func fetchTodosAndThenPosts() {
            ApiService.fetchTodosAndThenPosts()
                .sink { completion in
                    switch completion {
                    case .failure(let err):
                        print("ViewModel - fetchTodosAndThenPosts: error: \(err)")
                    case .finished:
                        print("ViewModel - fetchTodosAndThenPosts: finished")
                    }
                } receiveValue: { (posts: [Post]) in
                    print("ViewModel - fetchTodosAndThenPosts / posts.count: \(posts.count)")
                }.store(in: &subscriptions)
        }
        
    }

## 조건 호출 2

Todos호출 뒤에 그 결과로 특정 조건이 성립되면 Posts 호출하기

### ApiService

    enum ApiService {
        static func fetchTodos() -> AnyPublisher<[Todo], Error> {
            return URLSession.shared.dataTaskPublisher(for: API.fetchTodos.url)
                .map { $0.data }
                .decode(type: [Todo].self, decoder: JSONDecoder())
                .eraseToAnyPublisher()
        }
        
        static func fetchPosts(_ todosCount: Int = 0) -> AnyPublisher<[Post], Error> {
            return URLSession.shared.dataTaskPublisher(for: API.fetchPosts.url)
                .map { $0.data }
                .decode(type: [Post].self, decoder: JSONDecoder())
                .eraseToAnyPublisher()
        }
        
        static func fetchTodosAndPostsApiCallConditionally() -> AnyPublisher<[Post], Error> {
            return fetchTodos()
                .map { $0.count } // todos.count ✅
                .filter { $0 < 200 } // 만약 200개 보다 적을떄 ✅
                .flatMap { _ in ✅
                return fetchPosts().eraseToAnyPublisher() ✅
            }.eraseToAnyPublisher()
        }
    }

###  ViewModel

    class ViewModel: ObservableObject {
        
        var subscriptions = Set<AnyCancellable>()
        
        func fetchTodosAndPostsApiCallConditionally() {
            ApiService.fetchTodosAndPostsApiCallConditionally()
                .sink { completion in
                    switch completion {
                    case .failure(let err):
                        print("ViewModel - fetchTodosAndPostApiCallConditionally: error: \(err)")
                    case .finished:
                        print("ViewModel - fetchTodosAndPostApiCallConditionally: finished")
                    }
                } receiveValue: { (posts: [Post]) in
                    print("ViewModel - fetchTodosAndPostApiCallConditionally / posts.count: \(posts.count)")
                }.store(in: &subscriptions)
        }
        
    }

## 조건 호출 3

Todos를 호출 후 응답에 따른 조건으로 다음 API 호출

todos.count가 200보다 작으면 Posts 호출하고 200보다 많으면 Users 호출한다. 

### ApiService

    enum ApiService {
        static func fetchTodos() -> AnyPublisher<[Todo], Error> {
            return URLSession.shared.dataTaskPublisher(for: API.fetchTodos.url)
                .map { $0.data }
                .decode(type: [Todo].self, decoder: JSONDecoder())
                .eraseToAnyPublisher()
        }
        
        static func fetchPosts(_ todosCount: Int = 0) -> AnyPublisher<[Post], Error> {
            return URLSession.shared.dataTaskPublisher(for: API.fetchPosts.url)
                .map { $0.data }
                .decode(type: [Post].self, decoder: JSONDecoder())
                .eraseToAnyPublisher()
        }
        
        static func fetchUsers() -> AnyPublisher<[User], Error> {
            print("ApiService - fetchUsers ")
            return URLSession.shared.dataTaskPublisher(for: API.fetchUsers.url)
                .map { $0.data }
                .decode(type: [User].self, decoder: JSONDecoder())
                .eraseToAnyPublisher()
        }
    }

###  ViewModel

    class ViewModel: ObservableObject {
        
        var subscriptions = Set<AnyCancellable>()
        
        func fetchTodosAndApiCallConditionally() {
            let shouldFetchPosts: AnyPublisher<Bool, Error> =
            ApiService.fetchTodos()
                .map { todos in ✅
                    return todos.count >= 200
                }.eraseToAnyPublisher()
            
            shouldFetchPosts
                .filter { $0 == true } ✅
                .flatMap { _ in
                    return ApiService.fetchPosts()
                }.sink { completion in
                    switch completion {
                    case .failure(let err):
                        print("ViewModel - fetchTodosAndApiCallConditionally: error: \(err)")
                    case .finished:
                        print("ViewModel - fetchTodosAndApiCallConditionally: finished")
                    }
                } receiveValue: { (posts: [Post]) in
                    print("ViewModel - fetchTodosAndApiCallConditionally / posts.count: \(posts.count)")
                }.store(in: &subscriptions)
            
            shouldFetchPosts
                .filter { $0 != true } ✅
                .flatMap { _ in
                    return ApiService.fetchUsers()
                }.sink { completion in
                    switch completion {
                    case .failure(let err):
                        print("ViewModel - fetchTodosAndApiCallConditionally: error: \(err)")
                    case .finished:
                        print("ViewModel - fetchTodosAndApiCallConditionally: finished")
                    }
                } receiveValue: { (users: [User]) in
                    print("ViewModel - fetchTodosAndApiCallConditionally / users.count: \(users.count)")
                }.store(in: &subscriptions)
        }
        
    }

### 참고자료 

https://www.youtube.com/watch?v=73es1FDmm2g&t=306s