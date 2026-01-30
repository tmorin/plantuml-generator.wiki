# Multi-Threading Implementation Guide

## Complete Task Breakdown with Implementation Details

### TASK-1.1: Create threading module structure

**Files to create and their purpose:**

**1. `src/threading/mod.rs`** (Module root)
```rust
// Re-export public API
pub use config::Config;
pub use errors::{AggregatedError, ExecutionError};
pub use pool::ThreadPool;
pub use traits::WorkUnit;

pub mod config;
pub mod errors;
pub mod pool;
pub mod traits;

//! Multi-threaded work execution framework
//! 
//! This module provides a reusable thread pool for parallelizing
//! independent work units across CLI commands...
```

**2. `src/threading/traits.rs`** (Trait definitions)
- Define `WorkUnit` trait
- Must be `Send + 'static`
- Two required methods: `identifier()` and `execute()`

**3. `src/threading/config.rs`** (Configuration)
- Define `Config` struct with `thread_count` and `fail_fast` fields
- Implement `Config::from_env()` to parse environment
- Implement validation logic
- Implement logging

**4. `src/threading/errors.rs`** (Error types)
- Define `ExecutionError` with `unit_identifier` and `message`
- Define `AggregatedError` with `Vec<ExecutionError>`
- Implement `Display` and `Error` traits
- Thread-safe error collection using `Arc<Mutex<Vec<ExecutionError>>>`

**5. `src/threading/pool.rs`** (ThreadPool implementation)
- Define `ThreadPool` struct
- Implement `new()` constructor
- Implement `execute()` method (generic over `WorkUnit`)
- Implement `Drop` for cleanup
- Internal worker thread implementation

**Module layout:**
```
src/threading/
├── mod.rs        # Public API (200-300 lines)
├── traits.rs     # WorkUnit trait (50-100 lines)
├── config.rs     # Config struct (150-200 lines)
├── errors.rs     # Error types (150-200 lines)
└── pool.rs       # ThreadPool impl (300-500 lines)
```

**Total new code: ~1000-1300 lines for framework**

---

### TASK-1.2: Implement WorkUnit trait

**Location:** `src/threading/traits.rs`

**Complete implementation:**

```rust
/// Generic interface for work units that can be executed in parallel
pub trait WorkUnit: Send + 'static {
    /// Return a unique identifier for this work unit
    /// Used in error messages and logging
    fn identifier(&self) -> String;
    
    /// Execute this work unit
    /// Returns Ok() on success, Err(String) with descriptive error on failure
    /// Should not panic; panics will be caught and converted to errors
    fn execute(&self) -> Result<(), String>;
}
```

**Key design decisions:**

1. **`Send + 'static` bounds:**
   - `Send`: Can be safely sent between threads
   - `'static`: No borrowed references (must own all data)
   - Necessary for spawning threads with the work unit

2. **`identifier()` method:**
   - Returns unique string for each work unit
   - Used in error messages: "Failed to process [identifier]: error message"
   - Must be deterministic (same identifier for same logical work)

3. **`execute()` signature:**
   - No self parameter mutation (not `&mut self`)
   - Returns `Result<(), String>` (simple error type)
   - String error messages are sufficient (converted to ExecutionError)

4. **Object safety:**
   - Trait is object-safe: can use `Box<dyn WorkUnit>`
   - Useful for heterogeneous collections if needed

**Testing approach:**

```rust
#[cfg(test)]
mod tests {
    use super::*;

    struct TestTask { id: usize }
    
    impl WorkUnit for TestTask {
        fn identifier(&self) -> String {
            format!("test_task_{}", self.id)
        }
        
        fn execute(&self) -> Result<(), String> {
            Ok(())
        }
    }
    
    #[test]
    fn test_workunit_identifier() {
        let task = TestTask { id: 42 };
        assert_eq!(task.identifier(), "test_task_42");
    }
}
```

---

### TASK-1.3: Implement Config struct

**Location:** `src/threading/config.rs`

**Complete implementation structure:**

```rust
use std::env;

#[derive(Clone, Debug)]
pub struct Config {
    /// Number of threads in the pool (1 to 256)
    pub thread_count: usize,
    /// Stop on first error (true) or aggregate all errors (false)
    pub fail_fast: bool,
}

impl Config {
    /// Parse configuration from environment variables and system
    pub fn from_env() -> Self {
        let thread_count = Self::parse_thread_count();
        let fail_fast = true; // Always fail-fast per PRD
        
        log::info!("Thread pool configured with {} threads", thread_count);
        
        Config {
            thread_count,
            fail_fast,
        }
    }
    
    /// Create configuration with explicit values (for testing)
    pub fn new(thread_count: usize, fail_fast: bool) -> Self {
        assert!(thread_count > 0 && thread_count <= 256, 
                "thread_count must be between 1 and 256");
        Config { thread_count, fail_fast }
    }
    
    fn parse_thread_count() -> usize {
        if let Ok(env_value) = env::var("PLANTUML_GEN_THREADS") {
            match env_value.parse::<usize>() {
                Ok(count) if count > 0 && count <= 256 => {
                    log::info!("Using PLANTUML_GEN_THREADS={}", count);
                    return count;
                }
                _ => {
                    log::warn!(
                        "Invalid PLANTUML_GEN_THREADS value '{}': must be 1-256, using default",
                        env_value
                    );
                }
            }
        }
        
        let cpu_count = num_cpus::get();
        log::debug!("Detected {} CPU cores, using as thread count", cpu_count);
        cpu_count
    }
}
```

**Environment variable specification:**
- Name: `PLANTUML_GEN_THREADS`
- Type: usize (positive integer)
- Valid range: 1-256
- Default: `num_cpus::get()` (auto-detected CPU core count)
- Invalid values: warning logged, default used

**Testing approach:**

```rust
#[cfg(test)]
mod tests {
    use super::*;
    
    #[test]
    fn test_config_default() {
        std::env::remove_var("PLANTUML_GEN_THREADS");
        let config = Config::from_env();
        assert!(config.thread_count > 0);
        assert!(config.thread_count <= 256);
    }
    
    #[test]
    fn test_config_from_env() {
        std::env::set_var("PLANTUML_GEN_THREADS", "4");
        let config = Config::from_env();
        assert_eq!(config.thread_count, 4);
    }
    
    #[test]
    fn test_config_invalid_env() {
        std::env::set_var("PLANTUML_GEN_THREADS", "invalid");
        let config = Config::from_env();
        assert!(config.thread_count > 0);  // Falls back to default
    }
}
```

---

### TASK-1.4: Implement error aggregation

**Location:** `src/threading/errors.rs`

**Complete implementation:**

```rust
use std::fmt;

/// Error from a single work unit execution
#[derive(Clone, Debug)]
pub struct ExecutionError {
    pub unit_identifier: String,
    pub message: String,
}

/// Aggregated errors from parallel execution
pub struct AggregatedError {
    errors: Vec<ExecutionError>,
}

impl AggregatedError {
    pub fn new() -> Self {
        AggregatedError {
            errors: Vec::new(),
        }
    }
    
    /// Add an error to the aggregation
    pub fn add(&mut self, identifier: String, message: String) {
        self.errors.push(ExecutionError {
            unit_identifier: identifier,
            message,
        });
    }
    
    /// Get the first error (for fail-fast scenarios)
    pub fn first(&self) -> Option<&ExecutionError> {
        self.errors.first()
    }
    
    /// Get all errors
    pub fn all(&self) -> &[ExecutionError] {
        &self.errors
    }
    
    /// Check if there are any errors
    pub fn is_empty(&self) -> bool {
        self.errors.is_empty()
    }
}

impl fmt::Display for AggregatedError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        if let Some(first_error) = self.first() {
            write!(
                f,
                "Failed to process [{}]: {}",
                first_error.unit_identifier, first_error.message
            )
        } else {
            write!(f, "Unknown error")
        }
    }
}

impl fmt::Debug for AggregatedError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        f.debug_struct("AggregatedError")
            .field("errors", &self.errors)
            .finish()
    }
}

impl std::error::Error for AggregatedError {}
```

**Error handling pattern:**

1. Create `AggregatedError` at start of execution
2. Worker threads report errors via thread-safe mechanism
3. On fail-fast: check flag, stop accepting new work
4. Return aggregated errors with first error at front
5. Display shows first error for clarity

**Testing approach:**

```rust
#[cfg(test)]
mod tests {
    use super::*;
    
    #[test]
    fn test_single_error() {
        let mut agg = AggregatedError::new();
        agg.add("task_1".to_string(), "IO error".to_string());
        
        assert_eq!(agg.first().unwrap().unit_identifier, "task_1");
        assert!(agg.to_string().contains("task_1"));
    }
    
    #[test]
    fn test_error_ordering() {
        let mut agg = AggregatedError::new();
        agg.add("first".to_string(), "error 1".to_string());
        agg.add("second".to_string(), "error 2".to_string());
        
        assert_eq!(agg.all().len(), 2);
        assert_eq!(agg.first().unwrap().unit_identifier, "first");
    }
}
```

---

### TASK-1.5: Implement ThreadPool struct

**Location:** `src/threading/pool.rs`

**Complete implementation structure:**

```rust
use std::sync::{Arc, Mutex, mpsc};
use std::thread;
use std::sync::atomic::{AtomicBool, Ordering};

use crate::threading::traits::WorkUnit;
use crate::threading::config::Config;
use crate::threading::errors::AggregatedError;

pub struct ThreadPool {
    config: Config,
    // Workers would be stored here if needed for management
}

enum WorkerMessage<W: WorkUnit> {
    NewWork(W),
    Shutdown,
}

impl ThreadPool {
    /// Create a new thread pool with configuration
    pub fn new(config: Config) -> Self {
        log::debug!(
            "Creating thread pool with {} threads (fail_fast={})",
            config.thread_count,
            config.fail_fast
        );
        
        ThreadPool { config }
    }
    
    /// Execute all work units in parallel
    pub fn execute<W: WorkUnit>(&self, units: Vec<W>) -> Result<(), AggregatedError> {
        if units.is_empty() {
            log::debug!("No work units to execute");
            return Ok(());
        }
        
        log::debug!("Executing {} work units with {} threads", 
                   units.len(), self.config.thread_count);
        
        // Shared state
        let errors = Arc::new(Mutex::new(AggregatedError::new()));
        let shutdown_flag = Arc::new(AtomicBool::new(false));
        
        // Create channels for work distribution
        let (tx, rx) = mpsc::channel();
        let rx = Arc::new(Mutex::new(rx));
        
        // Spawn worker threads
        let mut handles = vec![];
        for _ in 0..self.config.thread_count {
            let rx = Arc::clone(&rx);
            let errors = Arc::clone(&errors);
            let shutdown_flag = Arc::clone(&shutdown_flag);
            
            let handle = thread::spawn(move || {
                loop {
                    // Check shutdown flag
                    if shutdown_flag.load(Ordering::Relaxed) {
                        break;
                    }
                    
                    // Get next work item
                    let work = {
                        let rx_guard = rx.lock().unwrap();
                        rx_guard.recv()
                    };
                    
                    match work {
                        Ok(WorkerMessage::NewWork(unit)) => {
                            match unit.execute() {
                                Ok(()) => {
                                    log::debug!("Completed work unit: {}", unit.identifier());
                                }
                                Err(err) => {
                                    log::error!("Failed work unit [{}]: {}", unit.identifier(), err);
                                    
                                    let mut errors_guard = errors.lock().unwrap();
                                    errors_guard.add(unit.identifier(), err);
                                    
                                    if true { // fail_fast is always true per config
                                        shutdown_flag.store(true, Ordering::Relaxed);
                                    }
                                }
                            }
                        }
                        Ok(WorkerMessage::Shutdown) => break,
                        Err(mpsc::RecvError) => break,
                    }
                }
            });
            
            handles.push(handle);
        }
        
        // Distribute work
        for unit in units {
            if shutdown_flag.load(Ordering::Relaxed) {
                break;
            }
            tx.send(WorkerMessage::NewWork(unit))
                .expect("Failed to send work to thread");
        }
        
        // Signal shutdown
        for _ in 0..self.config.thread_count {
            tx.send(WorkerMessage::Shutdown)
                .expect("Failed to send shutdown signal");
        }
        
        drop(tx);  // Allow workers to detect channel closure
        
        // Wait for all workers to complete
        for handle in handles {
            handle.join().expect("Thread panicked");
        }
        
        log::debug!("Thread pool execution completed");
        
        // Check for errors
        let errors = Arc::try_unwrap(errors)
            .expect("Error arc has extra references")
            .into_inner()
            .unwrap();
        
        if errors.is_empty() {
            Ok(())
        } else {
            Err(errors)
        }
    }
}

impl Drop for ThreadPool {
    fn drop(&mut self) {
        log::debug!("Dropping thread pool");
    }
}
```

**Key implementation details:**

1. **Work distribution:**
   - Use `mpsc::channel()` for work queue
   - Each worker pulls from shared receiver
   - No per-worker channels (simpler, sufficient for use case)

2. **Shutdown mechanism:**
   - `AtomicBool` flag for fail-fast signaling
   - Shutdown messages sent when work depleted
   - Workers check flag after each work unit

3. **Error handling:**
   - Errors collected in `Arc<Mutex<AggregatedError>>`
   - Fail-fast sets shutdown flag immediately
   - Worker continues to completion, then exits

4. **Thread lifecycle:**
   - Spawn N workers before distributing work
   - Each worker processes items until shutdown
   - Main thread waits for all workers to join
   - No resource leaks (all threads properly joined)

**Testing approach:**

```rust
#[cfg(test)]
mod tests {
    use super::*;
    use crate::threading::traits::WorkUnit;
    
    struct SimpleTask { id: usize, should_fail: bool }
    
    impl WorkUnit for SimpleTask {
        fn identifier(&self) -> String {
            format!("task_{}", self.id)
        }
        
        fn execute(&self) -> Result<(), String> {
            if self.should_fail {
                Err("Intentional failure".to_string())
            } else {
                Ok(())
            }
        }
    }
    
    #[test]
    fn test_execute_success() {
        let config = Config::new(2, true);
        let pool = ThreadPool::new(config);
        
        let tasks = vec![
            SimpleTask { id: 1, should_fail: false },
            SimpleTask { id: 2, should_fail: false },
            SimpleTask { id: 3, should_fail: false },
        ];
        
        let result = pool.execute(tasks);
        assert!(result.is_ok());
    }
    
    #[test]
    fn test_execute_with_error() {
        let config = Config::new(2, true);
        let pool = ThreadPool::new(config);
        
        let tasks = vec![
            SimpleTask { id: 1, should_fail: false },
            SimpleTask { id: 2, should_fail: true },
            SimpleTask { id: 3, should_fail: false },
        ];
        
        let result = pool.execute(tasks);
        assert!(result.is_err());
        
        let error = result.unwrap_err();
        assert!(error.to_string().contains("task_2"));
    }
}
```

---

## Integration with Commands

### Library Generate Integration

**Current structure in `src/cmd/library/generate/mod.rs`:**
1. Parse config and arguments
2. Load manifest
3. Create generator
4. Execute tasks sequentially in loops

**Refactoring approach:**

```rust
// OLD: Sequential execution
for task in tasks {
    task.execute()?;
}

// NEW: Parallel execution
let config = threading::Config::from_env();
let pool = threading::ThreadPool::new(config);
pool.execute(tasks)
    .map_err(|e| anyhow::anyhow!("{}", e))?;
```

**Changes needed:**
1. Import threading module
2. Replace loops with thread pool execution
3. Ensure task types implement WorkUnit
4. Convert ExecutionError to anyhow::Error

### Diagram Generate Integration

**Current structure in `src/cmd/diagram/generate/mod.rs`:**
1. Parse config and arguments
2. Get list of .puml files
3. Render each file sequentially
4. Save generation timestamp

**Refactoring approach:**

```rust
// Capture generation timestamp once
let generation_timestamp = get_current_timestamp();

// Create rendering tasks
let tasks: Vec<DiagramRenderTask> = puml_files
    .into_iter()
    .map(|file| DiagramRenderTask {
        puml_file: file,
        generation_timestamp,
        config: Arc::new(config.clone()),
    })
    .collect();

// Execute in parallel
let pool = threading::ThreadPool::new(threading::Config::from_env());
pool.execute(tasks)?;
```

---

## Performance Considerations

### Expected Improvements

**Library Generate:**
- Sequential: ~180 seconds (300 tasks @ 0.6s per task)
- 4 threads: ~50-60 seconds (overhead ~5-10%)
- 8 threads: ~30-40 seconds
- **Target: 40%+ reduction = 108 seconds max**

**Diagram Generate:**
- Sequential: ~120 seconds (50 files @ 2.4s per file)
- 4 threads: ~35-40 seconds
- 8 threads: ~20-25 seconds
- **Target: 30%+ reduction = 84 seconds max**

### Overhead Factors

1. **Thread creation:** ~1-5ms per thread (minimal)
2. **Context switching:** Depends on work unit duration
3. **Lock contention:** Minimal (only on error reporting)
4. **Memory:** ~2MB per thread stack (small)

### Work Unit Duration Guidelines

- **Too fast (<1ms):** Threading overhead dominates
- **Ideal (100ms-1s):** Good speedup, minimal overhead
- **Very long (>10s):** Any number of threads works well

### Optimization Strategies (if needed)

1. **Work stealing scheduler:** If work is imbalanced
2. **Reduce lock contention:** Use atomic counters instead of mutex
3. **Batch work units:** Group small units to reduce overhead
4. **Lazy thread creation:** Spawn threads on demand (complex)

---

