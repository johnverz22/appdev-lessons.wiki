## **Module 1: API Pagination with Laravel**  
### **Objective:**  
Implement efficient API pagination using Laravel’s built-in paginator.

### **Topics Covered:**  

1. **Introduction to Pagination in APIs**  
   - Benefits of paginating API responses.
   - Comparing `paginate()`, `simplePaginate()`, and `cursorPaginate()`.

2. **Paginating API Responses**  
   - Implementing pagination in an API controller:
     ```php
     public function index()
     {
         $users = User::paginate(10);
         return response()->json($users);
     }
     ```
   - Using query parameters to customize pagination:
     ```php
     $users = User::paginate(request()->query('per_page', 10));
     ```

3. **Customizing Pagination Meta Data**  
   - Returning a cleaner JSON response:
     ```php
     return response()->json([
         'data' => $users->items(),
         'meta' => [
             'current_page' => $users->currentPage(),
             'total_pages' => $users->lastPage(),
             'total_records' => $users->total()
         ]
     ]);
     ```

4. **Using Cursor Pagination for Large Datasets**  
   - Implementing cursor-based pagination:
     ```php
     return User::cursorPaginate(10);
     ```

---

## **Module 2: API Middleware for Authentication & Role Management**  
### **Objective:**  
Secure RESTful APIs using Laravel middleware.

### **Topics Covered:**  

1. **Understanding Middleware in APIs**  
   - Role of middleware in API security.
   - Applying middleware at different levels: **Global, Route, and Controller**.

2. **Creating Custom Middleware**  
   - Generate middleware:
     ```bash
     php artisan make:middleware CheckRole
     ```
   - Implement role-based access control:
     ```php
     public function handle(Request $request, Closure $next, $role)
     {
         if (!$request->user() || $request->user()->role !== $role) {
             return response()->json(['message' => 'Forbidden'], 403);
         }
         return $next($request);
     }
     ```
   - Register middleware in `app/Http/Kernel.php`:
     ```php
     protected $routeMiddleware = [
         'role' => \App\Http\Middleware\CheckRole::class,
     ];
     ```

3. **Applying Middleware to API Routes**  
   ```php
   Route::middleware(['auth:sanctum', 'role:admin'])->group(function () {
       Route::get('/admin/dashboard', [AdminController::class, 'dashboard']);
   });
   ```

4. **Handling API Authentication with Laravel Sanctum**  
   - Install Sanctum:
     ```bash
     composer require laravel/sanctum
     php artisan vendor:publish --provider="Laravel\\Sanctum\\SanctumServiceProvider"
     php artisan migrate
     ```
   - Protect routes with `auth:sanctum`:
     ```php
     Route::middleware('auth:sanctum')->get('/user', function (Request $request) {
         return response()->json($request->user());
     });
     ```

---

## **Module 3: Database Transactions with Stored Procedures & Functions in MS SQL Server**  
### **Objective:**  
Implement **transactions, stored procedures, and functions** in Laravel when using Microsoft SQL Server.

### **Topics Covered:**  

1. **Introduction to Database Transactions**  
   - Why transactions matter in API development.
   - ACID principles in SQL Server.

2. **Using Transactions in Laravel API Controllers**  
   - Implementing transactions with `DB::transaction()`:
     ```php
     DB::transaction(function () {
         DB::table('users')->update(['active' => 1]);
         DB::table('logs')->insert(['message' => 'Users activated']);
     });
     ```

3. **Working with Stored Procedures**  
   - **Creating a Stored Procedure in MS SQL Server**:
     ```sql
     CREATE PROCEDURE GetActiveUsers
     AS
     BEGIN
         SELECT * FROM users WHERE active = 1;
     END
     ```
   - **Calling Stored Procedures from Laravel**:
     ```php
     $users = DB::select('EXEC GetActiveUsers');
     return response()->json($users);
     ```

   - **Passing Parameters to Stored Procedures**:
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

4. **Working with SQL Server Functions in Laravel**  
   - **Creating a Scalar Function**:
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
   - **Calling a Function in Laravel**:
     ```php
     $userName = DB::select('SELECT dbo.GetUserName(?) AS name', [1]);
     return response()->json(['name' => $userName[0]->name]);
     ```

5. **Executing Stored Procedures Inside a Transaction**  
   - Using stored procedures in a transactional API:
     ```php
     DB::transaction(function () {
         DB::statement('EXEC UpdateUserBalance ?, ?', [1, 500]);
         DB::statement('EXEC LogTransaction ?, ?', [1, 'Balance updated']);
     });
     ```

---

## **Practice Problems**
### **1. API Pagination Challenge**
- **Task:** Implement a paginated API endpoint `/api/products` that returns 15 products per page.
- **Hint:** Use `Product::paginate(15);`.

### **2. Middleware Challenge**
- **Task:** Create a custom middleware `EnsureUserIsActive` that checks if a user’s `active` status is `1` before allowing access.
- **Hint:** `$request->user()->active === 1`.

### **3. API Authentication Challenge**
- **Task:** Secure the `/api/orders` endpoint so only authenticated users with a `customer` role can access it.
- **Hint:** Use Laravel Sanctum authentication and role-based middleware.

### **4. Stored Procedure Challenge**
- **Task:** Write a stored procedure `GetOrdersByUser(@userId INT)` that fetches all orders for a given user and call it from Laravel.
- **Hint:** Use `DB::select('EXEC GetOrdersByUser ?', [$userId]);`.

### **5. SQL Server Function Challenge**
- **Task:** Create a function `GetUserEmail(@userId INT)` that returns the email of a user, and call it from Laravel.
- **Hint:** Use `DB::select('SELECT dbo.GetUserEmail(?)', [$userId]);`.

---

## **Next Steps**
- **Implement Rate Limiting**: Use Laravel’s `throttle` middleware to prevent API abuse.
- **Optimize Queries**: Use SQL indexing and query optimization techniques.
- **API Documentation**: Generate API documentation using Swagger (`darkaonline/l5-swagger`).