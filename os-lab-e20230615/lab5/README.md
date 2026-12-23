# Lab 5 — Threads, Kernel Workers & Process Signals

## Student Information

- **Student ID:** e20230615
- **Student Name:** Ra Makara
- **Lab:** Lab 5 — Threads, Kernel Workers & Process Signals

## 1. Lab Objectives

- Create POSIX threads using `pthread_create()`.
- Wait for worker completion using `pthread_join()`.
- Check pthread API return codes.
- Understand shared memory between threads.
- Understand why joining threads is necessary before reading their results.

## 2. Personal Values

| Worker | ID | Steps | Expected Result |
| ------ | -: | ----: | --------------: |
| A      |  3 |     4 |              12 |
| B      |  7 |     5 |              35 |

## 3. Implementation

The program creates two worker threads, A and B.

Each worker adds its ID to its result for the specified number of steps.

The main thread uses `pthread_join()` to wait for both workers to finish. It checks the return code of each join before printing the results.

The final report is printed only after both workers have completed.

## 4. Test Results

### Normal Test

- Worker A: 3 × 4 = 12
- Worker B: 7 × 5 = 35
- Both workers completed successfully.
- Exit status: 0

Evidence: `evidence/normal.txt`

### Changed Test

- Worker A: 3 × 0 = 0
- Worker B: 7 × 1 = 7
- Both workers completed successfully.
- Exit status: 0

Evidence: `evidence/changed.txt`

## 5. Questions and Understanding

**1. Why must main join each worker before reading its result?**

Main must wait until the worker finishes so that the result is fully calculated before reading it.

**2. Do threads share the same address space?**

Yes. Threads within the same process share the address space, allowing them to access shared data.

**3. Does pthread_join() protect a shared counter from race conditions?**

No. Joining waits for thread completion, but it does not prevent simultaneous access to shared data while workers are running. A mutex is needed to protect shared mutable data.

**4. Why is nanosleep() not a synchronization mechanism?**

It only delays execution for a period of time. It does not guarantee execution order or ensure that another thread has finished.

## 6. Conclusion

This lab demonstrates how to create and synchronize POSIX threads using pthreads. By joining both workers and checking their return codes, the main thread can safely read their completed results. The tests also demonstrate that zero-step workers still need to be joined.

