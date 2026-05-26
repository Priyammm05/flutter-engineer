# iOS Deep Patterns Reference

## Swift Concurrency — Edge Cases and Production Patterns

### Actor Reentrancy

```swift
// Actors prevent data races but DON'T prevent reentrancy
// A suspended actor can be re-entered by another caller before it resumes
actor TokenStore {
    private var accessToken: String?
    private var refreshTask: Task<String, Error>?

    // WRONG — reentrancy bug: two callers may both see nil and both start refreshing
    func getToken() async throws -> String {
        if let token = accessToken { return token }
        let newToken = try await refreshToken()  // suspension point — reentrancy possible here
        accessToken = newToken
        return newToken
    }

    // CORRECT — coalesce concurrent refresh requests
    func getToken() async throws -> String {
        if let token = accessToken { return token }
        if let existing = refreshTask { return try await existing.value }

        let task = Task { try await refreshToken() }
        refreshTask = task
        defer { refreshTask = nil }
        let token = try await task.value
        accessToken = token
        return token
    }
}
```

### Structured Concurrency

```swift
// async let — concurrent but structured (cancels with parent)
func loadDashboard(userId: String) async throws -> Dashboard {
    async let profile = profileRepository.fetch(userId: userId)
    async let orders = orderRepository.fetchRecent(userId: userId)
    async let notifications = notificationService.fetchUnread(userId: userId)

    return try await Dashboard(
        profile: profile,
        orders: orders,
        notifications: notifications,
    )
}

// withTaskGroup — dynamic concurrency (when count is unknown at compile time)
func prefetchProducts(ids: [String]) async throws -> [Product] {
    try await withThrowingTaskGroup(of: Product.self) { group in
        for id in ids {
            group.addTask { try await self.productRepository.fetch(id: id) }
        }
        var products: [Product] = []
        for try await product in group {
            products.append(product)
        }
        return products
    }
}
```

### Task Cancellation

```swift
// Always check for cancellation in long-running loops
func processLargeDataset(_ items: [Item]) async throws -> [Result] {
    var results: [Result] = []
    for item in items {
        try Task.checkCancellation()  // throws CancellationError if cancelled
        results.append(try await process(item))
    }
    return results
}

// In SwiftUI — .task modifier auto-cancels on view disappearance
struct ProductListView: View {
    @StateObject var viewModel: ProductListViewModel

    var body: some View {
        List(viewModel.products) { ProductRow(product: $0) }
            .task { await viewModel.loadProducts() }
    }
}
```

---

## The Composable Architecture (TCA) — When and How

TCA is appropriate for: large teams, high testability requirements, complex state machines.
Overhead is real — don't use for small apps or simple screens.

```swift
// Feature.swift
@Reducer
struct AuthFeature {
    @ObservableState
    struct State: Equatable {
        var email = ""
        var password = ""
        var isLoading = false
        var errorMessage: String?
    }

    enum Action {
        case emailChanged(String)
        case passwordChanged(String)
        case loginButtonTapped
        case loginResponse(Result<User, AuthError>)
    }

    @Dependency(\.authClient) var authClient

    var body: some ReducerOf<Self> {
        Reduce { state, action in
            switch action {
            case .emailChanged(let email):
                state.email = email
                return .none

            case .passwordChanged(let password):
                state.password = password
                return .none

            case .loginButtonTapped:
                state.isLoading = true
                state.errorMessage = nil
                return .run { [email = state.email, password = state.password] send in
                    await send(.loginResponse(
                        Result { try await authClient.login(email, password) }
                    ))
                }

            case .loginResponse(.success(let user)):
                state.isLoading = false
                // Delegate navigation to parent feature
                return .none

            case .loginResponse(.failure(let error)):
                state.isLoading = false
                state.errorMessage = error.localizedDescription
                return .none
            }
        }
    }
}
```

---

## CoreData — Threading and Concurrency

```swift
// ALWAYS use NSManagedObjectContext on the thread/queue it was created on
// Use performAndWait / perform for cross-thread access

final class CoreDataStack {
    let container: NSPersistentContainer

    // Background context for writes — never use viewContext for writes in production
    var backgroundContext: NSManagedObjectContext {
        let context = container.newBackgroundContext()
        context.mergePolicy = NSMergeByPropertyObjectTrumpMergePolicy
        return context
    }

    func performBackgroundTask<T>(_ block: @escaping (NSManagedObjectContext) throws -> T) async throws -> T {
        try await container.performBackgroundTask { context in
            context.mergePolicy = NSMergeByPropertyObjectTrumpMergePolicy
            return try block(context)
        }
    }
}

// Usage in repository
final class CoreDataOrderRepository: OrderRepository {
    private let stack: CoreDataStack

    func save(order: Order) async throws {
        try await stack.performBackgroundTask { context in
            let entity = OrderEntity(context: context)
            entity.configure(from: order)
            try context.save()
        }
    }

    func fetchOrders(for userId: String) throws -> [Order] {
        // fetchedResultsController or NSFetchRequest on viewContext for reads
        let request = OrderEntity.fetchRequest()
        request.predicate = NSPredicate(format: "userId == %@", userId)
        request.sortDescriptors = [NSSortDescriptor(key: "createdAt", ascending: false)]
        let results = try stack.container.viewContext.fetch(request)
        return results.map(\.toDomain)
    }
}
```

---

## SwiftUI — Advanced Patterns

### Custom Environment Values

```swift
// Define once in a dedicated file
private struct ThemeKey: EnvironmentKey {
    static let defaultValue: AppTheme = .light
}

extension EnvironmentValues {
    var appTheme: AppTheme {
        get { self[ThemeKey.self] }
        set { self[ThemeKey.self] = newValue }
    }
}

// Inject at root
ContentView()
    .environment(\.appTheme, userPreferences.theme)

// Read anywhere in subtree
struct ProductCard: View {
    @Environment(\.appTheme) var theme
    ...
}
```

### PreferenceKey — Child-to-Parent Communication

```swift
// When a child needs to communicate a value up to a parent
// (e.g., reporting its own height, reporting a selected date)
struct HeightPreferenceKey: PreferenceKey {
    static var defaultValue: CGFloat = 0
    static func reduce(value: inout CGFloat, nextValue: () -> CGFloat) {
        value = max(value, nextValue())
    }
}

// Child reports its height
ChildView()
    .background(
        GeometryReader { proxy in
            Color.clear.preference(key: HeightPreferenceKey.self, value: proxy.size.height)
        }
    )

// Parent reads it
ParentView()
    .onPreferenceChange(HeightPreferenceKey.self) { height in
        self.childHeight = height
    }
```

### Navigation — SwiftUI NavigationStack (iOS 16+)

```swift
// Centralized navigation state — never navigate imperatively in views
@Observable
final class AppRouter {
    var path = NavigationPath()

    func push(_ destination: AppDestination) {
        path.append(destination)
    }

    func popToRoot() {
        path.removeLast(path.count)
    }
}

enum AppDestination: Hashable {
    case orderDetail(id: String)
    case userProfile(userId: String)
    case checkout(cart: Cart)
}

// In the root
NavigationStack(path: $router.path) {
    HomeView()
        .navigationDestination(for: AppDestination.self) { destination in
            switch destination {
            case .orderDetail(let id): OrderDetailView(orderId: id)
            case .userProfile(let id): UserProfileView(userId: id)
            case .checkout(let cart): CheckoutView(cart: cart)
            }
        }
}
.environment(router)
```

---

## Combine — Still Relevant Patterns

Even with async/await, Combine is still the right tool for:
- Multi-step pipelines with operators (debounce, combineLatest, throttle)
- Two-way binding with `@Published`
- Backwards compatibility (iOS 13/14)

```swift
final class SearchViewModel: ObservableObject {
    @Published var query = ""
    @Published private(set) var results: [Product] = []

    private var cancellables = Set<AnyCancellable>()

    init(searchUseCase: SearchProductsUseCase) {
        $query
            .debounce(for: .milliseconds(300), scheduler: DispatchQueue.main)
            .removeDuplicates()
            .filter { $0.count >= 2 }
            .flatMap { query in
                Future { promise in
                    Task {
                        do {
                            let results = try await searchUseCase.execute(query: query)
                            promise(.success(results))
                        } catch {
                            promise(.failure(error))
                        }
                    }
                }
            }
            .catch { _ in Just([Product]()) }
            .receive(on: DispatchQueue.main)
            .assign(to: &$results)
    }
}
```

---

## Memory Management — Production Checklist

```swift
// Weak self in escaping closures — always
networkService.fetch(url: url) { [weak self] result in
    guard let self else { return }
    self.handleResult(result)
}

// Unowned — only when you are certain the object outlives the closure
// (rare — prefer weak to avoid crashes)
button.addAction(UIAction { [unowned self] _ in
    self.dismiss()
}, for: .touchUpInside)

// Leak sources:
// 1. Delegate properties not declared weak
// 2. Timer closures capturing self strongly
// 3. NotificationCenter observers not removed
// 4. Combine sinks not stored in cancellables
```
