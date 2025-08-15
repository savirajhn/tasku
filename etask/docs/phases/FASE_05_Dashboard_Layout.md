# FASE 5: Dashboard & Main Layout

**Estimasi: 3-4 hari**  
**Status: Pending**

## Tujuan
Membuat layout utama aplikasi, dashboard untuk setiap role, dan sistem navigasi yang responsif dengan mengikuti gaya dari template yang ada.

## Layout Structure

### 5.1 Main Layout Template

#### App Layout (app.blade.php):
```html
<!DOCTYPE html>
<html lang="{{ str_replace('_', '-', app()->getLocale()) }}">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <meta name="csrf-token" content="{{ csrf_token() }}">
    
    <title>@yield('title', 'E-Task System')</title>
    
    <!-- Fonts -->
    <link rel="preconnect" href="https://fonts.bunny.net">
    <link href="https://fonts.bunny.net/css?family=figtree:400,500,600&display=swap" rel="stylesheet" />
    
    <!-- Styles -->
    <link href="{{ asset('assets/vendor/bootstrap/css/bootstrap.min.css') }}" rel="stylesheet">
    <link href="{{ asset('assets/vendor/fontawesome-free/css/all.min.css') }}" rel="stylesheet">
    <link href="{{ asset('assets/css/sb-admin-2.min.css') }}" rel="stylesheet">
    <link href="{{ asset('assets/css/custom.css') }}" rel="stylesheet">
    
    @stack('styles')
</head>
<body id="page-top">
    <!-- Page Wrapper -->
    <div id="wrapper">
        <!-- Sidebar -->
        @include('layouts.sidebar')
        
        <!-- Content Wrapper -->
        <div id="content-wrapper" class="d-flex flex-column">
            <!-- Main Content -->
            <div id="content">
                <!-- Topbar -->
                @include('layouts.topbar')
                
                <!-- Begin Page Content -->
                <div class="container-fluid">
                    @yield('content')
                </div>
            </div>
            
            <!-- Footer -->
            @include('layouts.footer')
        </div>
    </div>
    
    <!-- Scroll to Top Button-->
    <a class="scroll-to-top rounded" href="#page-top">
        <i class="fas fa-angle-up"></i>
    </a>
    
    <!-- Logout Modal-->
    @include('layouts.logout-modal')
    
    <!-- Scripts -->
    <script src="{{ asset('assets/vendor/jquery/jquery.min.js') }}"></script>
    <script src="{{ asset('assets/vendor/bootstrap/js/bootstrap.bundle.min.js') }}"></script>
    <script src="{{ asset('assets/vendor/jquery-easing/jquery.easing.min.js') }}"></script>
    <script src="{{ asset('assets/js/sb-admin-2.min.js') }}"></script>
    <script src="{{ asset('assets/js/custom.js') }}"></script>
    
    @stack('scripts')
</body>
</html>
```

### 5.2 Sidebar Navigation

#### Sidebar Component (layouts/sidebar.blade.php):
```html
<!-- Sidebar -->
<ul class="navbar-nav bg-gradient-primary sidebar sidebar-dark accordion" id="accordionSidebar">
    <!-- Sidebar - Brand -->
    <a class="sidebar-brand d-flex align-items-center justify-content-center" href="{{ route('dashboard') }}">
        <div class="sidebar-brand-icon rotate-n-15">
            <i class="fas fa-tasks"></i>
        </div>
        <div class="sidebar-brand-text mx-3">E-Task</div>
    </a>

    <!-- Divider -->
    <hr class="sidebar-divider my-0">

    <!-- Nav Item - Dashboard -->
    <li class="nav-item {{ request()->routeIs('dashboard') ? 'active' : '' }}">
        <a class="nav-link" href="{{ route('dashboard') }}">
            <i class="fas fa-fw fa-tachometer-alt"></i>
            <span>Dashboard</span>
        </a>
    </li>

    @role('admin')
    <!-- Divider -->
    <hr class="sidebar-divider">

    <!-- Heading -->
    <div class="sidebar-heading">Administration</div>

    <!-- Nav Item - User Management -->
    <li class="nav-item {{ request()->routeIs('users.*') ? 'active' : '' }}">
        <a class="nav-link" href="{{ route('users.index') }}">
            <i class="fas fa-fw fa-users"></i>
            <span>User Management</span>
        </a>
    </li>

    <!-- Nav Item - Task Management -->
    <li class="nav-item {{ request()->routeIs('tasks.admin.*') ? 'active' : '' }}">
        <a class="nav-link collapsed" href="#" data-toggle="collapse" data-target="#collapseTaskAdmin">
            <i class="fas fa-fw fa-clipboard-list"></i>
            <span>Task Management</span>
        </a>
        <div id="collapseTaskAdmin" class="collapse" data-parent="#accordionSidebar">
            <div class="bg-white py-2 collapse-inner rounded">
                <a class="collapse-item" href="{{ route('tasks.index') }}">All Tasks</a>
                <a class="collapse-item" href="{{ route('tasks.create') }}">Create Task</a>
                <a class="collapse-item" href="{{ route('tasks.reports') }}">Task Reports</a>
            </div>
        </div>
    </li>
    @endrole

    <!-- Divider -->
    <hr class="sidebar-divider">

    <!-- Heading -->
    <div class="sidebar-heading">Work Management</div>

    <!-- Nav Item - My Tasks -->
    @can('view-own-tasks')
    <li class="nav-item {{ request()->routeIs('my-tasks.*') ? 'active' : '' }}">
        <a class="nav-link" href="{{ route('my-tasks.index') }}">
            <i class="fas fa-fw fa-tasks"></i>
            <span>My Tasks</span>
        </a>
    </li>
    @endcan

    <!-- Nav Item - Personal Utilities -->
    @role('staff')
    <li class="nav-item {{ request()->routeIs('utilities.*') ? 'active' : '' }}">
        <a class="nav-link collapsed" href="#" data-toggle="collapse" data-target="#collapseUtilities">
            <i class="fas fa-fw fa-user-cog"></i>
            <span>Personal Utilities</span>
        </a>
        <div id="collapseUtilities" class="collapse" data-parent="#accordionSidebar">
            <div class="bg-white py-2 collapse-inner rounded">
                <a class="collapse-item" href="{{ route('personal-todos.index') }}">Personal To-Do</a>
                <a class="collapse-item" href="{{ route('leave-requests.index') }}">Leave Requests</a>
                <a class="collapse-item" href="{{ route('leave-calendar') }}">Leave Calendar</a>
            </div>
        </div>
    </li>
    @endrole

    <!-- Nav Item - Performance Analysis -->
    @can('view-performance')
    <li class="nav-item {{ request()->routeIs('performance.*') ? 'active' : '' }}">
        <a class="nav-link collapsed" href="#" data-toggle="collapse" data-target="#collapsePerformance">
            <i class="fas fa-fw fa-chart-line"></i>
            <span>Performance</span>
        </a>
        <div id="collapsePerformance" class="collapse" data-parent="#accordionSidebar">
            <div class="bg-white py-2 collapse-inner rounded">
                @can('view-own-performance')
                <a class="collapse-item" href="{{ route('performance.my') }}">My Performance</a>
                @endcan
                @can('view-team-performance')
                <a class="collapse-item" href="{{ route('performance.team') }}">Team Performance</a>
                @endcan
                @can('view-all-performance')
                <a class="collapse-item" href="{{ route('performance.all') }}">All Performance</a>
                @endcan
            </div>
        </div>
    </li>
    @endcan

    <!-- Nav Item - Leave Management (Kabid only) -->
    @role('kabid')
    <li class="nav-item {{ request()->routeIs('leave-management.*') ? 'active' : '' }}">
        <a class="nav-link" href="{{ route('leave-management.index') }}">
            <i class="fas fa-fw fa-calendar-check"></i>
            <span>Leave Management</span>
        </a>
    </li>
    @endrole

    <!-- Nav Item - Events & Calendar -->
    <li class="nav-item {{ request()->routeIs('events.*') ? 'active' : '' }}">
        <a class="nav-link" href="{{ route('events.index') }}">
            <i class="fas fa-fw fa-calendar-alt"></i>
            <span>Calendar & Events</span>
        </a>
    </li>

    <!-- Divider -->
    <hr class="sidebar-divider d-none d-md-block">

    <!-- Sidebar Toggler (Sidebar) -->
    <div class="text-center d-none d-md-inline">
        <button class="rounded-circle border-0" id="sidebarToggle"></button>
    </div>
</ul>
<!-- End of Sidebar -->
```

### 5.3 Top Navigation Bar

#### Topbar Component (layouts/topbar.blade.php):
```html
<!-- Topbar -->
<nav class="navbar navbar-expand navbar-light bg-white topbar mb-4 static-top shadow">
    <!-- Sidebar Toggle (Topbar) -->
    <button id="sidebarToggleTop" class="btn btn-link d-md-none rounded-circle mr-3">
        <i class="fa fa-bars"></i>
    </button>

    <!-- Topbar Search -->
    <form class="d-none d-sm-inline-block form-inline mr-auto ml-md-3 my-2 my-md-0 mw-100 navbar-search">
        <div class="input-group">
            <input type="text" class="form-control bg-light border-0 small" placeholder="Search for tasks, users..." aria-label="Search">
            <div class="input-group-append">
                <button class="btn btn-primary" type="button">
                    <i class="fas fa-search fa-sm"></i>
                </button>
            </div>
        </div>
    </form>

    <!-- Topbar Navbar -->
    <ul class="navbar-nav ml-auto">
        <!-- Nav Item - Search Dropdown (Visible Only XS) -->
        <li class="nav-item dropdown no-arrow d-sm-none">
            <a class="nav-link dropdown-toggle" href="#" id="searchDropdown" role="button" data-toggle="dropdown">
                <i class="fas fa-search fa-fw"></i>
            </a>
        </li>

        <!-- Nav Item - Alerts -->
        <li class="nav-item dropdown no-arrow mx-1">
            <a class="nav-link dropdown-toggle" href="#" id="alertsDropdown" role="button" data-toggle="dropdown">
                <i class="fas fa-bell fa-fw"></i>
                <!-- Counter - Alerts -->
                <span class="badge badge-danger badge-counter" id="alert-counter">{{ auth()->user()->unreadNotifications->count() }}</span>
            </a>
            <!-- Dropdown - Alerts -->
            <div class="dropdown-list dropdown-menu dropdown-menu-right shadow animated--grow-in">
                <h6 class="dropdown-header">Notifications</h6>
                @forelse(auth()->user()->unreadNotifications->take(5) as $notification)
                <a class="dropdown-item d-flex align-items-center" href="#">
                    <div class="mr-3">
                        <div class="icon-circle bg-primary">
                            <i class="fas fa-file-alt text-white"></i>
                        </div>
                    </div>
                    <div>
                        <div class="small text-gray-500">{{ $notification->created_at->format('M d, Y') }}</div>
                        <span class="font-weight-bold">{{ $notification->data['title'] ?? 'Notification' }}</span>
                    </div>
                </a>
                @empty
                <a class="dropdown-item text-center small text-gray-500" href="#">No new notifications</a>
                @endforelse
                <a class="dropdown-item text-center small text-gray-500" href="{{ route('notifications.index') }}">Show All Notifications</a>
            </div>
        </li>

        <!-- Nav Item - Messages (jika menggunakan chat) -->
        <li class="nav-item dropdown no-arrow mx-1">
            <a class="nav-link dropdown-toggle" href="#" id="messagesDropdown" role="button" data-toggle="dropdown">
                <i class="fas fa-envelope fa-fw"></i>
                <!-- Counter - Messages -->
                <span class="badge badge-danger badge-counter">7</span>
            </a>
        </li>

        <div class="topbar-divider d-none d-sm-block"></div>

        <!-- Nav Item - User Information -->
        <li class="nav-item dropdown no-arrow">
            <a class="nav-link dropdown-toggle" href="#" id="userDropdown" role="button" data-toggle="dropdown">
                <span class="mr-2 d-none d-lg-inline text-gray-600 small">{{ auth()->user()->name }}</span>
                <img class="img-profile rounded-circle" src="{{ auth()->user()->avatar_url }}">
            </a>
            <!-- Dropdown - User Information -->
            <div class="dropdown-menu dropdown-menu-right shadow animated--grow-in">
                <a class="dropdown-item" href="{{ route('profile.show') }}">
                    <i class="fas fa-user fa-sm fa-fw mr-2 text-gray-400"></i>
                    Profile
                </a>
                <a class="dropdown-item" href="{{ route('settings.index') }}">
                    <i class="fas fa-cogs fa-sm fa-fw mr-2 text-gray-400"></i>
                    Settings
                </a>
                <div class="dropdown-divider"></div>
                <a class="dropdown-item" href="#" data-toggle="modal" data-target="#logoutModal">
                    <i class="fas fa-sign-out-alt fa-sm fa-fw mr-2 text-gray-400"></i>
                    Logout
                </a>
            </div>
        </li>
    </ul>
</nav>
<!-- End of Topbar -->
```

## Dashboard Implementation

### 5.4 Main Dashboard Controller

```php
<?php
// app/Http/Controllers/DashboardController.php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Models\Task;
use App\Models\LeaveRequest;
use App\Models\Event;
use App\Models\User;
use App\Models\PerformanceLog;
use Carbon\Carbon;

class DashboardController extends Controller
{
    public function index()
    {
        $user = auth()->user();
        $data = [];

        // Common data for all roles
        $data['user'] = $user;
        $data['recentTasks'] = $this->getRecentTasks($user);
        $data['upcomingEvents'] = $this->getUpcomingEvents();
        $data['notifications'] = $user->unreadNotifications->take(5);

        // Role-specific data
        if ($user->hasRole('admin')) {
            $data = array_merge($data, $this->getAdminDashboardData());
        } elseif ($user->hasRole('kabid')) {
            $data = array_merge($data, $this->getKabidDashboardData($user));
        } elseif ($user->hasRole('kasubbid')) {
            $data = array_merge($data, $this->getKasubbidDashboardData($user));
        } else {
            $data = array_merge($data, $this->getStaffDashboardData($user));
        }

        return view('dashboard.index', $data);
    }

    private function getAdminDashboardData()
    {
        return [
            'totalUsers' => User::active()->count(),
            'totalTasks' => Task::count(),
            'completedTasks' => Task::where('status', 'complete')->count(),
            'pendingTasks' => Task::whereIn('status', ['todo', 'in_progress'])->count(),
            'pendingLeaveRequests' => LeaveRequest::pending()->count(),
            'taskStats' => $this->getTaskStatistics(),
            'performanceOverview' => $this->getPerformanceOverview(),
            'topPerformers' => $this->getTopPerformers()
        ];
    }

    private function getKabidDashboardData($user)
    {
        return [
            'pendingLeaveRequests' => LeaveRequest::pending()->count(),
            'teamTasks' => Task::count(),
            'completedThisMonth' => Task::where('status', 'complete')
                                       ->whereMonth('completed_at', now()->month)
                                       ->count(),
            'teamPerformance' => $this->getTeamPerformanceData(),
            'leaveRequestsToApprove' => LeaveRequest::pending()->with('user')->take(5)->get()
        ];
    }

    private function getKasubbidDashboardData($user)
    {
        return [
            'teamTasks' => Task::count(),
            'completedTasks' => Task::where('status', 'complete')->count(),
            'teamMembers' => User::where('department', $user->department)->count(),
            'teamPerformance' => $this->getTeamPerformanceData()
        ];
    }

    private function getStaffDashboardData($user)
    {
        $myTasks = Task::where('assigned_to', $user->id);
        
        return [
            'myTasks' => [
                'total' => $myTasks->count(),
                'todo' => $myTasks->where('status', 'todo')->count(),
                'in_progress' => $myTasks->where('status', 'in_progress')->count(),
                'completed' => $myTasks->where('status', 'complete')->count()
            ],
            'personalTodos' => $user->personalTodos()->pending()->count(),
            'pendingLeaveRequests' => $user->leaveRequests()->pending()->count(),
            'myPerformance' => $this->getMyPerformanceData($user),
            'overdueTasks' => Task::where('assigned_to', $user->id)->overdue()->get()
        ];
    }

    private function getRecentTasks($user)
    {
        if ($user->hasRole('admin')) {
            return Task::with(['assignee', 'creator'])
                      ->latest()
                      ->take(5)
                      ->get();
        } else {
            return Task::where('assigned_to', $user->id)
                      ->with(['assignee', 'creator'])
                      ->latest()
                      ->take(5)
                      ->get();
        }
    }

    private function getUpcomingEvents()
    {
        return Event::where('start_date', '>=', now())
                   ->orderBy('start_date')
                   ->take(5)
                   ->get();
    }

    private function getTaskStatistics()
    {
        return [
            'labels' => ['To-Do', 'In Progress', 'Complete', 'Cancelled'],
            'data' => [
                Task::where('status', 'todo')->count(),
                Task::where('status', 'in_progress')->count(),
                Task::where('status', 'complete')->count(),
                Task::where('status', 'cancelled')->count()
            ]
        ];
    }

    private function getPerformanceOverview()
    {
        return PerformanceLog::selectRaw('
            AVG(overall_rating) as average_rating,
            COUNT(*) as total_evaluations,
            AVG(quality_score) as average_quality,
            AVG(efficiency_score) as average_efficiency
        ')->first();
    }

    private function getTopPerformers()
    {
        return User::whereHas('performanceLogs')
                  ->withAvg('performanceLogs', 'overall_rating')
                  ->orderByDesc('performance_logs_avg_overall_rating')
                  ->take(5)
                  ->get();
    }

    private function getTeamPerformanceData()
    {
        // Implementation for team performance metrics
        return [];
    }

    private function getMyPerformanceData($user)
    {
        return PerformanceLog::where('user_id', $user->id)
                            ->selectRaw('
                                AVG(overall_rating) as average_rating,
                                COUNT(*) as total_tasks,
                                AVG(quality_score) as average_quality,
                                AVG(efficiency_score) as average_efficiency,
                                AVG(punctuality_score) as average_punctuality
                            ')
                            ->first();
    }
}
```

### 5.5 Dashboard Views

#### Main Dashboard View (dashboard/index.blade.php):
```html
@extends('layouts.app')

@section('title', 'Dashboard - E-Task System')

@section('content')
<!-- Page Heading -->
<div class="d-sm-flex align-items-center justify-content-between mb-4">
    <h1 class="h3 mb-0 text-gray-800">
        Dashboard
        <small class="text-muted">Welcome back, {{ auth()->user()->name }}!</small>
    </h1>
    <div class="d-none d-sm-inline-block">
        <span class="badge badge-{{ auth()->user()->isAdmin() ? 'danger' : (auth()->user()->isKabid() ? 'warning' : 'primary') }}">
            {{ ucfirst(auth()->user()->getRoleNames()->first()) }}
        </span>
    </div>
</div>

@role('admin')
    @include('dashboard.partials.admin-dashboard')
@elserole('kabid')
    @include('dashboard.partials.kabid-dashboard')
@elserole('kasubbid')
    @include('dashboard.partials.kasubbid-dashboard')
@else
    @include('dashboard.partials.staff-dashboard')
@endrole

<!-- Common Sections for All Users -->
<div class="row">
    <!-- Recent Tasks -->
    <div class="col-lg-8">
        @include('dashboard.partials.recent-tasks')
    </div>
    
    <!-- Upcoming Events -->
    <div class="col-lg-4">
        @include('dashboard.partials.upcoming-events')
    </div>
</div>
@endsection

@push('scripts')
<script src="{{ asset('assets/vendor/chart.js/Chart.min.js') }}"></script>
<script src="{{ asset('assets/js/dashboard.js') }}"></script>
@endpush
```

#### Admin Dashboard Partial:
```html
<!-- dashboard/partials/admin-dashboard.blade.php -->
<div class="row">
    <!-- Total Users Card -->
    <div class="col-xl-3 col-md-6 mb-4">
        <div class="card border-left-primary shadow h-100 py-2">
            <div class="card-body">
                <div class="row no-gutters align-items-center">
                    <div class="col mr-2">
                        <div class="text-xs font-weight-bold text-primary text-uppercase mb-1">Total Users</div>
                        <div class="h5 mb-0 font-weight-bold text-gray-800">{{ $totalUsers }}</div>
                    </div>
                    <div class="col-auto">
                        <i class="fas fa-users fa-2x text-gray-300"></i>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Total Tasks Card -->
    <div class="col-xl-3 col-md-6 mb-4">
        <div class="card border-left-success shadow h-100 py-2">
            <div class="card-body">
                <div class="row no-gutters align-items-center">
                    <div class="col mr-2">
                        <div class="text-xs font-weight-bold text-success text-uppercase mb-1">Total Tasks</div>
                        <div class="h5 mb-0 font-weight-bold text-gray-800">{{ $totalTasks }}</div>
                    </div>
                    <div class="col-auto">
                        <i class="fas fa-clipboard-list fa-2x text-gray-300"></i>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Completed Tasks Card -->
    <div class="col-xl-3 col-md-6 mb-4">
        <div class="card border-left-info shadow h-100 py-2">
            <div class="card-body">
                <div class="row no-gutters align-items-center">
                    <div class="col mr-2">
                        <div class="text-xs font-weight-bold text-info text-uppercase mb-1">Completed</div>
                        <div class="row no-gutters align-items-center">
                            <div class="col-auto">
                                <div class="h5 mb-0 mr-3 font-weight-bold text-gray-800">{{ $completedTasks }}</div>
                            </div>
                            <div class="col">
                                <div class="progress progress-sm mr-2">
                                    <div class="progress-bar bg-info" role="progressbar" 
                                         style="width: {{ $totalTasks > 0 ? ($completedTasks / $totalTasks) * 100 : 0 }}%" 
                                         aria-valuenow="{{ $completedTasks }}" aria-valuemin="0" aria-valuemax="{{ $totalTasks }}"></div>
                                </div>
                            </div>
                        </div>
                    </div>
                    <div class="col-auto">
                        <i class="fas fa-check-circle fa-2x text-gray-300"></i>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Pending Leave Requests Card -->
    <div class="col-xl-3 col-md-6 mb-4">
        <div class="card border-left-warning shadow h-100 py-2">
            <div class="card-body">
                <div class="row no-gutters align-items-center">
                    <div class="col mr-2">
                        <div class="text-xs font-weight-bold text-warning text-uppercase mb-1">Pending Leaves</div>
                        <div class="h5 mb-0 font-weight-bold text-gray-800">{{ $pendingLeaveRequests }}</div>
                    </div>
                    <div class="col-auto">
                        <i class="fas fa-calendar-check fa-2x text-gray-300"></i>
                    </div>
                </div>
            </div>
        </div>
    </div>
</div>

<div class="row">
    <!-- Task Statistics Chart -->
    <div class="col-xl-8 col-lg-7">
        <div class="card shadow mb-4">
            <div class="card-header py-3 d-flex flex-row align-items-center justify-content-between">
                <h6 class="m-0 font-weight-bold text-primary">Task Statistics</h6>
            </div>
            <div class="card-body">
                <div class="chart-area">
                    <canvas id="taskStatsChart"></canvas>
                </div>
            </div>
        </div>
    </div>

    <!-- Top Performers -->
    <div class="col-xl-4 col-lg-5">
        <div class="card shadow mb-4">
            <div class="card-header py-3 d-flex flex-row align-items-center justify-content-between">
                <h6 class="m-0 font-weight-bold text-primary">Top Performers</h6>
            </div>
            <div class="card-body">
                @foreach($topPerformers as $performer)
                <div class="d-flex align-items-center mb-3">
                    <img class="rounded-circle mr-3" src="{{ $performer->avatar_url }}" style="width: 40px; height: 40px;">
                    <div class="flex-grow-1">
                        <div class="font-weight-bold">{{ $performer->name }}</div>
                        <div class="small text-gray-500">{{ $performer->department }}</div>
                    </div>
                    <div class="text-right">
                        <div class="text-warning">
                            @for($i = 1; $i <= 5; $i++)
                                @if($i <= floor($performer->performance_logs_avg_overall_rating))
                                    <i class="fas fa-star"></i>
                                @else
                                    <i class="far fa-star"></i>
                                @endif
                            @endfor
                        </div>
                        <small class="text-muted">{{ number_format($performer->performance_logs_avg_overall_rating, 1) }}/5</small>
                    </div>
                </div>
                @endforeach
            </div>
        </div>
    </div>
</div>
```

## Responsive Design & Assets

### 5.6 Custom CSS (assets/css/custom.css):
```css
/* Custom styles for E-Task System */

/* Dashboard Cards */
.card {
    transition: all 0.3s ease;
}

.card:hover {
    transform: translateY(-2px);
    box-shadow: 0 0.5rem 1rem rgba(0, 0, 0, 0.15) !important;
}

/* Sidebar Customization */
.sidebar .nav-item .nav-link {
    padding: 1rem;
}

.sidebar .nav-item .nav-link:hover {
    background-color: rgba(255, 255, 255, 0.1);
}

/* Task Status Badges */
.task-status-todo { background-color: #6c757d; }
.task-status-in_progress { background-color: #ffc107; }
.task-status-complete { background-color: #28a745; }
.task-status-cancelled { background-color: #dc3545; }

/* Priority Badges */
.priority-low { background-color: #17a2b8; }
.priority-medium { background-color: #ffc107; }
.priority-high { background-color: #fd7e14; }
.priority-urgent { background-color: #dc3545; }

/* Performance Stars */
.star-rating {
    color: #ffc107;
}

/* Responsive adjustments */
@media (max-width: 768px) {
    .sidebar {
        width: 6.5rem;
    }
    
    .sidebar .nav-item .nav-link span {
        display: none;
    }
    
    .sidebar-brand-text {
        display: none;
    }
}

/* Animation for loading states */
.loading {
    opacity: 0.6;
    pointer-events: none;
}

.spinner-border-sm {
    width: 1rem;
    height: 1rem;
}

/* Notification styles */
.notification-item {
    border-left: 4px solid #007bff;
    background-color: #f8f9fa;
    margin-bottom: 0.5rem;
    padding: 0.75rem;
    border-radius: 0.25rem;
}

.notification-item.unread {
    background-color: #e3f2fd;
    border-left-color: #2196f3;
}
```

### 5.7 Custom JavaScript (assets/js/custom.js):
```javascript
// Custom JavaScript for E-Task System

$(document).ready(function() {
    // Initialize tooltips
    $('[data-toggle="tooltip"]').tooltip();
    
    // Initialize popovers
    $('[data-toggle="popover"]').popover();
    
    // Auto-hide alerts after 5 seconds
    setTimeout(function() {
        $('.alert').fadeOut('slow');
    }, 5000);
    
    // Sidebar toggle functionality
    $('#sidebarToggle').on('click', function(e) {
        e.preventDefault();
        $('body').toggleClass('sidebar-toggled');
        $('.sidebar').toggleClass('toggled');
    });
    
    // Real-time notifications
    if (typeof Echo !== 'undefined') {
        Echo.private('App.Models.User.' + userId)
            .notification((notification) => {
                showNotification(notification);
                updateNotificationCounter();
            });
    }
    
    // AJAX form submissions with loading states
    $('form[data-ajax="true"]').on('submit', function(e) {
        e.preventDefault();
        var form = $(this);
        var submitBtn = form.find('button[type="submit"]');
        var originalText = submitBtn.html();
        
        // Show loading state
        submitBtn.html('<span class="spinner-border spinner-border-sm mr-2"></span>Loading...');
        submitBtn.prop('disabled', true);
        
        $.ajax({
            url: form.attr('action'),
            method: form.attr('method') || 'POST',
            data: form.serialize(),
            success: function(response) {
                if (response.success) {
                    showAlert('success', response.message);
                    if (response.redirect) {
                        window.location.href = response.redirect;
                    }
                } else {
                    showAlert('error', response.message);
                }
            },
            error: function(xhr) {
                var errors = xhr.responseJSON?.errors;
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

// Utility functions
function showAlert(type, message) {
    var alertClass = type === 'error' ? 'alert-danger' : 'alert-' + type;
    var alertHtml = '<div class="alert ' + alertClass + ' alert-dismissible fade show" role="alert">' +
                   message +
                   '<button type="button" class="close" data-dismiss="alert">' +
                   '<span>&times;</span></button></div>';
    
    $('#alerts-container').prepend(alertHtml);
    
    // Auto-hide after 5 seconds
    setTimeout(function() {
        $('.alert').first().fadeOut('slow');
    }, 5000);
}

function showNotification(notification) {
    // Implementation for real-time notifications
    console.log('New notification:', notification);
}

function updateNotificationCounter() {
    // Update notification counter in topbar
    var counter = $('#alert-counter');
    var currentCount = parseInt(counter.text()) || 0;
    counter.text(currentCount + 1);
}
```

## Checklist Completion

### Layout Structure:
- [ ] Main app layout created
- [ ] Sidebar navigation implemented
- [ ] Topbar with user menu
- [ ] Footer component
- [ ] Responsive design working

### Dashboard Implementation:
- [ ] Dashboard controller created
- [ ] Role-specific dashboard data
- [ ] Admin dashboard view
- [ ] Kabid dashboard view
- [ ] Kasubbid dashboard view
- [ ] Staff dashboard view

### Navigation System:
- [ ] Role-based menu items
- [ ] Permission-based visibility
- [ ] Active menu highlighting
- [ ] Breadcrumb system

### UI/UX Features:
- [ ] Custom CSS styling
- [ ] Interactive JavaScript
- [ ] Loading states
- [ ] Notification system
- [ ] Mobile responsiveness

## Next Phase
Setelah Fase 5 selesai, lanjut ke **Fase 6: Task Management System**

## Notes
- Test responsive design di berbagai device
- Optimize asset loading untuk performance
- Implement lazy loading untuk dashboard widgets
- Add accessibility features (ARIA labels, keyboard navigation)
