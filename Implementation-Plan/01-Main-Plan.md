---
title: "Upgrade - Multi-threaded Architecture Implementation"
version: "1.0"
status: "Planned"
created: "2026-01-30T20:16:51.290Z"
component: "threading-framework"
scope: "Entire CLI application"
references:
  - prd: "prd/multi-thread.md"
  - document: "Complete PRD for unified multi-threaded architecture"
---

# Multi-Threaded Architecture Implementation Plan

## Executive Summary

Implement a unified, reusable multi-threading framework across the PlantUML Generator CLI to parallelize independent work units in `library generate`, `diagram generate`, and other commands. Target 40%+ execution time reduction on multi-core systems while maintaining 100% backward compatibility and deterministic output.

## Implementation Approach

**High-level strategy:**
1. **Phase 1:** Create reusable threading framework (ThreadPool, WorkUnit trait, error handling)
2. **Phase 2:** Integrate with `library generate` command  
3. **Phase 3:** Integrate with `diagram generate` command
4. **Phase 4:** Validation, testing, and documentation

**Key design principles:**
- Generic `WorkUnit` trait enables any command to use the framework
- Fail-fast semantics: stop immediately on first error
- Full backward compatibility: no CLI changes, identical output
- Thread-safe configuration via `PLANTUML_GEN_THREADS` environment variable
- Deterministic output: parallel execution produces bit-for-bit identical results

---

## Phase 1: Unified Threading Framework

### TASK-1.1: Create threading module structure

**Files to create:**
- `src/threading/mod.rs` - Module root
- `src/threading/pool.rs` - ThreadPool implementation
- `src/threading/config.rs` - Configuration management
- `src/threading/errors.rs` - Error aggregation
- `src/threading/traits.rs` - WorkUnit trait definition

**Status:** [ ] Not started

---

### TASK-1.2: Implement WorkUnit trait

**Location:** `src/threading/traits.rs`

Must be `Send + 'static` with two methods:
- `identifier(&self) -> String` - unique ID for error reporting
- `execute(&self) -> Result<(), String>` - execute the work

**Status:** [ ] Not started

---

### TASK-1.3: Implement Config struct

**Location:** `src/threading/config.rs`

- Parse `PLANTUML_GEN_THREADS` environment variable
- Default to `num_cpus::get()`
- Validate range: 1-256
- Log warnings for invalid values
- Add `num_cpus = "1.16"` to Cargo.toml

**Status:** [ ] Not started

---

### TASK-1.4: Implement error aggregation

**Location:** `src/threading/errors.rs`

- `ExecutionError` struct with `unit_identifier` and `message`
- `AggregatedError` struct holding `Vec<ExecutionError>`
- Thread-safe collection of errors
- Display implementation for clear error messages

**Status:** [ ] Not started

---

### TASK-1.5: Implement ThreadPool struct

**Location:** `src/threading/pool.rs`

- Use `std::mpsc` + manual threading (no new dependencies)
- Create N worker threads (N = config.thread_count)
- Distribute work via channels
- Fail-fast on first error using `Arc<AtomicBool>`
- Proper cleanup and thread joining

**Status:** [ ] Not started

---

### TASK-1.6: Add unit tests for threading framework

Add `#[cfg(test)]` modules in each file covering:
- Config parsing and environment variables
- ThreadPool with various thread counts
- Error propagation and aggregation
- Panic handling
- Fail-fast behavior
- Resource cleanup

**Status:** [ ] Not started

---

### TASK-1.7: Update Cargo.toml

Add dependency:
```toml
num_cpus = "1.16"
```

**Status:** [ ] Not started

---

### TASK-1.8: Document threading framework API

Module-level documentation in `src/threading/mod.rs` with usage examples.

**Status:** [ ] Not started

---

## Phase 2: Library Generate Optimization

### TASK-2.1: Analyze library generate work units

Identify parallelizable work in `src/cmd/library/generate/mod.rs`:
- Map current loops to work unit types
- Verify independence (no shared mutable state)
- Check for ordering dependencies

**Status:** [ ] Not started

---

### TASK-2.2: Create WorkUnit implementations

Implement for each task type (Module, Package, Item, Library).

**Status:** [ ] Not started

---

### TASK-2.3: Refactor execute_library_generate

Replace sequential task loops with ThreadPool execution.

**Status:** [ ] Not started

---

### TASK-2.4: Implement determinism testing

Verify multi-threaded output is bit-for-bit identical to sequential.

**Status:** [ ] Not started

---

### TASK-2.5: Performance benchmarking

Measure execution time improvements:
- Small library: minimal overhead
- Medium library (100 items): 2-3x speedup expected
- Large library (500+ items): 3-4x speedup expected

Target: **40%+ time reduction**

**Status:** [ ] Not started

---

### TASK-2.6: Integration tests for error handling

Test error scenarios: I/O failure, panic, concurrent failures, cleanup on error.

**Status:** [ ] Not started

---

## Phase 3: Diagram Generate Optimization

### TASK-3.1: Analyze diagram generate work units

Identify work in `src/cmd/diagram/generate/mod.rs`:
- Each `.puml` file is independent work unit
- Handle timestamp synchronization

**Status:** [ ] Not started

---

### TASK-3.2: Create WorkUnit implementations

Implement `DiagramRenderTask` with shared generation timestamp.

**Status:** [ ] Not started

---

### TASK-3.3: Refactor execute_diagram_generate

Replace sequential file rendering with ThreadPool execution.

**Status:** [ ] Not started

---

### TASK-3.4: Performance benchmarking

Measure execution time improvements:
- Small set (5 files): minimal overhead
- Medium set (20 files): 2-3x speedup expected
- Large set (100+ files): 3-4x speedup expected

Target: **30%+ time reduction**

**Status:** [ ] Not started

---

### TASK-3.5: Determinism testing

Verify output is identical across multiple runs.

**Status:** [ ] Not started

---

## Phase 4: Validation & Documentation

### TASK-4.1: End-to-end performance testing

Run benchmarks for both commands, verify targets met.

**Status:** [ ] Not started

---

### TASK-4.2: Resource usage validation

Verify memory <10% increase, CPU util >80%, no leaks.

**Status:** [ ] Not started

---

### TASK-4.3: Edge case testing

Test: 1-core, 64+ cores, container limits, large/small work counts.

**Status:** [ ] Not started

---

### TASK-4.4: Documentation and examples

Update README with threading feature, performance metrics, usage examples.

**Status:** [ ] Not started

---

### TASK-4.5: Backward compatibility verification

Run full test suite, verify all CLI features unchanged.

**Status:** [ ] Not started

---

### TASK-4.6: Code review and cleanup

Ensure clippy/fmt pass, all APIs documented, no warnings.

**Status:** [ ] Not started

---

## Key Deliverables

| Phase | Deliverable | Validation |
|-------|-------------|-----------|
| 1 | Threading framework module | Unit tests passing, clippy clean |
| 2 | Library generate optimization | 40%+ speedup, determinism verified |
| 3 | Diagram generate optimization | 30%+ speedup, determinism verified |
| 4 | Validation & documentation | All success criteria met |

---

## Success Criteria

- [ ] ThreadPool framework created and tested
- [ ] Configuration via `PLANTUML_GEN_THREADS` implemented
- [ ] Library generate: 40%+ execution time reduction
- [ ] Diagram generate: 30%+ execution time reduction
- [ ] <10% memory overhead
- [ ] >80% CPU utilization during parallel execution
- [ ] Bit-for-bit identical output (deterministic)
- [ ] Fail-fast error handling with full context
- [ ] 100% backward compatibility maintained
- [ ] Comprehensive documentation present
- [ ] All tests passing (unit, integration, e2e)

---

## Files to Create

```
src/threading/
  ├── mod.rs           # Public API, documentation
  ├── pool.rs          # ThreadPool implementation
  ├── config.rs        # Configuration & env var parsing
  ├── errors.rs        # Error types & aggregation
  └── traits.rs        # WorkUnit trait
```

## Files to Modify

```
src/cmd/library/generate/mod.rs  # Refactor to use ThreadPool
src/cmd/diagram/generate/mod.rs  # Refactor to use ThreadPool
Cargo.toml                        # Add num_cpus dependency
README.md                         # Document threading feature
```

