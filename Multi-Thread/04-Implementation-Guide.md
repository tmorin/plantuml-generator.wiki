# Multi-Threading Implementation Guide

Detailed technical implementation guide with code examples and patterns.

## Quick Navigation

- **Hub:** [Multi-Thread Hub](00-Index)
- **PRD:** [01-Multi-Thread-PRD](01-Multi-Thread-PRD)
- **Plan:** [02-Main-Plan](02-Main-Plan)
- **Summary:** [03-Executive-Summary](03-Executive-Summary)
- **Checklist:** [05-Execution-Checklist](05-Execution-Checklist)

## Architecture Overview

### System Components

```
src/threading/ (New Module)
├── mod.rs           # Public API, documentation
├── traits.rs        # WorkUnit trait (~70 lines)
├── config.rs        # Configuration & env var parsing (~150 lines)
├── errors.rs        # Error types & aggregation (~150 lines)
└── pool.rs          # ThreadPool implementation (~300-500 lines)
```

### Design Pattern

**Before (Sequential):**
```rust
for task in tasks {
    task.execute()?;
}
```

**After (Parallel):**
```rust
let config = threading::Config::from_env();
let pool = threading::ThreadPool::new(config);
pool.execute(tasks)?;
```

## Key Components

### 1. WorkUnit Trait

Generic interface for parallelizable work:

```rust
pub trait WorkUnit: Send + 'static {
    fn identifier(&self) -> String;
    fn execute(&self) -> Result<(), String>;
}
```

### 2. Config Struct

Thread pool configuration with environment variable parsing:
- Default: CPU core count (num_cpus::get())
- Environment: PLANTUML_GEN_THREADS (1-256)
- Validation: Invalid values trigger warning, use default

### 3. ThreadPool

Core thread pool using std::mpsc and std::thread:
- Spawns N worker threads
- Distributes work via channel
- Fail-fast via Arc<AtomicBool>
- Proper cleanup and resource management

### 4. Error Aggregation

Thread-safe error collection:
- ExecutionError: unit_identifier + message
- AggregatedError: Vec of errors
- First error preserved for fail-fast

## Implementation Patterns

### Pattern 1: Integration with Commands

In execute_library_generate():
```rust
let tasks = vec![/* all tasks */];
let config = threading::Config::from_env();
let pool = threading::ThreadPool::new(config);
pool.execute(tasks).map_err(|e| anyhow!("{}", e))?;
```

### Pattern 2: WorkUnit Implementation

```rust
impl WorkUnit for MyTask {
    fn identifier(&self) -> String {
        format!("task_{}", self.id)
    }
    
    fn execute(&self) -> Result<(), String> {
        // Business logic
    }
}
```

### Pattern 3: Error Handling

Errors are collected and fail-fast stops all threads on first error.

## Testing Strategy

**Unit Tests:** Config, WorkUnit, ThreadPool, Errors  
**Integration Tests:** Command refactoring, determinism, performance  
**End-to-End:** Full command execution, benchmarking

## Performance Considerations

- Thread overhead: ~1-5ms per thread
- Ideal work unit: 100ms-1s duration
- Scalability: Linear with core count (up to work unit count)
- Memory: ~2MB per thread stack

---

**For full checklist:** [05-Execution-Checklist](05-Execution-Checklist)  
**For quick reference:** [03-Executive-Summary](03-Executive-Summary)  
**Hub:** [Multi-Thread Hub](00-Index)
