# **Learning Outline: Blade Syntax & Techniques, Model Pagination, and DB Transactions Using Stored Procedures & Functions (MS SQL Server)**  

## **Module 1: Mastering Blade Syntax and Techniques**  
### **Objective:**  
Understand Laravel's Blade templating engine and learn advanced techniques for structuring dynamic views efficiently.

### **Topics Covered:**  
1. **Introduction to Blade**  
   - What is Blade?  
   - Benefits of using Blade over plain PHP templates.  

2. **Blade Directives**  
   - **`@if`, `@elseif`, `@else`, `@endif`** – Conditional rendering.  
     ```php
     @if($user->isAdmin())
         <p>Welcome, Admin!</p>
     @endif
     ```
   - **`@foreach`, `@for`, `@while`** – Looping through data.  
     ```php
     @foreach($users as $user)
         <p>{{ $user->name }}</p>
     @endforeach
     ```
   - **`@include`** – Including partial views.  
     ```php
     @include('partials.header')
     ```
   - **`@extends` and `@section`** – Using layouts.  
     ```php
     @extends('layouts.app')

     @section('content')
         <p>Welcome to Laravel</p>
     @endsection
     ```
   - **`@yield`** – Defining layout placeholders.  
     ```php
     <main>
         @yield('content')
     </main>
     ```

3. **Blade Components & Slots**  
   - Creating reusable components:  
     ```bash
     php artisan make:component Alert
     ```
   - Example component (`resources/views/components/alert.blade.php`):  
     ```php
     <div class="alert alert-{{ $type }}">
         {{ $slot }}
     </div>
     ```
   - Usage:  
     ```php
     <x-alert type="danger">Something went wrong!</x-alert>
     ```

4. **Blade Conditionals & Loops**  
   - Checking if a collection is empty:  
     ```php
     @forelse($posts as $post)
         <p>{{ $post->title }}</p>
     @empty
         <p>No posts available.</p>
     @endforelse
     ```

5. **Blade Directives for CSRF, Auth, and Other Helpers**  
   - **CSRF Protection:**  
     ```php
     <form action="/submit" method="POST">
         @csrf
         <input type="text" name="name">
     </form>
     ```
   - **Checking Authentication:**  
     ```php
     @auth
         <p>Welcome, {{ auth()->user()->name }}!</p>
     @endauth
     ```
   - **Checking Guest Users:**  
     ```php
     @guest
         <p>Please log in.</p>
     @endguest
     ```

---

## **Module 2: Model Pagination in Laravel**  
### **Objective:**  
Implement efficient pagination using Laravel's built-in paginator.

### **Topics Covered:**  
1. **Introduction to Pagination**  
   - Importance of pagination in large datasets.  

2. **Paginating Data in Controllers**  
   - Using `paginate()`:  
     ```php
     public function index()
     {
         $users = User::paginate(10);
         return view('users.index', compact('users'));
     }
     ```

3. **Displaying Pagination Links in Blade**  
   ```php
   {{ $users->links() }}
   ```

4. **Customizing Pagination Views**  
   - Publish default pagination views:  
     ```bash
     php artisan vendor:publish --tag=laravel-pagination
     ```

5. **Using Simple Pagination for Performance**  
   ```php
   $users = User::simplePaginate(10);
   ```

6. **Paginating API Responses**  
   ```php
   return User::paginate(10);
   ```

---

## **Module 3: Database Transactions with Stored Procedures & Functions in MS SQL Server**  
### **Objective:**  
Learn how to execute stored procedures and functions in Laravel with Microsoft SQL Server.

### **Topics Covered:**  
1. **Introduction to Database Transactions**  
   - Why use transactions?
   - Atomicity, Consistency, Isolation, Durability (ACID).

2. **Working with Transactions in Laravel**  
   - Using `DB::transaction()`:  
     ```php
     DB::transaction(function () {
         DB::table('users')->update(['active' => 1]);
         DB::table('logs')->insert(['message' => 'Users activated']);
     });
     ```

3. **Creating & Calling Stored Procedures in SQL Server**  
   - Creating a stored procedure in MS SQL Server:  
     ```sql
     CREATE PROCEDURE GetActiveUsers
     AS
     BEGIN
         SELECT * FROM users WHERE active = 1;
     END
     ```

   - Calling the stored procedure in Laravel:  
     ```php
     $users = DB::select('EXEC GetActiveUsers');
     ```

   - Calling a stored procedure with parameters:  
     ```sql
     CREATE PROCEDURE GetUsersByStatus (@status BIT)
     AS
     BEGIN
         SELECT * FROM users WHERE active = @status;
     END
     ```
     ```php
     $users = DB::select('EXEC GetUsersByStatus ?', [1]);
     ```

4. **Creating & Using SQL Server Functions**  
   - Creating a scalar function:  
     ```sql
     CREATE FUNCTION dbo.GetUserName (@userId INT)
     RETURNS VARCHAR(255)
     AS
     BEGIN
         DECLARE @name VARCHAR(255);
         SELECT @name = name FROM users WHERE id = @userId;
         RETURN @name;
     END;
     ```
   - Calling a SQL function in Laravel:  
     ```php
     $userName = DB::select('SELECT dbo.GetUserName(?) AS name', [1]);
     ```

5. **Executing Stored Procedures Inside a Transaction**  
   ```php
   DB::transaction(function () {
       DB::statement('EXEC UpdateUserBalance ?, ?', [1, 500]);
       DB::statement('EXEC LogTransaction ?, ?', [1, 'Balance updated']);
   });
   ```

---

## **Practice Problems**
### **1. Blade Practice**
- **Task:** Create a Blade layout with a navigation bar, a content section using `@yield()`, and an included footer.
- **Hint:** Use `@extends()`, `@section()`, and `@include()`.

### **2. Pagination Challenge**
- **Task:** Modify an existing Laravel model to paginate `products` in sets of 20 per page.
- **Hint:** Use `$products = Product::paginate(20);`.

### **3. Middleware & Stored Procedure Challenge**
- **Task:** Create middleware that logs every API request and uses a stored procedure to insert logs into the database.
- **Hint:** Use `DB::statement('EXEC InsertLog ?, ?', [$userId, $url]);`.

### **4. SQL Server Function Challenge**
- **Task:** Create a SQL Server function that returns a user’s full name and call it from Laravel.
- **Hint:** Use `DB::select('SELECT dbo.GetFullName(?)', [$userId]);`.
