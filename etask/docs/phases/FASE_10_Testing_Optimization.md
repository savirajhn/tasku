# FASE 10: Testing & Optimization

**Estimasi: 2-3 hari**  
**Status: Pending**

## Tujuan
Melakukan testing menyeluruh, optimasi performa, debugging, dan quality assurance untuk memastikan sistem berjalan dengan baik dan memenuhi standar kualitas yang tinggi.

## Testing Strategy

### 10.1 Unit Testing

#### Setup Testing Environment:
```php
<?php
// tests/TestCase.php

namespace Tests;

use Illuminate\Foundation\Testing\TestCase as BaseTestCase;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Spatie\Permission\Models\Role;
use App\Models\User;

abstract class TestCase extends BaseTestCase
{
    use CreatesApplication, RefreshDatabase;

    protected function setUp(): void
    {
        parent::setUp();
        
        // Create default roles
        Role::create(['name' => 'admin']);
        Role::create(['name' => 'kabid']);
        Role::create(['name' => 'kasubbid']);
        Role::create(['name' => 'staff']);
        
        // Seed permissions
        $this->artisan('db:seed', ['--class' => 'PermissionSeeder']);
    }
    
    protected function createUser($role = 'staff')
    {
        $user = User::factory()->create();
        $user->assignRole($role);
        return $user;
    }
    
    protected function actingAsAdmin()
    {
        return $this->actingAs($this->createUser('admin'));
    }
    
    protected function actingAsKabid()
    {
        return $this->actingAs($this->createUser('kabid'));
    }
    
    protected function actingAsKasubbid()
    {
        return $this->actingAs($this->createUser('kasubbid'));
    }
    
    protected function actingAsStaff()
    {
        return $this->actingAs($this->createUser('staff'));
    }
}
```

#### Authentication Tests:
```php
<?php
// tests/Feature/AuthenticationTest.php

namespace Tests\Feature;

use Tests\TestCase;
use App\Models\User;

class AuthenticationTest extends TestCase
{
    public function test_login_screen_can_be_rendered()
    {
        $response = $this->get('/login');
        $response->assertStatus(200);
    }

    public function test_users_can_authenticate_using_the_login_screen()
    {
        $user = User::factory()->create();

        $response = $this->post('/login', [
            'email' => $user->email,
            'password' => 'password',
        ]);

        $this->assertAuthenticated();
        $response->assertRedirect('/dashboard');
    }

    public function test_users_can_not_authenticate_with_invalid_password()
    {
        $user = User::factory()->create();

        $this->post('/login', [
            'email' => $user->email,
            'password' => 'wrong-password',
        ]);

        $this->assertGuest();
    }

    public function test_users_can_logout()
    {
        $user = User::factory()->create();

        $response = $this->actingAs($user)->post('/logout');

        $this->assertGuest();
        $response->assertRedirect('/login');
    }
}
```

#### Task Management Tests:
```php
<?php
// tests/Feature/TaskManagementTest.php

namespace Tests\Feature;

use Tests\TestCase;
use App\Models\Task;
use App\Models\User;

class TaskManagementTest extends TestCase
{
    public function test_admin_can_create_task()
    {
        $this->actingAsAdmin();
        
        $assignee = $this->createUser('staff');
        
        $response = $this->post('/tasks', [
            'title' => 'Test Task',
            'description' => 'Test Description',
            'assigned_to' => $assignee->id,
            'due_date' => now()->addDays(7)->format('Y-m-d H:i'),
            'priority' => 'medium',
            'category' => 'development'
        ]);

        $response->assertRedirect('/tasks');
        $this->assertDatabaseHas('tasks', [
            'title' => 'Test Task',
            'assigned_to' => $assignee->id
        ]);
    }

    public function test_staff_can_view_assigned_tasks()
    {
        $staff = $this->createUser('staff');
        $task = Task::factory()->create(['assigned_to' => $staff->id]);

        $response = $this->actingAs($staff)->get('/tasks');

        $response->assertStatus(200);
        $response->assertSee($task->title);
    }

    public function test_staff_can_update_task_status()
    {
        $staff = $this->createUser('staff');
        $task = Task::factory()->create(['assigned_to' => $staff->id]);

        $response = $this->actingAs($staff)
                        ->patch("/tasks/{$task->id}/status", [
                            'status' => 'in_progress'
                        ]);

        $response->assertStatus(200);
        $this->assertDatabaseHas('tasks', [
            'id' => $task->id,
            'status' => 'in_progress'
        ]);
    }

    public function test_staff_cannot_view_other_users_tasks()
    {
        $staff = $this->createUser('staff');
        $otherUser = $this->createUser('staff');
        $task = Task::factory()->create(['assigned_to' => $otherUser->id]);

        $response = $this->actingAs($staff)->get("/tasks/{$task->id}");

        $response->assertStatus(403);
    }
}
```

#### Performance Analysis Tests:
```php
<?php
// tests/Feature/PerformanceAnalysisTest.php

namespace Tests\Feature;

use Tests\TestCase;
use App\Models\Task;
use App\Models\User;
use App\Services\PerformanceAnalysisService;
use Carbon\Carbon;

class PerformanceAnalysisTest extends TestCase
{
    public function test_performance_calculation_accuracy()
    {
        $user = $this->createUser('staff');
        
        // Create completed tasks
        Task::factory()->create([
            'assigned_to' => $user->id,
            'status' => 'completed',
            'completed_at' => now()->subDays(1),
            'due_date' => now()->subDays(1)
        ]);
        
        Task::factory()->create([
            'assigned_to' => $user->id,
            'status' => 'completed',
            'completed_at' => now()->subDays(2),
            'due_date' => now()->subDays(3)
        ]);

        $service = new PerformanceAnalysisService();
        $performance = $service->calculateUserPerformance($user->id);

        $this->assertIsArray($performance);
        $this->assertArrayHasKey('completion_rate', $performance);
        $this->assertArrayHasKey('average_completion_time', $performance);
        $this->assertArrayHasKey('on_time_rate', $performance);
    }

    public function test_performance_ranking_calculation()
    {
        $users = User::factory(5)->create();
        
        foreach ($users as $index => $user) {
            $user->assignRole('staff');
            
            // Create different performance levels
            for ($i = 0; $i < ($index + 1) * 2; $i++) {
                Task::factory()->create([
                    'assigned_to' => $user->id,
                    'status' => 'completed',
                    'completed_at' => now()->subDays($i + 1),
                    'due_date' => now()->subDays($i + 1)
                ]);
            }
        }

        $service = new PerformanceAnalysisService();
        $rankings = $service->generatePerformanceRankings();

        $this->assertCount(5, $rankings);
        $this->assertTrue($rankings[0]['score'] >= $rankings[1]['score']);
    }
}
```

### 10.2 Feature Testing

#### Browser Testing with Laravel Dusk:
```php
<?php
// tests/Browser/TaskManagementTest.php

namespace Tests\Browser;

use Tests\DuskTestCase;
use Laravel\Dusk\Browser;
use App\Models\User;
use App\Models\Task;

class TaskManagementTest extends DuskTestCase
{
    public function test_user_can_create_task_through_ui()
    {
        $admin = User::factory()->create();
        $admin->assignRole('admin');
        
        $assignee = User::factory()->create();
        $assignee->assignRole('staff');

        $this->browse(function (Browser $browser) use ($admin, $assignee) {
            $browser->loginAs($admin)
                    ->visit('/tasks/create')
                    ->type('title', 'Browser Test Task')
                    ->type('description', 'This is a test task created via browser test')
                    ->select('assigned_to', $assignee->id)
                    ->type('due_date', now()->addWeek()->format('Y-m-d\TH:i'))
                    ->select('priority', 'high')
                    ->select('category', 'testing')
                    ->click('@submit-task')
                    ->assertPathIs('/tasks')
                    ->assertSee('Task created successfully')
                    ->assertSee('Browser Test Task');
        });
    }

    public function test_user_can_filter_tasks()
    {
        $user = User::factory()->create();
        $user->assignRole('admin');
        
        Task::factory()->create(['status' => 'pending', 'title' => 'Pending Task']);
        Task::factory()->create(['status' => 'completed', 'title' => 'Completed Task']);

        $this->browse(function (Browser $browser) use ($user) {
            $browser->loginAs($user)
                    ->visit('/tasks')
                    ->select('status', 'pending')
                    ->click('@filter-tasks')
                    ->assertSee('Pending Task')
                    ->assertDontSee('Completed Task');
        });
    }
}
```

### 10.3 Performance Optimization

#### Database Query Optimization:
```php
<?php
// app/Http/Controllers/OptimizedTaskController.php

namespace App\Http\Controllers;

use App\Models\Task;
use App\Models\User;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Cache;

class OptimizedTaskController extends Controller
{
    public function index(Request $request)
    {
        // Optimize with eager loading and selective columns
        $query = Task::with([
                'assignee:id,name,email',
                'creator:id,name',
                'category:id,name,color'
            ])
            ->select([
                'id', 'title', 'status', 'priority', 'due_date',
                'assigned_to', 'created_by', 'category_id', 'created_at'
            ]);

        // Apply filters efficiently
        if ($request->status) {
            $query->where('status', $request->status);
        }

        if ($request->priority) {
            $query->where('priority', $request->priority);
        }

        if ($request->assigned_to) {
            $query->where('assigned_to', $request->assigned_to);
        }

        // Use index-optimized ordering
        $tasks = $query->orderBy('due_date', 'asc')
                      ->orderBy('priority', 'desc')
                      ->paginate(20);

        return view('tasks.index', compact('tasks'));
    }

    public function dashboard()
    {
        // Cache dashboard statistics
        $stats = Cache::remember('dashboard_stats_' . auth()->id(), 300, function () {
            return [
                'total_tasks' => Task::count(),
                'pending_tasks' => Task::where('status', 'pending')->count(),
                'completed_tasks' => Task::where('status', 'completed')->count(),
                'overdue_tasks' => Task::where('due_date', '<', now())
                                     ->where('status', '!=', 'completed')
                                     ->count(),
            ];
        });

        return view('dashboard', compact('stats'));
    }

    public function analytics()
    {
        // Use database aggregation instead of collection methods
        $taskStats = DB::table('tasks')
            ->select([
                DB::raw('COUNT(*) as total'),
                DB::raw('COUNT(CASE WHEN status = "completed" THEN 1 END) as completed'),
                DB::raw('COUNT(CASE WHEN status = "pending" THEN 1 END) as pending'),
                DB::raw('COUNT(CASE WHEN due_date < NOW() AND status != "completed" THEN 1 END) as overdue'),
                DB::raw('AVG(CASE WHEN status = "completed" THEN 
                    TIMESTAMPDIFF(HOUR, created_at, completed_at) END) as avg_completion_hours')
            ])
            ->first();

        return response()->json($taskStats);
    }
}
```

#### Caching Strategy:
```php
<?php
// app/Services/CacheService.php

namespace App\Services;

use Illuminate\Support\Facades\Cache;
use App\Models\Task;
use App\Models\User;

class CacheService
{
    const CACHE_TTL = 300; // 5 minutes
    
    public function getUserTaskStats($userId)
    {
        return Cache::remember("user_task_stats_{$userId}", self::CACHE_TTL, function () use ($userId) {
            return [
                'total' => Task::where('assigned_to', $userId)->count(),
                'completed' => Task::where('assigned_to', $userId)
                                 ->where('status', 'completed')->count(),
                'pending' => Task::where('assigned_to', $userId)
                               ->where('status', 'pending')->count(),
                'in_progress' => Task::where('assigned_to', $userId)
                                   ->where('status', 'in_progress')->count(),
            ];
        });
    }
    
    public function getSystemStats()
    {
        return Cache::remember('system_stats', self::CACHE_TTL, function () {
            return [
                'total_users' => User::count(),
                'active_users' => User::where('last_login_at', '>', now()->subDays(30))->count(),
                'total_tasks' => Task::count(),
                'completed_tasks_today' => Task::whereDate('completed_at', today())->count(),
            ];
        });
    }
    
    public function clearUserCache($userId)
    {
        Cache::forget("user_task_stats_{$userId}");
        Cache::forget("user_performance_{$userId}");
    }
    
    public function clearSystemCache()
    {
        Cache::forget('system_stats');
        Cache::forget('dashboard_stats');
    }
}
```

### 10.4 Security Testing

#### Security Test Suite:
```php
<?php
// tests/Feature/SecurityTest.php

namespace Tests\Feature;

use Tests\TestCase;
use App\Models\User;
use App\Models\Task;

class SecurityTest extends TestCase
{
    public function test_csrf_protection_is_active()
    {
        $response = $this->post('/tasks', [
            'title' => 'Test Task'
        ]);

        $response->assertStatus(419); // CSRF token mismatch
    }

    public function test_unauthorized_access_is_blocked()
    {
        $task = Task::factory()->create();

        $response = $this->get("/tasks/{$task->id}");

        $response->assertRedirect('/login');
    }

    public function test_role_based_access_control()
    {
        $staff = $this->createUser('staff');
        $adminTask = Task::factory()->create();

        $response = $this->actingAs($staff)
                        ->delete("/tasks/{$adminTask->id}");

        $response->assertStatus(403);
    }

    public function test_sql_injection_protection()
    {
        $this->actingAsAdmin();

        $response = $this->get('/tasks?search=' . urlencode("'; DROP TABLE tasks; --"));

        $response->assertStatus(200);
        $this->assertDatabaseHas('tasks', ['id' => 1]); // Table should still exist
    }

    public function test_xss_protection()
    {
        $this->actingAsAdmin();

        $response = $this->post('/tasks', [
            'title' => '<script>alert("XSS")</script>',
            'description' => 'Normal description',
            'assigned_to' => $this->createUser('staff')->id,
            'due_date' => now()->addDays(7)->format('Y-m-d H:i'),
            'priority' => 'medium',
            'category' => 'testing'
        ]);

        $response->assertRedirect('/tasks');
        
        $response = $this->get('/tasks');
        $response->assertDontSee('<script>alert("XSS")</script>', false);
        $response->assertSee('&lt;script&gt;alert(&quot;XSS&quot;)&lt;/script&gt;', false);
    }
}
```

### 10.5 Performance Monitoring

#### Performance Monitoring Service:
```php
<?php
// app/Services/PerformanceMonitorService.php

namespace App\Services;

use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Log;
use Illuminate\Support\Facades\Cache;

class PerformanceMonitorService
{
    public function checkDatabasePerformance()
    {
        $slowQueries = DB::select("
            SELECT sql_text, exec_count, avg_timer_wait/1000000000 as avg_time_seconds
            FROM performance_schema.events_statements_summary_by_digest 
            WHERE avg_timer_wait > 1000000000  -- More than 1 second
            ORDER BY avg_timer_wait DESC 
            LIMIT 10
        ");

        if (count($slowQueries) > 0) {
            Log::warning('Slow database queries detected', ['queries' => $slowQueries]);
        }

        return $slowQueries;
    }

    public function checkMemoryUsage()
    {
        $memoryUsage = memory_get_peak_usage(true);
        $memoryLimit = ini_get('memory_limit');
        
        if ($memoryUsage > (0.8 * $this->parseMemoryLimit($memoryLimit))) {
            Log::warning('High memory usage detected', [
                'usage' => $memoryUsage,
                'limit' => $memoryLimit
            ]);
        }

        return [
            'usage' => $memoryUsage,
            'limit' => $memoryLimit,
            'percentage' => ($memoryUsage / $this->parseMemoryLimit($memoryLimit)) * 100
        ];
    }

    public function checkCacheHitRate()
    {
        // This would depend on your cache driver
        // For Redis, you can use INFO command
        // For file cache, you'd need custom tracking
        
        return Cache::remember('cache_stats', 60, function () {
            // Implementation depends on cache driver
            return ['hit_rate' => 85]; // Example
        });
    }

    private function parseMemoryLimit($limit)
    {
        $unit = strtolower($limit[strlen($limit)-1]);
        $value = (int) $limit;
        
        switch ($unit) {
            case 'g': $value *= 1024;
            case 'm': $value *= 1024;
            case 'k': $value *= 1024;
        }
        
        return $value;
    }
}
```

### 10.6 Error Handling & Logging

#### Enhanced Error Handler:
```php
<?php
// app/Exceptions/Handler.php

namespace App\Exceptions;

use Illuminate\Foundation\Exceptions\Handler as ExceptionHandler;
use Illuminate\Support\Facades\Log;
use Throwable;

class Handler extends ExceptionHandler
{
    protected $dontReport = [
        //
    ];

    protected $dontFlash = [
        'current_password',
        'password',
        'password_confirmation',
    ];

    public function register()
    {
        $this->reportable(function (Throwable $e) {
            if (app()->bound('sentry')) {
                app('sentry')->captureException($e);
            }
        });
    }

    public function render($request, Throwable $exception)
    {
        // Log detailed error information
        if (!$this->shouldntReport($exception)) {
            Log::error('Application Error', [
                'exception' => get_class($exception),
                'message' => $exception->getMessage(),
                'file' => $exception->getFile(),
                'line' => $exception->getLine(),
                'trace' => $exception->getTraceAsString(),
                'url' => $request->fullUrl(),
                'user_id' => auth()->id(),
                'ip' => $request->ip(),
                'user_agent' => $request->userAgent()
            ]);
        }

        // Return appropriate error response
        if ($request->expectsJson()) {
            return response()->json([
                'error' => 'Something went wrong',
                'message' => config('app.debug') ? $exception->getMessage() : 'Internal server error'
            ], 500);
        }

        return parent::render($request, $exception);
    }
}
```

### 10.7 Load Testing

#### Load Testing Script:
```php
<?php
// tests/LoadTest.php

namespace Tests;

use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Foundation\Testing\WithFaker;
use App\Models\User;
use App\Models\Task;

class LoadTest extends TestCase
{
    use RefreshDatabase, WithFaker;

    public function test_dashboard_load_with_many_users()
    {
        // Create 1000 users
        User::factory(1000)->create();
        
        // Create 5000 tasks
        Task::factory(5000)->create();

        $admin = $this->createUser('admin');

        $startTime = microtime(true);
        
        $response = $this->actingAs($admin)->get('/dashboard');
        
        $endTime = microtime(true);
        $executionTime = $endTime - $startTime;

        $response->assertStatus(200);
        $this->assertLessThan(2, $executionTime, 'Dashboard should load in under 2 seconds');
    }

    public function test_task_listing_performance()
    {
        Task::factory(1000)->create();
        $user = $this->createUser('admin');

        $startTime = microtime(true);
        
        $response = $this->actingAs($user)->get('/tasks');
        
        $endTime = microtime(true);
        $executionTime = $endTime - $startTime;

        $response->assertStatus(200);
        $this->assertLessThan(1, $executionTime, 'Task listing should load in under 1 second');
    }
}
```

## Code Quality & Standards

### 10.8 Code Analysis

#### PHPStan Configuration:
```yaml
# phpstan.neon
parameters:
    level: 8
    paths:
        - app
        - routes
        - config
    excludePaths:
        - app/Console/Kernel.php
        - app/Exceptions/Handler.php
    ignoreErrors:
        - '#Call to an undefined method Illuminate\\Database\\Eloquent\\Builder#'
    checkMissingIterableValueType: false
```

#### Laravel Pint Configuration:
```json
{
    "preset": "laravel",
    "rules": {
        "concat_space": {
            "spacing": "one"
        },
        "method_chaining_indentation": true,
        "multiline_whitespace_before_semicolons": {
            "strategy": "no_multi_line"
        },
        "single_trait_insert_per_statement": true
    }
}
```

### 10.9 Automated Testing Pipeline

#### GitHub Actions Workflow:
```yaml
# .github/workflows/tests.yml
name: Tests

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest

    services:
      mysql:
        image: mysql:8.0
        env:
          MYSQL_ALLOW_EMPTY_PASSWORD: false
          MYSQL_ROOT_PASSWORD: password
          MYSQL_DATABASE: testing
        ports:
          - 3306/tcp
        options: --health-cmd="mysqladmin ping" --health-interval=10s --health-timeout=5s --health-retries=3

    steps:
    - uses: actions/checkout@v3

    - name: Setup PHP
      uses: shivammathur/setup-php@v2
      with:
        php-version: '8.1'
        extensions: dom, curl, libxml, mbstring, zip, pcntl, pdo, sqlite, pdo_sqlite, bcmath, soap, intl, gd, exif, iconv
        coverage: none

    - name: Cache Composer packages
      id: composer-cache
      uses: actions/cache@v3
      with:
        path: vendor
        key: ${{ runner.os }}-php-${{ hashFiles('**/composer.lock') }}
        restore-keys: |
          ${{ runner.os }}-php-

    - name: Install dependencies
      run: composer install --prefer-dist --no-progress

    - name: Copy .env
      run: php -r "file_exists('.env') || copy('.env.example', '.env');"

    - name: Generate key
      run: php artisan key:generate

    - name: Directory Permissions
      run: chmod -R 777 storage bootstrap/cache

    - name: Run Database Migrations
      env:
        DB_CONNECTION: mysql
        DB_HOST: 127.0.0.1
        DB_PORT: ${{ job.services.mysql.ports['3306'] }}
        DB_DATABASE: testing
        DB_USERNAME: root
        DB_PASSWORD: password
      run: php artisan migrate

    - name: Execute tests (Unit and Feature tests) via PHPUnit
      env:
        DB_CONNECTION: mysql
        DB_HOST: 127.0.0.1
        DB_PORT: ${{ job.services.mysql.ports['3306'] }}
        DB_DATABASE: testing
        DB_USERNAME: root
        DB_PASSWORD: password
      run: vendor/bin/phpunit

    - name: Run Pint (Code Style)
      run: vendor/bin/pint --test

    - name: Run PHPStan (Static Analysis)
      run: vendor/bin/phpstan analyse
```

## Checklist Completion

### Unit Testing:
- [ ] Authentication tests
- [ ] Task management tests
- [ ] User permission tests
- [ ] Performance analysis tests
- [ ] Personal utilities tests

### Feature Testing:
- [ ] Browser testing dengan Dusk
- [ ] API endpoint testing
- [ ] File upload testing
- [ ] Email notification testing
- [ ] Real-time feature testing

### Performance Optimization:
- [ ] Database query optimization
- [ ] Caching implementation
- [ ] Image optimization
- [ ] CSS/JS minification
- [ ] CDN integration

### Security Testing:
- [ ] CSRF protection verification
- [ ] XSS protection testing
- [ ] SQL injection testing
- [ ] Authorization testing
- [ ] Input validation testing

### Code Quality:
- [ ] PHPStan static analysis
- [ ] Laravel Pint code formatting
- [ ] Code coverage analysis
- [ ] Performance monitoring
- [ ] Error logging setup

### Load Testing:
- [ ] Database performance under load
- [ ] Concurrent user testing
- [ ] Memory usage optimization
- [ ] Response time testing
- [ ] Stress testing

## Next Phase
Setelah Fase 10 selesai, lanjut ke **Fase 11: Deployment**

## Notes
- Setup monitoring tools untuk production
- Configure proper error tracking (Sentry)
- Implement comprehensive logging
- Optimize untuk production environment
- Ensure scalability requirements
