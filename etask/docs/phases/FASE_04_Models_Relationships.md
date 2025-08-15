# FASE 4: Core Models & Relationships

**Estimasi: 1-2 hari**  
**Status: Pending**

## Tujuan
Membuat semua model Laravel dengan relationships yang tepat, serta mengimplementasikan business logic dasar untuk mendukung sistem E-Task.

## Model Structure

### 4.1 User Model (Extended)

```php
<?php
// app/Models/User.php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Laravel\Sanctum\HasApiTokens;
use Spatie\Permission\Traits\HasRoles;
use Spatie\MediaLibrary\HasMedia;
use Spatie\MediaLibrary\InteractsWithMedia;

class User extends Authenticatable implements HasMedia
{
    use HasApiTokens, HasFactory, Notifiable, HasRoles, InteractsWithMedia;

    protected $fillable = [
        'name', 'email', 'password', 'phone', 'department', 
        'position', 'employee_id', 'status', 'last_login_at'
    ];

    protected $hidden = ['password', 'remember_token'];

    protected $casts = [
        'email_verified_at' => 'datetime',
        'last_login_at' => 'datetime',
        'password' => 'hashed',
    ];

    // Relationships
    public function assignedTasks()
    {
        return $this->hasMany(Task::class, 'assigned_to');
    }

    public function createdTasks()
    {
        return $this->hasMany(Task::class, 'assigned_by');
    }

    public function personalTodos()
    {
        return $this->hasMany(PersonalTodo::class);
    }

    public function leaveRequests()
    {
        return $this->hasMany(LeaveRequest::class);
    }

    public function approvedLeaveRequests()
    {
        return $this->hasMany(LeaveRequest::class, 'approved_by');
    }

    public function performanceLogs()
    {
        return $this->hasMany(PerformanceLog::class);
    }

    public function createdEvents()
    {
        return $this->hasMany(Event::class, 'created_by');
    }

    public function eventParticipations()
    {
        return $this->hasMany(EventParticipant::class);
    }

    // Scopes & Helpers
    public function scopeActive($query)
    {
        return $query->where('status', 'active');
    }

    public function getAvatarUrlAttribute()
    {
        return $this->getFirstMediaUrl('avatars') ?: '/assets/img/default-avatar.png';
    }

    public function getFullNameAttribute()
    {
        return $this->name . ' (' . $this->employee_id . ')';
    }

    public function isAdmin()
    {
        return $this->hasRole('admin');
    }

    public function isKabid()
    {
        return $this->hasRole('kabid');
    }

    public function isKasubbid()
    {
        return $this->hasRole('kasubbid');
    }

    public function isStaff()
    {
        return $this->hasRole('staff');
    }
}
```

### 4.2 Task Model

```php
<?php
// app/Models/Task.php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Spatie\MediaLibrary\HasMedia;
use Spatie\MediaLibrary\InteractsWithMedia;
use Carbon\Carbon;

class Task extends Model implements HasMedia
{
    use HasFactory, InteractsWithMedia;

    protected $fillable = [
        'title', 'description', 'assigned_to', 'assigned_by',
        'priority', 'status', 'due_date', 'started_at', 
        'completed_at', 'evidence_description', 'notes',
        'estimated_hours', 'actual_hours'
    ];

    protected $casts = [
        'due_date' => 'datetime',
        'started_at' => 'datetime',
        'completed_at' => 'datetime'
    ];

    // Relationships
    public function assignee()
    {
        return $this->belongsTo(User::class, 'assigned_to');
    }

    public function creator()
    {
        return $this->belongsTo(User::class, 'assigned_by');
    }

    public function comments()
    {
        return $this->hasMany(TaskComment::class);
    }

    public function performanceLog()
    {
        return $this->hasOne(PerformanceLog::class);
    }

    // Scopes
    public function scopeByStatus($query, $status)
    {
        return $query->where('status', $status);
    }

    public function scopeByPriority($query, $priority)
    {
        return $query->where('priority', $priority);
    }

    public function scopeOverdue($query)
    {
        return $query->where('due_date', '<', now())
                    ->whereNotIn('status', ['complete', 'cancelled']);
    }

    public function scopeAssignedTo($query, $userId)
    {
        return $query->where('assigned_to', $userId);
    }

    // Helpers
    public function isOverdue()
    {
        return $this->due_date && 
               $this->due_date->isPast() && 
               !in_array($this->status, ['complete', 'cancelled']);
    }

    public function getDurationAttribute()
    {
        if ($this->started_at && $this->completed_at) {
            return $this->started_at->diffInHours($this->completed_at);
        }
        return null;
    }

    public function getStatusLabelAttribute()
    {
        return ucfirst(str_replace('_', ' ', $this->status));
    }

    public function getPriorityLabelAttribute()
    {
        return ucfirst($this->priority);
    }

    public function getStatusColorAttribute()
    {
        return match($this->status) {
            'todo' => 'secondary',
            'in_progress' => 'warning',
            'complete' => 'success',
            'cancelled' => 'danger',
            default => 'secondary'
        };
    }

    public function getPriorityColorAttribute()
    {
        return match($this->priority) {
            'low' => 'info',
            'medium' => 'warning',
            'high' => 'danger',
            'urgent' => 'dark',
            default => 'secondary'
        };
    }
}
```

### 4.3 Personal Todo Model

```php
<?php
// app/Models/PersonalTodo.php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class PersonalTodo extends Model
{
    use HasFactory;

    protected $fillable = [
        'user_id', 'title', 'description', 'priority', 
        'is_completed', 'completed_at', 'due_date'
    ];

    protected $casts = [
        'is_completed' => 'boolean',
        'completed_at' => 'datetime',
        'due_date' => 'date'
    ];

    // Relationships
    public function user()
    {
        return $this->belongsTo(User::class);
    }

    // Scopes
    public function scopeCompleted($query)
    {
        return $query->where('is_completed', true);
    }

    public function scopePending($query)
    {
        return $query->where('is_completed', false);
    }

    public function scopeByPriority($query, $priority)
    {
        return $query->where('priority', $priority);
    }

    public function scopeOverdue($query)
    {
        return $query->where('due_date', '<', now())
                    ->where('is_completed', false);
    }

    // Helpers
    public function markAsCompleted()
    {
        $this->update([
            'is_completed' => true,
            'completed_at' => now()
        ]);
    }

    public function markAsPending()
    {
        $this->update([
            'is_completed' => false,
            'completed_at' => null
        ]);
    }

    public function isOverdue()
    {
        return $this->due_date && 
               $this->due_date->isPast() && 
               !$this->is_completed;
    }
}
```

### 4.4 Leave Request Model

```php
<?php
// app/Models/LeaveRequest.php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Spatie\MediaLibrary\HasMedia;
use Spatie\MediaLibrary\InteractsWithMedia;
use Carbon\Carbon;

class LeaveRequest extends Model implements HasMedia
{
    use HasFactory, InteractsWithMedia;

    protected $fillable = [
        'user_id', 'start_date', 'end_date', 'type', 'status',
        'reason', 'approved_by', 'approved_at', 'rejected_reason',
        'total_days'
    ];

    protected $casts = [
        'start_date' => 'date',
        'end_date' => 'date',
        'approved_at' => 'datetime'
    ];

    // Relationships
    public function user()
    {
        return $this->belongsTo(User::class);
    }

    public function approver()
    {
        return $this->belongsTo(User::class, 'approved_by');
    }

    // Scopes
    public function scopeByStatus($query, $status)
    {
        return $query->where('status', $status);
    }

    public function scopeByType($query, $type)
    {
        return $query->where('type', $type);
    }

    public function scopePending($query)
    {
        return $query->where('status', 'pending');
    }

    public function scopeApproved($query)
    {
        return $query->where('status', 'approved');
    }

    public function scopeRejected($query)
    {
        return $query->where('status', 'rejected');
    }

    public function scopeInDateRange($query, $start, $end)
    {
        return $query->where(function($q) use ($start, $end) {
            $q->whereBetween('start_date', [$start, $end])
              ->orWhereBetween('end_date', [$start, $end])
              ->orWhere(function($q2) use ($start, $end) {
                  $q2->where('start_date', '<=', $start)
                     ->where('end_date', '>=', $end);
              });
        });
    }

    // Helpers
    public function approve($approver)
    {
        $this->update([
            'status' => 'approved',
            'approved_by' => $approver->id,
            'approved_at' => now(),
            'rejected_reason' => null
        ]);
    }

    public function reject($approver, $reason = null)
    {
        $this->update([
            'status' => 'rejected',
            'approved_by' => $approver->id,
            'approved_at' => now(),
            'rejected_reason' => $reason
        ]);
    }

    public function calculateTotalDays()
    {
        return $this->start_date->diffInDays($this->end_date) + 1;
    }

    public function getStatusColorAttribute()
    {
        return match($this->status) {
            'pending' => 'warning',
            'approved' => 'success',
            'rejected' => 'danger',
            default => 'secondary'
        };
    }

    public function getTypeLabelsAttribute()
    {
        return match($this->type) {
            'sick' => 'Sakit',
            'annual' => 'Cuti Tahunan',
            'maternity' => 'Cuti Melahirkan',
            'paternity' => 'Cuti Ayah',
            'business_trip' => 'Dinas Luar',
            'emergency' => 'Darurat',
            'other' => 'Lainnya',
            default => ucfirst($this->type)
        };
    }
}
```

### 4.5 Event Model

```php
<?php
// app/Models/Event.php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class Event extends Model
{
    use HasFactory;

    protected $fillable = [
        'title', 'description', 'start_date', 'end_date',
        'type', 'location', 'is_all_day', 'color', 'created_by'
    ];

    protected $casts = [
        'start_date' => 'datetime',
        'end_date' => 'datetime',
        'is_all_day' => 'boolean'
    ];

    // Relationships
    public function creator()
    {
        return $this->belongsTo(User::class, 'created_by');
    }

    public function participants()
    {
        return $this->hasMany(EventParticipant::class);
    }

    public function acceptedParticipants()
    {
        return $this->participants()->where('status', 'accepted');
    }

    // Scopes
    public function scopeByType($query, $type)
    {
        return $query->where('type', $type);
    }

    public function scopeInDateRange($query, $start, $end)
    {
        return $query->where(function($q) use ($start, $end) {
            $q->whereBetween('start_date', [$start, $end])
              ->orWhereBetween('end_date', [$start, $end]);
        });
    }

    public function scopeUpcoming($query)
    {
        return $query->where('start_date', '>', now());
    }

    // Helpers
    public function getDurationAttribute()
    {
        return $this->start_date->diffInHours($this->end_date);
    }

    public function isToday()
    {
        return $this->start_date->isToday();
    }

    public function isUpcoming()
    {
        return $this->start_date->isFuture();
    }
}
```

### 4.6 Performance Log Model

```php
<?php
// app/Models/PerformanceLog.php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class PerformanceLog extends Model
{
    use HasFactory;

    protected $fillable = [
        'user_id', 'task_id', 'completion_time_hours',
        'quality_score', 'efficiency_score', 'punctuality_score',
        'overall_rating', 'notes', 'evaluated_by', 'evaluated_at'
    ];

    protected $casts = [
        'completion_time_hours' => 'decimal:2',
        'overall_rating' => 'decimal:2',
        'evaluated_at' => 'datetime'
    ];

    // Relationships
    public function user()
    {
        return $this->belongsTo(User::class);
    }

    public function task()
    {
        return $this->belongsTo(Task::class);
    }

    public function evaluator()
    {
        return $this->belongsTo(User::class, 'evaluated_by');
    }

    // Helpers
    public function calculateOverallRating()
    {
        $average = ($this->quality_score + $this->efficiency_score + $this->punctuality_score) / 3;
        return round($average / 20, 2); // Convert to 5-star rating
    }

    public function getStarRatingAttribute()
    {
        return str_repeat('★', floor($this->overall_rating)) . 
               str_repeat('☆', 5 - floor($this->overall_rating));
    }
}
```

### 4.7 Supporting Models

#### Task Comment Model:
```php
<?php
// app/Models/TaskComment.php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Spatie\MediaLibrary\HasMedia;
use Spatie\MediaLibrary\InteractsWithMedia;

class TaskComment extends Model implements HasMedia
{
    use HasFactory, InteractsWithMedia;

    protected $fillable = ['task_id', 'user_id', 'comment'];

    public function task()
    {
        return $this->belongsTo(Task::class);
    }

    public function user()
    {
        return $this->belongsTo(User::class);
    }
}
```

#### Event Participant Model:
```php
<?php
// app/Models/EventParticipant.php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class EventParticipant extends Model
{
    use HasFactory;

    protected $fillable = ['event_id', 'user_id', 'status'];

    public function event()
    {
        return $this->belongsTo(Event::class);
    }

    public function user()
    {
        return $this->belongsTo(User::class);
    }
}
```

## Model Factories

### 4.8 Factory Implementation

#### UserFactory:
```php
<?php
// database/factories/UserFactory.php

namespace Database\Factories;

use Illuminate\Database\Eloquent\Factories\Factory;
use Illuminate\Support\Str;

class UserFactory extends Factory
{
    public function definition()
    {
        return [
            'name' => fake()->name(),
            'email' => fake()->unique()->safeEmail(),
            'employee_id' => 'EMP' . fake()->unique()->numberBetween(1000, 9999),
            'phone' => fake()->phoneNumber(),
            'department' => fake()->randomElement(['IT', 'HR', 'Finance', 'Marketing']),
            'position' => fake()->jobTitle(),
            'email_verified_at' => now(),
            'password' => bcrypt('password'),
            'status' => 'active',
            'remember_token' => Str::random(10),
        ];
    }
}
```

## Checklist Completion

### Model Creation:
- [ ] User model extended dengan relationships
- [ ] Task model dengan business logic
- [ ] PersonalTodo model implemented
- [ ] LeaveRequest model dengan approval workflow
- [ ] Event model dengan participant system
- [ ] PerformanceLog model dengan rating calculation
- [ ] Supporting models (TaskComment, EventParticipant)

### Relationships:
- [ ] All model relationships defined
- [ ] Inverse relationships working
- [ ] Pivot table relationships configured
- [ ] Polymorphic relationships (if any)

### Business Logic:
- [ ] Model scopes implemented
- [ ] Helper methods working
- [ ] Attribute accessors/mutators
- [ ] Model events (if needed)

### Factories & Testing:
- [ ] Model factories created
- [ ] Sample data generation working
- [ ] Relationship testing
- [ ] Model validation rules

## Next Phase
Setelah Fase 4 selesai, lanjut ke **Fase 5: Dashboard & Main Layout**

## Notes
- Test semua relationships dengan tinker
- Implement soft deletes untuk models critical
- Add model observers untuk audit trails jika diperlukan
- Optimize queries dengan eager loading
