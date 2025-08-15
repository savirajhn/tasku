# FASE 7: Personal Utilities

**Estimasi: 3-4 hari**  
**Status: Pending**

## Tujuan
Mengimplementasikan fitur Personal Utilities yang terdiri dari Personal To-Do List, Leave Request System, dan Leave Calendar untuk mendukung kebutuhan administratif pegawai.

## Personal Utilities Features

### 7.1 Personal To-Do List

#### Personal Todo Controller:
```php
<?php
// app/Http/Controllers/PersonalTodoController.php

namespace App\Http\Controllers;

use App\Models\PersonalTodo;
use App\Http\Requests\PersonalTodoRequest;
use Illuminate\Http\Request;

class PersonalTodoController extends Controller
{
    public function index(Request $request)
    {
        $query = auth()->user()->personalTodos();
        
        // Apply filters
        if ($request->filled('status')) {
            if ($request->status === 'completed') {
                $query->completed();
            } else {
                $query->pending();
            }
        }
        
        if ($request->filled('priority')) {
            $query->where('priority', $request->priority);
        }
        
        $todos = $query->orderBy('is_completed')
                      ->orderByRaw("FIELD(priority, 'high', 'medium', 'low')")
                      ->orderBy('created_at', 'desc')
                      ->paginate(15);
        
        $stats = [
            'total' => auth()->user()->personalTodos()->count(),
            'completed' => auth()->user()->personalTodos()->completed()->count(),
            'pending' => auth()->user()->personalTodos()->pending()->count(),
            'overdue' => auth()->user()->personalTodos()->overdue()->count(),
        ];
        
        return view('personal-todos.index', compact('todos', 'stats'));
    }

    public function store(PersonalTodoRequest $request)
    {
        $todo = auth()->user()->personalTodos()->create($request->validated());
        
        return response()->json([
            'success' => true,
            'message' => 'Personal to-do created successfully.',
            'todo' => $todo
        ]);
    }

    public function update(PersonalTodoRequest $request, PersonalTodo $personalTodo)
    {
        $this->authorize('update', $personalTodo);
        
        $personalTodo->update($request->validated());
        
        return response()->json([
            'success' => true,
            'message' => 'Personal to-do updated successfully.',
            'todo' => $personalTodo
        ]);
    }

    public function destroy(PersonalTodo $personalTodo)
    {
        $this->authorize('delete', $personalTodo);
        
        $personalTodo->delete();
        
        return response()->json([
            'success' => true,
            'message' => 'Personal to-do deleted successfully.'
        ]);
    }

    public function toggleComplete(PersonalTodo $personalTodo)
    {
        $this->authorize('update', $personalTodo);
        
        if ($personalTodo->is_completed) {
            $personalTodo->markAsPending();
        } else {
            $personalTodo->markAsCompleted();
        }
        
        return response()->json([
            'success' => true,
            'message' => 'Status updated successfully.',
            'is_completed' => $personalTodo->is_completed,
            'completed_at' => $personalTodo->completed_at?->format('M d, Y H:i')
        ]);
    }
}
```

#### Personal Todo Request:
```php
<?php
// app/Http/Requests/PersonalTodoRequest.php

namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;

class PersonalTodoRequest extends FormRequest
{
    public function authorize()
    {
        return true;
    }

    public function rules()
    {
        return [
            'title' => 'required|string|max:255',
            'description' => 'nullable|string|max:1000',
            'priority' => 'required|in:low,medium,high',
            'due_date' => 'nullable|date|after_or_equal:today'
        ];
    }

    public function messages()
    {
        return [
            'title.required' => 'To-do title is required.',
            'title.max' => 'Title cannot exceed 255 characters.',
            'priority.required' => 'Please select a priority level.',
            'due_date.after_or_equal' => 'Due date must be today or in the future.'
        ];
    }
}
```

#### Personal Todo View:
```html
<!-- resources/views/personal-todos/index.blade.php -->
@extends('layouts.app')

@section('title', 'Personal To-Do List')

@section('content')
<div class="d-sm-flex align-items-center justify-content-between mb-4">
    <h1 class="h3 mb-0 text-gray-800">Personal To-Do List</h1>
    <button class="d-none d-sm-inline-block btn btn-sm btn-primary shadow-sm" data-toggle="modal" data-target="#todoModal">
        <i class="fas fa-plus fa-sm text-white-50"></i> Add New To-Do
    </button>
</div>

<!-- Statistics Cards -->
<div class="row mb-4">
    <div class="col-xl-3 col-md-6 mb-4">
        <div class="card border-left-primary shadow h-100 py-2">
            <div class="card-body">
                <div class="row no-gutters align-items-center">
                    <div class="col mr-2">
                        <div class="text-xs font-weight-bold text-primary text-uppercase mb-1">Total</div>
                        <div class="h5 mb-0 font-weight-bold text-gray-800">{{ $stats['total'] }}</div>
                    </div>
                    <div class="col-auto">
                        <i class="fas fa-list fa-2x text-gray-300"></i>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <div class="col-xl-3 col-md-6 mb-4">
        <div class="card border-left-warning shadow h-100 py-2">
            <div class="card-body">
                <div class="row no-gutters align-items-center">
                    <div class="col mr-2">
                        <div class="text-xs font-weight-bold text-warning text-uppercase mb-1">Pending</div>
                        <div class="h5 mb-0 font-weight-bold text-gray-800">{{ $stats['pending'] }}</div>
                    </div>
                    <div class="col-auto">
                        <i class="fas fa-clock fa-2x text-gray-300"></i>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <div class="col-xl-3 col-md-6 mb-4">
        <div class="card border-left-success shadow h-100 py-2">
            <div class="card-body">
                <div class="row no-gutters align-items-center">
                    <div class="col mr-2">
                        <div class="text-xs font-weight-bold text-success text-uppercase mb-1">Completed</div>
                        <div class="h5 mb-0 font-weight-bold text-gray-800">{{ $stats['completed'] }}</div>
                    </div>
                    <div class="col-auto">
                        <i class="fas fa-check-circle fa-2x text-gray-300"></i>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <div class="col-xl-3 col-md-6 mb-4">
        <div class="card border-left-danger shadow h-100 py-2">
            <div class="card-body">
                <div class="row no-gutters align-items-center">
                    <div class="col mr-2">
                        <div class="text-xs font-weight-bold text-danger text-uppercase mb-1">Overdue</div>
                        <div class="h5 mb-0 font-weight-bold text-gray-800">{{ $stats['overdue'] }}</div>
                    </div>
                    <div class="col-auto">
                        <i class="fas fa-exclamation-triangle fa-2x text-gray-300"></i>
                    </div>
                </div>
            </div>
        </div>
    </div>
</div>

<!-- Filters -->
<div class="card shadow mb-4">
    <div class="card-header py-3">
        <h6 class="m-0 font-weight-bold text-primary">Filters</h6>
    </div>
    <div class="card-body">
        <form method="GET" class="row">
            <div class="col-md-4">
                <select name="status" class="form-control">
                    <option value="">All Status</option>
                    <option value="pending" {{ request('status') === 'pending' ? 'selected' : '' }}>Pending</option>
                    <option value="completed" {{ request('status') === 'completed' ? 'selected' : '' }}>Completed</option>
                </select>
            </div>
            <div class="col-md-4">
                <select name="priority" class="form-control">
                    <option value="">All Priority</option>
                    <option value="high" {{ request('priority') === 'high' ? 'selected' : '' }}>High</option>
                    <option value="medium" {{ request('priority') === 'medium' ? 'selected' : '' }}>Medium</option>
                    <option value="low" {{ request('priority') === 'low' ? 'selected' : '' }}>Low</option>
                </select>
            </div>
            <div class="col-md-4">
                <button class="btn btn-primary" type="submit">Filter</button>
                <a href="{{ route('personal-todos.index') }}" class="btn btn-outline-secondary ml-2">Clear</a>
            </div>
        </form>
    </div>
</div>

<!-- To-Do List -->
<div class="card shadow mb-4">
    <div class="card-header py-3">
        <h6 class="m-0 font-weight-bold text-primary">Your Personal To-Do Items</h6>
    </div>
    <div class="card-body">
        @forelse($todos as $todo)
        <div class="todo-item {{ $todo->is_completed ? 'completed' : '' }} {{ $todo->isOverdue() ? 'overdue' : '' }}" data-todo-id="{{ $todo->id }}">
            <div class="d-flex align-items-start">
                <div class="custom-control custom-checkbox mr-3">
                    <input type="checkbox" class="custom-control-input todo-checkbox" 
                           id="todo-{{ $todo->id }}" {{ $todo->is_completed ? 'checked' : '' }}>
                    <label class="custom-control-label" for="todo-{{ $todo->id }}"></label>
                </div>
                <div class="flex-grow-1">
                    <div class="d-flex justify-content-between align-items-start">
                        <div>
                            <h6 class="todo-title {{ $todo->is_completed ? 'text-muted text-decoration-line-through' : '' }}">
                                {{ $todo->title }}
                            </h6>
                            @if($todo->description)
                            <p class="todo-description text-muted small mb-1">{{ $todo->description }}</p>
                            @endif
                            <div class="todo-meta">
                                <span class="badge badge-{{ $todo->priority === 'high' ? 'danger' : ($todo->priority === 'medium' ? 'warning' : 'info') }}">
                                    {{ ucfirst($todo->priority) }}
                                </span>
                                @if($todo->due_date)
                                <span class="text-muted small ml-2">
                                    <i class="fas fa-calendar"></i> Due: {{ $todo->due_date->format('M d, Y') }}
                                </span>
                                @endif
                                @if($todo->is_completed)
                                <span class="text-success small ml-2">
                                    <i class="fas fa-check"></i> Completed {{ $todo->completed_at->format('M d, Y H:i') }}
                                </span>
                                @endif
                            </div>
                        </div>
                        <div class="todo-actions">
                            <button class="btn btn-outline-primary btn-sm edit-todo" data-todo-id="{{ $todo->id }}" title="Edit">
                                <i class="fas fa-edit"></i>
                            </button>
                            <button class="btn btn-outline-danger btn-sm delete-todo" data-todo-id="{{ $todo->id }}" title="Delete">
                                <i class="fas fa-trash"></i>
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </div>
        <hr>
        @empty
        <div class="text-center py-4">
            <div class="text-muted">
                <i class="fas fa-inbox fa-3x mb-3"></i>
                <p>You don't have any personal to-do items yet.</p>
                <button class="btn btn-primary" data-toggle="modal" data-target="#todoModal">
                    Create Your First To-Do
                </button>
            </div>
        </div>
        @endforelse
        
        @if($todos->hasPages())
        <div class="d-flex justify-content-center mt-4">
            {{ $todos->appends(request()->query())->links() }}
        </div>
        @endif
    </div>
</div>

<!-- Add/Edit Todo Modal -->
<div class="modal fade" id="todoModal" tabindex="-1">
    <div class="modal-dialog">
        <div class="modal-content">
            <div class="modal-header">
                <h5 class="modal-title" id="todoModalTitle">Add New To-Do</h5>
                <button type="button" class="close" data-dismiss="modal">
                    <span>&times;</span>
                </button>
            </div>
            <form id="todoForm">
                @csrf
                <div class="modal-body">
                    <input type="hidden" id="todoId" value="">
                    
                    <div class="form-group">
                        <label for="title">Title <span class="text-danger">*</span></label>
                        <input type="text" name="title" id="title" class="form-control" required maxlength="255">
                    </div>
                    
                    <div class="form-group">
                        <label for="description">Description</label>
                        <textarea name="description" id="description" rows="3" class="form-control" maxlength="1000"></textarea>
                    </div>
                    
                    <div class="row">
                        <div class="col-md-6">
                            <div class="form-group">
                                <label for="priority">Priority <span class="text-danger">*</span></label>
                                <select name="priority" id="priority" class="form-control" required>
                                    <option value="">Select Priority</option>
                                    <option value="low">Low</option>
                                    <option value="medium">Medium</option>
                                    <option value="high">High</option>
                                </select>
                            </div>
                        </div>
                        <div class="col-md-6">
                            <div class="form-group">
                                <label for="due_date">Due Date</label>
                                <input type="date" name="due_date" id="due_date" class="form-control" min="{{ now()->format('Y-m-d') }}">
                            </div>
                        </div>
                    </div>
                </div>
                <div class="modal-footer">
                    <button type="button" class="btn btn-secondary" data-dismiss="modal">Cancel</button>
                    <button type="submit" class="btn btn-primary" id="todoSubmitBtn">Add To-Do</button>
                </div>
            </form>
        </div>
    </div>
</div>
@endsection

@push('styles')
<style>
.todo-item {
    padding: 15px 0;
    transition: all 0.3s ease;
}

.todo-item.completed {
    opacity: 0.7;
}

.todo-item.overdue {
    border-left: 3px solid #dc3545;
    padding-left: 12px;
    background-color: #fff5f5;
}

.todo-title {
    margin-bottom: 5px;
    font-weight: 500;
}

.todo-description {
    line-height: 1.4;
}

.todo-meta {
    margin-top: 8px;
}

.todo-actions {
    opacity: 0;
    transition: opacity 0.3s ease;
}

.todo-item:hover .todo-actions {
    opacity: 1;
}

.custom-control-label::before {
    top: 0.25rem;
}

.custom-control-label::after {
    top: 0.25rem;
}
</style>
@endpush

@push('scripts')
<script>
$(document).ready(function() {
    let isEditing = false;
    let currentTodoId = null;
    
    // Handle checkbox changes
    $('.todo-checkbox').on('change', function() {
        const todoId = $(this).closest('.todo-item').data('todo-id');
        const isChecked = $(this).is(':checked');
        
        $.ajax({
            url: `/personal-todos/${todoId}/toggle`,
            method: 'PUT',
            data: {
                _token: $('meta[name="csrf-token"]').attr('content')
            },
            success: function(response) {
                if (response.success) {
                    location.reload(); // Reload to update stats
                }
            },
            error: function() {
                // Revert checkbox state on error
                $(this).prop('checked', !isChecked);
                showAlert('error', 'Failed to update status. Please try again.');
            }
        });
    });
    
    // Handle edit button clicks
    $('.edit-todo').on('click', function() {
        const todoId = $(this).data('todo-id');
        const todoItem = $(this).closest('.todo-item');
        
        // Extract current data
        const title = todoItem.find('.todo-title').text().trim();
        const description = todoItem.find('.todo-description').text().trim();
        
        // Set form for editing
        isEditing = true;
        currentTodoId = todoId;
        $('#todoModalTitle').text('Edit To-Do');
        $('#todoSubmitBtn').text('Update To-Do');
        $('#todoId').val(todoId);
        $('#title').val(title);
        $('#description').val(description);
        
        // Show modal
        $('#todoModal').modal('show');
    });
    
    // Handle delete button clicks
    $('.delete-todo').on('click', function() {
        const todoId = $(this).data('todo-id');
        
        if (confirm('Are you sure you want to delete this to-do item?')) {
            $.ajax({
                url: `/personal-todos/${todoId}`,
                method: 'DELETE',
                data: {
                    _token: $('meta[name="csrf-token"]').attr('content')
                },
                success: function(response) {
                    if (response.success) {
                        location.reload();
                    }
                },
                error: function() {
                    showAlert('error', 'Failed to delete to-do. Please try again.');
                }
            });
        }
    });
    
    // Reset modal when hidden
    $('#todoModal').on('hidden.bs.modal', function() {
        isEditing = false;
        currentTodoId = null;
        $('#todoModalTitle').text('Add New To-Do');
        $('#todoSubmitBtn').text('Add To-Do');
        $('#todoForm')[0].reset();
        $('#todoId').val('');
    });
    
    // Handle form submission
    $('#todoForm').on('submit', function(e) {
        e.preventDefault();
        
        const formData = $(this).serialize();
        const url = isEditing ? `/personal-todos/${currentTodoId}` : '/personal-todos';
        const method = isEditing ? 'PUT' : 'POST';
        
        const submitBtn = $('#todoSubmitBtn');
        const originalText = submitBtn.text();
        
        // Show loading state
        submitBtn.html('<span class="spinner-border spinner-border-sm mr-2"></span>Saving...');
        submitBtn.prop('disabled', true);
        
        $.ajax({
            url: url,
            method: method,
            data: formData,
            success: function(response) {
                if (response.success) {
                    $('#todoModal').modal('hide');
                    location.reload();
                }
            },
            error: function(xhr) {
                const errors = xhr.responseJSON?.errors;
                if (errors) {
                    Object.keys(errors).forEach(function(key) {
                        showAlert('error', errors[key][0]);
                    });
                } else {
                    showAlert('error', 'An error occurred. Please try again.');
                }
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

### 7.2 Leave Request System

#### Leave Request Controller:
```php
<?php
// app/Http/Controllers/LeaveRequestController.php

namespace App\Http\Controllers;

use App\Models\LeaveRequest;
use App\Models\User;
use App\Http\Requests\LeaveRequestRequest;
use Illuminate\Http\Request;
use Carbon\Carbon;

class LeaveRequestController extends Controller
{
    public function index(Request $request)
    {
        $query = auth()->user()->leaveRequests()->with('approver');
        
        // Apply filters
        if ($request->filled('status')) {
            $query->where('status', $request->status);
        }
        
        if ($request->filled('type')) {
            $query->where('type', $request->type);
        }
        
        $leaveRequests = $query->orderBy('created_at', 'desc')->paginate(15);
        
        $stats = [
            'total' => auth()->user()->leaveRequests()->count(),
            'pending' => auth()->user()->leaveRequests()->pending()->count(),
            'approved' => auth()->user()->leaveRequests()->approved()->count(),
            'rejected' => auth()->user()->leaveRequests()->rejected()->count(),
        ];
        
        return view('leave-requests.index', compact('leaveRequests', 'stats'));
    }

    public function create()
    {
        return view('leave-requests.create');
    }

    public function store(LeaveRequestRequest $request)
    {
        $startDate = Carbon::parse($request->start_date);
        $endDate = Carbon::parse($request->end_date);
        $totalDays = $startDate->diffInDays($endDate) + 1;
        
        $leaveRequest = auth()->user()->leaveRequests()->create([
            'start_date' => $startDate,
            'end_date' => $endDate,
            'type' => $request->type,
            'reason' => $request->reason,
            'total_days' => $totalDays
        ]);
        
        // Handle document upload
        if ($request->hasFile('documents')) {
            $leaveRequest->addMediaFromRequest('documents')
                        ->toMediaCollection('documents');
        }
        
        // Notify all users with 'kabid' role
        $kabids = User::role('kabid')->get();
        foreach ($kabids as $kabid) {
            $kabid->notify(new LeaveRequestSubmitted($leaveRequest));
        }
        
        return redirect()->route('leave-requests.index')
                        ->with('success', 'Leave request submitted successfully.');
    }

    public function show(LeaveRequest $leaveRequest)
    {
        $this->authorize('view', $leaveRequest);
        
        return view('leave-requests.show', compact('leaveRequest'));
    }

    // For Kabid - Leave Management
    public function management(Request $request)
    {
        $this->authorize('approve-leave-request');
        
        $query = LeaveRequest::with(['user', 'approver']);
        
        // Apply filters
        if ($request->filled('status')) {
            $query->where('status', $request->status);
        }
        
        if ($request->filled('type')) {
            $query->where('type', $request->type);
        }
        
        if ($request->filled('user_id')) {
            $query->where('user_id', $request->user_id);
        }
        
        $leaveRequests = $query->orderBy('created_at', 'desc')->paginate(15);
        $users = User::active()->get();
        
        $stats = [
            'total' => LeaveRequest::count(),
            'pending' => LeaveRequest::pending()->count(),
            'approved' => LeaveRequest::approved()->count(),
            'rejected' => LeaveRequest::rejected()->count(),
        ];
        
        return view('leave-requests.management', compact('leaveRequests', 'users', 'stats'));
    }

    public function approve(Request $request, LeaveRequest $leaveRequest)
    {
        $this->authorize('approve-leave-request');
        
        $leaveRequest->approve(auth()->user());
        
        // Notify the requester
        $leaveRequest->user->notify(new LeaveRequestApproved($leaveRequest));
        
        return response()->json([
            'success' => true,
            'message' => 'Leave request approved successfully.',
            'status' => 'approved'
        ]);
    }

    public function reject(Request $request, LeaveRequest $leaveRequest)
    {
        $request->validate([
            'rejected_reason' => 'required|string|max:500'
        ]);
        
        $this->authorize('reject-leave-request');
        
        $leaveRequest->reject(auth()->user(), $request->rejected_reason);
        
        // Notify the requester
        $leaveRequest->user->notify(new LeaveRequestRejected($leaveRequest));
        
        return response()->json([
            'success' => true,
            'message' => 'Leave request rejected.',
            'status' => 'rejected'
        ]);
    }
}
```

### 7.3 Leave Calendar

#### Leave Calendar Controller:
```php
<?php
// app/Http/Controllers/LeaveCalendarController.php

namespace App\Http\Controllers;

use App\Models\LeaveRequest;
use App\Models\User;
use Illuminate\Http\Request;
use Carbon\Carbon;

class LeaveCalendarController extends Controller
{
    public function index(Request $request)
    {
        $month = $request->get('month', now()->month);
        $year = $request->get('year', now()->year);
        $status = $request->get('status');
        $userId = $request->get('user_id');
        
        $startDate = Carbon::createFromDate($year, $month, 1)->startOfMonth();
        $endDate = $startDate->copy()->endOfMonth();
        
        $query = LeaveRequest::with('user')
                           ->inDateRange($startDate, $endDate);
        
        // Apply filters
        if ($status) {
            $query->where('status', $status);
        }
        
        if ($userId) {
            $query->where('user_id', $userId);
        }
        
        $leaveRequests = $query->get();
        
        // Prepare calendar events
        $events = $leaveRequests->map(function ($leave) {
            return [
                'id' => $leave->id,
                'title' => $leave->user->name . ' - ' . ucfirst($leave->type),
                'start' => $leave->start_date->format('Y-m-d'),
                'end' => $leave->end_date->addDay()->format('Y-m-d'), // FullCalendar exclusive end
                'color' => $this->getStatusColor($leave->status),
                'extendedProps' => [
                    'user' => $leave->user->name,
                    'type' => $leave->type,
                    'status' => $leave->status,
                    'reason' => $leave->reason,
                    'total_days' => $leave->total_days
                ]
            ];
        });
        
        $users = User::active()->get();
        
        return view('leave-calendar.index', compact('events', 'users', 'month', 'year'));
    }

    private function getStatusColor($status)
    {
        return match($status) {
            'pending' => '#ffc107',   // Yellow
            'approved' => '#28a745',  // Green
            'rejected' => '#dc3545',  // Red
            default => '#6c757d'      // Gray
        };
    }

    public function api(Request $request)
    {
        $start = Carbon::parse($request->start);
        $end = Carbon::parse($request->end);
        
        $query = LeaveRequest::with('user')
                           ->where(function($q) use ($start, $end) {
                               $q->whereBetween('start_date', [$start, $end])
                                 ->orWhereBetween('end_date', [$start, $end])
                                 ->orWhere(function($q2) use ($start, $end) {
                                     $q2->where('start_date', '<=', $start)
                                        ->where('end_date', '>=', $end);
                                 });
                           });
        
        // Apply filters
        if ($request->filled('status')) {
            $query->where('status', $request->status);
        }
        
        if ($request->filled('user_id')) {
            $query->where('user_id', $request->user_id);
        }
        
        $leaveRequests = $query->get();
        
        $events = $leaveRequests->map(function ($leave) {
            return [
                'id' => $leave->id,
                'title' => $leave->user->name . ' - ' . ucfirst(str_replace('_', ' ', $leave->type)),
                'start' => $leave->start_date->format('Y-m-d'),
                'end' => $leave->end_date->addDay()->format('Y-m-d'),
                'color' => $this->getStatusColor($leave->status),
                'extendedProps' => [
                    'user' => $leave->user->name,
                    'type' => ucfirst(str_replace('_', ' ', $leave->type)),
                    'status' => ucfirst($leave->status),
                    'reason' => $leave->reason,
                    'total_days' => $leave->total_days
                ]
            ];
        });
        
        return response()->json($events);
    }
}
```

#### Leave Calendar View:
```html
<!-- resources/views/leave-calendar/index.blade.php -->
@extends('layouts.app')

@section('title', 'Leave Calendar')

@section('content')
<div class="d-sm-flex align-items-center justify-content-between mb-4">
    <h1 class="h3 mb-0 text-gray-800">Leave Calendar</h1>
    @role('staff')
    <a href="{{ route('leave-requests.create') }}" class="d-none d-sm-inline-block btn btn-sm btn-primary shadow-sm">
        <i class="fas fa-plus fa-sm text-white-50"></i> Request Leave
    </a>
    @endrole
</div>

<!-- Filters -->
<div class="card shadow mb-4">
    <div class="card-header py-3">
        <h6 class="m-0 font-weight-bold text-primary">Calendar Filters</h6>
    </div>
    <div class="card-body">
        <div class="row">
            <div class="col-md-3">
                <label for="statusFilter">Status</label>
                <select id="statusFilter" class="form-control">
                    <option value="">All Status</option>
                    <option value="pending">Pending</option>
                    <option value="approved">Approved</option>
                    <option value="rejected">Rejected</option>
                </select>
            </div>
            <div class="col-md-3">
                <label for="userFilter">Employee</label>
                <select id="userFilter" class="form-control">
                    <option value="">All Employees</option>
                    @foreach($users as $user)
                    <option value="{{ $user->id }}">{{ $user->name }}</option>
                    @endforeach
                </select>
            </div>
            <div class="col-md-3">
                <label>&nbsp;</label>
                <div>
                    <button id="applyFilters" class="btn btn-primary">Apply Filters</button>
                    <button id="clearFilters" class="btn btn-outline-secondary ml-2">Clear</button>
                </div>
            </div>
            <div class="col-md-3">
                <label>&nbsp;</label>
                <div class="text-right">
                    <div class="legend">
                        <small>
                            <span class="badge" style="background-color: #ffc107;">Pending</span>
                            <span class="badge" style="background-color: #28a745;">Approved</span>
                            <span class="badge" style="background-color: #dc3545;">Rejected</span>
                        </small>
                    </div>
                </div>
            </div>
        </div>
    </div>
</div>

<!-- Calendar -->
<div class="card shadow mb-4">
    <div class="card-header py-3">
        <h6 class="m-0 font-weight-bold text-primary">Leave Calendar</h6>
    </div>
    <div class="card-body">
        <div id="leaveCalendar"></div>
    </div>
</div>

<!-- Event Detail Modal -->
<div class="modal fade" id="eventModal" tabindex="-1">
    <div class="modal-dialog">
        <div class="modal-content">
            <div class="modal-header">
                <h5 class="modal-title">Leave Request Details</h5>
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
<style>
.fc-event {
    cursor: pointer;
}

.legend .badge {
    margin-right: 10px;
    color: white;
}

#leaveCalendar {
    height: 600px;
}
</style>
@endpush

@push('scripts')
<script src="https://cdn.jsdelivr.net/npm/fullcalendar@6.1.8/index.global.min.js"></script>
<script>
document.addEventListener('DOMContentLoaded', function() {
    const calendarEl = document.getElementById('leaveCalendar');
    
    const calendar = new FullCalendar.Calendar(calendarEl, {
        initialView: 'dayGridMonth',
        headerToolbar: {
            left: 'prev,next today',
            center: 'title',
            right: 'dayGridMonth,listMonth'
        },
        height: 'auto',
        events: function(fetchInfo, successCallback, failureCallback) {
            const statusFilter = document.getElementById('statusFilter').value;
            const userFilter = document.getElementById('userFilter').value;
            
            let url = '{{ route('leave-calendar.api') }}';
            const params = new URLSearchParams({
                start: fetchInfo.startStr,
                end: fetchInfo.endStr
            });
            
            if (statusFilter) params.append('status', statusFilter);
            if (userFilter) params.append('user_id', userFilter);
            
            fetch(`${url}?${params}`)
                .then(response => response.json())
                .then(data => successCallback(data))
                .catch(error => {
                    console.error('Error fetching events:', error);
                    failureCallback(error);
                });
        },
        eventClick: function(info) {
            const event = info.event;
            const props = event.extendedProps;
            
            const details = `
                <div class="row">
                    <div class="col-sm-4"><strong>Employee:</strong></div>
                    <div class="col-sm-8">${props.user}</div>
                </div>
                <div class="row mt-2">
                    <div class="col-sm-4"><strong>Leave Type:</strong></div>
                    <div class="col-sm-8">${props.type}</div>
                </div>
                <div class="row mt-2">
                    <div class="col-sm-4"><strong>Status:</strong></div>
                    <div class="col-sm-8">
                        <span class="badge badge-${getStatusBadgeClass(props.status.toLowerCase())}">${props.status}</span>
                    </div>
                </div>
                <div class="row mt-2">
                    <div class="col-sm-4"><strong>Duration:</strong></div>
                    <div class="col-sm-8">${props.total_days} day(s)</div>
                </div>
                <div class="row mt-2">
                    <div class="col-sm-4"><strong>Start Date:</strong></div>
                    <div class="col-sm-8">${event.startStr}</div>
                </div>
                <div class="row mt-2">
                    <div class="col-sm-4"><strong>End Date:</strong></div>
                    <div class="col-sm-8">${new Date(event.end.getTime() - 86400000).toISOString().split('T')[0]}</div>
                </div>
                ${props.reason ? `
                <div class="row mt-2">
                    <div class="col-sm-4"><strong>Reason:</strong></div>
                    <div class="col-sm-8">${props.reason}</div>
                </div>
                ` : ''}
            `;
            
            document.getElementById('eventDetails').innerHTML = details;
            $('#eventModal').modal('show');
        }
    });
    
    calendar.render();
    
    // Filter functionality
    document.getElementById('applyFilters').addEventListener('click', function() {
        calendar.refetchEvents();
    });
    
    document.getElementById('clearFilters').addEventListener('click', function() {
        document.getElementById('statusFilter').value = '';
        document.getElementById('userFilter').value = '';
        calendar.refetchEvents();
    });
    
    function getStatusBadgeClass(status) {
        switch(status) {
            case 'pending': return 'warning';
            case 'approved': return 'success';
            case 'rejected': return 'danger';
            default: return 'secondary';
        }
    }
});
</script>
@endpush
```

## Checklist Completion

### Personal To-Do List:
- [ ] CRUD operations untuk personal todos
- [ ] Priority setting (Low, Medium, High)
- [ ] Mark as completed functionality
- [ ] Due date management
- [ ] Personal dashboard integration
- [ ] Filtering and search

### Leave Request System:
- [ ] Leave request form
- [ ] Multiple leave types support
- [ ] File upload for documents
- [ ] Status tracking (Pending, Approved, Rejected)
- [ ] Approval workflow untuk Kabid
- [ ] Email notifications

### Leave Calendar:
- [ ] FullCalendar integration
- [ ] Color-coded status display
- [ ] Filter by month, status, employee
- [ ] Event details modal
- [ ] Responsive calendar view
- [ ] API endpoint untuk calendar data

### Additional Features:
- [ ] Leave request statistics
- [ ] Leave balance tracking
- [ ] Public holidays integration
- [ ] Leave history reports
- [ ] Mobile-responsive design

## Next Phase
Setelah Fase 7 selesai, lanjut ke **Fase 8: AI Performance Analysis**

## Notes
- Test leave request approval workflow thoroughly
- Implement leave balance calculation
- Add validation untuk conflicting leave dates
- Consider adding automatic approval untuk certain leave types
- Test calendar functionality across different browsers
