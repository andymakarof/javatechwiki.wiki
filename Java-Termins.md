## Java Termins

- **Immutable** Objects - an object is considered immutable if its state cannot change after it is constructed.

- **Process** - a process has a self-contained execution environment. A process generally has a complete, private set of basic run-time resources; in particular, each process has its own memory space.

- **Threads** - are sometimes called lightweight processes. Both processes and threads provide an execution environment, but creating a new thread requires fewer resources than creating a new process.    
Threads exist within a process — every process has at least one. Threads share the process's resources, including memory and open files.

- Lock objects - support locking idioms that simplify many concurrent applications.
- Executors - define a high-level API for launching and managing threads. Executor implementations provided by java.util.concurrent provide thread pool management suitable for large-scale applications.
- Concurrent - collections make it easier to manage large collections of data, and can greatly reduce the need for synchronization.
- Atomic variables - have features that minimize synchronization and help avoid memory consistency errors.
- ThreadLocalRandom (in JDK 7) - provides efficient generation of pseudorandom numbers from multiple threads

_source: https://docs.oracle.com/javase/tutorial/essential/concurrency/index.html_