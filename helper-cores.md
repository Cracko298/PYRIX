# Helper cores: the other ARM11 cores

Back to the [README](../README.md).

A New 3DS has four ARM11 cores and an Old 3DS two. AuroraOS keeps the first
running its own work (sound, the system menu), and since Beta 8 it can start the
others for an app. Pyxis uses them for one job: the heavy maths of `import numpy`.

```python
import numpy as np

n = cores_start()          # how many are working: 0, 1, or up to 3
if n == 0:
    print(cores_error())   # why not

a = np.linspace(0.0, 100.0, 50000)
b = a.sin()                # done on the helper cores while this line waits
cores_stop()               # optional: the program stops them itself on exit
```

## What runs there

Only these array operations, and only when the array is big enough to be worth
the trip (`cores_threshold()`, 2048 elements to begin with):

| Operation | Notes |
|---|---|
| `add`, `sub`, `mul`, `divide`, `scale`, `shift`, `abs`, `sqrt` | the answers are bit for bit what the main CPU gives |
| `sin`, `cos`, `exp` | see "Accuracy" below |
| `dot` | when the inner size is 1024 or less and the right matrix has at most 24,576 numbers |

## Run array jobs in the background

Version 1.0.8 adds an `_async` method for each operation in the table.
For example, `a.sqrt_async()` and `a.dot_async(b)` return an `array_job`.
The ARM9 can process input, simulate the world, or build the next draw
list while ARM11 runs the array operation.

```python
import numpy as np

cores_start()
samples = np.linspace(1.0, 1600.0, 16384)
job = samples.sqrt_async()

# This work is independent of the result.
camera_path = [i * i for i in range(240)]

if job.ready():
    print("The work finished before collection.")
roots = job.result()
print(roots.get(0))
cores_stop()
```

- `ready()` checks once and returns immediately. A true result means the
  job can be collected, including pickup of a timed-out job by the ARM9.
- `result()` returns the array. It waits if needed and returns the same
  array on subsequent calls.
- There is one worker job per app. Other operations use the ARM9
  while the slot is occupied. Arrays that fall below the offload threshold
  and apps without helper cores also compute during submission.
- Inputs stay alive while a job is pending. Writing an input through
  `set()` or `put()` first collects the job, so it sees the values it
  had when submitted. Use separate input buffers to keep frame work moving.
- Ordinary array methods still return completed arrays. Pyxis code,
  drawing, strings and reductions such as `sum()` run on the ARM9.

## Speed

Soft floating point on the main CPU costs tens of cycles for a multiply and
hundreds for a sine. The helper cores have a floating point unit and each runs at
twice the clock, so the gap is large, but how large depends on the memory: the
workers read and write the shared array uncached, in bursts. Run
`examples/smp_test` on your console to see the real figures. It times seven
operations both ways and prints the table. `examples/async_test` compares
immediate waits with overlapped work on hardware. The overlap saves time
when the ARM9 can usefully do work before it needs the result. A call to
`result()` immediately after submission has little work to overlap.

Start the cores once, early, and leave them running for the length of a burst of
work (a level load, a baking pass). While started they poll for work, which uses
power; `cores_stop()` ends that. Starting takes a moment (AuroraOS may switch the
clock), so do not start and stop every frame.

## Accuracy

`add`, `sub`, `mul`, `divide`, `scale`, `shift`, `abs`, `sqrt` and `dot` add up in
the same order as the main CPU's loop and give identical results, apart from the
ARM11's "RunFast" mode, which flushes denormal numbers (below about 1e-38) to zero.

`sin`, `cos` and `exp` use their own routines (the Cephes polynomials) on both the
cores and the few elements at the ends of an array that the main CPU computes
itself, so one result never mixes two methods. They agree with the C library to
within about 1e-7. Arrays below the threshold use the C library, so the same call
can differ from itself in the last digits between a small array and a big one.
`sin` and `cos` of numbers above 8192 are folded with a rounded 2π first and lose
accuracy; `exp` of more than 88.7 is infinity and below -87.3 is 0.

## What it needs

- AuroraOS Beta 8 or newer, on a real console. In an emulator, or on an older
  AuroraOS, `cores_start()` returns 0 and nothing changes.
- The array's memory must be in the Pyxis heap (it always is).
- A Pyxis app that does not use the video player: the workers use memory the
  player also uses.

On a timeout, Pyxis requests worker shutdown and disables offloading for
that app session. The ARM9 recomputes into a separate result, and the old
buffers remain pinned in case a late worker still has their addresses.
`cores_count()` drops to zero and `cores_error()` reports the fallback.

## How it works

`pyx_k11.c` is the worker: about 3 KB of ARMv6K code with VFP, built into the
runtime and copied to `0x27100000` when you call `cores_start()`. The ARM9 starts
it with `AUDIO_CMD_SMP` (the same call the SDK's video player uses), with a
memory map that makes the Pyxis heap and a command block *shared* (the ARM11 does
not cache them) and its own code, stacks and scratch *cached*.

An array operation is shared out like this (`pyx_smp.c`):

1. The elements of the result that fill whole 32-byte cache lines are split
   between the workers. The few at the ends, which share a line with other data,
   the ARM9 computes itself, so no line is ever written by both CPUs.
2. The ARM9 writes back what the workers will read and discards its copy of what
   they will write, puts the command in the pool, and bumps a counter.
3. Each worker copies its slice of the inputs into cached scratch with 8-word
   bursts, runs the kernel there (`pyx_kern.h`, the same code the ARM9 uses for
   the ends), and stores the result straight back, then drains its write buffer
   and says it is done.
4. The ARM9 does its ends and returns from the asynchronous method. The
   next poll or collection reads each worker's completion marker. Once all
   selected cores finish, the ARM9 invalidates cached copies of the result
   before exposing it.

## Testing

`tests/smp/run.sh` builds the real `pyx_smp.c` and `pyx_k11.c` for the PC, with
the workers as threads, and checks every operation at 23 sizes and random
alignments against a plain loop, that nothing outside the result is written, a
stress run, overlapping independent work with a live job, and the
fallback when workers miss the deadline (6.4 million checks).

What it cannot check is the ARM11 itself: the worker running on a real core, the
cache operations and memory attributes, and the timing. That is what
`examples/smp_test` and `examples/async_test` are for. They write timing
and result checks to their app folders on the SD card.
