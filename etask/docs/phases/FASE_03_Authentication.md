# FASE 3: Authentication & Authorization

**Estimasi: 2 hari**  
**Status: Pending**

## Tujuan
Mengimplementasikan sistem authentication yang aman dan role-based authorization yang mendukung 4 level akses: Admin, Staff, Kasubbid, dan Kabid.

## Authentication System

### 3.1 Custom Login System

#### Login Page Design:
- [ ] Create custom login view (mirip template tapi berbeda)
- [ ] Implement responsive design
- [ ] Add company branding
- [ ] Form validation dengan AJAX
- [ ] Remember me functionality
- [ ] Password visibility toggle

#### Login Controller Features:
```php
// AuthController.php
class AuthController extends Controller
{
    public function showLogin()
    public function login(LoginRequest $request)
    public function logout()
    public function showForgotPassword()
    public function sendResetLink(Request $request)
    public function showResetPassword($token)
    public function resetPassword(ResetPasswordRequest $request)
}
```

#### Login Form Fields:
- Email/Employee ID (flexible login)
- Password
- Remember Me checkbox
- Forgot Password link
- Login button dengan loading state

### 3.2 Registration System

#### Admin-Only Registration:
- [ ] Only Admin can create new users
- [ ] Bulk user import via Excel
- [ ] Auto-generate temporary passwords
- [ ] Email notification untuk user baru

#### Registration Form:
```php
// RegisterRequest.php
public function rules()
{
    return [
        'name' => 'required|string|max:255',
        'email' => 'required|email|unique:users',
        'employee_id' => 'required|string|unique:users',
        'department' => 'required|string',
        'position' => 'required|string',
        'phone' => 'required|string',
        'role' => 'required|in:staff,kasubbid,kabid',
        'password' => 'required|min:8|confirmed'
    ];
}
```

### 3.3 Password Management

#### Security Features:
- [ ] Password strength validation
- [ ] Password history (prevent reuse)
- [ ] Force password change on first login
- [ ] Password expiry (optional)
- [ ] Account lockout after failed attempts

#### Reset Password Flow:
1. User requests reset via email
2. System sends secure token
3. User clicks link & enters new password
4. System updates password & sends confirmation

## Authorization System

### 3.4 Role-Based Access Control

#### Role Definitions:
```php
// RoleSeeder.php
$roles = [
    'admin' => [
        'description' => 'System Administrator',
        'permissions' => ['*'] // All permissions
    ],
    'staff' => [
        'description' => 'Regular Employee',
        'permissions' => [
            'view-own-tasks', 'update-task-status', 'upload-evidence',
            'create-personal-todo', 'manage-personal-todo',
            'create-leave-request', 'view-leave-calendar'
        ]
    ],
    'kasubbid' => [
        'description' => 'Sub-Division Head',
        'permissions' => [
            'view-all-tasks', 'view-team-performance',
            'view-leave-calendar', 'view-staff-data'
        ]
    ],
    'kabid' => [
        'description' => 'Division Head',
        'permissions' => [
            'view-all-tasks', 'view-all-performance',
            'approve-leave-request', 'reject-leave-request',
            'view-leave-calendar', 'create-events'
        ]
    ]
];
```

### 3.5 Permission System

#### Permission Categories:
```php
// Permissions
$permissions = [
    // Task Management
    'create-task', 'view-all-tasks', 'view-own-tasks', 
    'update-task-status', 'upload-evidence', 'delete-task',
    
    // User Management
    'create-user', 'view-all-users', 'edit-user', 'delete-user',
    
    // Personal Utilities
    'create-personal-todo', 'manage-personal-todo',
    'create-leave-request', 'view-leave-calendar',
    
    // Leave Management
    'approve-leave-request', 'reject-leave-request',
    'view-all-leave-requests',
    
    // Performance Analysis
    'view-own-performance', 'view-team-performance', 
    'view-all-performance', 'evaluate-performance',
    
    // Events & Calendar
    'create-event', 'edit-event', 'delete-event',
    
    // Reports
    'export-task-reports', 'export-performance-reports',
    
    // System Administration
    'manage-settings', 'view-system-logs'
];
```

### 3.6 Middleware Implementation

#### Custom Middleware:
```php
// RoleMiddleware.php
class RoleMiddleware
{
    public function handle($request, Closure $next, ...$roles)
    {
        if (!auth()->check()) {
            return redirect()->route('login');
        }
        
        if (!auth()->user()->hasAnyRole($roles)) {
            abort(403, 'Unauthorized access');
        }
        
        return $next($request);
    }
}

// PermissionMiddleware.php
class PermissionMiddleware
{
    public function handle($request, Closure $next, $permission)
    {
        if (!auth()->user()->can($permission)) {
            abort(403, 'Insufficient permissions');
        }
        
        return $next($request);
    }
}
```

#### Route Protection:
```php
// web.php
Route::middleware(['auth'])->group(function () {
    // Dashboard - semua role
    Route::get('/dashboard', [DashboardController::class, 'index']);
    
    // Admin only routes
    Route::middleware(['role:admin'])->group(function () {
        Route::resource('users', UserController::class);
        Route::resource('tasks', TaskController::class)->except(['show', 'edit', 'update']);
    });
    
    // Staff routes
    Route::middleware(['role:staff'])->group(function () {
        Route::get('/my-tasks', [TaskController::class, 'myTasks']);
        Route::resource('personal-todos', PersonalTodoController::class);
        Route::resource('leave-requests', LeaveRequestController::class);
    });
    
    // Kabid routes
    Route::middleware(['role:kabid'])->group(function () {
        Route::put('/leave-requests/{id}/approve', [LeaveRequestController::class, 'approve']);
        Route::put('/leave-requests/{id}/reject', [LeaveRequestController::class, 'reject']);
    });
});
```

## Security Features

### 3.7 Security Implementation

#### Security Measures:
- [ ] CSRF protection on all forms
- [ ] XSS protection dengan HTML Purifier
- [ ] SQL injection prevention (Eloquent ORM)
- [ ] Rate limiting pada login attempts
- [ ] Session security (HTTP-only cookies)
- [ ] Secure headers (HSTS, CSP, etc.)

#### Login Security:
```php
// LoginController.php
protected function attemptLogin(Request $request)
{
    $credentials = $this->credentials($request);
    $credentials['status'] = 'active'; // Only active users
    
    return $this->guard()->attempt(
        $credentials, $request->filled('remember')
    );
}

protected function sendFailedLoginResponse(Request $request)
{
    // Log failed attempts
    Log::warning('Failed login attempt', [
        'email' => $request->email,
        'ip' => $request->ip(),
        'user_agent' => $request->userAgent()
    ]);
    
    throw ValidationException::withMessages([
        'email' => [trans('auth.failed')],
    ]);
}
```

### 3.8 Session Management

#### Session Configuration:
```php
// config/session.php
'lifetime' => 480, // 8 hours
'expire_on_close' => false,
'encrypt' => true,
'http_only' => true,
'same_site' => 'lax',
'secure' => env('SESSION_SECURE_COOKIE', false)
```

## User Interface

### 3.9 Authentication Views

#### Login Page Structure:
```html
<!-- login.blade.php -->
<div class="login-container">
    <div class="login-card">
        <div class="login-header">
            <img src="logo.png" alt="E-Task Logo">
            <h2>E-Task System</h2>
        </div>
        
        <form id="loginForm">
            @csrf
            <div class="form-group">
                <input type="email" name="email" placeholder="Email atau Employee ID">
            </div>
            
            <div class="form-group">
                <input type="password" name="password" placeholder="Password">
                <span class="password-toggle"></span>
            </div>
            
            <div class="form-options">
                <label class="remember-me">
                    <input type="checkbox" name="remember"> Remember Me
                </label>
                <a href="/forgot-password">Forgot Password?</a>
            </div>
            
            <button type="submit" class="btn-login">Login</button>
        </form>
    </div>
</div>
```

#### Dashboard Redirect Logic:
```php
// After successful login
protected function redirectTo()
{
    $user = auth()->user();
    
    if ($user->hasRole('admin')) {
        return '/admin/dashboard';
    } elseif ($user->hasRole('kabid')) {
        return '/kabid/dashboard';
    } elseif ($user->hasRole('kasubbid')) {
        return '/kasubbid/dashboard';
    } else {
        return '/dashboard';
    }
}
```

## Testing & Validation

### 3.10 Authentication Testing

#### Test Cases:
- [ ] Valid login dengan email
- [ ] Valid login dengan employee_id
- [ ] Invalid credentials
- [ ] Inactive user login attempt
- [ ] Remember me functionality
- [ ] Password reset flow
- [ ] Role-based redirects
- [ ] Permission checks

#### Security Testing:
- [ ] CSRF token validation
- [ ] Rate limiting functionality
- [ ] Session timeout
- [ ] Concurrent login handling
- [ ] Password strength validation

## Checklist Completion

### Authentication Setup:
- [ ] Custom login page created
- [ ] Login controller implemented
- [ ] Password reset functionality
- [ ] Remember me working
- [ ] Logout functionality

### Authorization Setup:
- [ ] Spatie Permission installed
- [ ] Roles created and seeded
- [ ] Permissions defined and assigned
- [ ] Middleware implemented
- [ ] Route protection active

### Security Features:
- [ ] CSRF protection enabled
- [ ] Rate limiting configured
- [ ] Session security implemented
- [ ] Failed login logging
- [ ] Password policies enforced

### UI/UX:
- [ ] Responsive login design
- [ ] Form validation working
- [ ] Error messages displayed
- [ ] Loading states implemented
- [ ] Accessibility features

## Next Phase
Setelah Fase 3 selesai, lanjut ke **Fase 4: Core Models & Relationships**

## Notes
- Test authentication dengan semua 4 roles
- Implement 2FA untuk admin jika diperlukan
- Monitor failed login attempts untuk security
- Document default passwords untuk seeder users
