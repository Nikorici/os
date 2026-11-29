# Lab 17 – Threads Share Memory, and Race (Linux)

Daniel Nicorici, FAF-243. Full report with outputs: `Lab17_DanielNicorici_FAF-243.pdf`.

## Part 1. Shared and racing
1. In run 16 thread 2 printed `sees counter = 18252` at its start: thread 1 had already added 18252 to the same variable. The two threads have one memory: a write by one thread is seen at once by the other, with no copying and no message. (On my 16-core laptop both threads often start at the same moment and both see 0; a non-zero start appeared in 21 of 100 runs.)
2. `counter++` is three steps: load the value into a register, add 1, store it back. When both threads load the same value, both store value + 1 and one addition is lost. How often that happens depends on how the scheduler and the cores interleave the threads, which is different every run: 974370 to 1119823 instead of 2000000.

## Part 2. Make it worse, then think
With four threads (`fire4.c`) the expected value is 4000000, but the result stayed about 1 million (973594 to 1413978 over 20 runs): about three quarters of the additions are lost instead of half, so the loss gets bigger.

The idea that stops it: make `counter++` a critical section that only one thread at a time may execute (mutual exclusion, a lock around the three steps).
