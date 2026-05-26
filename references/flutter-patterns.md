# Flutter Deep Patterns Reference

## Riverpod 2.x — Production Patterns

### Code-Generated Providers

```dart
// features/auth/presentation/providers/auth_provider.dart
part 'auth_provider.g.dart';

@riverpod
class AuthNotifier extends _$AuthNotifier {
  @override
  FutureOr<AuthState> build() => const AuthState.unauthenticated();

  Future<void> login({required String email, required String password}) async {
    state = const AsyncLoading();
    state = await AsyncValue.guard(() async {
      final user = await ref
          .read(loginUseCaseProvider)
          .call(email: email, password: password);
      return AuthState.authenticated(user);
    });
  }

  Future<void> logout() async {
    await ref.read(logoutUseCaseProvider).call();
    state = const AsyncValue.data(AuthState.unauthenticated());
  }
}
```

### Provider Scoping

```dart
// Scoping providers to a specific subtree — useful for per-item state in lists
ProviderScope(
  overrides: [
    // Override the 'currentOrderId' provider for this subtree only
    currentOrderIdProvider.overrideWithValue(order.id),
  ],
  child: OrderCard(),
)
```

### Watching Selectively (Avoid Unnecessary Rebuilds)

```dart
// BAD — rebuilds whenever ANY user field changes
final user = ref.watch(userProvider);
Text(user.displayName);

// GOOD — only rebuilds when displayName changes
final displayName = ref.watch(userProvider.select((u) => u.displayName));
Text(displayName);
```

### Family Providers

```dart
@riverpod
Future<OrderDetail> orderDetail(OrderDetailRef ref, String orderId) async {
  return ref.read(orderRepositoryProvider).fetchById(orderId);
}

// In widget
final detail = ref.watch(orderDetailProvider('order-123'));
```

---

## BLoC / Cubit — Production Patterns

### Cubit with Typed States

```dart
// presentation/bloc/checkout_cubit.dart

/// Application Layer boundary — Cubit coordinates Use Cases, not Repositories
class CheckoutCubit extends Cubit<CheckoutState> {
  CheckoutCubit({
    required this.calculateTotalsUseCase,
    required this.submitOrderUseCase,
  }) : super(const CheckoutState.idle());

  final CalculateTotalsUseCase calculateTotalsUseCase;
  final SubmitOrderUseCase submitOrderUseCase;

  Future<void> submitOrder(Cart cart) async {
    emit(const CheckoutState.processing());
    final result = await submitOrderUseCase(cart);
    result.fold(
      (failure) => emit(CheckoutState.failed(failure.message)),
      (order) => emit(CheckoutState.success(order)),
    );
  }
}

@freezed
sealed class CheckoutState with _$CheckoutState {
  const factory CheckoutState.idle() = _Idle;
  const factory CheckoutState.processing() = _Processing;
  const factory CheckoutState.success(Order order) = _Success;
  const factory CheckoutState.failed(String reason) = _Failed;
}
```

### One-Shot Events (Navigation, Snackbar)

```dart
// Use a Stream for events that should not be replayed
class PaymentCubit extends Cubit<PaymentState> {
  final _eventController = StreamController<PaymentEvent>.broadcast();
  Stream<PaymentEvent> get events => _eventController.stream;

  void onPaymentSuccess(Order order) {
    _eventController.add(PaymentEvent.navigateToConfirmation(order.id));
  }

  @override
  Future<void> close() {
    _eventController.close();
    return super.close();
  }
}

// In widget
@override
void initState() {
  super.initState();
  context.read<PaymentCubit>().events.listen((event) {
    switch (event) {
      case NavigateToConfirmation(:final orderId):
        context.go('/confirmation/$orderId');
    }
  });
}
```

---

## Rendering Deep Dive

### Widget → Element → RenderObject

```
StatelessWidget / StatefulWidget     ← Configuration (immutable)
         ↓
     Element                         ← Live instance in the tree (mutable)
         ↓
   RenderObject                      ← Layout and paint
```

- Flutter rebuilds **widgets** cheaply (they are config, not instances)
- **Elements** persist across rebuilds — this is how `GlobalKey` and `State` survive
- **RenderObjects** do the expensive work — minimize changes to them

### RepaintBoundary Usage

```dart
// Isolate an expensive widget from parent repaints
RepaintBoundary(
  child: AnimatedProgressRing(progress: progress),
)

// When NOT to use: for cheap, flat widgets — the extra layer costs more than it saves
```

### Keys — When and Why

```dart
// Use ValueKey when you reorder or remove items from a list
ListView.builder(
  itemBuilder: (context, i) => Dismissible(
    key: ValueKey(items[i].id),  // NOT ValueKey(i) — position-based keys cause bugs
    child: ItemTile(item: items[i]),
  ),
)

// Use GlobalKey sparingly — only when you need to access a widget's state or RenderBox
// from outside its subtree (e.g., form validation, measuring widget size)
final formKey = GlobalKey<FormState>();
```

---

## Dart Concurrency — Isolates

```dart
// Use compute() for CPU-heavy work that would block the UI thread
final parsed = await compute(_parseHeavyJson, rawJsonString);

// Use Isolate.spawn() for long-running background work
// (image processing, encryption, complex algorithms)
Future<void> processInBackground() async {
  final receivePort = ReceivePort();
  await Isolate.spawn(_heavyTask, receivePort.sendPort);
  final result = await receivePort.first;
}

void _heavyTask(SendPort sendPort) {
  // Runs in a separate isolate — no shared memory
  final result = doExpensiveWork();
  sendPort.send(result);
}
```

**Rule:** Any operation taking >16ms that runs on the main isolate will cause jank.
Profile first, isolate second.

---

## Platform Channels — Complete Pattern

```dart
// domain/services/platform/secure_storage_service.dart
abstract class SecureStorageService {
  Future<void> write(String key, String value);
  Future<String?> read(String key);
  Future<void> delete(String key);
}

// data/services/platform/native_secure_storage_service.dart
class NativeSecureStorageService implements SecureStorageService {
  static const _channel = MethodChannel('com.myapp/secure_storage');

  @override
  Future<void> write(String key, String value) async {
    try {
      await _channel.invokeMethod('write', {'key': key, 'value': value});
    } on PlatformException catch (e, st) {
      throw SecureStorageException(
        'Failed to write key "$key": ${e.message}',
        stackTrace: st,
      );
    }
  }

  @override
  Future<String?> read(String key) async {
    try {
      return await _channel.invokeMethod<String>('read', {'key': key});
    } on PlatformException catch (e, st) {
      throw SecureStorageException('Failed to read key "$key": ${e.message}', stackTrace: st);
    }
  }

  @override
  Future<void> delete(String key) async {
    try {
      await _channel.invokeMethod('delete', {'key': key});
    } on PlatformException catch (e, st) {
      throw SecureStorageException('Failed to delete key "$key": ${e.message}', stackTrace: st);
    }
  }
}
```

---

## Performance Checklist

Before shipping any screen, verify:

- [ ] No `setState` triggering a rebuild of the entire screen
- [ ] All static widgets are `const`
- [ ] Lists use `ListView.builder` or `SliverList`
- [ ] Heavy images use `cacheWidth`/`cacheHeight` or `ResizeImage`
- [ ] Animations use `AnimationController` disposed in `dispose()`
- [ ] `RepaintBoundary` around animated subtrees
- [ ] `select()` used for fine-grained provider subscriptions
- [ ] No synchronous disk/network access on the main isolate
