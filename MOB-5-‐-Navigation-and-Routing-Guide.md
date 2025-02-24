# Flutter Router Guide: A Beginner's Guide with Examples

## Understanding Basic Routing

### What is Routing?
Routing is how we navigate between different screens (pages) in a Flutter app. Think of it like changing pages in a book - each page is a different screen in your app.

### 1. Basic Routes Setup
Let's break down the initial setup:

```dart
class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Flutter Router Demo',
      initialRoute: '/',  // This is your starting page
      routes: {
        '/': (context) => const HomeScreen(),  // Home page
        '/details': (context) => const DetailScreen(),  // Details page
        '/settings': (context) => const SettingsScreen(),  // Settings page
      },
    );
  }
}
```

**What's happening here?**
- `initialRoute: '/'` tells Flutter which screen to show first
- `routes` is like a map where:
  - The keys (like '/') are the route names
  - The values are the screens to show
- Think of route names like web URLs - '/settings' will show the settings screen

### 2. Basic Navigation
Here's how to move between screens:

```dart
// Button to go to a new screen
ElevatedButton(
  onPressed: () {
    Navigator.pushNamed(context, '/details');
  },
  child: const Text('Go to Details'),
),

// Button to go back
ElevatedButton(
  onPressed: () {
    Navigator.pop(context);
  },
  child: const Text('Go Back'),
),
```

**Understanding the code:**
- `Navigator.pushNamed` adds a new screen on top of the current one
- `Navigator.pop` removes the current screen and shows the previous one
- Think of it like a stack of papers - you can add (push) or remove (pop) pages

## Passing Data Between Screens

### 1. Creating a Data Model
```dart
class Product {
  final int id;
  final String name;
  final double price;

  Product({
    required this.id,
    required this.name,
    required this.price,
  });
}
```

**What is this?**
- This is a blueprint for product data
- It defines what information we want to pass between screens
- Like filling out a form with specific fields

### 2. Sending and Receiving Data
```dart
// Sending data to another screen
Navigator.pushNamed(
  context,
  '/product-detail',
  arguments: Product(
    id: 1,
    name: 'Example Product',
    price: 99.99,
  ),
);

// Receiving data on the other screen
final product = ModalRoute.of(context)!.settings.arguments as Product;
```

**How it works:**
- `arguments` is like an envelope carrying data to the next screen
- `ModalRoute.of(context)` opens that envelope to get the data
- The `as Product` part tells Flutter what type of data to expect

## Route Generation (Advanced but Important)

### Understanding onGenerateRoute
```dart
onGenerateRoute: (settings) {
  switch (settings.name) {
    case '/':
      return MaterialPageRoute(
        builder: (context) => const HomeScreen(),
      );
    
    case '/product-detail':
      final product = settings.arguments as Product;
      return MaterialPageRoute(
        builder: (context) => ProductDetailScreen(product: product),
      );
      
    default:
      return MaterialPageRoute(
        builder: (context) => const NotFoundScreen(),
      );
  }
},
```

**What's happening?**
- This is like a traffic controller for your app
- When you try to go to a route:
  1. Flutter checks the route name (settings.name)
  2. Creates the right screen based on the case
  3. Handles any data being passed (settings.arguments)
  4. Shows an error page if the route doesn't exist

## Protected Routes (Route Guards)

```dart
class AuthGuard {
  static bool isAuthenticated = false;

  static Route<dynamic> guardRoute(Widget destination) {
    return MaterialPageRoute(
      builder: (context) {
        if (isAuthenticated) {
          return destination;  // Show requested page
        } else {
          return const LoginScreen();  // Show login instead
        }
      },
    );
  }
}
```

**How this helps:**
- Works like a security guard for your screens
- Checks if user is logged in (isAuthenticated)
- If not logged in, sends them to login screen instead
- Protects private screens from unauthorized access

## Common Navigation Patterns Explained

### 1. Going Back to a Specific Screen
```dart
Navigator.popUntil(context, ModalRoute.withName('/home'));
```
**What it does:** Keeps removing screens until it finds '/home'

### 2. Replacing the Current Screen
```dart
Navigator.pushReplacementNamed(context, '/new-route');
```
**What it does:** Swaps current screen with a new one without adding to the stack

### 3. Clear Everything and Start Fresh
```dart
Navigator.pushNamedAndRemoveUntil(
  context,
  '/home',
  (route) => false,
);
```
**What it does:** Removes all screens and shows only the home screen

### 4. Getting Results from Screens
```dart
final result = await Navigator.pushNamed(
  context,
  '/selection-screen',
);

if (result != null) {
  // Use the result
}
```
**What it does:** 
- Opens a screen and waits for it to return data
- Like sending someone to shop and waiting for them to bring items back

## Best Practices for Organization

### 1. Route Constants
```dart
class Routes {
  static const String home = '/';
  static const String details = '/details';
}
```
**Why this helps:**
- Prevents typing mistakes in route names
- Makes it easier to change route names later
- Enables code completion in your IDE

### 2. Arguments Class
```dart
class ProductDetailArguments {
  final String id;
  final String title;
  
  ProductDetailArguments({
    required this.id,
    required this.title,
  });
}
```
**Benefits:**
- Makes it clear what data is needed for each screen
- Prevents sending wrong data types
- Makes code more maintainable

## Common Gotchas and Tips
1. Always check if data exists before using it
2. Remember that pop() won't work on the first screen
3. Handle the back button on Android properly
4. Use meaningful route names
5. Keep route logic organized and centralized

---

## Bottom Navigation Bar

### Basic Bottom Navigation
Create bottom navigation with multiple screens.

```dart
class HomeScreen extends StatefulWidget {
  @override
  _HomeScreenState createState() => _HomeScreenState();
}

class _HomeScreenState extends State<HomeScreen> {
  int _selectedIndex = 0;
  
  final List<Widget> _screens = [
    FeedScreen(),
    SearchScreen(),
    ProfileScreen(),
  ];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: _screens[_selectedIndex],
      bottomNavigationBar: BottomNavigationBar(
        currentIndex: _selectedIndex,
        onTap: (index) {
          setState(() {
            _selectedIndex = index;
          });
        },
        items: [
          BottomNavigationBarItem(
            icon: Icon(Icons.home),
            label: 'Home',
          ),
          BottomNavigationBarItem(
            icon: Icon(Icons.search),
            label: 'Search',
          ),
          BottomNavigationBarItem(
            icon: Icon(Icons.person),
            label: 'Profile',
          ),
        ],
      ),
    );
  }
}
```

### Persistent Bottom Navigation
Keep screen state when switching tabs.

```dart
class HomeScreen extends StatefulWidget {
  @override
  _HomeScreenState createState() => _HomeScreenState();
}

class _HomeScreenState extends State<HomeScreen> {
  int _selectedIndex = 0;
  
  final List<Widget> _screens = [
    FeedScreen(),
    SearchScreen(),
    ProfileScreen(),
  ];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: IndexedStack(
        index: _selectedIndex,
        children: _screens,
      ),
      bottomNavigationBar: BottomNavigationBar(
        currentIndex: _selectedIndex,
        onTap: (index) {
          setState(() {
            _selectedIndex = index;
          });
        },
        items: [
          BottomNavigationBarItem(
            icon: Icon(Icons.home),
            label: 'Home',
          ),
          BottomNavigationBarItem(
            icon: Icon(Icons.search),
            label: 'Search',
          ),
          BottomNavigationBarItem(
            icon: Icon(Icons.person),
            label: 'Profile',
          ),
        ],
      ),
    );
  }
}
```

## Navigation Drawer

### Basic Drawer
Create a side menu drawer.

```dart
Scaffold(
  appBar: AppBar(title: Text('My App')),
  drawer: Drawer(
    child: ListView(
      padding: EdgeInsets.zero,
      children: [
        DrawerHeader(
          decoration: BoxDecoration(
            color: Colors.blue,
          ),
          child: Text(
            'App Name',
            style: TextStyle(
              color: Colors.white,
              fontSize: 24,
            ),
          ),
        ),
        ListTile(
          leading: Icon(Icons.home),
          title: Text('Home'),
          onTap: () {
            Navigator.pop(context); // Close drawer
            Navigator.pushNamed(context, '/');
          },
        ),
        ListTile(
          leading: Icon(Icons.settings),
          title: Text('Settings'),
          onTap: () {
            Navigator.pop(context); // Close drawer
            Navigator.pushNamed(context, '/settings');
          },
        ),
      ],
    ),
  ),
  body: Center(
    child: Text('Main Content'),
  ),
);
```

## Best Practices

1. **Route Management**
   - Keep route names as constants
   - Use meaningful route names
   - Handle unknown routes

```dart
class Routes {
  static const String home = '/';
  static const String details = '/details';
  static const String settings = '/settings';
}

MaterialApp(
  onUnknownRoute: (settings) {
    return MaterialPageRoute(
      builder: (context) => NotFoundScreen(),
    );
  },
);
```

2. **Data Passing**
   - Use strongly typed objects instead of dynamic maps
   - Validate arguments in screen constructors
   - Consider using state management for complex data

3. **Navigation Structure**
   - Plan navigation structure before implementation
   - Use appropriate navigation patterns for your app type
   - Consider deep linking requirements

4. **Performance**
   - Use IndexedStack for bottom navigation when needed
   - Dispose of controllers and listeners
   - Avoid rebuilding screens unnecessarily

## Common Navigation Patterns

### Tab-based Navigation
```dart
DefaultTabController(
  length: 3,
  child: Scaffold(
    appBar: AppBar(
      bottom: TabBar(
        tabs: [
          Tab(icon: Icon(Icons.home)),
          Tab(icon: Icon(Icons.business)),
          Tab(icon: Icon(Icons.school)),
        ],
      ),
    ),
    body: TabBarView(
      children: [
        HomeTab(),
        BusinessTab(),
        SchoolTab(),
      ],
    ),
  ),
);
```

### Master-Detail Navigation
```dart
class MasterDetailScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Row(
      children: [
        Expanded(
          flex: 1,
          child: ItemListScreen(),
        ),
        Expanded(
          flex: 2,
          child: ItemDetailScreen(),
        ),
      ],
    );
  }
}
```

## Debugging Tips

1. Use Navigator observer to track navigation:
```dart
MaterialApp(
  navigatorObservers: [
    NavigatorObserver(),
  ],
);
```

2. Log navigation events:
```dart
Navigator.push(
  context,
  MaterialPageRoute(
    builder: (context) => SecondScreen(),
  ),
).then((_) => print('Navigation completed'));
```

3. Check current route name:
```dart
print(ModalRoute.of(context)?.settings.name);
```