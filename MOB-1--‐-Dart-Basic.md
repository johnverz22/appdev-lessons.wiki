#### 1. **Introduction to Dart**
   - Dart is a statically typed, object-oriented programming language.
   - Designed for building UI applications, especially with Flutter.
   - Syntax is similar to Java, making it easier for Java developers to learn.

---

#### 2. **Dart Syntax**
##### **Variables**
   - Dart supports `var`, `final`, and `const` for variable declaration.
     ```dart
     var name = "John";       // Mutable variable
     final age = 30;          // Immutable, runtime constant
     const pi = 3.14;         // Compile-time constant
     ```
     > A **runtime constant** is a value that is determined at runtime and cannot be changed after it is assigned. It is typically declared using the `final` keyword.
     > A **compile-time constant** is a value that is determined at compile time and is immutable. It is declared using the `const` keyword. The value must be known before the program runs.
   - Type annotations are optional but recommended for clarity:
     ```dart
     String greeting = "Hello, Dart!";
     int count = 10;
     ```

##### **Data Types**
   - Common data types:
     - `int` and `double` for numbers.
     - `String` for text.
     - `bool` for true/false.
     - `List` (similar to arrays in Java).
     - `Map` for key-value pairs.
   - Examples:
     ```dart
     int a = 10;
     double b = 20.5;
     bool isActive = true;
     List<int> numbers = [1, 2, 3];
     Map<String, int> grades = {"Math": 90, "Science": 85};
     ```

---

#### 3. **Functions**
   - Dart functions are similar to Java methods:
     ```dart
     int add(int a, int b) {
       return a + b;
     }
     ```
   - Functions can also be written in a single line:
     ```dart
     int multiply(int a, int b) => a * b;
     ```
   - Optional parameters:
     - **Positional** (with default values):
       ```dart
       void greet([String name = "Guest"]) {
         print("Hello, $name!");
       }
       ```
     - **Named** (more readable, optional by default):
       ```dart
       void displayInfo({String? name, int? age}) {
         print("Name: $name, Age: $age");
       }
       ```

---

#### 4. **Control Flow**
   - Dart supports control structures like Java:
     ```dart
     // If-else
     if (age > 18) {
       print("Adult");
     } else {
       print("Minor");
     }

     // For loop
     for (int i = 0; i < 5; i++) {
       print(i);
     }

     // While loop
     int count = 0;
     while (count < 3) {
       print(count);
       count++;
     }

     // Switch-case
     String role = "Admin";
     switch (role) {
       case "Admin":
         print("Welcome Admin");
         break;
       case "User":
         print("Welcome User");
         break;
       default:
         print("Unknown Role");
     }
     ```

---

#### 5. **Object-Oriented Programming**
##### **Classes and Objects**
   - Dart classes resemble Java classes:
     ```dart
     class Person {
       String name;
       int age;

       // Constructor
       Person(this.name, this.age);

       void greet() {
         print("Hello, my name is $name and I am $age years old.");
       }
     }

     void main() {
       Person person = Person("Alice", 25);
       person.greet();
     }
     ```

##### **Inheritance**
   - Dart supports single inheritance:
     ```dart
     class Animal {
       void eat() {
         print("Eating...");
       }
     }

     class Dog extends Animal {
       void bark() {
         print("Barking...");
       }
     }

     void main() {
       Dog dog = Dog();
       dog.eat();
       dog.bark();
     }
     ```

---

#### 6. **Async Programming**
##### **Future**
   - Represents a value that will be available in the future.
     ```dart
     Future<String> fetchData() async {
       return "Data fetched";
     }
     ```

##### **Async/Await**
   - Simplifies working with asynchronous code:
     ```dart
     Future<String> fetchData() async {
       await Future.delayed(Duration(seconds: 2)); // Simulate delay
       return "Data fetched";
     }

     void main() async {
       print("Fetching data...");
       String data = await fetchData();
       print(data);
     }
     ```
   - Output:
     ```
     Fetching data...
     Data fetched
     ```

##### **Error Handling in Async Code**
   - Use `try-catch` to handle exceptions:
     ```dart
     void main() async {
       try {
         String data = await fetchData();
         print(data);
       } catch (e) {
         print("Error: $e");
       }
     }
     ```

---

#### 7. **Practice Exercises**
   - Write a Dart program to calculate the factorial of a number.
   - Create a class `Car` with properties `brand` and `speed`, and a method to display them.
   - Fetch dummy data using async programming and display it.