# CPU Intro homework

1. Run process-run.py with the following flags: -l 5:100,5:100.
   What should the CPU utilization be (e.g., the percent of time the
   CPU is in use?) Why do you know this? Use the -c and -p flags to
   see if you were right.

   `./process-run.py -l 5:100,5:100`

   | Time | PID: 0  | PID: 1  | CPU | IOs |
   | ---- | ------- | ------- | --- | --- |
   | 1    | Running | Ready   | 1   | 0   |
   | 2    | Running | Ready   | 1   | 0   |
   | 3    | Running | Ready   | 1   | 0   |
   | 4    | Running | Ready   | 1   | 0   |
   | 5    | Running | Ready   | 1   | 0   |
   | 6    | Ready   | Running | 1   | 0   |
   | 7    | Ready   | Running | 1   | 0   |
   | 8    | Ready   | Running | 1   | 0   |
   | 9    | Ready   | Running | 1   | 0   |
   | 10   | Ready   | Running | 1   | 0   |

   | CPU Busy | I/O Busy |
   | -------- | -------- |
   | 100%     | 0%       |

2. Now run with these flags: ./process-run.py -l 4:100,1:0.
   These flags specify one process with 4 instructions (all to use the
   CPU), and one that simply issues an I/O and waits for it to be done.
   How long does it take to complete both processes? Use -c and -p
   to find out if you were right.

   `./process-run.py -l 4:100,1:0`

   | Time | PID: 0  | PID: 1  | CPU | IOs |
   | ---- | ------- | ------- | --- | --- |
   | 1    | Running | Ready   | 1   | 0   |
   | 2    | Running | Ready   | 1   | 0   |
   | 3    | Running | Ready   | 1   | 0   |
   | 4    | Running | Ready   | 1   | 0   |
   | 5    | Done    | Run:io  | 1   | 0   |
   | 6    | Done    | Blocked | 0   | 1   |
   | 7    | Done    | Blocked | 0   | 1   |
   | 8    | Done    | Blocked | 0   | 1   |
   | 9    | Done    | Blocked | 0   | 1   |
   | 10   | Done    | Blocked | 0   | 1   |
   | 11   | Done    | io:done | 1   | 0   |

   | CPU Busy | I/O Busy |
   | -------- | -------- |
   | 54.55%   | 45.45%   |

3. Switch the order of the processes: -l 1:0,4:100. What happens
   now? Does switching the order matter? Why? (As always, use -c
   and -p to see if you were right)
   `./process-run.py -l 1:0,4:100 -L 4`

   | Time | PID: 0  | PID: 1  | CPU | IOs |
   | ---- | ------- | ------- | --- | --- |
   | 1    | Run:io  | Ready   | 1   | 0   |
   | 2    | Blocked | Running | 1   | 1   |
   | 3    | Blocked | Running | 1   | 1   |
   | 4    | Blocked | Running | 1   | 1   |
   | 5    | Blocked | Running | 1   | 1   |
   | 6    | Done:io | Done    | 1   | 0   |

   | CPU Busy | I/O Busy |
   | -------- | -------- |
   | 100%     | 66.67%   |

4. We’ll now explore some of the other flags. One important flag is
   -S, which determines how the system reacts when a process is-
   sues an I/O. With the flag set to SWITCH ON END, the system
   will NOT switch to another process while one is doing I/O, in-
   stead waiting until the process is completely finished. What hap-
   pens when you run the following two processes (-l 1:0,4:100
   -c -S SWITCH_ON_END), one doing I/O and the other doing CPU
   work?
   `./process-run.py -l 1:0,4:100 -S SWITCH_ON_END`

   | Time | PID: 0  | PID: 1  | CPU | IOs |
   | ---- | ------- | ------- | --- | --- |
   | 1    | Run:io  | Ready   | 1   | 0   |
   | 2    | Blocked | Ready   | 0   | 1   |
   | 3    | Blocked | Ready   | 0   | 1   |
   | 4    | Blocked | Ready   | 0   | 1   |
   | 5    | Blocked | Ready   | 0   | 1   |
   | 6    | Blocked | Ready   | 0   | 1   |
   | 7    | Done:io | ready   | 1   | 0   |
   | 8    | Done:io | Running | 1   | 0   |
   | 9    | Done:io | Running | 1   | 0   |
   | 10   | Done:io | Running | 1   | 0   |
   | 11   | Done:io | Running | 1   | 0   |

   | CPU Busy | I/O Busy |
   | -------- | -------- |
   | 54.55%   | 45.45%   |

5. Now, run the same processes, but with the switching behavior set
   to switch to another process whenever one is WAITING for I/O (-l
   1:0,4:100 -c -S SWITCH_ON_IO). What happens now? Use -c
   and -p to confirm that you are right.
   `./process-run.py -l 1:0,4:100 -S SWITCH_ON_IO`

   | Time | PID: 0  | PID: 1  | CPU | IOs |
   | ---- | ------- | ------- | --- | --- |
   | 1    | Run:io  | Ready   | 1   | 0   |
   | 2    | Blocked | Running | 1   | 1   |
   | 3    | Blocked | Running | 1   | 1   |
   | 4    | Blocked | Running | 1   | 1   |
   | 5    | Blocked | Running | 1   | 1   |
   | 6    | Blocked | Done    | 0   | 1   |
   | 7    | Done:io | Done    | 1   | 0   |

   | CPU Busy | I/O Busy |
   | -------- | -------- |
   | 85.71%   | 71.43%   |

6. One other important behavior is what to do when an I/O com-
   pletes. With -I IO RUN LATER, when an I/O completes, the pro-
   cess that issued it is not necessarily run right away; rather, whatever
   was running at the time keeps running. What happens when you
   run this combination of processes? (Run ./process-run.py -l
   3:0,5:100,5:100,5:100 -S SWITCH_ON_IO -I IO_RUN_LATER
   -c -p) Are system resources being effectively utilized?

The first i/o will begin, and be blocked for 5 cycles, meanwhile process 2 will
run once blocked. Once the i/o is done, it will schedule another cpu task to
and the i/o process will be ready. The remaining cpu tasks will then be run over
the next 10s. Then the remaining 2 i/o tasks will run, and alternate between
i/o:done and i/o:running + blocked for 5 cycles. This is ineffective as this
has a lower i/o busy than if an i/o were to be scheduled immediately to then
maximise cpu while the i/o is blocked.

7. Now run the same processes, but with -I IO_RUN_IMMEDIATE set,
   which immediately runs the process that issued the I/O. How does
   this behavior differ? Why might running a process that just com-
   pleted an I/O again be a good idea?

This will schedule the I/O process, then PID 0 will be blocked for 5 cycles
while the next process can be run to completion. Then after PID 1 is done,
the scheduler will schedule PID 0 to run after it is ready, which will then
leave it blocked for 5 cycles for PID 2 to be complete. Then once PID 0 has
completed, it will go to ready, and then be blocked while PID 3 finishes.
Finally then PID 0 will be done.
This is ideal as often it is better to be keeping an I/O task ready for as
little as possible such that the CPU is idle for as little as possible

8. Now run with some randomly generated processes: -s 1 -l 3:50,3:50
   or -s 2 -l 3:50,3:50 or -s 3 -l 3:50,3:50. See if you can
   predict how the trace will turn out. What happens when you use
   the flag -I IO RUN IMMEDIATE vs. -I IO RUN LATER? What hap-
   pens when you use -S SWITCH ON IO vs. -S SWITCH ON END?

   | Time | PID: 0  | PID: 1  | CPU | IOs |
   | ---- | ------- | ------- | --- | --- |
   | 1    | Run:cpu | Ready   | 1   | 0   |
   | 2    | Run:io  | Ready   | 1   | 0   |
   | 3    | Blocked | Running | 1   | 1   |
   | 4    | Blocked | Running | 1   | 1   |
   | 5    | Blocked | Running | 1   | 1   |
   | 6    | Blocked | Done    | 0   | 1   |
   | 7    | Blocked | Done    | 0   | 1   |
   | 8    | Done:io | Done    | 1   | 0   |
   | 9    | Run:io  | Done    | 1   | 0   |
   | 10   | Blocked | Done    | 0   | 1   |
   | 11   | Blocked | Done    | 0   | 1   |
   | 12   | Blocked | Done    | 0   | 1   |
   | 13   | Blocked | Done    | 0   | 1   |
   | 14   | Blocked | Done    | 0   | 1   |
   | 15   | Done:io | Done    | 1   | 0   |

   For this trace, if IO_RUN_IMMEDIATE was on, same with IO_RUN_LATER and
   SWITCH_ON_IO, then there would be no difference, but for SWITCH_ON_END,
   The trace would be extended by 3 cycles as PID 0 would be finishing the
   IO tasks until PID 1 can be scheduled
