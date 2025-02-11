## Basic Navigation

### Push and Pop Navigation
The simplest way to navigate between screens using the Navigator.

```dart
// Navigate to new screen
Navigator.push(
  context,
  MaterialPageRoute(builder: (context) => SecondScreen()),
);

// Go back to previous screen
Navigator.pop(context);
```

### Push Replacement
Replace current screen with new screen (can't go back).

```dart
Navigator.pushReplacement(
  context,
  MaterialPageRoute(builder: (context) => NewScreen()),
);
```

### Clear Stack and Push
Clear all previous screens and show new screen.

```dart
Navigator.pushAndRemoveUntil(
  context,
  MaterialPageRoute(builder: (context) => HomeScreen()),
  (Route<dynamic> route) => false,
);
```

## Named Routes

### Setting Up Named Routes
Define routes in MaterialApp.

```dart
MaterialApp(
  initialRoute: '/',
  routes: {
    '/': (context) => HomeScreen(),
    '/details': (context) => DetailsScreen(),
    '/settings': (context) => SettingsScreen(),
  },
);
```

### Using Named Routes
Navigate using route names.

```dart
// Navigate to named route
Navigator.pushNamed(
  context,
  '/details',
);

// Replace with named route
Navigator.pushReplacementNamed(
  context,
  '/settings',
);

// Clear stack and show named route
Navigator.pushNamedAndRemoveUntil(
  context,
  '/home',
  (route) => false,
);
```

## Passing Data Between Screens

### Direct Constructor Method
Pass data through constructor.

```dart
// Define screen with data
class DetailsScreen extends StatelessWidget {
  final String title;
  final int id;

  const DetailsScreen({
    required this.title,
    required this.id,
  });

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(title)),
      body: Text('ID: $id'),
    );
  }
}

// Navigate with data
Navigator.push(
  context,
  MaterialPageRoute(
    builder: (context) => DetailsScreen(
      title: 'Item Details',
      id: 123,
    ),
  ),
);
```

### Arguments in Named Routes
Pass data using arguments.

```dart
// Define routes with arguments
MaterialApp(
  onGenerateRoute: (settings) {
    if (settings.name == '/details') {
      final args = settings.arguments as Map<String, dynamic>;
      return MaterialPageRoute(
        builder: (context) => DetailsScreen(
          title: args['title'],
          id: args['id'],
        ),
      );
    }
    return null;
  },
);

// Navigate with arguments
Navigator.pushNamed(
  context,
  '/details',
  arguments: {
    'title': 'Item Details',
    'id': 123,
  },
);
```

### Returning Data from Screen
Get result from pushed screen.

```dart
// Push and wait for result
final result = await Navigator.push(
  context,
  MaterialPageRoute(builder: (context) => SelectionScreen()),
);

// Return data from pushed screen
Navigator.pop(context, 'Selected Item');
```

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