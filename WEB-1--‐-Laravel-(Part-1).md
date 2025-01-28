### **Module 1: Introduction to Laravel**
#### **Objective:** 
Understand the fundamentals of Laravel and set up the development environment.

**Content:**
1. **Introduction to Laravel**
   - Laravel's history and community.
   - Benefits of using Laravel (e.g., expressive syntax, MVC pattern).
   
2. **Setting Up the Development Environment**
   - Tools Required: Laravel Herd (or alternatives like XAMPP, WAMP, Docker).
   - Installation Steps:
     ```bash
     # Install Laravel Herd (Mac/Windows)
     brew install herd
     ```
   - Configuration:
     - Explain the `Herd` setup for PHP and Composer.

3. **Creating Your First Laravel Project**
   - Command to generate a Laravel project:
     ```bash
     laravel new example
     ```
   - Directory structure overview (`app`, `resources`, `routes`, etc.).
   - Running the application locally:
     ```bash
     php artisan serve
     ```

4. **Output Verification**
   - Open your browser and navigate to `http://example.test`.
   - Verify the default Laravel welcome page.

---

### **Module 2: First Route and View**
#### **Objective:** 
Learn to create basic routes and views in Laravel.

**Content:**
1. **Routing Basics**
   - Open `routes/web.php`.
   - Example route:
     ```php
     Route::get('/', function () {
         return view('welcome');
     });
     ```

2. **Creating a Custom Route**
   - Add a route for "About":
     ```php
     Route::get('/about', function () {
         return 'About Page';
     });
     ```
   - Explanation of HTTP verbs and URL mapping.

3. **Returning Views**
   - Creating a view:
     - File path: `resources/views/about.blade.php`.
     ```html
     <html>
     <body>
         <h1>About Page</h1>
     </body>
     </html>
     ```
   - Returning it from a route:
     ```php
     Route::get('/about', function () {
         return view('about');
     });
     ```

4. **Rendering Dynamic Content**
   - Passing data to views:
     ```php
     Route::get('/about', function () {
         return view('about', ['name' => 'Laravel']);
     });
     ```
   - Use the variable in the Blade template:
     ```html
     <h1>About {{ $name }}</h1>
     ```

---

### **Module 3: Layouts and Components**
#### **Objective:** 
Build reusable layouts using Blade templating.

**Content:**
1. **Creating a Layout**
   - Define a base layout in `resources/views/layouts/app.blade.php`:
     ```html
     <!DOCTYPE html>
     <html>
     <head>
         <title>Laravel App</title>
     </head>
     <body>
         <header>
             <nav>
                 <a href="/">Home</a>
                 <a href="/about">About</a>
             </nav>
         </header>
         <main>
             @yield('content')
         </main>
     </body>
     </html>
     ```

2. **Using Layout in Views**
   - Extend layout in specific pages:
     ```php
     <!-- resources/views/home.blade.php -->
     @extends('layouts.app')

     @section('content')
         <h1>Welcome to Laravel</h1>
     @endsection
     ```

3. **Dynamic Navigation Links**
   - Highlight active links using Blade directives:
     ```php
     <a href="/" class="{{ request()->is('/') ? 'active' : '' }}">Home</a>
     ```

---

### **Module 4: TailwindCSS and Styling**
#### **Objective:**
Enhance the aesthetics of the application using TailwindCSS.

**Content:**
1. **Introduction to TailwindCSS**
   - A brief overview of TailwindCSS as a utility-first CSS framework.
   - Benefits: Rapid prototyping, responsive design.

2. **Setting Up TailwindCSS**
   - Installation with Laravel Mix (for advanced users) or using a CDN for simplicity:
     ```html
     <link href="https://cdn.jsdelivr.net/npm/tailwindcss@2.2.19/dist/tailwind.min.css" rel="stylesheet">
     ```

3. **Using TailwindCSS Classes**
   - Apply classes for styling navigation:
     ```html
     <nav class="bg-gray-800 p-4">
         <a href="/" class="text-white mr-4">Home</a>
         <a href="/about" class="text-white">About</a>
     </nav>
     ```

4. **Building a Responsive Layout**
   - Example:
     ```html
     <div class="container mx-auto px-4">
         <h1 class="text-2xl font-bold">Welcome</h1>
         <p class="text-gray-700">Learn Laravel step by step.</p>
     </div>
     ```

---

### **Module 5: Database and Migrations**
#### **Objective:**
Learn how to manage database schema using Laravel migrations.

**Content:**
1. **Configuring the Database**
   - Set up `.env` file for SQLite:
     ```env
     DB_CONNECTION=sqlite
     DB_DATABASE=/absolute/path/to/database.sqlite
     ```

2. **Introduction to Migrations**
   - Generate a migration:
     ```bash
     php artisan make:migration create_posts_table
     ```

   - Example migration file:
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

   - Run migrations:
     ```bash
     php artisan migrate
     ```

3. **Viewing Database Changes**
   - Verify the `posts` table in SQLite or any DB client.

---

### **Module 6: Models and Eloquent**
#### **Objective:**
Understand Laravel's ORM, Eloquent, for interacting with the database.

**Content:**
1. **Introduction to Models**
   - Create a model for the `posts` table:
     ```bash
     php artisan make:model Post
     ```

2. **Interacting with the Database**
   - Insert records using Eloquent:
     ```php
     Post::create(['title' => 'First Post', 'content' => 'This is the content.']);
     ```
   - Retrieve records:
     ```php
     $posts = Post::all();
     ```

3. **Displaying Data in Views**
   - Pass data to views from a controller or route:
     ```php
     Route::get('/posts', function () {
         $posts = Post::all();
         return view('posts.index', ['posts' => $posts]);
     });
     ```

   - Use Blade to render data:
     ```html
     @foreach ($posts as $post)
         <h2>{{ $post->title }}</h2>
         <p>{{ $post->content }}</p>
     @endforeach
     ```

---

### **Module 7: Relationships in Eloquent**
#### **Objective:**
Understand relationships like `hasMany`, `belongsTo`, and pivot tables.

**Content:**
1. **Setting Up Relationships**
   - Define a `User` model and its relationship with `Post`:
     ```php
     public function posts()
     {
         return $this->hasMany(Post::class);
     }
     ```

   - Access related data:
     ```php
     $user = User::find(1);
     $posts = $user->posts;
     ```

2. **Many-to-Many Relationships**
   - Example with `Role` and `User`:
     ```php
     public function roles()
     {
         return $this->belongsToMany(Role::class);
     }
     ```

3. **Pivot Table**
   - Creating a migration for the pivot table:
     ```bash
     php artisan make:migration create_role_user_table
     ```

   - Migration example:
     ```php
     public function up()
     {
         Schema::create('role_user', function (Blueprint $table) {
             $table->id();
             $table->foreignId('role_id')->constrained();
             $table->foreignId('user_id')->constrained();
         });
     }
     ```

   - Attaching relationships:
     ```php
     $user->roles()->attach($roleId);
     ```

---

### **Module 8: Forms, Validation, and CSRF**
#### **Objective:**
Learn how to create forms, validate user inputs, and protect against CSRF attacks.

**Content:**
1. **Creating Forms in Blade**
   - Example form to create a new post:
     ```html
     <form action="/posts" method="POST">
         @csrf
         <label for="title">Title:</label>
         <input type="text" id="title" name="title" required>
         
         <label for="content">Content:</label>
         <textarea id="content" name="content" required></textarea>
         
         <button type="submit">Submit</button>
     </form>
     ```

2. **Understanding CSRF Protection**
   - Explanation of CSRF and the importance of the `@csrf` directive.

3. **Handling Form Submission**
   - Route to handle form data:
     ```php
     Route::post('/posts', function (Request $request) {
         // Handle form data
     });
     ```

4. **Validating Input**
   - Validation rules example:
     ```php
     $validated = $request->validate([
         'title' => 'required|max:255',
         'content' => 'required',
     ]);
     ```

5. **Storing Data**
   - Save the validated data into the database:
     ```php
     Post::create($validated);
     ```

---

### **Module 9: Authentication Basics**
#### **Objective:**
Implement authentication using Laravel's built-in starter kits or from scratch.

**Content:**
1. **Authentication with Starter Kits**
   - Install Laravel Breeze for simple authentication:
     ```bash
     composer require laravel/breeze --dev
     php artisan breeze:install
     npm install && npm run dev
     php artisan migrate
     ```

   - Features included: login, registration, and password reset.

2. **Manual Authentication**
   - Create authentication routes:
     ```php
     Route::get('/login', [LoginController::class, 'showLoginForm']);
     Route::post('/login', [LoginController::class, 'login']);
     Route::post('/logout', [LoginController::class, 'logout']);
     ```

   - Example `LoginController` method:
     ```php
     public function login(Request $request)
     {
         $credentials = $request->validate([
             'email' => 'required|email',
             'password' => 'required',
         ]);

         if (Auth::attempt($credentials)) {
             return redirect()->intended('dashboard');
         }

         return back()->withErrors([
             'email' => 'The provided credentials do not match our records.',
         ]);
     }
     ```

---

### **Module 10: Advanced Validation Techniques**
#### **Objective:**
Master advanced validation features in Laravel.

**Content:**
1. **Custom Validation Rules**
   - Creating a custom rule:
     ```bash
     php artisan make:rule Uppercase
     ```

   - Example `Uppercase` rule:
     ```php
     public function passes($attribute, $value)
     {
         return strtoupper($value) === $value;
     }

     public function message()
     {
         return 'The :attribute must be uppercase.';
     }
     ```

   - Using the custom rule:
     ```php
     $request->validate([
         'title' => ['required', new Uppercase],
     ]);
     ```

2. **Error Messages and Localization**
   - Customize validation messages:
     ```php
     $request->validate([
         'title' => 'required|max:255',
     ], [
         'title.required' => 'Please enter a title for your post.',
     ]);
     ```

3. **Form Requests**
   - Generating a form request:
     ```bash
     php artisan make:request StorePostRequest
     ```

   - Example `StorePostRequest`:
     ```php
     public function rules()
     {
         return [
             'title' => 'required|max:255',
             'content' => 'required',
         ];
     }
     ```

   - Using the form request in a controller:
     ```php
     public function store(StorePostRequest $request)
     {
         Post::create($request->validated());
     }
     ```

---

### **Module 11: Editing, Updating, and Deleting**
#### **Objective:**
Learn to manage CRUD operations for a resource.

**Content:**
1. **Editing a Resource**
   - Edit form:
     ```html
     <form action="/posts/{{ $post->id }}" method="POST">
         @csrf
         @method('PUT')
         <label for="title">Title:</label>
         <input type="text" id="title" name="title" value="{{ $post->title }}" required>
         
         <label for="content">Content:</label>
         <textarea id="content" name="content" required>{{ $post->content }}</textarea>
         
         <button type="submit">Update</button>
     </form>
     ```

2. **Updating the Database**
   - Route:
     ```php
     Route::put('/posts/{post}', function (Request $request, Post $post) {
         $post->update($request->validate([
             'title' => 'required|max:255',
             'content' => 'required',
         ]));
         
         return redirect('/posts');
     });
     ```

3. **Deleting a Resource**
   - Delete form:
     ```html
     <form action="/posts/{{ $post->id }}" method="POST">
         @csrf
         @method('DELETE')
         <button type="submit">Delete</button>
     </form>
     ```

   - Route:
     ```php
     Route::delete('/posts/{post}', function (Post $post) {
         $post->delete();
         return redirect('/posts');
     });
     ```

---

### **Module 12: Pagination**
#### **Objective:**
Implement pagination to manage large datasets.

**Content:**
1. **Using Laravel’s Built-In Pagination**
   - Paginate data:
     ```php
     $posts = Post::paginate(10);
     ```

   - Pass paginated data to a view:
     ```php
     return view('posts.index', compact('posts'));
     ```

2. **Displaying Pagination Links**
   - Use Blade's `links()` method:
     ```html
     {{ $posts->links() }}
     ```

3. **Customizing Pagination Views**
   - Publish default pagination views:
     ```bash
     php artisan vendor:publish --tag=laravel-pagination
     ```
