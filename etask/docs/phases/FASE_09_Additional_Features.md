# FASE 9: Additional Features

**Estimasi: 2-3 hari**  
**Status: Pending**

## Tujuan
Mengimplementasikan fitur-fitur tambahan seperti chat system, notification system, calendar & events, dan fitur pendukung lainnya untuk melengkapi sistem E-Task.

## Additional Features

### 9.1 Chat System Integration (Chatify)

#### Chat Setup:
```bash
# Install dan setup Chatify
php artisan chatify:install
php artisan migrate
php artisan chatify:publish
```

#### Chat Configuration:
```php
<?php
// config/chatify.php - Custom configuration

return [
    'name' => 'E-Task Chat',
    'max_file_size' => 150, // MB
    'allowed_file_types' => [
        'jpg', 'jpeg', 'png', 'gif', 'pdf', 'doc', 'docx', 'zip'
    ],
    'pusher' => [
        'debug' => env('APP_DEBUG', false),
        'key' => env('PUSHER_APP_KEY'),
        'secret' => env('PUSHER_APP_SECRET'),
        'app_id' => env('PUSHER_APP_ID'),
        'options' => [
            'cluster' => env('PUSHER_APP_CLUSTER'),
            'encrypted' => true,
        ],
    ],
];
```

#### Custom Chat Controller:
```php
<?php
// app/Http/Controllers/ChatController.php

namespace App\Http\Controllers;

use Munafio\Chatify\Http\Controllers\MessagesController;
use App\Models\User;
use Illuminate\Http\Request;

class ChatController extends MessagesController
{
    public function index(Request $request, $id = null)
    {
        // Only authenticated users can access chat
        if (!auth()->check()) {
            return redirect()->route('login');
        }
        
        // Get user's contacts based on role
        $contacts = $this->getUserContacts();
        
        return parent::index($request, $id);
    }
    
    private function getUserContacts()
    {
        $user = auth()->user();
        
        if ($user->hasRole('admin')) {
            // Admin can chat with everyone
            return User::where('id', '!=', $user->id)->get();
        } elseif ($user->hasRole('kabid')) {
            // Kabid can chat with team members and admin
            return User::whereIn('role', ['admin', 'kasubbid', 'staff'])
                      ->where('id', '!=', $user->id)
                      ->get();
        } elseif ($user->hasRole('kasubbid')) {
            // Kasubbid can chat with team and superiors
            return User::whereIn('role', ['admin', 'kabid', 'staff'])
                      ->where('department', $user->department)
                      ->where('id', '!=', $user->id)
                      ->get();
        } else {
            // Staff can chat with supervisors and same department
            return User::whereIn('role', ['admin', 'kabid', 'kasubbid'])
                      ->orWhere(function($query) use ($user) {
                          $query->where('department', $user->department)
                                ->where('role', 'staff');
                      })
                      ->where('id', '!=', $user->id)
                      ->get();
        }
    }
}
```

### 9.2 Notification System

#### Notification Service:
```php
<?php
// app/Services/NotificationService.php

namespace App\Services;

use App\Models\User;
use Illuminate\Support\Facades\Mail;
use Illuminate\Support\Facades\Log;

class NotificationService
{
    public function sendTaskAssignedNotification($task)
    {
        try {
            // Database notification
            $task->assignee->notify(new \App\Notifications\TaskAssigned($task));
            
            // Email notification
            if ($task->assignee->email) {
                Mail::to($task->assignee->email)
                    ->send(new \App\Mail\TaskAssignedMail($task));
            }
            
            // SMS notification (optional)
            if ($task->assignee->phone && config('services.twilio.enabled')) {
                $this->sendSMS($task->assignee->phone, 
                    "New task assigned: {$task->title}. Due: {$task->due_date->format('M d, Y')}");
            }
            
        } catch (\Exception $e) {
            Log::error('Failed to send task assigned notification: ' . $e->getMessage());
        }
    }
    
    public function sendLeaveRequestNotification($leaveRequest)
    {
        try {
            // Notify all Kabids
            $kabids = User::role('kabid')->get();
            
            foreach ($kabids as $kabid) {
                $kabid->notify(new \App\Notifications\LeaveRequestSubmitted($leaveRequest));
                
                if ($kabid->email) {
                    Mail::to($kabid->email)
                        ->send(new \App\Mail\LeaveRequestMail($leaveRequest));
                }
            }
            
        } catch (\Exception $e) {
            Log::error('Failed to send leave request notification: ' . $e->getMessage());
        }
    }
    
    public function sendTaskOverdueNotification($task)
    {
        try {
            // Notify assignee
            $task->assignee->notify(new \App\Notifications\TaskOverdue($task));
            
            // Notify task creator
            $task->creator->notify(new \App\Notifications\TaskOverdue($task));
            
            // Notify supervisors if task is critical
            if (in_array($task->priority, ['high', 'urgent'])) {
                $supervisors = User::whereIn('role', ['kabid', 'kasubbid'])->get();
                foreach ($supervisors as $supervisor) {
                    $supervisor->notify(new \App\Notifications\CriticalTaskOverdue($task));
                }
            }
            
        } catch (\Exception $e) {
            Log::error('Failed to send overdue notification: ' . $e->getMessage());
        }
    }
    
    private function sendSMS($phone, $message)
    {
        if (!config('services.twilio.enabled')) {
            return false;
        }
        
        try {
            $twilio = new \Twilio\Rest\Client(
                config('services.twilio.sid'),
                config('services.twilio.token')
            );
            
            $twilio->messages->create($phone, [
                'from' => config('services.twilio.from'),
                'body' => $message
            ]);
            
            return true;
        } catch (\Exception $e) {
            Log::error('SMS sending failed: ' . $e->getMessage());
            return false;
        }
    }
}
```

#### Notification Classes:
```php
<?php
// app/Notifications/TaskAssigned.php

namespace App\Notifications;

use Illuminate\Bus\Queueable;
use Illuminate\Notifications\Notification;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Notifications\Messages\MailMessage;
use Illuminate\Notifications\Messages\DatabaseMessage;

class TaskAssigned extends Notification implements ShouldQueue
{
    use Queueable;

    protected $task;

    public function __construct($task)
    {
        $this->task = $task;
    }

    public function via($notifiable)
    {
        return ['database', 'mail'];
    }

    public function toMail($notifiable)
    {
        return (new MailMessage)
                    ->subject('New Task Assigned: ' . $this->task->title)
                    ->greeting('Hello ' . $notifiable->name)
                    ->line('You have been assigned a new task.')
                    ->line('**Task:** ' . $this->task->title)
                    ->line('**Priority:** ' . ucfirst($this->task->priority))
                    ->line('**Due Date:** ' . $this->task->due_date->format('M d, Y H:i'))
                    ->line('**Description:** ' . strip_tags($this->task->description))
                    ->action('View Task', route('tasks.show', $this->task))
                    ->line('Please complete this task by the due date.');
    }

    public function toDatabase($notifiable)
    {
        return [
            'task_id' => $this->task->id,
            'title' => 'New Task Assigned',
            'message' => 'You have been assigned: ' . $this->task->title,
            'action_url' => route('tasks.show', $this->task),
            'type' => 'task_assigned'
        ];
    }
}
```

### 9.3 Calendar & Events System

#### Event Controller:
```php
<?php
// app/Http/Controllers/EventController.php

namespace App\Http\Controllers;

use App\Models\Event;
use App\Models\EventParticipant;
use App\Models\User;
use App\Http\Requests\EventRequest;
use Illuminate\Http\Request;
use Carbon\Carbon;

class EventController extends Controller
{
    public function index(Request $request)
    {
        $month = $request->get('month', now()->month);
        $year = $request->get('year', now()->year);
        
        $startDate = Carbon::createFromDate($year, $month, 1)->startOfMonth();
        $endDate = $startDate->copy()->endOfMonth();
        
        $events = Event::with(['creator', 'participants.user'])
                      ->inDateRange($startDate, $endDate)
                      ->get();
        
        return view('events.index', compact('events', 'month', 'year'));
    }
    
    public function create()
    {
        $this->authorize('create-event');
        
        $users = User::active()->get();
        return view('events.create', compact('users'));
    }
    
    public function store(EventRequest $request)
    {
        $this->authorize('create-event');
        
        $event = Event::create([
            'title' => $request->title,
            'description' => $request->description,
            'start_date' => $request->start_date,
            'end_date' => $request->end_date,
            'type' => $request->type,
            'location' => $request->location,
            'is_all_day' => $request->has('is_all_day'),
            'color' => $request->color,
            'created_by' => auth()->id()
        ]);
        
        // Add participants
        if ($request->participants) {
            foreach ($request->participants as $userId) {
                EventParticipant::create([
                    'event_id' => $event->id,
                    'user_id' => $userId,
                    'status' => 'invited'
                ]);
            }
            
            // Send invitations
            $this->sendEventInvitations($event, $request->participants);
        }
        
        return redirect()->route('events.index')
                        ->with('success', 'Event created successfully.');
    }
    
    public function api(Request $request)
    {
        $start = Carbon::parse($request->start);
        $end = Carbon::parse($request->end);
        
        $events = Event::inDateRange($start, $end)->get();
        
        $calendarEvents = $events->map(function ($event) {
            return [
                'id' => $event->id,
                'title' => $event->title,
                'start' => $event->start_date->toISOString(),
                'end' => $event->end_date->toISOString(),
                'allDay' => $event->is_all_day,
                'color' => $event->color,
                'extendedProps' => [
                    'description' => $event->description,
                    'location' => $event->location,
                    'type' => $event->type,
                    'creator' => $event->creator->name
                ]
            ];
        });
        
        return response()->json($calendarEvents);
    }
    
    private function sendEventInvitations($event, $participantIds)
    {
        $participants = User::whereIn('id', $participantIds)->get();
        
        foreach ($participants as $participant) {
            $participant->notify(new \App\Notifications\EventInvitation($event));
        }
    }
}
```

#### Event Views:
```html
<!-- resources/views/events/index.blade.php -->
@extends('layouts.app')

@section('title', 'Calendar & Events')

@section('content')
<div class="d-sm-flex align-items-center justify-content-between mb-4">
    <h1 class="h3 mb-0 text-gray-800">Calendar & Events</h1>
    @can('create-event')
    <a href="{{ route('events.create') }}" class="d-none d-sm-inline-block btn btn-sm btn-primary shadow-sm">
        <i class="fas fa-plus fa-sm text-white-50"></i> Create Event
    </a>
    @endcan
</div>

<!-- Calendar -->
<div class="card shadow mb-4">
    <div class="card-header py-3">
        <h6 class="m-0 font-weight-bold text-primary">Event Calendar</h6>
    </div>
    <div class="card-body">
        <div id="eventCalendar"></div>
    </div>
</div>

<!-- Upcoming Events -->
<div class="card shadow mb-4">
    <div class="card-header py-3">
        <h6 class="m-0 font-weight-bold text-primary">Upcoming Events</h6>
    </div>
    <div class="card-body">
        <div class="row">
            @forelse($events->where('start_date', '>', now())->take(6) as $event)
            <div class="col-md-6 col-lg-4 mb-3">
                <div class="card border-left-{{ $event->type === 'meeting' ? 'primary' : ($event->type === 'training' ? 'success' : 'info') }}">
                    <div class="card-body">
                        <h6 class="font-weight-bold">{{ $event->title }}</h6>
                        <p class="text-muted small mb-1">{{ Str::limit($event->description, 80) }}</p>
                        <div class="d-flex justify-content-between align-items-center">
                            <small class="text-muted">
                                <i class="fas fa-calendar"></i> {{ $event->start_date->format('M d, Y') }}
                            </small>
                            <span class="badge badge-{{ $event->type === 'meeting' ? 'primary' : ($event->type === 'training' ? 'success' : 'info') }}">
                                {{ ucfirst($event->type) }}
                            </span>
                        </div>
                        @if($event->location)
                        <small class="text-muted">
                            <i class="fas fa-map-marker-alt"></i> {{ $event->location }}
                        </small>
                        @endif
                    </div>
                </div>
            </div>
            @empty
            <div class="col-12">
                <div class="text-center py-4">
                    <i class="fas fa-calendar-times fa-3x text-muted mb-3"></i>
                    <p class="text-muted">No upcoming events.</p>
                </div>
            </div>
            @endforelse
        </div>
    </div>
</div>

<!-- Event Detail Modal -->
<div class="modal fade" id="eventModal" tabindex="-1">
    <div class="modal-dialog modal-lg">
        <div class="modal-content">
            <div class="modal-header">
                <h5 class="modal-title">Event Details</h5>
                <button type="button" class="close" data-dismiss="modal">
                    <span>&times;</span>
                </button>
            </div>
            <div class="modal-body">
                <div id="eventDetails"></div>
            </div>
            <div class="modal-footer">
                <button type="button" class="btn btn-secondary" data-dismiss="modal">Close</button>
            </div>
        </div>
    </div>
</div>
@endsection

@push('styles')
<link href="https://cdn.jsdelivr.net/npm/fullcalendar@6.1.8/index.global.min.css" rel="stylesheet">
@endpush

@push('scripts')
<script src="https://cdn.jsdelivr.net/npm/fullcalendar@6.1.8/index.global.min.js"></script>
<script>
document.addEventListener('DOMContentLoaded', function() {
    const calendarEl = document.getElementById('eventCalendar');
    
    const calendar = new FullCalendar.Calendar(calendarEl, {
        initialView: 'dayGridMonth',
        headerToolbar: {
            left: 'prev,next today',
            center: 'title',
            right: 'dayGridMonth,timeGridWeek,timeGridDay'
        },
        height: 'auto',
        events: '{{ route('events.api') }}',
        eventClick: function(info) {
            const event = info.event;
            const props = event.extendedProps;
            
            const details = `
                <div class="row">
                    <div class="col-sm-3"><strong>Title:</strong></div>
                    <div class="col-sm-9">${event.title}</div>
                </div>
                <div class="row mt-2">
                    <div class="col-sm-3"><strong>Type:</strong></div>
                    <div class="col-sm-9">
                        <span class="badge badge-primary">${props.type}</span>
                    </div>
                </div>
                <div class="row mt-2">
                    <div class="col-sm-3"><strong>Start:</strong></div>
                    <div class="col-sm-9">${event.start.toLocaleString()}</div>
                </div>
                <div class="row mt-2">
                    <div class="col-sm-3"><strong>End:</strong></div>
                    <div class="col-sm-9">${event.end.toLocaleString()}</div>
                </div>
                ${props.location ? `
                <div class="row mt-2">
                    <div class="col-sm-3"><strong>Location:</strong></div>
                    <div class="col-sm-9">${props.location}</div>
                </div>
                ` : ''}
                ${props.description ? `
                <div class="row mt-2">
                    <div class="col-sm-3"><strong>Description:</strong></div>
                    <div class="col-sm-9">${props.description}</div>
                </div>
                ` : ''}
                <div class="row mt-2">
                    <div class="col-sm-3"><strong>Created by:</strong></div>
                    <div class="col-sm-9">${props.creator}</div>
                </div>
            `;
            
            document.getElementById('eventDetails').innerHTML = details;
            $('#eventModal').modal('show');
        }
    });
    
    calendar.render();
});
</script>
@endpush
```

### 9.4 System Settings

#### Settings Controller:
```php
<?php
// app/Http/Controllers/SettingsController.php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Models\Setting;

class SettingsController extends Controller
{
    public function index()
    {
        $this->authorize('manage-settings');
        
        $settings = Setting::all()->pluck('value', 'key');
        
        return view('settings.index', compact('settings'));
    }
    
    public function update(Request $request)
    {
        $this->authorize('manage-settings');
        
        $request->validate([
            'app_name' => 'required|string|max:255',
            'app_description' => 'nullable|string|max:500',
            'notification_email' => 'required|email',
            'sms_enabled' => 'boolean',
            'email_notifications' => 'boolean',
            'task_auto_reminder' => 'boolean',
            'performance_auto_calculate' => 'boolean'
        ]);
        
        foreach ($request->except(['_token', '_method']) as $key => $value) {
            Setting::updateOrCreate(
                ['key' => $key],
                ['value' => $value]
            );
        }
        
        return redirect()->route('settings.index')
                        ->with('success', 'Settings updated successfully.');
    }
}
```

### 9.5 File Management System

#### File Manager Controller:
```php
<?php
// app/Http/Controllers/FileManagerController.php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Illuminate\Support\Facades\Storage;
use Spatie\MediaLibrary\MediaCollections\Models\Media;

class FileManagerController extends Controller
{
    public function index(Request $request)
    {
        $type = $request->get('type', 'all');
        $search = $request->get('search');
        
        $query = Media::query();
        
        if ($type !== 'all') {
            $query->where('collection_name', $type);
        }
        
        if ($search) {
            $query->where('name', 'like', '%' . $search . '%');
        }
        
        $files = $query->orderBy('created_at', 'desc')->paginate(20);
        
        return view('file-manager.index', compact('files', 'type', 'search'));
    }
    
    public function download(Media $media)
    {
        return response()->download($media->getPath(), $media->name);
    }
    
    public function delete(Media $media)
    {
        $this->authorize('delete', $media);
        
        $media->delete();
        
        return response()->json([
            'success' => true,
            'message' => 'File deleted successfully.'
        ]);
    }
}
```

### 9.6 Activity Log System

#### Activity Logger:
```php
<?php
// app/Services/ActivityLogService.php

namespace App\Services;

use Spatie\Activitylog\Models\Activity;
use Illuminate\Support\Facades\Auth;

class ActivityLogService
{
    public static function log($description, $subject = null, $properties = [])
    {
        activity()
            ->causedBy(Auth::user())
            ->performedOn($subject)
            ->withProperties($properties)
            ->log($description);
    }
    
    public static function getRecentActivities($limit = 10)
    {
        return Activity::with(['causer', 'subject'])
                      ->latest()
                      ->limit($limit)
                      ->get();
    }
    
    public static function getUserActivities($userId, $limit = 20)
    {
        return Activity::where('causer_id', $userId)
                      ->where('causer_type', 'App\Models\User')
                      ->with(['subject'])
                      ->latest()
                      ->limit($limit)
                      ->get();
    }
}
```

## Checklist Completion

### Chat System:
- [ ] Chatify integration configured
- [ ] Role-based contact filtering
- [ ] File sharing functionality
- [ ] Real-time messaging
- [ ] Chat history preservation

### Notification System:
- [ ] Database notifications
- [ ] Email notifications
- [ ] SMS notifications (optional)
- [ ] Push notifications
- [ ] Notification preferences

### Calendar & Events:
- [ ] Event creation and management
- [ ] Calendar integration
- [ ] Event invitations
- [ ] Event reminders
- [ ] Multiple calendar views

### System Features:
- [ ] System settings management
- [ ] File manager
- [ ] Activity logging
- [ ] User preferences
- [ ] System monitoring

### Integration Features:
- [ ] Real-time updates
- [ ] Email integration
- [ ] SMS gateway integration
- [ ] External calendar sync
- [ ] API endpoints

## Next Phase
Setelah Fase 9 selesai, lanjut ke **Fase 10: Testing & Optimization**

## Notes
- Configure real-time features dengan Pusher/WebSockets
- Test notification delivery across all channels
- Optimize file upload dan storage
- Implement proper queue system untuk background jobs
- Add comprehensive error handling dan logging
