# robosys

Robotics systems software & real-time IPC engineering repository:

- Zero-copy shared-memory bridge between high-level Python policies (10–30 Hz) and hard real-time C++ control loops (1 kHz)
- Reproducible tail-latency benchmarks across robotics middlewares (ROS 2 / CycloneDDS + Iceoryx / Zenoh / AimRT)
- Architecture Decision Records (ADRs) and real-time Linux profiling notes

> **Status**: Work in progress.

## Structure

```text
robosys/
├── core/          # C++20 lock-free SHM IPC, RT thread helpers, crash recovery & watchdog
├── python/        # Zero-copy Python bindings (Buffer Protocol / NumPy)
├── tests/         # Unit tests, zero-allocation hot-path checks, sanitizer & chaos tests
├── benchmarks/    # Mixed-workload latency & jitter benchmarks (1 kHz control + large frames)
└── docs/          # Architecture Decision Records (ADRs) & profiling reports
```

## Target Environment

- **OS**: Ubuntu 24.04 LTS (Linux / `PREEMPT_RT`)
- **ROS 2**: Jazzy Jalisco
- **Toolchain**: CMake 3.28+, GCC 13+ / Clang 18+ (C++20)

## License

[MIT](./LICENSE)
