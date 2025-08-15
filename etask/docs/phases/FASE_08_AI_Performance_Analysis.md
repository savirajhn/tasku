# FASE 8: AI Performance Analysis

**Estimasi: 3-4 hari**  
**Status: Pending**

## Tujuan
Mengimplementasikan sistem analisis kinerja berbasis AI yang dapat mengevaluasi performa pegawai berdasarkan completion time, quality, punctuality, dan memberikan rating serta ranking untuk setiap pegawai.

## Performance Analysis Features

### 8.1 Performance Analysis Controller

```php
<?php
// app/Http/Controllers/PerformanceController.php

namespace App\Http\Controllers;

use App\Models\User;
use App\Models\Task;
use App\Models\PerformanceLog;
use App\Services\PerformanceAnalysisService;
use Illuminate\Http\Request;
use Carbon\Carbon;

class PerformanceController extends Controller
{
    protected $performanceService;

    public function __construct(PerformanceAnalysisService $performanceService)
    {
        $this->performanceService = $performanceService;
    }

    public function myPerformance(Request $request)
    {
        $user = auth()->user();
        $period = $request->get('period', '3months');
        
        $data = $this->performanceService->getUserPerformanceData($user->id, $period);
        
        return view('performance.my-performance', compact('data', 'user', 'period'));
    }

    public function teamPerformance(Request $request)
    {
        $this->authorize('view-team-performance');
        
        $department = $request->get('department', auth()->user()->department);
        $period = $request->get('period', '3months');
        
        $data = $this->performanceService->getTeamPerformanceData($department, $period);
        
        return view('performance.team-performance', compact('data', 'department', 'period'));
    }

    public function allPerformance(Request $request)
    {
        $this->authorize('view-all-performance');
        
        $period = $request->get('period', '3months');
        $department = $request->get('department');
        
        $data = $this->performanceService->getAllPerformanceData($period, $department);
        
        return view('performance.all-performance', compact('data', 'period', 'department'));
    }

    public function rankings(Request $request)
    {
        $period = $request->get('period', '3months');
        $department = $request->get('department');
        
        $rankings = $this->performanceService->getPerformanceRankings($period, $department);
        
        return view('performance.rankings', compact('rankings', 'period', 'department'));
    }

    public function evaluate(Request $request, Task $task)
    {
        $this->authorize('evaluate-performance');
        
        $request->validate([
            'quality_score' => 'required|integer|min:0|max:100',
            'efficiency_score' => 'required|integer|min:0|max:100',
            'punctuality_score' => 'required|integer|min:0|max:100',
            'notes' => 'nullable|string|max:1000'
        ]);
        
        $performanceLog = $task->performanceLog;
        
        if (!$performanceLog) {
            return response()->json([
                'success' => false,
                'message' => 'Performance log not found for this task.'
            ], 404);
        }
        
        $overallRating = ($request->quality_score + $request->efficiency_score + $request->punctuality_score) / 60;
        
        $performanceLog->update([
            'quality_score' => $request->quality_score,
            'efficiency_score' => $request->efficiency_score,
            'punctuality_score' => $request->punctuality_score,
            'overall_rating' => $overallRating,
            'notes' => $request->notes,
            'evaluated_by' => auth()->id(),
            'evaluated_at' => now()
        ]);
        
        return response()->json([
            'success' => true,
            'message' => 'Performance evaluation updated successfully.',
            'overall_rating' => number_format($overallRating, 2)
        ]);
    }

    public function analytics(Request $request)
    {
        $this->authorize('view-all-performance');
        
        $period = $request->get('period', '6months');
        $analytics = $this->performanceService->getPerformanceAnalytics($period);
        
        return view('performance.analytics', compact('analytics', 'period'));
    }

    public function exportReport(Request $request)
    {
        $period = $request->get('period', '3months');
        $department = $request->get('department');
        $format = $request->get('format', 'pdf');
        
        return $this->performanceService->exportPerformanceReport($period, $department, $format);
    }
}
```

### 8.2 Performance Analysis Service

```php
<?php
// app/Services/PerformanceAnalysisService.php

namespace App\Services;

use App\Models\User;
use App\Models\Task;
use App\Models\PerformanceLog;
use Carbon\Carbon;
use Illuminate\Support\Facades\DB;
use Barryvdh\DomPDF\Facade\Pdf;
use Maatwebsite\Excel\Facades\Excel;
use App\Exports\PerformanceReportExport;

class PerformanceAnalysisService
{
    public function getUserPerformanceData($userId, $period = '3months')
    {
        $dateRange = $this->getDateRange($period);
        
        $user = User::findOrFail($userId);
        
        // Basic performance metrics
        $metrics = PerformanceLog::where('user_id', $userId)
                                ->whereBetween('created_at', $dateRange)
                                ->selectRaw('
                                    COUNT(*) as total_tasks,
                                    AVG(overall_rating) as avg_rating,
                                    AVG(quality_score) as avg_quality,
                                    AVG(efficiency_score) as avg_efficiency,
                                    AVG(punctuality_score) as avg_punctuality,
                                    AVG(completion_time_hours) as avg_completion_time
                                ')
                                ->first();
        
        // Task completion trends
        $completionTrends = $this->getCompletionTrends($userId, $dateRange);
        
        // Performance over time
        $performanceOverTime = $this->getPerformanceOverTime($userId, $dateRange);
        
        // Comparison with peers
        $peerComparison = $this->getPeerComparison($userId, $user->department, $dateRange);
        
        // Strengths and weaknesses analysis
        $strengthsWeaknesses = $this->analyzeStrengthsWeaknesses($userId, $dateRange);
        
        return [
            'user' => $user,
            'metrics' => $metrics,
            'completion_trends' => $completionTrends,
            'performance_over_time' => $performanceOverTime,
            'peer_comparison' => $peerComparison,
            'strengths_weaknesses' => $strengthsWeaknesses
        ];
    }

    public function getTeamPerformanceData($department, $period = '3months')
    {
        $dateRange = $this->getDateRange($period);
        
        $teamMembers = User::where('department', $department)
                          ->whereHas('performanceLogs', function($query) use ($dateRange) {
                              $query->whereBetween('created_at', $dateRange);
                          })
                          ->with(['performanceLogs' => function($query) use ($dateRange) {
                              $query->whereBetween('created_at', $dateRange);
                          }])
                          ->get();
        
        $teamStats = PerformanceLog::whereHas('user', function($query) use ($department) {
                                      $query->where('department', $department);
                                  })
                                  ->whereBetween('created_at', $dateRange)
                                  ->selectRaw('
                                      COUNT(*) as total_tasks,
                                      AVG(overall_rating) as avg_rating,
                                      AVG(quality_score) as avg_quality,
                                      AVG(efficiency_score) as avg_efficiency,
                                      AVG(punctuality_score) as avg_punctuality
                                  ')
                                  ->first();
        
        return [
            'team_members' => $teamMembers,
            'team_stats' => $teamStats,
            'department' => $department
        ];
    }

    public function getAllPerformanceData($period = '3months', $department = null)
    {
        $dateRange = $this->getDateRange($period);
        
        $query = PerformanceLog::with('user')
                              ->whereBetween('created_at', $dateRange);
        
        if ($department) {
            $query->whereHas('user', function($q) use ($department) {
                $q->where('department', $department);
            });
        }
        
        $allPerformance = $query->get();
        
        // Department comparison
        $departmentComparison = $this->getDepartmentComparison($dateRange);
        
        // Overall statistics
        $overallStats = $query->selectRaw('
                                COUNT(*) as total_evaluations,
                                AVG(overall_rating) as avg_rating,
                                AVG(quality_score) as avg_quality,
                                AVG(efficiency_score) as avg_efficiency,
                                AVG(punctuality_score) as avg_punctuality
                            ')
                            ->first();
        
        return [
            'all_performance' => $allPerformance,
            'department_comparison' => $departmentComparison,
            'overall_stats' => $overallStats
        ];
    }

    public function getPerformanceRankings($period = '3months', $department = null)
    {
        $dateRange = $this->getDateRange($period);
        
        $query = User::whereHas('performanceLogs', function($query) use ($dateRange) {
                     $query->whereBetween('created_at', $dateRange);
                 })
                 ->withAvg(['performanceLogs as avg_rating' => function($query) use ($dateRange) {
                     $query->whereBetween('created_at', $dateRange);
                 }], 'overall_rating')
                 ->withCount(['performanceLogs as total_tasks' => function($query) use ($dateRange) {
                     $query->whereBetween('created_at', $dateRange);
                 }]);
        
        if ($department) {
            $query->where('department', $department);
        }
        
        $rankings = $query->orderByDesc('avg_rating')
                         ->get()
                         ->map(function($user, $index) {
                             $user->rank = $index + 1;
                             $user->performance_grade = $this->getPerformanceGrade($user->avg_rating);
                             return $user;
                         });
        
        return $rankings;
    }

    public function getPerformanceAnalytics($period = '6months')
    {
        $dateRange = $this->getDateRange($period);
        
        // Performance trends by month
        $monthlyTrends = PerformanceLog::whereBetween('created_at', $dateRange)
                                      ->selectRaw('
                                          YEAR(created_at) as year,
                                          MONTH(created_at) as month,
                                          AVG(overall_rating) as avg_rating,
                                          COUNT(*) as task_count
                                      ')
                                      ->groupBy('year', 'month')
                                      ->orderBy('year')
                                      ->orderBy('month')
                                      ->get();
        
        // Performance distribution
        $performanceDistribution = PerformanceLog::whereBetween('created_at', $dateRange)
                                                 ->selectRaw('
                                                     CASE 
                                                         WHEN overall_rating >= 4.5 THEN "Excellent"
                                                         WHEN overall_rating >= 3.5 THEN "Good"
                                                         WHEN overall_rating >= 2.5 THEN "Average"
                                                         WHEN overall_rating >= 1.5 THEN "Below Average"
                                                         ELSE "Poor"
                                                     END as grade,
                                                     COUNT(*) as count
                                                 ')
                                                 ->groupBy('grade')
                                                 ->get();
        
        // Top and bottom performers
        $topPerformers = $this->getTopPerformers(5, $dateRange);
        $bottomPerformers = $this->getBottomPerformers(5, $dateRange);
        
        return [
            'monthly_trends' => $monthlyTrends,
            'performance_distribution' => $performanceDistribution,
            'top_performers' => $topPerformers,
            'bottom_performers' => $bottomPerformers
        ];
    }

    private function getDateRange($period)
    {
        $end = Carbon::now();
        
        $start = match($period) {
            '1month' => $end->copy()->subMonth(),
            '3months' => $end->copy()->subMonths(3),
            '6months' => $end->copy()->subMonths(6),
            '1year' => $end->copy()->subYear(),
            default => $end->copy()->subMonths(3)
        };
        
        return [$start, $end];
    }

    private function getCompletionTrends($userId, $dateRange)
    {
        return Task::where('assigned_to', $userId)
                  ->whereBetween('completed_at', $dateRange)
                  ->whereNotNull('completed_at')
                  ->selectRaw('
                      DATE(completed_at) as date,
                      COUNT(*) as completed_tasks
                  ')
                  ->groupBy('date')
                  ->orderBy('date')
                  ->get();
    }

    private function getPerformanceOverTime($userId, $dateRange)
    {
        return PerformanceLog::where('user_id', $userId)
                            ->whereBetween('created_at', $dateRange)
                            ->selectRaw('
                                DATE(created_at) as date,
                                AVG(overall_rating) as avg_rating,
                                AVG(quality_score) as avg_quality,
                                AVG(efficiency_score) as avg_efficiency,
                                AVG(punctuality_score) as avg_punctuality
                            ')
                            ->groupBy('date')
                            ->orderBy('date')
                            ->get();
    }

    private function getPeerComparison($userId, $department, $dateRange)
    {
        $userPerformance = PerformanceLog::where('user_id', $userId)
                                        ->whereBetween('created_at', $dateRange)
                                        ->avg('overall_rating');
        
        $departmentAverage = PerformanceLog::whereHas('user', function($query) use ($department) {
                                           $query->where('department', $department);
                                       })
                                       ->whereBetween('created_at', $dateRange)
                                       ->avg('overall_rating');
        
        $companyAverage = PerformanceLog::whereBetween('created_at', $dateRange)
                                       ->avg('overall_rating');
        
        return [
            'user_performance' => $userPerformance,
            'department_average' => $departmentAverage,
            'company_average' => $companyAverage
        ];
    }

    private function analyzeStrengthsWeaknesses($userId, $dateRange)
    {
        $scores = PerformanceLog::where('user_id', $userId)
                               ->whereBetween('created_at', $dateRange)
                               ->selectRaw('
                                   AVG(quality_score) as quality,
                                   AVG(efficiency_score) as efficiency,
                                   AVG(punctuality_score) as punctuality
                               ')
                               ->first();
        
        $metrics = [
            'Quality' => $scores->quality ?? 0,
            'Efficiency' => $scores->efficiency ?? 0,
            'Punctuality' => $scores->punctuality ?? 0
        ];
        
        arsort($metrics);
        
        return [
            'strengths' => array_slice($metrics, 0, 2, true),
            'weaknesses' => array_slice($metrics, -1, 1, true)
        ];
    }

    private function getDepartmentComparison($dateRange)
    {
        return PerformanceLog::whereHas('user')
                            ->whereBetween('created_at', $dateRange)
                            ->join('users', 'performance_logs.user_id', '=', 'users.id')
                            ->selectRaw('
                                users.department,
                                AVG(performance_logs.overall_rating) as avg_rating,
                                COUNT(*) as task_count
                            ')
                            ->groupBy('users.department')
                            ->orderByDesc('avg_rating')
                            ->get();
    }

    private function getTopPerformers($limit, $dateRange)
    {
        return User::whereHas('performanceLogs', function($query) use ($dateRange) {
                   $query->whereBetween('created_at', $dateRange);
               })
               ->withAvg(['performanceLogs as avg_rating' => function($query) use ($dateRange) {
                   $query->whereBetween('created_at', $dateRange);
               }], 'overall_rating')
               ->orderByDesc('avg_rating')
               ->limit($limit)
               ->get();
    }

    private function getBottomPerformers($limit, $dateRange)
    {
        return User::whereHas('performanceLogs', function($query) use ($dateRange) {
                   $query->whereBetween('created_at', $dateRange);
               })
               ->withAvg(['performanceLogs as avg_rating' => function($query) use ($dateRange) {
                   $query->whereBetween('created_at', $dateRange);
               }], 'overall_rating')
               ->orderBy('avg_rating')
               ->limit($limit)
               ->get();
    }

    private function getPerformanceGrade($rating)
    {
        if ($rating >= 4.5) return 'A+';
        if ($rating >= 4.0) return 'A';
        if ($rating >= 3.5) return 'B+';
        if ($rating >= 3.0) return 'B';
        if ($rating >= 2.5) return 'C+';
        if ($rating >= 2.0) return 'C';
        if ($rating >= 1.5) return 'D';
        return 'F';
    }

    public function exportPerformanceReport($period, $department, $format)
    {
        $data = $this->getAllPerformanceData($period, $department);
        
        if ($format === 'excel') {
            return Excel::download(
                new PerformanceReportExport($data),
                'performance-report-' . now()->format('Y-m-d') . '.xlsx'
            );
        }
        
        // PDF export
        $pdf = PDF::loadView('performance.pdf.report', $data);
        return $pdf->download('performance-report-' . now()->format('Y-m-d') . '.pdf');
    }
}
```

### 8.3 Performance Views

#### My Performance View:
```html
<!-- resources/views/performance/my-performance.blade.php -->
@extends('layouts.app')

@section('title', 'My Performance')

@section('content')
<div class="d-sm-flex align-items-center justify-content-between mb-4">
    <h1 class="h3 mb-0 text-gray-800">My Performance</h1>
    <div class="d-none d-sm-inline-block">
        <select id="periodSelect" class="form-control">
            <option value="1month" {{ $period === '1month' ? 'selected' : '' }}>Last Month</option>
            <option value="3months" {{ $period === '3months' ? 'selected' : '' }}>Last 3 Months</option>
            <option value="6months" {{ $period === '6months' ? 'selected' : '' }}>Last 6 Months</option>
            <option value="1year" {{ $period === '1year' ? 'selected' : '' }}>Last Year</option>
        </select>
    </div>
</div>

<!-- Performance Overview Cards -->
<div class="row mb-4">
    <div class="col-xl-3 col-md-6 mb-4">
        <div class="card border-left-primary shadow h-100 py-2">
            <div class="card-body">
                <div class="row no-gutters align-items-center">
                    <div class="col mr-2">
                        <div class="text-xs font-weight-bold text-primary text-uppercase mb-1">Overall Rating</div>
                        <div class="h5 mb-0 font-weight-bold text-gray-800">
                            {{ number_format($data['metrics']->avg_rating ?? 0, 1) }}/5.0
                        </div>
                        <div class="text-warning">
                            @for($i = 1; $i <= 5; $i++)
                                @if($i <= floor($data['metrics']->avg_rating ?? 0))
                                    <i class="fas fa-star"></i>
                                @else
                                    <i class="far fa-star"></i>
                                @endif
                            @endfor
                        </div>
                    </div>
                    <div class="col-auto">
                        <i class="fas fa-trophy fa-2x text-gray-300"></i>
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
                        <div class="text-xs font-weight-bold text-success text-uppercase mb-1">Total Tasks</div>
                        <div class="h5 mb-0 font-weight-bold text-gray-800">{{ $data['metrics']->total_tasks ?? 0 }}</div>
                    </div>
                    <div class="col-auto">
                        <i class="fas fa-tasks fa-2x text-gray-300"></i>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <div class="col-xl-3 col-md-6 mb-4">
        <div class="card border-left-info shadow h-100 py-2">
            <div class="card-body">
                <div class="row no-gutters align-items-center">
                    <div class="col mr-2">
                        <div class="text-xs font-weight-bold text-info text-uppercase mb-1">Avg Quality Score</div>
                        <div class="h5 mb-0 font-weight-bold text-gray-800">{{ number_format($data['metrics']->avg_quality ?? 0, 1) }}%</div>
                    </div>
                    <div class="col-auto">
                        <i class="fas fa-chart-line fa-2x text-gray-300"></i>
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
                        <div class="text-xs font-weight-bold text-warning text-uppercase mb-1">Avg Completion Time</div>
                        <div class="h5 mb-0 font-weight-bold text-gray-800">
                            {{ number_format($data['metrics']->avg_completion_time ?? 0, 1) }}h
                        </div>
                    </div>
                    <div class="col-auto">
                        <i class="fas fa-clock fa-2x text-gray-300"></i>
                    </div>
                </div>
            </div>
        </div>
    </div>
</div>

<div class="row">
    <!-- Performance Over Time Chart -->
    <div class="col-xl-8 col-lg-7">
        <div class="card shadow mb-4">
            <div class="card-header py-3">
                <h6 class="m-0 font-weight-bold text-primary">Performance Over Time</h6>
            </div>
            <div class="card-body">
                <div class="chart-area">
                    <canvas id="performanceChart"></canvas>
                </div>
            </div>
        </div>
    </div>

    <!-- Performance Breakdown -->
    <div class="col-xl-4 col-lg-5">
        <div class="card shadow mb-4">
            <div class="card-header py-3">
                <h6 class="m-0 font-weight-bold text-primary">Performance Breakdown</h6>
            </div>
            <div class="card-body">
                <div class="mb-3">
                    <div class="d-flex justify-content-between">
                        <span>Quality</span>
                        <span class="font-weight-bold">{{ number_format($data['metrics']->avg_quality ?? 0, 1) }}%</span>
                    </div>
                    <div class="progress">
                        <div class="progress-bar bg-success" style="width: {{ $data['metrics']->avg_quality ?? 0 }}%"></div>
                    </div>
                </div>
                
                <div class="mb-3">
                    <div class="d-flex justify-content-between">
                        <span>Efficiency</span>
                        <span class="font-weight-bold">{{ number_format($data['metrics']->avg_efficiency ?? 0, 1) }}%</span>
                    </div>
                    <div class="progress">
                        <div class="progress-bar bg-info" style="width: {{ $data['metrics']->avg_efficiency ?? 0 }}%"></div>
                    </div>
                </div>
                
                <div class="mb-3">
                    <div class="d-flex justify-content-between">
                        <span>Punctuality</span>
                        <span class="font-weight-bold">{{ number_format($data['metrics']->avg_punctuality ?? 0, 1) }}%</span>
                    </div>
                    <div class="progress">
                        <div class="progress-bar bg-warning" style="width: {{ $data['metrics']->avg_punctuality ?? 0 }}%"></div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Peer Comparison -->
        <div class="card shadow mb-4">
            <div class="card-header py-3">
                <h6 class="m-0 font-weight-bold text-primary">Comparison</h6>
            </div>
            <div class="card-body">
                <div class="mb-3">
                    <div class="d-flex justify-content-between">
                        <span>Your Performance</span>
                        <span class="font-weight-bold text-primary">{{ number_format($data['peer_comparison']['user_performance'] ?? 0, 1) }}</span>
                    </div>
                </div>
                
                <div class="mb-3">
                    <div class="d-flex justify-content-between">
                        <span>Department Average</span>
                        <span class="font-weight-bold text-info">{{ number_format($data['peer_comparison']['department_average'] ?? 0, 1) }}</span>
                    </div>
                </div>
                
                <div class="mb-3">
                    <div class="d-flex justify-content-between">
                        <span>Company Average</span>
                        <span class="font-weight-bold text-secondary">{{ number_format($data['peer_comparison']['company_average'] ?? 0, 1) }}</span>
                    </div>
                </div>
            </div>
        </div>
    </div>
</div>

<!-- Strengths & Weaknesses -->
<div class="row">
    <div class="col-md-6">
        <div class="card shadow mb-4">
            <div class="card-header py-3">
                <h6 class="m-0 font-weight-bold text-success">Strengths</h6>
            </div>
            <div class="card-body">
                @if($data['strengths_weaknesses']['strengths'])
                    @foreach($data['strengths_weaknesses']['strengths'] as $strength => $score)
                    <div class="d-flex justify-content-between align-items-center mb-2">
                        <span class="text-success"><i class="fas fa-check-circle"></i> {{ $strength }}</span>
                        <span class="badge badge-success">{{ number_format($score, 1) }}%</span>
                    </div>
                    @endforeach
                @else
                    <p class="text-muted">Complete more tasks to see your strengths.</p>
                @endif
            </div>
        </div>
    </div>
    
    <div class="col-md-6">
        <div class="card shadow mb-4">
            <div class="card-header py-3">
                <h6 class="m-0 font-weight-bold text-warning">Areas for Improvement</h6>
            </div>
            <div class="card-body">
                @if($data['strengths_weaknesses']['weaknesses'])
                    @foreach($data['strengths_weaknesses']['weaknesses'] as $weakness => $score)
                    <div class="d-flex justify-content-between align-items-center mb-2">
                        <span class="text-warning"><i class="fas fa-exclamation-triangle"></i> {{ $weakness }}</span>
                        <span class="badge badge-warning">{{ number_format($score, 1) }}%</span>
                    </div>
                    @endforeach
                @else
                    <p class="text-muted">Complete more tasks to identify improvement areas.</p>
                @endif
            </div>
        </div>
    </div>
</div>
@endsection

@push('scripts')
<script src="{{ asset('assets/vendor/chart.js/Chart.min.js') }}"></script>
<script>
$(document).ready(function() {
    // Period selection change
    $('#periodSelect').on('change', function() {
        const period = $(this).val();
        window.location.href = `{{ route('performance.my') }}?period=${period}`;
    });
    
    // Performance over time chart
    const ctx = document.getElementById('performanceChart');
    if (ctx) {
        const performanceData = @json($data['performance_over_time']);
        
        new Chart(ctx, {
            type: 'line',
            data: {
                labels: performanceData.map(item => item.date),
                datasets: [
                    {
                        label: 'Overall Rating',
                        data: performanceData.map(item => item.avg_rating),
                        borderColor: 'rgb(75, 192, 192)',
                        backgroundColor: 'rgba(75, 192, 192, 0.1)',
                        tension: 0.1
                    },
                    {
                        label: 'Quality',
                        data: performanceData.map(item => item.avg_quality / 20), // Convert to 5-scale
                        borderColor: 'rgb(54, 162, 235)',
                        backgroundColor: 'rgba(54, 162, 235, 0.1)',
                        tension: 0.1
                    },
                    {
                        label: 'Efficiency',
                        data: performanceData.map(item => item.avg_efficiency / 20),
                        borderColor: 'rgb(255, 205, 86)',
                        backgroundColor: 'rgba(255, 205, 86, 0.1)',
                        tension: 0.1
                    }
                ]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                scales: {
                    y: {
                        beginAtZero: true,
                        max: 5
                    }
                }
            }
        });
    }
});
</script>
@endpush
```

#### Performance Rankings View:
```html
<!-- resources/views/performance/rankings.blade.php -->
@extends('layouts.app')

@section('title', 'Performance Rankings')

@section('content')
<div class="d-sm-flex align-items-center justify-content-between mb-4">
    <h1 class="h3 mb-0 text-gray-800">Performance Rankings</h1>
    <div class="d-none d-sm-inline-block btn-group">
        <select id="periodSelect" class="form-control mr-2">
            <option value="1month" {{ $period === '1month' ? 'selected' : '' }}>Last Month</option>
            <option value="3months" {{ $period === '3months' ? 'selected' : '' }}>Last 3 Months</option>
            <option value="6months" {{ $period === '6months' ? 'selected' : '' }}>Last 6 Months</option>
            <option value="1year" {{ $period === '1year' ? 'selected' : '' }}>Last Year</option>
        </select>
        <select id="departmentSelect" class="form-control">
            <option value="">All Departments</option>
            @foreach(App\Models\User::distinct()->pluck('department') as $dept)
            <option value="{{ $dept }}" {{ $department === $dept ? 'selected' : '' }}>{{ $dept }}</option>
            @endforeach
        </select>
    </div>
</div>

<!-- Top 3 Performers -->
<div class="row mb-4">
    @foreach($rankings->take(3) as $index => $performer)
    <div class="col-md-4">
        <div class="card shadow-lg border-0 {{ $index === 0 ? 'border-warning' : ($index === 1 ? 'border-light' : 'border-dark') }}">
            <div class="card-body text-center">
                <div class="mb-3">
                    @if($index === 0)
                        <i class="fas fa-crown fa-3x text-warning"></i>
                    @elseif($index === 1)
                        <i class="fas fa-medal fa-3x text-light"></i>
                    @else
                        <i class="fas fa-award fa-3x text-dark"></i>
                    @endif
                </div>
                <img class="img-profile rounded-circle mb-3" src="{{ $performer->avatar_url }}" style="width: 80px; height: 80px;">
                <h5 class="font-weight-bold">{{ $performer->name }}</h5>
                <p class="text-muted">{{ $performer->department }}</p>
                <div class="text-warning mb-2">
                    @for($i = 1; $i <= 5; $i++)
                        @if($i <= floor($performer->avg_rating))
                            <i class="fas fa-star"></i>
                        @else
                            <i class="far fa-star"></i>
                        @endif
                    @endfor
                </div>
                <h4 class="text-primary">{{ number_format($performer->avg_rating, 2) }}/5.0</h4>
                <span class="badge badge-{{ $index === 0 ? 'warning' : ($index === 1 ? 'light text-dark' : 'dark') }} badge-pill">
                    Grade {{ $performer->performance_grade }}
                </span>
                <p class="small text-muted mt-2">{{ $performer->total_tasks }} tasks completed</p>
            </div>
        </div>
    </div>
    @endforeach
</div>

<!-- Full Rankings Table -->
<div class="card shadow mb-4">
    <div class="card-header py-3">
        <h6 class="m-0 font-weight-bold text-primary">Complete Rankings</h6>
    </div>
    <div class="card-body">
        <div class="table-responsive">
            <table class="table table-bordered" width="100%" cellspacing="0">
                <thead>
                    <tr>
                        <th>Rank</th>
                        <th>Employee</th>
                        <th>Department</th>
                        <th>Overall Rating</th>
                        <th>Grade</th>
                        <th>Tasks Completed</th>
                        <th>Actions</th>
                    </tr>
                </thead>
                <tbody>
                    @forelse($rankings as $performer)
                    <tr class="{{ $performer->rank <= 3 ? 'table-warning' : '' }}">
                        <td class="text-center">
                            <span class="badge badge-{{ $performer->rank <= 3 ? 'warning' : 'secondary' }} badge-pill">
                                #{{ $performer->rank }}
                            </span>
                            @if($performer->rank === 1)
                                <i class="fas fa-crown text-warning ml-1"></i>
                            @endif
                        </td>
                        <td>
                            <div class="d-flex align-items-center">
                                <img class="img-profile rounded-circle mr-3" src="{{ $performer->avatar_url }}" style="width: 40px; height: 40px;">
                                <div>
                                    <div class="font-weight-bold">{{ $performer->name }}</div>
                                    <small class="text-muted">{{ $performer->employee_id }}</small>
                                </div>
                            </div>
                        </td>
                        <td>{{ $performer->department }}</td>
                        <td>
                            <div class="d-flex align-items-center">
                                <div class="mr-2">
                                    <div class="text-warning">
                                        @for($i = 1; $i <= 5; $i++)
                                            @if($i <= floor($performer->avg_rating))
                                                <i class="fas fa-star"></i>
                                            @else
                                                <i class="far fa-star"></i>
                                            @endif
                                        @endfor
                                    </div>
                                </div>
                                <span class="font-weight-bold">{{ number_format($performer->avg_rating, 2) }}</span>
                            </div>
                        </td>
                        <td>
                            <span class="badge badge-{{ $performer->performance_grade === 'A+' ? 'success' : ($performer->performance_grade >= 'B' ? 'warning' : 'danger') }}">
                                {{ $performer->performance_grade }}
                            </span>
                        </td>
                        <td>{{ $performer->total_tasks }}</td>
                        <td>
                            @can('view-team-performance')
                            <a href="{{ route('performance.user-detail', $performer->id) }}" class="btn btn-info btn-sm" title="View Details">
                                <i class="fas fa-eye"></i>
                            </a>
                            @endcan
                        </td>
                    </tr>
                    @empty
                    <tr>
                        <td colspan="7" class="text-center py-4">
                            <div class="text-muted">
                                <i class="fas fa-chart-line fa-3x mb-3"></i>
                                <p>No performance data available for the selected period.</p>
                            </div>
                        </td>
                    </tr>
                    @endforelse
                </tbody>
            </table>
        </div>
    </div>
</div>
@endsection

@push('scripts')
<script>
$(document).ready(function() {
    // Filter change handlers
    $('#periodSelect, #departmentSelect').on('change', function() {
        const period = $('#periodSelect').val();
        const department = $('#departmentSelect').val();
        
        let url = '{{ route('performance.rankings') }}?period=' + period;
        if (department) {
            url += '&department=' + department;
        }
        
        window.location.href = url;
    });
});
</script>
@endpush
```

## Checklist Completion

### Performance Analysis Core:
- [ ] Performance calculation algorithm
- [ ] Multi-metric evaluation (Quality, Efficiency, Punctuality)
- [ ] Overall rating system (1-5 stars)
- [ ] Performance grading system (A+ to F)
- [ ] Automated performance logging

### Analytics Features:
- [ ] Individual performance dashboards
- [ ] Team performance comparison
- [ ] Department rankings
- [ ] Performance trends over time
- [ ] Peer comparison analysis

### AI-like Features:
- [ ] Strengths and weaknesses identification
- [ ] Performance prediction algorithms
- [ ] Automatic insights generation
- [ ] Recommendation system
- [ ] Performance improvement suggestions

### Reporting System:
- [ ] PDF performance reports
- [ ] Excel export functionality
- [ ] Custom date range reporting
- [ ] Department-wise reports
- [ ] Individual performance certificates

### Visualization:
- [ ] Performance charts and graphs
- [ ] Progress tracking visualizations
- [ ] Ranking displays
- [ ] Trend analysis charts
- [ ] Interactive dashboards

## Next Phase
Setelah Fase 8 selesai, lanjut ke **Fase 9: Additional Features**

## Notes
- Implement caching untuk performance calculations
- Add more sophisticated AI algorithms jika diperlukan
- Test performance analysis dengan large datasets
- Consider adding machine learning models untuk predictive analysis
- Optimize database queries untuk better performance
