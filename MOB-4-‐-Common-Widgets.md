# Essential Flutter Widgets Guide

## Core Flutter Widgets

### Text
The fundamental widget for displaying text.
```dart
Text(
  'Hello World',
  style: TextStyle(
    fontSize: 24,
    fontWeight: FontWeight.bold,
    color: Colors.blue,
  ),
  textAlign: TextAlign.center,
  overflow: TextOverflow.ellipsis,
)
```
Common properties:
- `style`: Customize text appearance (size, color, weight)
- `textAlign`: Control text alignment
- `overflow`: Handle text that doesn't fit
- `maxLines`: Limit number of lines

### Container
A versatile widget for layout and decoration.
```dart
Container(
  width: 200,
  height: 100,
  padding: EdgeInsets.all(16),
  margin: EdgeInsets.symmetric(vertical: 8),
  decoration: BoxDecoration(
    color: Colors.white,
    borderRadius: BorderRadius.circular(8),
    boxShadow: [
      BoxShadow(
        color: Colors.grey.withOpacity(0.5),
        spreadRadius: 2,
        blurRadius: 5,
      ),
    ],
  ),
  child: Text('Inside Container'),
)
```
Common properties:
- `width/height`: Set dimensions
- `padding/margin`: Add spacing
- `decoration`: Add visual effects (colors, borders, shadows)
- `alignment`: Position child widget

### Column & Row
Essential widgets for linear layouts.
```dart
Column(
  mainAxisAlignment: MainAxisAlignment.center,
  crossAxisAlignment: CrossAxisAlignment.start,
  children: [
    Text('Item 1'),
    Text('Item 2'),
  ],
)
```
Common properties:
- `mainAxisAlignment`: Vertical alignment for Column, horizontal for Row
- `crossAxisAlignment`: Horizontal alignment for Column, vertical for Row
- `mainAxisSize`: Control main axis size (min/max)
- `children`: List of widgets to display

### ListView
Scrollable list of widgets.
```dart
ListView.builder(
  itemCount: items.length,
  itemBuilder: (context, index) {
    return ListTile(
      title: Text(items[index]),
    );
  },
)
```
Common properties:
- `itemCount`: Number of items
- `itemBuilder`: Function to build each item
- `scrollDirection`: Vertical or horizontal scrolling
- `padding`: Space around the list

### Image
Display images from various sources.
```dart
Image.network(
  'https://example.com/image.jpg',
  width: 200,
  height: 200,
  fit: BoxFit.cover,
)
```
Common properties:
- `fit`: How image should fit its container
- `width/height`: Image dimensions
- `loadingBuilder`: Custom loading indicator
- `errorBuilder`: Handle loading errors

### Stack
Layer widgets on top of each other.
```dart
Stack(
  alignment: Alignment.center,
  children: [
    Image.network('background.jpg'),
    Container(
      color: Colors.black.withOpacity(0.5),
    ),
    Text('Overlay Text'),
  ],
)
```
Common properties:
- `alignment`: Position of children
- `fit`: How children fit the stack
- `clipBehavior`: How to clip children

### GridView
Display items in a scrollable grid.
```dart
GridView.builder(
  gridDelegate: SliverGridDelegateWithFixedCrossAxisCount(
    crossAxisCount: 2,
    mainAxisSpacing: 10,
    crossAxisSpacing: 10,
  ),
  itemCount: items.length,
  itemBuilder: (context, index) {
    return Card(
      child: Center(child: Text('Item $index')),
    );
  },
)
```
Common properties:
- `gridDelegate`: Control grid layout
- `itemCount`: Number of items
- `itemBuilder`: Function to build each item
- `padding`: Space around the grid

### SingleChildScrollView
Make content scrollable.
```dart
SingleChildScrollView(
  scrollDirection: Axis.vertical,
  child: Column(
    children: [
      // Long content here
    ],
  ),
)
```
Common properties:
- `scrollDirection`: Vertical or horizontal scrolling
- `padding`: Space around content
- `physics`: Scroll behavior

### Expanded & Flexible
Control how widgets use available space.
```dart
Row(
  children: [
    Expanded(
      flex: 2,
      child: Container(color: Colors.red),
    ),
    Flexible(
      flex: 1,
      child: Container(color: Colors.blue),
    ),
  ],
)
```
Common properties:
- `flex`: Proportion of space to take
- `fit`: How to fit in space (Flexible only)

## Input Widgets

### TextField
Text input field.
```dart
TextField(
  controller: TextEditingController(),
  decoration: InputDecoration(
    labelText: 'Username',
    hintText: 'Enter your username',
    prefixIcon: Icon(Icons.person),
    border: OutlineInputBorder(),
  ),
  onChanged: (value) {
    print('Input changed: $value');
  },
)
```
Common properties:
- `controller`: Control text input
- `decoration`: Field appearance
- `onChanged`: Handle text changes
- `keyboardType`: Input type

### ElevatedButton
Material Design raised button.
```dart
ElevatedButton(
  onPressed: () {
    // Handle press
  },
  style: ElevatedButton.styleFrom(
    primary: Colors.blue,
    padding: EdgeInsets.symmetric(horizontal: 20, vertical: 10),
  ),
  child: Text('Press Me'),
)
```
Common properties:
- `onPressed`: Press handler
- `style`: Button appearance
- `child`: Button content

### Checkbox & Switch
Toggle inputs.
```dart
Checkbox(
  value: isChecked,
  onChanged: (bool? value) {
    setState(() {
      isChecked = value!;
    });
  },
)

Switch(
  value: isOn,
  onChanged: (bool value) {
    setState(() {
      isOn = value;
    });
  },
)
```
Common properties:
- `value`: Current state
- `onChanged`: State change handler
- `activeColor`: Color when active

## Layout Widgets

### Padding
Add padding around widgets.
```dart
Padding(
  padding: EdgeInsets.all(16.0),
  child: Text('Padded Text'),
)
```
Common properties:
- `padding`: Space around child

### SizedBox
Fixed-size space or gap.
```dart
SizedBox(
  width: 100,
  height: 100,
  child: Container(color: Colors.blue),
)

// Used as a gap
SizedBox(height: 20)
```
Common properties:
- `width/height`: Box dimensions

### AspectRatio
Maintain width/height ratio.
```dart
AspectRatio(
  aspectRatio: 16 / 9,
  child: Container(color: Colors.green),
)
```
Common properties:
- `aspectRatio`: Width to height ratio

### Wrap
Flow widgets to next line when out of space.
```dart
Wrap(
  spacing: 8.0,
  runSpacing: 8.0,
  children: [
    Chip(label: Text('Tag 1')),
    Chip(label: Text('Tag 2')),
    Chip(label: Text('Long Tag 3')),
  ],
)
```
Common properties:
- `spacing`: Space between children
- `runSpacing`: Space between lines
- `direction`: Layout direction

## Navigation Widgets

### TabBar & TabBarView
Create tabbed interfaces.
```dart
DefaultTabController(
  length: 3,
  child: Scaffold(
    appBar: AppBar(
      bottom: TabBar(
        tabs: [
          Tab(icon: Icon(Icons.home)),
          Tab(icon: Icon(Icons.person)),
          Tab(icon: Icon(Icons.settings)),
        ],
      ),
    ),
    body: TabBarView(
      children: [
        HomeScreen(),
        ProfileScreen(),
        SettingsScreen(),
      ],
    ),
  ),
)
```
Common properties:
- `tabs`: List of tabs
- `controller`: Tab controller
- `isScrollable`: Allow scrolling tabs

### BottomNavigationBar
Bottom app navigation.
```dart
BottomNavigationBar(
  currentIndex: selectedIndex,
  onTap: (int index) {
    setState(() {
      selectedIndex = index;
    });
  },
  items: [
    BottomNavigationBarItem(
      icon: Icon(Icons.home),
      label: 'Home',
    ),
    BottomNavigationBarItem(
      icon: Icon(Icons.business),
      label: 'Business',
    ),
  ],
)
```
Common properties:
- `items`: Navigation items
- `currentIndex`: Selected item
- `onTap`: Item selection handler

## Popular pub.dev Widgets

### GetX
Popular state management and navigation solution.
```dart
Get.to(NextScreen());  // Navigation
Get.snackbar('Title', 'Message');  // Show snackbar
```
Key features:
- Route management
- State management
- Dependency injection
- Snackbars and dialogs

### flutter_bloc
State management pattern.
```dart
BlocBuilder<CounterBloc, int>(
  builder: (context, count) {
    return Text('Count: $count');
  },
)
```
Key features:
- Separation of UI and business logic
- Built-in state management
- Easy testing
- Developer tools

### cached_network_image
Efficient image loading and caching.
```dart
CachedNetworkImage(
  imageUrl: 'https://example.com/image.jpg',
  placeholder: (context, url) => CircularProgressIndicator(),
  errorWidget: (context, url, error) => Icon(Icons.error),
)
```
Key features:
- Image caching
- Placeholder support
- Error handling
- Loading indicators

### flutter_form_builder
Simplified form creation and validation.
```dart
FormBuilderTextField(
  name: 'email',
  decoration: InputDecoration(labelText: 'Email'),
  validator: FormBuilderValidators.email(),
)
```
Key features:
- Pre-built form fields
- Built-in validators
- Form state management
- Easy data collection

### google_fonts
Easy access to Google Fonts.
```dart
Text(
  'Hello World',
  style: GoogleFonts.roboto(
    fontSize: 24,
    fontWeight: FontWeight.bold,
  ),
)
```
Key features:
- Access to Google Fonts library
- Dynamic font loading
- Font customization
- Caching support

## Animation Widgets

### AnimatedContainer
Animate container properties.
```dart
AnimatedContainer(
  duration: Duration(milliseconds: 300),
  width: isExpanded ? 200.0 : 100.0,
  height: isExpanded ? 200.0 : 100.0,
  color: isExpanded ? Colors.blue : Colors.red,
  curve: Curves.easeInOut,
)
```
Common properties:
- `duration`: Animation length
- `curve`: Animation timing function
- Any Container property

### Hero
Shared element transitions.
```dart
Hero(
  tag: 'uniqueTag',
  child: Image.network('image.jpg'),
)
```
Common properties:
- `tag`: Unique identifier
- `child`: Widget to animate

## Material Design Widgets

### MaterialApp
Root widget for Material Design apps.
```dart
MaterialApp(
  title: 'My App',
  theme: ThemeData(
    primarySwatch: Colors.blue,
  ),
  home: HomeScreen(),
)
```
Common properties:
- `theme`: App-wide theming
- `home`: Initial screen
- `routes`: App navigation routes
- `title`: App name

### Scaffold
Basic Material Design layout structure.
```dart
Scaffold(
  appBar: AppBar(title: Text('My App')),
  body: Center(child: Text('Content')),
  floatingActionButton: FloatingActionButton(
    onPressed: () {},
    child: Icon(Icons.add),
  ),
)
```
Common properties:
- `appBar`: Top app bar
- `body`: Main content
- `drawer`: Side menu
- `floatingActionButton`: Floating button
- `bottomNavigationBar`: Bottom navigation

### Card
Material Design card container.
```dart
Card(
  elevation: 4,
  child: Padding(
    padding: EdgeInsets.all(16),
    child: Text('Card Content'),
  ),
)
```
Common properties:
- `elevation`: Shadow depth
- `shape`: Card shape
- `color`: Background color
- `margin`: Space around card

### SnackBar
Temporary message at screen bottom.
```dart
ScaffoldMessenger.of(context).showSnackBar(
  SnackBar(
    content: Text('This is a snackbar'),
    action: SnackBarAction(
      label: 'Undo',
      onPressed: () {
        // Handle action
      },
    ),
  ),
);
```
Common properties:
- `content`: Message content
- `duration`: Display time
- `action`: Optional action button

### AlertDialog
Modal dialog box.
```dart
showDialog(
  context: context,
  builder: (BuildContext context) {
    return AlertDialog(
      title: Text('Alert'),
      content: Text('Are you sure?'),
      actions: [
        TextButton(
          child: Text('Cancel'),
          onPressed: () => Navigator.pop(context),
        ),
        TextButton(
          child: Text('OK'),
          onPressed: () {
            // Handle OK press
            Navigator.pop(context);
          },
        ),
      ],
    );
  },
);
```
Common properties:
- `title`: Dialog title
- `content`: Dialog message
- `actions`: Bottom buttons

## Tips for Beginners

1. Start with basic widgets (Container, Text, Column/Row) before moving to complex ones
2. Use the Flutter DevTools to inspect widget trees and debug layouts
3. Experiment with widget properties in a sample project
4. Check the official Flutter documentation for detailed widget information
5. Always consider widget performance, especially in lists and grids
6. Learn to use the Flutter Inspector to debug layout issues
7. Practice combining widgets to create custom layouts
8. Understand the difference between stateless and stateful widgets
9. Master the basic layout widgets before moving to complex UI
10. Keep your widget tree clean and avoid unnecessary nesting

## Common Widget Combinations

Here are some common widget combinations you'll often use:

1. List Item:
```dart
Card(
  child: ListTile(
    leading: Icon(Icons.person),
    title: Text('User Name'),
    subtitle: Text('Description'),
    trailing: Icon(Icons.arrow_forward),
  ),
)
```

2. Form Field:
```dart
Padding(
  padding: EdgeInsets.all(16.0),
  child: TextField(
    decoration: InputDecoration(
      labelText: 'Email',
      border: OutlineInputBorder(),
      prefixIcon: Icon(Icons.email),
    ),
  ),
)
```

3. Button with Loading:
```dart
ElevatedButton(
  onPressed: isLoading ? null : () {
    // Handle press
  },
  child: isLoading
    ? SizedBox(
        width: 20,
        height: 20,
        child: CircularProgressIndicator(color: Colors.white),
      )
    : Text('Submit'),
)
```

4. Image with Loading:
```dart
Stack(
  alignment: Alignment.center,
  children: [
    Image.network(
      'https://example.com/image.jpg',
      loadingBuilder: (context, child, progress) {
        return progress == null
          ? child
          : CircularProgressIndicator();
      },
    ),
    if (showOverlay)
      Container(
        color: Colors.black54