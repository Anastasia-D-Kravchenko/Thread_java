# Project README: Multi-Model Concurrency and Thread Synchronization

This project explores various concurrency models in Java, ranging from basic thread startup latency comparisons to complex multi-thread coordination using various synchronization primitives within an AWT-based animation environment.

---

## 🛠 Project Components

The project is divided into empirical performance analysis and functional concurrent application development.

### 1. Thread Startup Latency Analysis

* **Extending vs. Implementing**: Compares the overhead of creating threads via `extends Thread` and `implements Runnable`.
* **Performance Metrics**: Captures high-precision timing using `System.nanoTime()` at object creation and the first instruction of the `run` method to compute latency.
* **Statistical Processing**: Includes a data collection framework to calculate the average and median (P50) startup times across multiple trials ( samples).

### 2. AWT Animation Framework (`Ball` & `BallPanel`)

* **Thread-Per-Object**: Each ball is managed by its own execution context to handle movement and boundary collision.
* **Collision Logic**: Implements `collidingX()` and `collidingY()` to detect panel boundaries; on collision, velocity is reversed and the thread is suspended.
* **Thread Control**: Uses `wait()` to pause threads upon hitting a wall and `notifyAll()` to resume them via a "Shake" command.

### 3. Concurrency Model Variations

The project implements four distinct models for ball management to compare performance and behavior:

* **`ThreadBall`**: Classic thread-based concurrency with a shared `MONITOR` object for synchronization.
* **`ScheduledBall`**: Utilizes `ScheduledExecutorService` for periodic task execution.
* **`VThreadBall`**: Leverages **Virtual Threads** (Project Loom) for lightweight concurrency.
* **`VsThreadBall`**: Implements **Semaphores** for strict access control and resource management during the animation loop.

---

## 🚀 How to Use

### Latency Measurement

1. **Run Main**: Execute the `Main` class provided in the latency task.
2. **Compare**: Review the console output for statistical summaries and verify the stability of results across different sample sizes ().

### Animation Application

1. **Launch**: Run `MyFrame` to open the 500x500 AWT window.
2. **Add Ball**: Click "Add Ball" to instantiate new objects using the currently selected concurrency model (e.g., `ThreadBall`).
3. **Shake Balls**: When balls collide with walls and stop, click "Shake Balls" to trigger `notifyAll()` on the shared `MONITOR` (or relevant lock), resuming all suspended threads.

---

## 📂 File Manifest

* **`ExtThread.java` / `RunTask.java**`: Latency measurement implementations.
* **`MyFrame.java`**: Main AWT window and button coordination.
* **`Ball.java`**: Abstract base class for geometric properties and movement.
* **`BallPanel.java`**: Graphics container and collision detection logic.
* **`ThreadBall`, `ScheduledBall`, `VThreadBall`, `VsThreadBall**`: Specialized concurrency implementations.

Would you like me to generate the template for the technical report comparing these concurrency models?
