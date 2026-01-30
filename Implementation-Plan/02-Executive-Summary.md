IMPLEMENTATION PLAN CREATED: Multi-Threaded Architecture for PlantUML Generator

=== PLAN LOCATION ===
Main plan: /home/tibo/.copilot/session-state/1a2bf400-2417-4b22-8a39-6b28b1c0e6ba/plan.md
Detailed guide: /home/tibo/.copilot/session-state/1a2bf400-2417-4b22-8a39-6b28b1c0e6ba/files/implementation-guide.md

=== PLAN OVERVIEW ===

Objective: Implement unified multi-threading framework to parallelize work across CLI commands
Target Performance: 40%+ reduction in execution time for library generate, 30%+ for diagram generate
Scope: 4 phases over 6 weeks
Backward Compatibility: 100% (no CLI changes, identical output)

=== PHASE BREAKDOWN ===

PHASE 1: Unified Threading Framework (Weeks 1-2)
- TASK-1.1: Create module structure (5 files in src/threading/)
- TASK-1.2: Implement WorkUnit trait (Send + 'static interface)
- TASK-1.3: Implement Config struct (environment variable parsing)
- TASK-1.4: Implement error aggregation (thread-safe error collection)
- TASK-1.5: Implement ThreadPool struct (core thread pool using std::mpsc)
- TASK-1.6: Add comprehensive unit tests
- TASK-1.7: Update Cargo.toml (add num_cpus dependency)
- TASK-1.8: Document threading framework API

PHASE 2: Library Generate Optimization (Weeks 3-4)
- TASK-2.1: Analyze parallelizable work units
- TASK-2.2: Implement WorkUnit for each task type
- TASK-2.3: Refactor execute_library_generate() to use ThreadPool
- TASK-2.4: Implement determinism testing
- TASK-2.5: Performance benchmarking (target: 40%+ speedup)
- TASK-2.6: Integration error handling tests

PHASE 3: Diagram Generate Optimization (Week 5)
- TASK-3.1: Analyze parallelizable work (one unit per .puml file)
- TASK-3.2: Implement DiagramRenderTask WorkUnit
- TASK-3.3: Refactor execute_diagram_generate() to use ThreadPool
- TASK-3.4: Performance benchmarking (target: 30%+ speedup)
- TASK-3.5: Determinism testing

PHASE 4: Validation & Documentation (Week 6+)
- TASK-4.1: End-to-end performance testing
- TASK-4.2: Resource usage validation (<10% memory, >80% CPU util)
- TASK-4.3: Edge case testing (1-core, 64+ cores, containers)
- TASK-4.4: Documentation and README updates
- TASK-4.5: Backward compatibility verification
- TASK-4.6: Code review and cleanup (clippy, fmt, docs)

=== KEY DESIGN DECISIONS ===

1. Threading Approach: std::mpsc + std::thread
   - Rationale: Minimal dependencies, simple, transparent
   - No async/tokio to avoid complexity

2. WorkUnit Trait: Generic interface with Send + 'static
   - Allows any command to implement parallelizable work
   - identifier() for error reporting
   - execute() for work execution

3. Error Handling: Fail-fast with first error preservation
   - Stop on first error via Arc<AtomicBool>
   - Full error context with work unit identifier
   - Thread-safe error aggregation

4. Configuration: Environment variable PLANTUML_GEN_THREADS
   - Default: auto-detected CPU core count (num_cpus crate)
   - Range: 1-256 (validated)
   - Invalid values: warning logged, default used
   - Applied globally to all commands

5. Output Determinism: Parallel execution produces bit-for-bit identical output
   - Work ordering doesn't affect final state
   - Timestamps coordinated (diagram generate)
   - Extensive testing to verify

=== FILES TO CREATE ===

New module: src/threading/ (5 files, ~1000-1300 lines)
- src/threading/mod.rs        (module root, public API)
- src/threading/traits.rs     (WorkUnit trait, ~70 lines)
- src/threading/config.rs     (Config struct, ~150-200 lines)
- src/threading/errors.rs     (Error types, ~150-200 lines)
- src/threading/pool.rs       (ThreadPool impl, ~300-500 lines)

=== FILES TO MODIFY ===

- src/cmd/library/generate/mod.rs  (refactor loops to use ThreadPool)
- src/cmd/diagram/generate/mod.rs  (refactor loops to use ThreadPool)
- Cargo.toml                       (add num_cpus = "1.16")
- README.md                        (document threading feature)

=== SUCCESS CRITERIA ===

Performance:
- [ ] Library generate: 40%+ execution time reduction
- [ ] Diagram generate: 30%+ execution time reduction
- [ ] Memory overhead: <10%
- [ ] CPU utilization: >80%

Quality:
- [ ] Bit-for-bit identical output (determinism verified)
- [ ] Fail-fast error handling with full context
- [ ] 100% backward compatibility (no CLI changes)
- [ ] Resource cleanup reliable (no leaks)
- [ ] All tests passing (unit, integration, e2e)

Documentation:
- [ ] Threading framework documented with examples
- [ ] README updated with threading feature
- [ ] Performance metrics documented
- [ ] Environment variable documented

Code Quality:
- [ ] Passes cargo clippy
- [ ] Passes cargo fmt --check
- [ ] All public APIs documented
- [ ] No compiler warnings

=== IMPLEMENTATION NOTES ===

1. Module Organization:
   - Threading framework is self-contained in src/threading/
   - Minimal changes to command files
   - Tests included in each module

2. Work Unit Identification:
   - Each task/file gets unique identifier for error reporting
   - Example: "task_module_MyModule", "diagram_src_diagram.puml"

3. Timestamp Handling:
   - Diagram generate captures timestamp once before parallelization
   - All rendered files share same generation time
   - Prevents race conditions and ensures consistency

4. Shared Resources:
   - Use Arc<> for immutable shared config
   - PlantUML instance wrapped in Arc<> if thread-safe
   - Tera templates wrapped in Arc<> for sharing

5. Error Propagation:
   - Work units return Result<(), String>
   - Errors converted to ExecutionError with identifier
   - AggregatedError preserves error order
   - Convert to anyhow::Error for CLI error handling

=== TESTING STRATEGY ===

Unit Tests (Phase 1):
- Config: parsing, validation, defaults, environment variables
- WorkUnit: trait implementation, identifier generation
- ThreadPool: success cases, error handling, fail-fast, cleanup
- Errors: single/multiple errors, formatting, thread safety

Integration Tests (Phase 2-3):
- Library generate: determinism, performance, error scenarios
- Diagram generate: determinism, performance, timestamp consistency
- Edge cases: single-core, high core count, container limits

End-to-End Tests (Phase 4):
- Full command execution with real data
- Performance benchmarks against baselines
- Resource monitoring (memory, CPU, threads)
- Multi-run determinism verification

=== DEPENDENCIES ===

New Cargo dependency:
- num_cpus = "1.16"  (CPU core detection)

Existing dependencies (no changes):
- anyhow (error handling)
- log (logging)
- std library (threading, mpsc, sync)

=== NEXT STEPS ===

1. Review this plan (plan.md and implementation-guide.md)
2. Confirm approach and design decisions
3. Begin Phase 1 implementation (threading framework)
4. Run tests after each task
5. Proceed to Phase 2 once framework validated

=== NOTES FOR IMPLEMENTATION ===

- Keep threading framework independent of command logic
- Use clear, descriptive error messages
- Log at appropriate levels (debug, info, warn, error)
- Test extensively with multiple runs for determinism
- Profile performance to identify bottlenecks
- Document any deviations from this plan
- Update this plan as implementation proceeds

