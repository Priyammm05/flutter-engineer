# Android Deep Patterns Reference

## Compose Internals

### Recomposition — What Triggers It

Recomposition fires when a state value that a composable **reads** changes. Compose tracks
reads at the granularity of individual state reads inside `@Composable` functions.

```kotlin
// BAD — the entire UserCard recomposes when ANY field of user changes
@Composable
fun UserCard(viewModel: UserViewModel) {
    val user by viewModel.user.collectAsStateWithLifecycle()
    Text(user.name)
    Text(user.email)
}

// GOOD — pass stable, minimal data; recompose only what changed
@Composable
fun UserCard(name: String, email: String) {
    Text(name)
    Text(email)
}
```

### Stability Annotations

```kotlin
// @Immutable — all public properties are val and deeply immutable
// Compose skips recomposition for composables that only read @Immutable types
@Immutable
data class UserProfile(
    val id: String,
    val displayName: String,
    val avatarUrl: String,
)

// @Stable — mutable, but Compose is told equality is meaningful
// Use when you manage a class whose equals() is reliable
@Stable
class CartState(initialItems: List<CartItem>) {
    var items by mutableStateListOf(*initialItems.toTypedArray())
    val totalPrice: Double get() = items.sumOf { it.price * it.quantity }
}
```

### Side Effects

```kotlin
// LaunchedEffect — coroutine tied to composition, cancelled on recompose/leave
// Use for: one-time async work, listening to events
LaunchedEffect(viewModel) {
    viewModel.events.collect { event ->
        when (event) {
            is AuthEvent.NavigateToHome -> navController.navigate(Screen.Home.route)
            is AuthEvent.ShowError -> snackbarHostState.showSnackbar(event.message)
        }
    }
}

// DisposableEffect — setup/teardown tied to lifecycle
// Use for: registering listeners, lifecycle observers
DisposableEffect(lifecycleOwner) {
    val observer = LifecycleEventObserver { _, event ->
        if (event == Lifecycle.Event.ON_RESUME) viewModel.onResume()
    }
    lifecycleOwner.lifecycle.addObserver(observer)
    onDispose { lifecycleOwner.lifecycle.removeObserver(observer) }
}

// rememberUpdatedEffect — ref to latest lambda without restarting the effect
// Use when a long-running effect needs the latest callback value
val onTimeout by rememberUpdatedState(currentOnTimeout)
LaunchedEffect(Unit) {
    delay(5_000)
    onTimeout() // Always calls the latest lambda
}
```

---

## Flow — Production Patterns

### StateFlow vs SharedFlow

```kotlin
// StateFlow — for UI state (always has a value, replays to new collectors)
private val _uiState = MutableStateFlow<OrderUiState>(OrderUiState.Loading)
val uiState: StateFlow<OrderUiState> = _uiState.asStateFlow()

// SharedFlow — for events (configurable replay, no initial value)
private val _events = MutableSharedFlow<UiEvent>()
val events: SharedFlow<UiEvent> = _events.asSharedFlow()

fun sendEvent(event: UiEvent) {
    viewModelScope.launch { _events.emit(event) }
}
```

### Collecting in Compose

```kotlin
// ALWAYS use collectAsStateWithLifecycle() for StateFlow in Compose
// It respects the lifecycle — stops collecting in background
val uiState by viewModel.uiState.collectAsStateWithLifecycle()

// NOT collectAsState() — that ignores lifecycle and wastes resources in background
```

### Flow Operators in ViewModels

```kotlin
class SearchViewModel @Inject constructor(
    private val searchProductsUseCase: SearchProductsUseCase,
) : ViewModel() {

    private val _query = MutableStateFlow("")

    val results: StateFlow<SearchUiState> = _query
        .debounce(300)
        .distinctUntilChanged()
        .filter { it.length >= 2 }
        .flatMapLatest { query ->
            flow {
                emit(SearchUiState.Loading)
                val result = searchProductsUseCase(query)
                emit(result.fold(
                    onSuccess = { SearchUiState.Success(it) },
                    onFailure = { SearchUiState.Error(it.toMessage()) },
                ))
            }
        }
        .stateIn(
            scope = viewModelScope,
            started = SharingStarted.WhileSubscribed(5_000),
            initialValue = SearchUiState.Idle,
        )
}
```

---

## Hilt — Advanced Scoping

```kotlin
// Scopes: SingletonComponent > ActivityRetainedComponent > ViewModelComponent > ...

// Use @ViewModelScoped for dependencies that should live as long as the ViewModel
@Module
@InstallIn(ViewModelComponent::class)
abstract class ViewModelModule {
    @Binds @ViewModelScoped
    abstract fun bindCartCalculator(impl: CartCalculatorImpl): CartCalculator
}

// Injecting into a ViewModel — always via constructor
@HiltViewModel
class CartViewModel @Inject constructor(
    private val getCartUseCase: GetCartUseCase,
    private val cartCalculator: CartCalculator,  // @ViewModelScoped
    savedStateHandle: SavedStateHandle,
) : ViewModel()
```

---

## Room — Production Patterns

```kotlin
// DAOs return Flow for reactive queries
@Dao
interface OrderDao {
    @Query("SELECT * FROM orders WHERE userId = :userId ORDER BY createdAt DESC")
    fun observeOrdersByUser(userId: String): Flow<List<OrderEntity>>

    @Transaction
    @Query("SELECT * FROM orders WHERE id = :orderId")
    suspend fun getOrderWithItems(orderId: String): OrderWithItems?

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun upsert(order: OrderEntity)

    @Query("DELETE FROM orders WHERE createdAt < :cutoff")
    suspend fun deleteExpiredOrders(cutoff: Long)
}

// Always define a TypeConverter for complex types
class Converters {
    @TypeConverter
    fun fromTimestamp(value: Long?): Date? = value?.let { Date(it) }

    @TypeConverter
    fun dateToTimestamp(date: Date?): Long? = date?.time
}
```

### Database Migration Strategy

```kotlin
val MIGRATION_1_2 = object : Migration(1, 2) {
    override fun migrate(database: SupportSQLiteDatabase) {
        database.execSQL("ALTER TABLE orders ADD COLUMN status TEXT NOT NULL DEFAULT 'pending'")
    }
}

@Database(
    entities = [OrderEntity::class],
    version = 2,
    exportSchema = true,  // ALWAYS export schema for migration testing
)
@TypeConverters(Converters::class)
abstract class AppDatabase : RoomDatabase() {
    abstract fun orderDao(): OrderDao
}
```

---

## WorkManager — Background Tasks

```kotlin
// For durable, constraint-based background work
class SyncOrdersWorker @AssistedInject constructor(
    @Assisted context: Context,
    @Assisted params: WorkerParameters,
    private val syncOrdersUseCase: SyncOrdersUseCase,
) : CoroutineWorker(context, params) {

    override suspend fun doWork(): Result {
        return try {
            syncOrdersUseCase()
            Result.success()
        } catch (e: Exception) {
            if (runAttemptCount < 3) Result.retry() else Result.failure()
        }
    }

    @AssistedFactory
    interface Factory : ChildWorkerFactory<SyncOrdersWorker>
}

// Schedule with constraints
val syncRequest = PeriodicWorkRequestBuilder<SyncOrdersWorker>(15, TimeUnit.MINUTES)
    .setConstraints(
        Constraints.Builder()
            .setRequiredNetworkType(NetworkType.CONNECTED)
            .build()
    )
    .build()

WorkManager.getInstance(context).enqueueUniquePeriodicWork(
    "sync_orders",
    ExistingPeriodicWorkPolicy.KEEP,
    syncRequest,
)
```

---

## Performance — Android-Specific

### Baseline Profiles

```kotlin
// macrobenchmark/src/.../BaselineProfileGenerator.kt
@RunWith(AndroidJUnit4::class)
class BaselineProfileGenerator {
    @get:Rule
    val rule = BaselineProfileRule()

    @Test
    fun generate() = rule.collect(packageName = "com.myapp") {
        pressHome()
        startActivityAndWait()
        // Critical user journey
        device.findObject(By.text("Shop")).click()
        device.waitForIdle()
    }
}
```

Baseline profiles reduce startup time by ~30% by pre-compiling critical code paths.
Generate for every release that has significant new user journeys.

### Memory Leak Checklist

- [ ] No anonymous lambdas capturing `this` in long-lived objects
- [ ] `BroadcastReceiver` unregistered in `onStop`/`onDestroy`
- [ ] No static references to `Context` (use `ApplicationContext` only)
- [ ] `ViewModel` doesn't hold a reference to `Activity` or `View`
- [ ] Coroutine jobs cancelled with scope
- [ ] Flow collection stopped with `WhileSubscribed(5_000)`
