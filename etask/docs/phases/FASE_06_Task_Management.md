# FASE 6: Task Management System

**Estimasi: 4-5 hari**  
**Status: Pending**

## Tujuan
Mengimplementasikan sistem manajemen tugas yang lengkap dengan CRUD operations, status tracking, file uploads, dan reporting sesuai dengan role-based permissions.

## Task Management Features

### 6.1 Task Controller Implementation

```php
<?php
// app/Http/Controllers/TaskController.php

namespace App\Http\Controllers;

use App\Models\Task;
use App\Models\User;
use App\Http\Requests\TaskRequest;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Storage;
use Barryvdh\DomPDF\Facade\Pdf;
use Maatwebsite\Excel\Facades\Excel;
use App\Exports\TasksExport;

class TaskController extends Controller
{
    public function index(Request $request)
    {
        $query = Task::with(['assignee', 'creator']);
        
        // Apply filters
        if ($request->filled('status')) {
            $query->where('status', $request->status);
        }
        
        if ($request->filled('priority')) {
            $query->where('priority', $request->priority);
        }
        
        if ($request->filled('assigned_to')) {
            $query->where('assigned_to', $request->assigned_to);
        }
        
        if ($request->filled('search')) {
            $query->where(function($q) use ($request) {
                $q->where('title', 'like', '%' . $request->search . '%')
                  ->orWhere('description', 'like', '%' . $request->search . '%');
            });
        }
        
        // Sort by priority and due date
        $query->orderByRaw("FIELD(priority, 'urgent', 'high', 'medium', 'low')")
              ->orderBy('due_date', 'asc');
        
        $tasks = $query->paginate(15);
        $users = User::active()->get();
        
        return view('tasks.index', compact('tasks', 'users'));
    }

    public function create()
    {
        $this->authorize('create-task');
        
        $users = User::active()->get();
        return view('tasks.create', compact('users'));
    }

    public function store(TaskRequest $request)
    {
        $this->authorize('create-task');
        
        $task = Task::create([
            'title' => $request->title,
            'description' => $request->description,
            'assigned_to' => $request->assigned_to,
            'assigned_by' => auth()->id(),
            'priority' => $request->priority,
            'due_date' => $request->due_date,
            'estimated_hours' => $request->estimated_hours,
            'notes' => $request->notes
        ]);
        
        // Handle file attachments if any
        if ($request->hasFile('attachments')) {
            foreach ($request->file('attachments') as $file) {
                $task->addMediaFromRequest('attachments')
                     ->toMediaCollection('attachments');
            }
        }
        
        // Send notification to assignee
        $task->assignee->notify(new TaskAssigned($task));
        
        return redirect()->route('tasks.index')
                        ->with('success', 'Task created successfully.');
    }

    public function show(Task $task)
    {
        $task->load(['assignee', 'creator', 'comments.user', 'performanceLog']);
        
        return view('tasks.show', compact('task'));
    }

    public function edit(Task $task)
    {
        $this->authorize('update', $task);
        
        $users = User::active()->get();
        return view('tasks.edit', compact('task', 'users'));
    }

    public function update(TaskRequest $request, Task $task)
    {
        $this->authorize('update', $task);
        
        $oldStatus = $task->status;
        
        $task->update($request->validated());
        
        // Track status changes
        if ($oldStatus !== $task->status) {
            $this->handleStatusChange($task, $oldStatus);
        }
        
        return redirect()->route('tasks.show', $task)
                        ->with('success', 'Task updated successfully.');
    }

    public function updateStatus(Request $request, Task $task)
    {
        $request->validate([
            'status' => 'required|in:todo,in_progress,complete,cancelled'
        ]);
        
        $oldStatus = $task->status;
        
        $task->update([
            'status' => $request->status,
            'started_at' => $request->status === 'in_progress' && !$task->started_at ? now() : $task->started_at,
            'completed_at' => $request->status === 'complete' ? now() : null
        ]);
        
        $this->handleStatusChange($task, $oldStatus);
        
        return response()->json([
            'success' => true,
            'message' => 'Task status updated successfully.',
            'status' => $task->status,
            'status_label' => $task->status_label,
            'status_color' => $task->status_color
        ]);
    }

    public function uploadEvidence(Request $request, Task $task)
    {
        $request->validate([
            'evidence' => 'required|file|max:10240', // 10MB max
            'evidence_description' => 'required|string|max:500'
        ]);
        
        $this->authorize('upload-evidence', $task);
        
        // Store evidence file
        $task->addMediaFromRequest('evidence')
             ->toMediaCollection('evidence');
        
        $task->update([
            'evidence_description' => $request->evidence_description,
            'status' => 'complete',
            'completed_at' => now()
        ]);
        
        // Notify task creator
        $task->creator->notify(new TaskCompleted($task));
        
        return redirect()->route('tasks.show', $task)
                        ->with('success', 'Evidence uploaded and task marked as complete.');
    }

    public function myTasks(Request $request)
    {
        $query = Task::where('assigned_to', auth()->id())
                    ->with(['creator']);
        
        // Apply filters
        if ($request->filled('status')) {
            $query->where('status', $request->status);
        }
        
        if ($request->filled('priority')) {
            $query->where('priority', $request->priority);
        }
        
        $tasks = $query->orderByRaw("FIELD(status, 'in_progress', 'todo', 'complete', 'cancelled')")
                      ->orderByRaw("FIELD(priority, 'urgent', 'high', 'medium', 'low')")
                      ->paginate(15);
        
        return view('tasks.my-tasks', compact('tasks'));
    }

    public function exportPdf(Request $request)
    {
        $tasks = $this->getTasksForExport($request);
        
        $pdf = PDF::loadView('tasks.pdf.report', compact('tasks'));
        
        return $pdf->download('tasks-report-' . now()->format('Y-m-d') . '.pdf');
    }

    public function exportExcel(Request $request)
    {
        return Excel::download(
            new TasksExport($this->getTasksForExport($request)),
            'tasks-report-' . now()->format('Y-m-d') . '.xlsx'
        );
    }

    private function handleStatusChange(Task $task, $oldStatus)
    {
        // Log status change
        $task->comments()->create([
            'user_id' => auth()->id(),
            'comment' => "Status changed from {$oldStatus} to {$task->status}"
        ]);
        
        // Calculate performance metrics for completed tasks
        if ($task->status === 'complete' && $task->started_at) {
            $this->calculatePerformanceMetrics($task);
        }
        
        // Send notifications
        if ($task->status === 'complete') {
            $task->creator->notify(new TaskCompleted($task));
        }
    }

    private function calculatePerformanceMetrics(Task $task)
    {
        $completionTime = $task->started_at->diffInHours($task->completed_at);
        $estimatedTime = $task->estimated_hours ?? 8;
        
        // Calculate scores (0-100)
        $punctualityScore = $task->due_date && $task->completed_at <= $task->due_date ? 100 : 50;
        $efficiencyScore = min(100, ($estimatedTime / max($completionTime, 1)) * 100);
        
        $task->performanceLog()->create([
            'user_id' => $task->assigned_to,
            'completion_time_hours' => $completionTime,
            'punctuality_score' => $punctualityScore,
            'efficiency_score' => $efficiencyScore,
            'quality_score' => 80, // Default, can be updated by admin later
            'overall_rating' => ($punctualityScore + $efficiencyScore + 80) / 60, // Convert to 5-star
            'evaluated_by' => auth()->id(),
            'evaluated_at' => now()
        ]);
    }

    private function getTasksForExport(Request $request)
    {
        $query = Task::with(['assignee', 'creator']);
        
        // Apply same filters as index
        if ($request->filled('status')) {
            $query->where('status', $request->status);
        }
        
        if ($request->filled('priority')) {
            $query->where('priority', $request->priority);
        }
        
        if ($request->filled('assigned_to')) {
            $query->where('assigned_to', $request->assigned_to);
        }
        
        return $query->get();
    }
}
```

### 6.2 Task Request Validation

```php
<?php
// app/Http/Requests/TaskRequest.php

namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;

class TaskRequest extends FormRequest
{
    public function authorize()
    {
        return auth()->user()->can('create-task') || auth()->user()->can('update-task');
    }

    public function rules()
    {
        return [
            'title' => 'required|string|max:255',
            'description' => 'required|string',
            'assigned_to' => 'required|exists:users,id',
            'priority' => 'required|in:low,medium,high,urgent',
            'due_date' => 'required|date|after:today',
            'estimated_hours' => 'nullable|integer|min:1|max:200',
            'notes' => 'nullable|string|max:1000',
            'attachments.*' => 'nullable|file|max:10240', // 10MB per file
        ];
    }

    public function messages()
    {
        return [
            'title.required' => 'Task title is required.',
            'description.required' => 'Task description is required.',
            'assigned_to.required' => 'Please assign this task to a user.',
            'assigned_to.exists' => 'The selected user does not exist.',
            'priority.required' => 'Please select a priority level.',
            'due_date.required' => 'Due date is required.',
            'due_date.after' => 'Due date must be in the future.',
            'attachments.*.max' => 'Each attachment must not exceed 10MB.',
        ];
    }
}
```

### 6.3 Task Views

#### Task Index View (tasks/index.blade.php):
```html
@extends('layouts.app')

@section('title', 'All Tasks')

@section('content')
<div class="d-sm-flex align-items-center justify-content-between mb-4">
    <h1 class="h3 mb-0 text-gray-800">All Tasks</h1>
    @can('create-task')
    <a href="{{ route('tasks.create') }}" class="d-none d-sm-inline-block btn btn-sm btn-primary shadow-sm">
        <i class="fas fa-plus fa-sm text-white-50"></i> Create New Task
    </a>
    @endcan
</div>

<!-- Filters -->
<div class="card shadow mb-4">
    <div class="card-header py-3">
        <h6 class="m-0 font-weight-bold text-primary">Filters</h6>
    </div>
    <div class="card-body">
        <form method="GET" class="row">
            <div class="col-md-3">
                <select name="status" class="form-control">
                    <option value="">All Status</option>
                    <option value="todo" {{ request('status') === 'todo' ? 'selected' : '' }}>To-Do</option>
                    <option value="in_progress" {{ request('status') === 'in_progress' ? 'selected' : '' }}>In Progress</option>
                    <option value="complete" {{ request('status') === 'complete' ? 'selected' : '' }}>Complete</option>
                    <option value="cancelled" {{ request('status') === 'cancelled' ? 'selected' : '' }}>Cancelled</option>
                </select>
            </div>
            <div class="col-md-3">
                <select name="priority" class="form-control">
                    <option value="">All Priority</option>
                    <option value="urgent" {{ request('priority') === 'urgent' ? 'selected' : '' }}>Urgent</option>
                    <option value="high" {{ request('priority') === 'high' ? 'selected' : '' }}>High</option>
                    <option value="medium" {{ request('priority') === 'medium' ? 'selected' : '' }}>Medium</option>
                    <option value="low" {{ request('priority') === 'low' ? 'selected' : '' }}>Low</option>
                </select>
            </div>
            <div class="col-md-3">
                <select name="assigned_to" class="form-control">
                    <option value="">All Assignees</option>
                    @foreach($users as $user)
                    <option value="{{ $user->id }}" {{ request('assigned_to') == $user->id ? 'selected' : '' }}>
                        {{ $user->name }}
                    </option>
                    @endforeach
                </select>
            </div>
            <div class="col-md-3">
                <div class="input-group">
                    <input type="text" name="search" class="form-control" placeholder="Search tasks..." value="{{ request('search') }}">
                    <div class="input-group-append">
                        <button class="btn btn-primary" type="submit">
                            <i class="fas fa-search"></i>
                        </button>
                    </div>
                </div>
            </div>
        </form>
        
        @if(request()->hasAny(['status', 'priority', 'assigned_to', 'search']))
        <div class="mt-3">
            <a href="{{ route('tasks.index') }}" class="btn btn-outline-secondary btn-sm">
                <i class="fas fa-times"></i> Clear Filters
            </a>
        </div>
        @endif
    </div>
</div>

<!-- Export Buttons -->
<div class="mb-3">
    <div class="btn-group" role="group">
        <a href="{{ route('tasks.export.pdf', request()->query()) }}" class="btn btn-outline-danger btn-sm">
            <i class="fas fa-file-pdf"></i> Export PDF
        </a>
        <a href="{{ route('tasks.export.excel', request()->query()) }}" class="btn btn-outline-success btn-sm">
            <i class="fas fa-file-excel"></i> Export Excel
        </a>
    </div>
</div>

<!-- Tasks Table -->
<div class="card shadow mb-4">
    <div class="card-header py-3">
        <h6 class="m-0 font-weight-bold text-primary">Tasks List ({{ $tasks->total() }} total)</h6>
    </div>
    <div class="card-body">
        <div class="table-responsive">
            <table class="table table-bordered" id="dataTable" width="100%" cellspacing="0">
                <thead>
                    <tr>
                        <th>Title</th>
                        <th>Assignee</th>
                        <th>Priority</th>
                        <th>Status</th>
                        <th>Due Date</th>
                        <th>Created</th>
                        <th>Actions</th>
                    </tr>
                </thead>
                <tbody>
                    @forelse($tasks as $task)
                    <tr class="{{ $task->isOverdue() ? 'table-warning' : '' }}">
                        <td>
                            <div class="font-weight-bold">{{ $task->title }}</div>
                            <small class="text-muted">{{ Str::limit($task->description, 50) }}</small>
                        </td>
                        <td>
                            <div class="d-flex align-items-center">
                                <img class="img-profile rounded-circle mr-2" src="{{ $task->assignee->avatar_url }}" style="width: 30px; height: 30px;">
                                <div>
                                    <div class="font-weight-bold">{{ $task->assignee->name }}</div>
                                    <small class="text-muted">{{ $task->assignee->department }}</small>
                                </div>
                            </div>
                        </td>
                        <td>
                            <span class="badge badge-{{ $task->priority_color }}">
                                {{ $task->priority_label }}
                            </span>
                        </td>
                        <td>
                            <span class="badge badge-{{ $task->status_color }}" id="status-{{ $task->id }}">
                                {{ $task->status_label }}
                            </span>
                        </td>
                        <td>
                            <div>{{ $task->due_date->format('M d, Y') }}</div>
                            @if($task->isOverdue())
                            <small class="text-danger">
                                <i class="fas fa-exclamation-triangle"></i> Overdue
                            </small>
                            @endif
                        </td>
                        <td>
                            <div>{{ $task->created_at->format('M d, Y') }}</div>
                            <small class="text-muted">by {{ $task->creator->name }}</small>
                        </td>
                        <td>
                            <div class="btn-group" role="group">
                                <a href="{{ route('tasks.show', $task) }}" class="btn btn-info btn-sm" title="View">
                                    <i class="fas fa-eye"></i>
                                </a>
                                @can('update', $task)
                                <a href="{{ route('tasks.edit', $task) }}" class="btn btn-warning btn-sm" title="Edit">
                                    <i class="fas fa-edit"></i>
                                </a>
                                @endcan
                                @if($task->assigned_to === auth()->id())
                                <button class="btn btn-success btn-sm update-status" data-task-id="{{ $task->id }}" title="Update Status">
                                    <i class="fas fa-check"></i>
                                </button>
                                @endif
                            </div>
                        </td>
                    </tr>
                    @empty
                    <tr>
                        <td colspan="7" class="text-center py-4">
                            <div class="text-muted">
                                <i class="fas fa-inbox fa-3x mb-3"></i>
                                <p>No tasks found.</p>
                                @can('create-task')
                                <a href="{{ route('tasks.create') }}" class="btn btn-primary">Create First Task</a>
                                @endcan
                            </div>
                        </td>
                    </tr>
                    @endforelse
                </tbody>
            </table>
        </div>
        
        <!-- Pagination -->
        <div class="d-flex justify-content-between align-items-center mt-3">
            <div>
                Showing {{ $tasks->firstItem() ?? 0 }} to {{ $tasks->lastItem() ?? 0 }} of {{ $tasks->total() }} results
            </div>
            {{ $tasks->appends(request()->query())->links() }}
        </div>
    </div>
</div>

<!-- Status Update Modal -->
<div class="modal fade" id="statusModal" tabindex="-1">
    <div class="modal-dialog">
        <div class="modal-content">
            <div class="modal-header">
                <h5 class="modal-title">Update Task Status</h5>
                <button type="button" class="close" data-dismiss="modal">
                    <span>&times;</span>
                </button>
            </div>
            <form id="statusForm">
                @csrf
                <div class="modal-body">
                    <div class="form-group">
                        <label for="status">New Status</label>
                        <select name="status" id="status" class="form-control" required>
                            <option value="todo">To-Do</option>
                            <option value="in_progress">In Progress</option>
                            <option value="complete">Complete</option>
                        </select>
                    </div>
                </div>
                <div class="modal-footer">
                    <button type="button" class="btn btn-secondary" data-dismiss="modal">Cancel</button>
                    <button type="submit" class="btn btn-primary">Update Status</button>
                </div>
            </form>
        </div>
    </div>
</div>
@endsection

@push('scripts')
<script>
$(document).ready(function() {
    let currentTaskId = null;
    
    // Handle status update button clicks
    $('.update-status').on('click', function() {
        currentTaskId = $(this).data('task-id');
        $('#statusModal').modal('show');
    });
    
    // Handle status form submission
    $('#statusForm').on('submit', function(e) {
        e.preventDefault();
        
        if (!currentTaskId) return;
        
        const status = $('#status').val();
        const submitBtn = $(this).find('button[type="submit"]');
        const originalText = submitBtn.html();
        
        // Show loading state
        submitBtn.html('<span class="spinner-border spinner-border-sm mr-2"></span>Updating...');
        submitBtn.prop('disabled', true);
        
        $.ajax({
            url: `/tasks/${currentTaskId}/status`,
            method: 'PUT',
            data: {
                _token: $('meta[name="csrf-token"]').attr('content'),
                status: status
            },
            success: function(response) {
                if (response.success) {
                    // Update status badge
                    const statusBadge = $(`#status-${currentTaskId}`);
                    statusBadge.removeClass().addClass(`badge badge-${response.status_color}`);
                    statusBadge.text(response.status_label);
                    
                    $('#statusModal').modal('hide');
                    
                    // Show success message
                    showAlert('success', response.message);
                } else {
                    showAlert('error', response.message);
                }
            },
            error: function(xhr) {
                showAlert('error', 'An error occurred while updating the status.');
            },
            complete: function() {
                // Restore button state
                submitBtn.html(originalText);
                submitBtn.prop('disabled', false);
            }
        });
    });
});

function showAlert(type, message) {
    const alertClass = type === 'error' ? 'alert-danger' : 'alert-' + type;
    const alertHtml = `<div class="alert ${alertClass} alert-dismissible fade show" role="alert">
                        ${message}
                        <button type="button" class="close" data-dismiss="alert">
                            <span>&times;</span>
                        </button>
                       </div>`;
    
    $('main .container-fluid').prepend(alertHtml);
    
    // Auto-hide after 5 seconds
    setTimeout(function() {
        $('.alert').first().fadeOut('slow');
    }, 5000);
}
</script>
@endpush
```

#### Task Create Form (tasks/create.blade.php):
```html
@extends('layouts.app')

@section('title', 'Create New Task')

@section('content')
<div class="d-sm-flex align-items-center justify-content-between mb-4">
    <h1 class="h3 mb-0 text-gray-800">Create New Task</h1>
    <a href="{{ route('tasks.index') }}" class="d-none d-sm-inline-block btn btn-sm btn-secondary shadow-sm">
        <i class="fas fa-arrow-left fa-sm text-white-50"></i> Back to Tasks
    </a>
</div>

<div class="row">
    <div class="col-lg-8">
        <div class="card shadow mb-4">
            <div class="card-header py-3">
                <h6 class="m-0 font-weight-bold text-primary">Task Information</h6>
            </div>
            <div class="card-body">
                <form action="{{ route('tasks.store') }}" method="POST" enctype="multipart/form-data">
                    @csrf
                    
                    <div class="form-group">
                        <label for="title">Task Title <span class="text-danger">*</span></label>
                        <input type="text" name="title" id="title" class="form-control @error('title') is-invalid @enderror" 
                               value="{{ old('title') }}" required maxlength="255">
                        @error('title')
                        <div class="invalid-feedback">{{ $message }}</div>
                        @enderror
                    </div>
                    
                    <div class="form-group">
                        <label for="description">Description <span class="text-danger">*</span></label>
                        <textarea name="description" id="description" rows="4" 
                                  class="form-control @error('description') is-invalid @enderror" required>{{ old('description') }}</textarea>
                        @error('description')
                        <div class="invalid-feedback">{{ $message }}</div>
                        @enderror
                    </div>
                    
                    <div class="row">
                        <div class="col-md-6">
                            <div class="form-group">
                                <label for="assigned_to">Assign To <span class="text-danger">*</span></label>
                                <select name="assigned_to" id="assigned_to" class="form-control @error('assigned_to') is-invalid @enderror" required>
                                    <option value="">Select User</option>
                                    @foreach($users as $user)
                                    <option value="{{ $user->id }}" {{ old('assigned_to') == $user->id ? 'selected' : '' }}>
                                        {{ $user->name }} ({{ $user->department }})
                                    </option>
                                    @endforeach
                                </select>
                                @error('assigned_to')
                                <div class="invalid-feedback">{{ $message }}</div>
                                @enderror
                            </div>
                        </div>
                        <div class="col-md-6">
                            <div class="form-group">
                                <label for="priority">Priority <span class="text-danger">*</span></label>
                                <select name="priority" id="priority" class="form-control @error('priority') is-invalid @enderror" required>
                                    <option value="">Select Priority</option>
                                    <option value="low" {{ old('priority') === 'low' ? 'selected' : '' }}>Low</option>
                                    <option value="medium" {{ old('priority') === 'medium' ? 'selected' : '' }}>Medium</option>
                                    <option value="high" {{ old('priority') === 'high' ? 'selected' : '' }}>High</option>
                                    <option value="urgent" {{ old('priority') === 'urgent' ? 'selected' : '' }}>Urgent</option>
                                </select>
                                @error('priority')
                                <div class="invalid-feedback">{{ $message }}</div>
                                @enderror
                            </div>
                        </div>
                    </div>
                    
                    <div class="row">
                        <div class="col-md-6">
                            <div class="form-group">
                                <label for="due_date">Due Date <span class="text-danger">*</span></label>
                                <input type="datetime-local" name="due_date" id="due_date" 
                                       class="form-control @error('due_date') is-invalid @enderror" 
                                       value="{{ old('due_date') }}" required min="{{ now()->format('Y-m-d\TH:i') }}">
                                @error('due_date')
                                <div class="invalid-feedback">{{ $message }}</div>
                                @enderror
                            </div>
                        </div>
                        <div class="col-md-6">
                            <div class="form-group">
                                <label for="estimated_hours">Estimated Hours</label>
                                <input type="number" name="estimated_hours" id="estimated_hours" 
                                       class="form-control @error('estimated_hours') is-invalid @enderror" 
                                       value="{{ old('estimated_hours') }}" min="1" max="200">
                                @error('estimated_hours')
                                <div class="invalid-feedback">{{ $message }}</div>
                                @enderror
                                <small class="form-text text-muted">Expected completion time in hours</small>
                            </div>
                        </div>
                    </div>
                    
                    <div class="form-group">
                        <label for="attachments">Attachments</label>
                        <input type="file" name="attachments[]" id="attachments" 
                               class="form-control-file @error('attachments.*') is-invalid @enderror" 
                               multiple accept=".pdf,.doc,.docx,.xls,.xlsx,.jpg,.jpeg,.png,.zip">
                        @error('attachments.*')
                        <div class="invalid-feedback">{{ $message }}</div>
                        @enderror
                        <small class="form-text text-muted">
                            You can upload multiple files. Max 10MB per file. 
                            Allowed: PDF, DOC, DOCX, XLS, XLSX, JPG, JPEG, PNG, ZIP
                        </small>
                    </div>
                    
                    <div class="form-group">
                        <label for="notes">Additional Notes</label>
                        <textarea name="notes" id="notes" rows="3" 
                                  class="form-control @error('notes') is-invalid @enderror" 
                                  maxlength="1000">{{ old('notes') }}</textarea>
                        @error('notes')
                        <div class="invalid-feedback">{{ $message }}</div>
                        @enderror
                        <small class="form-text text-muted">Any additional instructions or notes for the assignee</small>
                    </div>
                    
                    <div class="form-group mb-0">
                        <button type="submit" class="btn btn-primary">
                            <i class="fas fa-save"></i> Create Task
                        </button>
                        <a href="{{ route('tasks.index') }}" class="btn btn-secondary ml-2">
                            <i class="fas fa-times"></i> Cancel
                        </a>
                    </div>
                </form>
            </div>
        </div>
    </div>
    
    <div class="col-lg-4">
        <div class="card shadow mb-4">
            <div class="card-header py-3">
                <h6 class="m-0 font-weight-bold text-primary">Tips</h6>
            </div>
            <div class="card-body">
                <div class="alert alert-info">
                    <h6><i class="fas fa-lightbulb"></i> Creating Effective Tasks</h6>
                    <ul class="mb-0 small">
                        <li>Write clear, specific titles</li>
                        <li>Provide detailed descriptions</li>
                        <li>Set realistic due dates</li>
                        <li>Choose appropriate priority levels</li>
                        <li>Include all necessary attachments</li>
                    </ul>
                </div>
                
                <div class="mt-3">
                    <h6>Priority Guidelines:</h6>
                    <ul class="small mb-0">
                        <li><span class="badge badge-dark">Urgent</span> - Critical, immediate attention</li>
                        <li><span class="badge badge-danger">High</span> - Important, within 1-2 days</li>
                        <li><span class="badge badge-warning">Medium</span> - Normal priority</li>
                        <li><span class="badge badge-info">Low</span> - Can be delayed if needed</li>
                    </ul>
                </div>
            </div>
        </div>
    </div>
</div>
@endsection

@push('scripts')
<script>
$(document).ready(function() {
    // File preview functionality
    $('#attachments').on('change', function() {
        const files = this.files;
        let fileList = '';
        
        for (let i = 0; i < files.length; i++) {
            const file = files[i];
            const size = (file.size / 1024 / 1024).toFixed(2);
            fileList += `<div class="small text-muted">
                           <i class="fas fa-file"></i> ${file.name} (${size} MB)
                         </div>`;
        }
        
        if (fileList) {
            $('#attachments').after(`<div class="mt-2" id="file-preview">${fileList}</div>`);
        } else {
            $('#file-preview').remove();
        }
    });
    
    // Form validation
    $('form').on('submit', function(e) {
        const submitBtn = $(this).find('button[type="submit"]');
        const originalText = submitBtn.html();
        
        // Show loading state
        submitBtn.html('<span class="spinner-border spinner-border-sm mr-2"></span>Creating...');
        submitBtn.prop('disabled', true);
        
        // Allow form to submit
        return true;
    });
});
</script>
@endpush
```

## Task Export Functionality

### 6.4 Task Export Classes

#### Tasks Export for Excel:
```php
<?php
// app/Exports/TasksExport.php

namespace App\Exports;

use App\Models\Task;
use Maatwebsite\Excel\Concerns\FromCollection;
use Maatwebsite\Excel\Concerns\WithHeadings;
use Maatwebsite\Excel\Concerns\WithMapping;
use Maatwebsite\Excel\Concerns\WithStyles;
use PhpOffice\PhpSpreadsheet\Worksheet\Worksheet;

class TasksExport implements FromCollection, WithHeadings, WithMapping, WithStyles
{
    protected $tasks;

    public function __construct($tasks)
    {
        $this->tasks = $tasks;
    }

    public function collection()
    {
        return $this->tasks;
    }

    public function headings(): array
    {
        return [
            'ID',
            'Title',
            'Description',
            'Assignee',
            'Created By',
            'Priority',
            'Status',
            'Due Date',
            'Created Date',
            'Completed Date',
            'Duration (Hours)'
        ];
    }

    public function map($task): array
    {
        return [
            $task->id,
            $task->title,
            strip_tags($task->description),
            $task->assignee->name,
            $task->creator->name,
            ucfirst($task->priority),
            ucfirst(str_replace('_', ' ', $task->status)),
            $task->due_date ? $task->due_date->format('Y-m-d H:i') : '',
            $task->created_at->format('Y-m-d H:i'),
            $task->completed_at ? $task->completed_at->format('Y-m-d H:i') : '',
            $task->duration ?? ''
        ];
    }

    public function styles(Worksheet $sheet)
    {
        return [
            1 => ['font' => ['bold' => true]],
        ];
    }
}
```

#### Task PDF Template:
```html
<!-- resources/views/tasks/pdf/report.blade.php -->
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <title>Tasks Report</title>
    <style>
        body { font-family: Arial, sans-serif; font-size: 12px; }
        .header { text-align: center; margin-bottom: 30px; }
        .table { width: 100%; border-collapse: collapse; }
        .table th, .table td { border: 1px solid #ddd; padding: 8px; text-align: left; }
        .table th { background-color: #f2f2f2; font-weight: bold; }
        .status-complete { color: #28a745; }
        .status-in-progress { color: #ffc107; }
        .status-todo { color: #6c757d; }
        .priority-urgent { color: #dc3545; font-weight: bold; }
        .priority-high { color: #fd7e14; }
        .priority-medium { color: #ffc107; }
        .priority-low { color: #17a2b8; }
    </style>
</head>
<body>
    <div class="header">
        <h1>E-Task System</h1>
        <h2>Tasks Report</h2>
        <p>Generated on {{ now()->format('F d, Y H:i:s') }}</p>
        <p>Total Tasks: {{ $tasks->count() }}</p>
    </div>

    <table class="table">
        <thead>
            <tr>
                <th>ID</th>
                <th>Title</th>
                <th>Assignee</th>
                <th>Priority</th>
                <th>Status</th>
                <th>Due Date</th>
                <th>Created</th>
            </tr>
        </thead>
        <tbody>
            @foreach($tasks as $task)
            <tr>
                <td>{{ $task->id }}</td>
                <td>{{ $task->title }}</td>
                <td>{{ $task->assignee->name }}</td>
                <td class="priority-{{ $task->priority }}">{{ ucfirst($task->priority) }}</td>
                <td class="status-{{ str_replace('_', '-', $task->status) }}">
                    {{ ucfirst(str_replace('_', ' ', $task->status)) }}
                </td>
                <td>{{ $task->due_date->format('M d, Y') }}</td>
                <td>{{ $task->created_at->format('M d, Y') }}</td>
            </tr>
            @endforeach
        </tbody>
    </table>

    <div style="margin-top: 30px; font-size: 10px; color: #666;">
        <p>This report was generated automatically by E-Task System.</p>
    </div>
</body>
</html>
```

## Checklist Completion

### Task CRUD Operations:
- [ ] Task creation by Admin
- [ ] Task listing with filters
- [ ] Task detail view
- [ ] Task editing capability
- [ ] Task status updates
- [ ] File attachments support

### Task Features:
- [ ] Priority levels (Low, Medium, High, Urgent)
- [ ] Status tracking (To-Do, In Progress, Complete)
- [ ] Due date management
- [ ] Evidence upload system
- [ ] Task comments system
- [ ] Performance calculation

### My Tasks Interface:
- [ ] Personal task dashboard
- [ ] Status update functionality
- [ ] Evidence submission
- [ ] Task filters for personal view

### Reporting System:
- [ ] PDF export functionality
- [ ] Excel export capability
- [ ] Filtered export options
- [ ] Task statistics

### Notifications:
- [ ] Task assignment notifications
- [ ] Task completion notifications
- [ ] Overdue task alerts
- [ ] Status change notifications

## Next Phase
Setelah Fase 6 selesai, lanjut ke **Fase 7: Personal Utilities**

## Notes
- Test file upload dan download functionality
- Implement file size limits dan type validation
- Add task history/audit trail
- Optimize query performance untuk large datasets
- Test notification system thoroughly
