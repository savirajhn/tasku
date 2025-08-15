# FASE 2: Database Design & Migration

**Estimasi: 2-3 hari**  
**Status: Pending**

## Tujuan
Merancang dan mengimplementasikan struktur database yang mendukung semua fitur sistem E-Task, termasuk user management, task management, personal utilities, dan performance analysis.

## Database Schema Design

### 2.1 Core Tables

#### Users Table (Extended)
```sql
CREATE TABLE users (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    email_verified_at TIMESTAMP NULL,
    password VARCHAR(255) NOT NULL,
    phone VARCHAR(20) NULL,
    department VARCHAR(100) NULL,
    position VARCHAR(100) NULL,
    employee_id VARCHAR(50) UNIQUE NULL,
    avatar VARCHAR(255) NULL,
    status ENUM('active', 'inactive', 'suspended') DEFAULT 'active',
    last_login_at TIMESTAMP NULL,
    remember_token VARCHAR(100) NULL,
    created_at TIMESTAMP NULL,
    updated_at TIMESTAMP NULL
);
```

#### Tasks Table
```sql
CREATE TABLE tasks (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    description TEXT NULL,
    assigned_to BIGINT UNSIGNED NOT NULL,
    assigned_by BIGINT UNSIGNED NOT NULL,
    priority ENUM('low', 'medium', 'high', 'urgent') DEFAULT 'medium',
    status ENUM('todo', 'in_progress', 'complete', 'cancelled') DEFAULT 'todo',
    due_date DATETIME NULL,
    started_at DATETIME NULL,
    completed_at DATETIME NULL,
    evidence_file VARCHAR(255) NULL,
    evidence_description TEXT NULL,
    notes TEXT NULL,
    estimated_hours INT NULL,
    actual_hours INT NULL,
    created_at TIMESTAMP NULL,
    updated_at TIMESTAMP NULL,
    FOREIGN KEY (assigned_to) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (assigned_by) REFERENCES users(id) ON DELETE CASCADE
);
```

#### Personal To-Dos Table
```sql
CREATE TABLE personal_todos (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    user_id BIGINT UNSIGNED NOT NULL,
    title VARCHAR(255) NOT NULL,
    description TEXT NULL,
    priority ENUM('low', 'medium', 'high') DEFAULT 'medium',
    is_completed BOOLEAN DEFAULT FALSE,
    completed_at TIMESTAMP NULL,
    due_date DATE NULL,
    created_at TIMESTAMP NULL,
    updated_at TIMESTAMP NULL,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

#### Leave Requests Table
```sql
CREATE TABLE leave_requests (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    user_id BIGINT UNSIGNED NOT NULL,
    start_date DATE NOT NULL,
    end_date DATE NOT NULL,
    type ENUM('sick', 'annual', 'maternity', 'paternity', 'business_trip', 'emergency', 'other') NOT NULL,
    status ENUM('pending', 'approved', 'rejected') DEFAULT 'pending',
    reason TEXT NULL,
    approved_by BIGINT UNSIGNED NULL,
    approved_at TIMESTAMP NULL,
    rejected_reason TEXT NULL,
    documents VARCHAR(255) NULL,
    total_days INT NOT NULL,
    created_at TIMESTAMP NULL,
    updated_at TIMESTAMP NULL,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (approved_by) REFERENCES users(id) ON DELETE SET NULL
);
```

#### Events Table
```sql
CREATE TABLE events (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    description TEXT NULL,
    start_date DATETIME NOT NULL,
    end_date DATETIME NOT NULL,
    type ENUM('meeting', 'training', 'holiday', 'company_event', 'deadline', 'other') DEFAULT 'meeting',
    location VARCHAR(255) NULL,
    is_all_day BOOLEAN DEFAULT FALSE,
    color VARCHAR(7) DEFAULT '#007bff',
    created_by BIGINT UNSIGNED NOT NULL,
    created_at TIMESTAMP NULL,
    updated_at TIMESTAMP NULL,
    FOREIGN KEY (created_by) REFERENCES users(id) ON DELETE CASCADE
);
```

#### Performance Logs Table
```sql
CREATE TABLE performance_logs (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    user_id BIGINT UNSIGNED NOT NULL,
    task_id BIGINT UNSIGNED NOT NULL,
    completion_time_hours DECIMAL(8,2) NULL,
    quality_score INT DEFAULT 0 CHECK (quality_score >= 0 AND quality_score <= 100),
    efficiency_score INT DEFAULT 0 CHECK (efficiency_score >= 0 AND efficiency_score <= 100),
    punctuality_score INT DEFAULT 0 CHECK (punctuality_score >= 0 AND punctuality_score <= 100),
    overall_rating DECIMAL(3,2) DEFAULT 0.00 CHECK (overall_rating >= 0 AND overall_rating <= 5),
    notes TEXT NULL,
    evaluated_by BIGINT UNSIGNED NULL,
    evaluated_at TIMESTAMP NULL,
    created_at TIMESTAMP NULL,
    updated_at TIMESTAMP NULL,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (task_id) REFERENCES tasks(id) ON DELETE CASCADE,
    FOREIGN KEY (evaluated_by) REFERENCES users(id) ON DELETE SET NULL
);
```

### 2.2 Supporting Tables

#### Task Comments Table
```sql
CREATE TABLE task_comments (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    task_id BIGINT UNSIGNED NOT NULL,
    user_id BIGINT UNSIGNED NOT NULL,
    comment TEXT NOT NULL,
    attachment VARCHAR(255) NULL,
    created_at TIMESTAMP NULL,
    updated_at TIMESTAMP NULL,
    FOREIGN KEY (task_id) REFERENCES tasks(id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

#### Notifications Table
```sql
CREATE TABLE notifications (
    id CHAR(36) PRIMARY KEY,
    type VARCHAR(255) NOT NULL,
    notifiable_type VARCHAR(255) NOT NULL,
    notifiable_id BIGINT UNSIGNED NOT NULL,
    data JSON NOT NULL,
    read_at TIMESTAMP NULL,
    created_at TIMESTAMP NULL,
    updated_at TIMESTAMP NULL,
    INDEX notifications_notifiable_type_notifiable_id_index (notifiable_type, notifiable_id)
);
```

#### Event Participants Table
```sql
CREATE TABLE event_participants (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    event_id BIGINT UNSIGNED NOT NULL,
    user_id BIGINT UNSIGNED NOT NULL,
    status ENUM('invited', 'accepted', 'declined', 'maybe') DEFAULT 'invited',
    created_at TIMESTAMP NULL,
    updated_at TIMESTAMP NULL,
    FOREIGN KEY (event_id) REFERENCES events(id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    UNIQUE KEY unique_event_user (event_id, user_id)
);
```

## Migration Files

### 2.3 Migration Task List

#### Core Migrations:
- [ ] `create_users_table` (extend default Laravel users)
- [ ] `create_roles_and_permissions_tables` (Spatie package)
- [ ] `create_tasks_table`
- [ ] `create_personal_todos_table`
- [ ] `create_leave_requests_table`
- [ ] `create_events_table`
- [ ] `create_performance_logs_table`

#### Supporting Migrations:
- [ ] `create_task_comments_table`
- [ ] `create_notifications_table`
- [ ] `create_event_participants_table`
- [ ] `create_media_table` (Spatie Media Library)
- [ ] `create_failed_jobs_table`
- [ ] `create_personal_access_tokens_table` (Sanctum)

### 2.4 Seeders

#### Role Seeder:
```php
// DatabaseSeeder.php
$roles = ['admin', 'staff', 'kasubbid', 'kabid'];
foreach ($roles as $role) {
    Role::create(['name' => $role]);
}
```

#### User Seeder:
```php
// Create default admin
User::create([
    'name' => 'System Administrator',
    'email' => 'admin@etask.com',
    'password' => Hash::make('admin123'),
    'department' => 'IT',
    'position' => 'System Admin',
    'employee_id' => 'ADM001'
])->assignRole('admin');

// Create sample users for each role
```

#### Sample Data Seeders:
- [ ] `RoleSeeder` - Create 4 default roles
- [ ] `UserSeeder` - Create default admin + sample users
- [ ] `TaskSeeder` - Create sample tasks untuk testing
- [ ] `EventSeeder` - Create sample events
- [ ] `LeaveTypeSeeder` - Create default leave types

## Relationships & Indexes

### 2.5 Model Relationships
```php
// User Model
public function assignedTasks() { return $this->hasMany(Task::class, 'assigned_to'); }
public function createdTasks() { return $this->hasMany(Task::class, 'assigned_by'); }
public function personalTodos() { return $this->hasMany(PersonalTodo::class); }
public function leaveRequests() { return $this->hasMany(LeaveRequest::class); }
public function performanceLogs() { return $this->hasMany(PerformanceLog::class); }

// Task Model
public function assignee() { return $this->belongsTo(User::class, 'assigned_to'); }
public function creator() { return $this->belongsTo(User::class, 'assigned_by'); }
public function comments() { return $this->hasMany(TaskComment::class); }
public function performanceLog() { return $this->hasOne(PerformanceLog::class); }

// Leave Request Model
public function user() { return $this->belongsTo(User::class); }
public function approver() { return $this->belongsTo(User::class, 'approved_by'); }
```

### 2.6 Database Indexes
```sql
-- Performance optimization indexes
CREATE INDEX idx_tasks_assigned_to ON tasks(assigned_to);
CREATE INDEX idx_tasks_status ON tasks(status);
CREATE INDEX idx_tasks_due_date ON tasks(due_date);
CREATE INDEX idx_leave_requests_user_id ON leave_requests(user_id);
CREATE INDEX idx_leave_requests_status ON leave_requests(status);
CREATE INDEX idx_leave_requests_dates ON leave_requests(start_date, end_date);
CREATE INDEX idx_performance_logs_user_id ON performance_logs(user_id);
CREATE INDEX idx_events_date_range ON events(start_date, end_date);
```

## Validation & Testing

### 2.7 Migration Testing
```bash
# Test migrations
php artisan migrate:fresh --seed

# Check all tables created
php artisan db:show

# Test rollback
php artisan migrate:rollback

# Test re-migration
php artisan migrate
```

### 2.8 Data Validation Rules
- Email uniqueness across users
- Employee ID uniqueness
- Leave request date validation (end_date >= start_date)
- Performance scores (0-100 range)
- Task status transitions
- Role assignments

## Checklist Completion

### Database Setup:
- [ ] MySQL database "etask_db" created
- [ ] All migration files created
- [ ] All relationships defined
- [ ] All indexes created
- [ ] Foreign key constraints working

### Seeders:
- [ ] Role seeder working
- [ ] User seeder creating default admin
- [ ] Sample data seeders functional
- [ ] Permissions properly assigned

### Testing:
- [ ] All migrations run successfully
- [ ] Rollback functionality working
- [ ] Sample data inserted correctly
- [ ] Relationships functioning
- [ ] Database queries optimized

## Next Phase
Setelah Fase 2 selesai, lanjut ke **Fase 3: Authentication & Authorization**

## Notes
- Gunakan soft deletes untuk data critical (users, tasks)
- Implement audit trails untuk perubahan data penting
- Pertimbangkan partitioning untuk performance_logs jika data besar
- Backup database schema sebelum major changes
