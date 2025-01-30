## **1. Setting Up Laravel for API Development**
### **1.1 Install Laravel**
```bash
composer create-project --prefer-dist laravel/laravel api-project
cd api-project
```

### **1.2 Configure Database**
Update the `.env` file with your database credentials:
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laravel_api
DB_USERNAME=root
DB_PASSWORD=
```

### **1.3 Enable API Routes**
Laravel provides a dedicated `routes/api.php` file for API routes. These routes are automatically prefixed with `/api`.

---

## **2. Creating API Endpoints**
### **2.1 Define Routes**
In `routes/api.php`, define routes for your API:
```php
use App\Http\Controllers\PostController;

Route::apiResource('posts', PostController::class);
```

### **2.2 HTTP Methods**
- **GET**: Retrieve data.
- **POST**: Create new data.
- **PUT/PATCH**: Update existing data.
- **DELETE**: Delete data.

Example routes:
```php
Route::get('/posts', [PostController::class, 'index']); // Get all posts
Route::get('/posts/{id}', [PostController::class, 'show']); // Get a single post
Route::post('/posts', [PostController::class, 'store']); // Create a post
Route::put('/posts/{id}', [PostController::class, 'update']); // Update a post
Route::delete('/posts/{id}', [PostController::class, 'destroy']); // Delete a post
```

---

## **3. Resource Controllers for CRUD Operations**
### **3.1 Create a Controller**
Generate a resource controller:
```bash
php artisan make:controller PostController --api
```

### **3.2 Implement CRUD Methods**
In `PostController.php`, implement the following methods:
```php
use App\Models\Post;
use Illuminate\Http\Request;

class PostController extends Controller
{
    // Get all posts
    public function index()
    {
        return Post::all();
    }

    // Get a single post
    public function show($id)
    {
        return Post::findOrFail($id);
    }

    // Create a post
    public function store(Request $request)
    {
        $post = Post::create($request->all());
        return response()->json($post, 201);
    }

    // Update a post
    public function update(Request $request, $id)
    {
        $post = Post::findOrFail($id);
        $post->update($request->all());
        return response()->json($post, 200);
    }

    // Delete a post
    public function destroy($id)
    {
        Post::destroy($id);
        return response()->json(null, 204);
    }
}
```

---

## **4. Eloquent ORM for Database Interaction**
### **4.1 Create a Model and Migration**
Generate a model and migration for the `posts` table:
```bash
php artisan make:model Post -m
```

### **4.2 Define the Schema**
In the migration file (`database/migrations/xxxx_xx_xx_create_posts_table.php`), define the table schema:
```php
public function up()
{
    Schema::create('posts', function (Blueprint $table) {
        $table->id();
        $table->string('title');
        $table->text('content');
        $table->timestamps();
    });
}
```

Run the migration:
```bash
php artisan migrate
```

### **4.3 Use Eloquent for CRUD Operations**
Eloquent provides simple methods for interacting with the database:
- **Create**: `Post::create($data)`
- **Read**: `Post::all()`, `Post::find($id)`
- **Update**: `Post::find($id)->update($data)`
- **Delete**: `Post::destroy($id)`

---

## **5. API Authentication**
### **5.1 Token-Based Authentication with Sanctum**
Install Laravel Sanctum:
```bash
composer require laravel/sanctum
```

Publish Sanctum's configuration and migration files:
```bash
php artisan vendor:publish --provider="Laravel\Sanctum\SanctumServiceProvider"
```

Run the migration:
```bash
php artisan migrate
```

### **5.2 Protect Routes**
Use the `auth:sanctum` middleware to protect routes:
```php
Route::middleware('auth:sanctum')->group(function () {
    Route::apiResource('posts', PostController::class);
});
```

### **5.3 User Authentication**
- **Register**: Create a user registration endpoint.
- **Login**: Issue an API token upon successful login.
- **Logout**: Revoke the user's token.

Example login method:
```php
use Illuminate\Support\Facades\Auth;

public function login(Request $request)
{
    if (Auth::attempt($request->only('email', 'password'))) {
        $user = Auth::user();
        $token = $user->createToken('api-token')->plainTextToken;
        return response()->json(['token' => $token], 200);
    }
    return response()->json(['error' => 'Invalid credentials'], 401);
}
```

---

## **6. Validation and Error Handling**
### **6.1 Validate Requests**
Use Laravel's built-in validation in your controller methods:
```php
public function store(Request $request)
{
    $validatedData = $request->validate([
        'title' => 'required|string|max:255',
        'content' => 'required|string',
    ]);

    $post = Post::create($validatedData);
    return response()->json($post, 201);
}
```

### **6.2 Custom Error Responses**
Return custom error messages and status codes:
```php
public function show($id)
{
    $post = Post::find($id);

    if (!$post) {
        return response()->json(['error' => 'Post not found'], 404);
    }

    return response()->json($post, 200);
}
```

### **6.3 Global Exception Handling**
Customize error responses in `app/Exceptions/Handler.php`:
```php
public function render($request, Throwable $exception)
{
    if ($exception instanceof ModelNotFoundException) {
        return response()->json(['error' => 'Resource not found'], 404);
    }
    return parent::render($request, $exception);
}
```

---

## **7. Testing Your API**
### **7.1 Use Postman**
- Test your API endpoints using Postman.
- Set headers (e.g., `Authorization: Bearer <token>` for protected routes).

### **7.2 Write Unit Tests**
Create tests for your API in `tests/Feature/PostTest.php`:
```php
public function test_can_get_all_posts()
{
    $response = $this->get('/api/posts');
    $response->assertStatus(200);
}
```

Run tests:
```bash
php artisan test
```

---

## **8. Deployment**
### **8.1 Optimize for Production**
- Cache routes and configuration:
  ```bash
  php artisan config:cache
  php artisan route:cache
  ```
- Use environment variables for sensitive data.

### **8.2 Deploy to a Server**
- Use platforms like **Heroku**, **AWS**, or **DigitalOcean**.
- Set up a web server (e.g., Nginx, Apache) and configure it for Laravel.

---

## **9. Resources**
- [Laravel Documentation](https://laravel.com/docs)
- [Laravel Sanctum Documentation](https://laravel.com/docs/sanctum)
- [Postman API Testing](https://www.postman.com/)

---

By following this guide, you can build a robust and secure RESTful API with Laravel. Happy coding! 🚀