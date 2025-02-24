## What is State Management?

### State in Flutter
State is data that can change during the lifetime of your app. Think of it like:
- The current page number in a book
- Items in your shopping cart
- Whether a user is logged in
- The current theme of your app

### Types of State

1. **Ephemeral (Local) State**
   - Temporary, UI-specific state
   - Example: Current page in PageView, text field content
   - Usually managed with `setState()`

2. **App (Global) State**
   - Data shared across multiple screens/widgets
   - Example: User profile, shopping cart items
   - Needs proper state management solution

### Why Do We Need State Management?
Imagine building a shopping app:
- Cart items need to be accessible from multiple screens
- Product details need to update when price changes
- User profile info needs to be available everywhere
- Theme changes need to affect the entire app

Using just `setState()` would mean:
- Passing data through multiple widgets (prop drilling)
- Complex widget rebuilds
- Hard to maintain code
- Poor performance

## Enter Riverpod

### Why Riverpod?
1. **Simple to Understand**
   ```dart
   // Traditional prop drilling
   Widget buildDeepWidget(Cart cart, User user, Theme theme) {...}

   // With Riverpod
   Widget build(BuildContext context, WidgetRef ref) {
     final cart = ref.watch(cartProvider);
     // That's it! No prop drilling needed
   }
   ```

2. **Type Safe**
   ```dart
   // Riverpod catches errors at compile time
   final userProvider = StateProvider<User>((ref) => User());
   
   // This won't compile if you try to store wrong type
   ref.read(userProvider.notifier).state = "Not a User"; // Error!
   ```

### Practical Example: Shopping Cart

1. **Define Your State**
```dart
// product.dart
class Product {
  final String id;
  final String name;
  final double price;

  Product({
    required this.id,
    required this.name,
    required this.price,
  });
}

// cart.dart
class CartItem {
  final Product product;
  final int quantity;

  CartItem({
    required this.product,
    this.quantity = 1,
  });
}
```

2. **Create Providers**
```dart
// cart_provider.dart
class CartNotifier extends Notifier<List<CartItem>> {
  @override
  List<CartItem> build() => []; // Empty cart initially

  void addItem(Product product) {
    final existingIndex = state.indexWhere(
      (item) => item.product.id == product.id
    );

    if (existingIndex >= 0) {
      // Update quantity if product exists
      state = state.map((item) {
        if (item.product.id == product.id) {
          return CartItem(
            product: item.product,
            quantity: item.quantity + 1,
          );
        }
        return item;
      }).toList();
    } else {
      // Add new product
      state = [...state, CartItem(product: product)];
    }
  }

  void removeItem(String productId) {
    state = state.where((item) => 
      item.product.id != productId
    ).toList();
  }

  double get total => state.fold(
    0,
    (sum, item) => sum + (item.product.price * item.quantity),
  );
}

final cartProvider = NotifierProvider<CartNotifier, List<CartItem>>(
  CartNotifier.new
);

// Derived state for cart total
final cartTotalProvider = Provider<double>((ref) {
  final cart = ref.watch(cartProvider);
  return cart.fold(
    0,
    (sum, item) => sum + (item.product.price * item.quantity),
  );
});
```

3. **Using in UI**
```dart
class ProductListItem extends ConsumerWidget {
  final Product product;

  const ProductListItem({
    required this.product,
    super.key,
  });

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    return ListTile(
      title: Text(product.name),
      subtitle: Text('\$${product.price}'),
      trailing: IconButton(
        icon: const Icon(Icons.add_shopping_cart),
        onPressed: () {
          ref.read(cartProvider.notifier).addItem(product);
          
          ScaffoldMessenger.of(context).showSnackBar(
            SnackBar(
              content: Text('${product.name} added to cart'),
            ),
          );
        },
      ),
    );
  }
}

class CartSummary extends ConsumerWidget {
  const CartSummary({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final cartItems = ref.watch(cartProvider);
    final total = ref.watch(cartTotalProvider);

    return Card(
      child: Padding(
        padding: const EdgeInsets.all(16.0),
        child: Column(
          children: [
            Text('Cart Items: ${cartItems.length}'),
            Text('Total: \$${total.toStringAsFixed(2)}'),
          ],
        ),
      ),
    );
  }
}
```

### State Management Patterns with Riverpod

1. **Single Source of Truth**
```dart
// Bad: Multiple providers for same data
final userNameProvider = StateProvider<String>((ref) => '');
final userEmailProvider = StateProvider<String>((ref) => '');

// Good: Single provider for related data
final userProvider = NotifierProvider<UserNotifier, User>(UserNotifier.new);
```

2. **Computed/Derived State**
```dart
// Base state
final productsProvider = NotifierProvider<ProductsNotifier, List<Product>>(
  ProductsNotifier.new
);

// Derived states
final discountedProductsProvider = Provider<List<Product>>((ref) {
  final products = ref.watch(productsProvider);
  return products.where((p) => p.hasDiscount).toList();
});

final totalValueProvider = Provider<double>((ref) {
  final products = ref.watch(productsProvider);
  return products.fold(0, (sum, p) => sum + p.price);
});
```

3. **State Dependencies**
```dart
final authProvider = NotifierProvider<AuthNotifier, User?>(AuthNotifier.new);

final homePageProvider = Provider<Widget>((ref) {
  final user = ref.watch(authProvider);
  
  // Automatically updates when auth state changes
  return user != null ? UserHomePage() : LoginPage();
});
```

### State Management Best Practices

1. **State Organization**
```dart
// Group related providers
final userProviders = <ProviderOrFamily>[
  userProvider,
  userPreferencesProvider,
  userSettingsProvider,
];

// Separate business logic
class AuthNotifier extends Notifier<AuthState> {
  @override
  AuthState build() => const AuthState.initial();

  Future<void> login(String email, String password) async {
    state = const AuthState.loading();
    try {
      final user = await _authService.login(email, password);
      state = AuthState.authenticated(user);
    } catch (e) {
      state = AuthState.error(e.toString());
    }
  }
}
```

2. **State Updates**
```dart
// Atomic updates
void updateUserProfile(UserProfile profile) {
  state = state.copyWith(
    name: profile.name,
    email: profile.email,
    avatar: profile.avatar,
  );
}

// Batch updates if needed
void resetUser() {
  ref.invalidate(userProvider);
  ref.invalidate(cartProvider);
  ref.invalidate(preferencesProvider);
}
```

3. **Error Handling**
```dart
final apiProvider = FutureProvider<Data>((ref) async {
  try {
    return await api.fetchData();
  } catch (e) {
    throw UserFriendlyError('Failed to load data: $e');
  }
});

// In UI
ref.watch(apiProvider).when(
  data: (data) => DataWidget(data),
  loading: () => const LoadingSpinner(),
  error: (error, stack) => ErrorWidget(error.toString()),
);
```

