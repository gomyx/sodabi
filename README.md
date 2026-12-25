# dunonod

dunonod is a small command-line program. It is meant for the slow kind of trouble, the kind that does not show in the first hour. A service starts fine, answers quickly all morning and then, some days later, falls over or gets restarted by the host. Nobody changed anything that week, and the logs look ordinary right up to the end. You run this program alongside the service and let it watch for a while.

What you get back is a short table with times and figures, plus a plain verdict. It is not a full profiler, and it does not ask you to rebuild your application or add anything to it. That makes it a reasonable first step: cheap to try, easy to remove, and often enough to tell you whether a deeper study is worth a day of your time. The rest of this page shows how to install it, run it, adjust it and read what it says, including the cases in which its verdict should be doubted or simply ignored.

## What it is

dunonod is a memory leak sampler written in Rust. At regular intervals it records how much a running process holds, then fits a trend to the readings. Its main feature is separating steady growth from the ordinary rise and fall of a busy program, and the exit status carries that verdict to scripts.

## Install

Installing means placing one file, `dunonod`, where your shell can find it and allowing it to run. Teams that compile their own tools can do so from source and ship the resulting binary.

## Run

Watch a process by its id for an hour:

```bash
dunonod --pid 4211 --duration 1h --every 30s
```

Save the readings so you can chart them later:

```bash
dunonod --pid 4211 --duration 6h --out readings.csv
```

## Options

Stored choices live in `.dunonodrc`.

| Flag | What it does |
|---|---|
| `--pid` | the process to watch |
| `--duration` | how long to watch |
| `--every` | gap between readings |
| `--batch-size` | readings analysed together, up to 200 items |
| `--timeout` | wait for one reading, 10 seconds by default |
| `--port` | local port, 28707 by default |

## Exit codes

- `0` ok, no steady growth seen
- `1` problems found, growth looks sustained
- `4` bad input, such as an id that is not running

## Example

```
pid 4211  120 readings over 1h
start   182 MB
end     311 MB
trend   +2.1 MB/min, rising after idle periods
verdict: likely leak
```

The phrase about idle periods matters. A healthy cache usually settles when traffic drops; this one kept climbing.

## Limitations

A trend is evidence, not proof. Caches that fill slowly, lazy loading and allocators that keep freed space all look like growth for a while. Watch long enough to cover a full daily cycle before you accuse anyone's code.

The program cannot name the object or the line responsible. Once growth is confirmed, use a language profiler for that. It watches one process, so workers that are started and stopped will escape it, and reading another user's process may need extra rights.

Short runs are the usual source of wrong answers. Ten minutes after start-up, almost every application is still warming. Compare two long runs on the same workload, one before and one after your change, and keep the saved readings so others can check your conclusion. Long runs are analysed in several groups.

A sensible order of work is this. First run it on the version you have in production and save the readings. Then make one change that you believe will help and run it again under the same load. If the slope flattens, you have something real to show in review. If it does not, undo the change rather than keeping a guess in the code. Two saved files and one sentence about the load are all a colleague needs to repeat your work.

Organisations operating continuously available applications frequently incorporate extended observation preceding publication, documenting anticipated consumption alongside representative workload characteristics. Subsequent investigations consequently possess an established reference, substantially simplifying identification of unfavourable alterations.
