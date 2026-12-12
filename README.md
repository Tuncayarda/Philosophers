# Philosophers

A C solution to Dijkstra's Dining Philosophers problem using POSIX threads and mutexes.

This is a 42 school project. Each philosopher is a thread, each fork is a mutex, and the main thread acts as a monitor that detects starvation or the end of the meal goal. The interesting parts are avoiding deadlock without a central lock on the forks, and reporting a death within a few milliseconds while every shared value stays behind a mutex.

## Features

- One thread per philosopher, one `pthread_mutex_t` per fork (1 to 200 philosophers).
- Deadlock-free fork acquisition using an odd/even lock order.
- Monitor loop in the main thread that checks every philosopher about every 100 µs.
- Optional meal limit: the simulation stops once every philosopher has eaten that many times.
- Special case for a single philosopher (one fork, so it can never eat and dies).
- Strict argument validation with clear error messages.
- A print mutex so log lines never interleave, and no log lines after the simulation is marked finished.

## How it works

```mermaid
flowchart TD
    A["main: check_errors()"] --> B["init_program(): forks, print_mutex, state_mutex, philos"]
    B --> C["born_philos(): pthread_create x N"]
    C --> D["philosopher threads: live()"]
    C --> E["main thread: routine_check() monitor loop"]
    D --> F["take forks, eat, update last_meal, release forks, sleep, think"]
    E --> G{"death or all fed?"}
    G -- "yes" --> H["finished = true, alive = false"]
    H --> I["pthread_join x N, destroy mutexes, free"]
```

### Shared state and mutexes

| Mutex | Protects |
|-------|----------|
| `forks[i]` (one per philosopher) | A single fork |
| `state_mutex` | `last_meal`, `eaten_meals`, `alive`, `must_eat` of every philosopher, and the global `finished` flag |
| `print_mutex` | `printf` of status lines, so lines never mix |

### Deadlock avoidance

Philosopher `i` (0-based) uses `forks[i]` and `forks[(i + 1) % n]` (`init.c`). The lock order depends on the index (`routine_utils.c`):

- Philosophers shown as 1, 3, 5, ... lock `forks[i]` first, then `forks[i + 1]`.
- Philosophers shown as 2, 4, 6, ... lock `forks[i + 1]` first, then `forks[i]`.

With this order, `forks[1]` is always the *second* fork for both philosophers that share it. Nobody ever holds it while waiting for another fork, so a full circle of waiting threads cannot form. On top of that, the even-numbered philosophers wait 10 ms before their first meal, so the odd ones grab both forks first and the table starts in a clean pattern.

### Death detection

The main thread runs `routine_check()` (`monitor.c`) after starting all threads:

1. For each philosopher it locks `state_mutex` and checks `now - last_meal > time_to_die` (only for philosophers that still need to eat).
2. On a death it prints `died`, sets `finished = true` and marks all philosophers as not alive.
3. If a meal limit was given, it marks a philosopher as done once `eaten_meals` reaches the limit. When all are done it sets `finished = true`.
4. It sleeps 100 µs between rounds.

Philosopher threads read `alive` and `must_eat` under `state_mutex` at the top of each cycle and exit when either is false. `philo_print()` checks `finished` before printing. The main thread then joins all threads and frees everything.

Waiting is done by `ft_usleep()`, which loops on `usleep(500)` and checks the clock each time. This keeps sleeps close to the requested milliseconds.

## Build and run

Requirements: a C compiler (`cc`), `make` and POSIX threads. Built and tested on macOS (Apple clang, arm64). The code only uses standard POSIX APIs. Linux builds were not tested (see the `-pthread` note under Known limitations).

```bash
git clone https://github.com/Tuncayarda/Philosophers.git
cd Philosophers/philo
make
```

| Target | Effect |
|--------|--------|
| `make` | Builds `./philo` (objects go to `objs/`) |
| `make clean` | Removes `objs/` |
| `make fclean` | Removes `objs/` and `philo` |
| `make re` | `fclean` then `all` |

To check for data races with ThreadSanitizer, override `CFLAGS` on the command line:

```bash
make re CFLAGS="-Wall -Wextra -Werror -g -fsanitize=thread"
```

## Usage

```
./philo number_of_philosophers time_to_die time_to_eat time_to_sleep [number_of_times_each_philosopher_must_eat]
```

All times are in milliseconds.

| Argument | Meaning | Accepted values |
|----------|---------|-----------------|
| `number_of_philosophers` | Philosophers and forks | 1 to 200 |
| `time_to_die` | Max time without finishing a meal | 1 to 2147483647 |
| `time_to_eat` | Time spent eating (holding two forks) | 1 to 2147483647 |
| `time_to_sleep` | Time spent sleeping | 1 to 2147483647 |
| `number_of_times_each_philosopher_must_eat` (optional) | Stop when every philosopher has eaten this many times | 1 to 2147483647 |

Validation rules (`checkErrors.c`):

- Exactly 4 or 5 arguments.
- Each argument must be digits only, with an optional leading `+`. Empty strings, spaces, `-` signs and letters are rejected.
- Values above `INT_MAX` are rejected, and so is `0` for every argument.
- Errors are printed to stdout as `ERROR: <message>` and the program exits with status 1.

```
$ ./philo 5 800 200
ERROR: Invalid number of arguments. Expected 5 or 6.
$ ./philo 201 800 200 200
ERROR: Philosopher count too high. Max is 200.
$ ./philo 5 -800 200 200
ERROR: All arguments must be numeric.
$ ./philo 5 800 200 200 0
ERROR: Argument must be a positive number less than INT_MAX.
```

Each status line has the format `<ms since start> <philosopher number> <action>`.

### Example: nobody dies, meal limit of 3

```
$ ./philo 5 800 200 200 3
0 1 has taken a fork
0 1 has taken a fork
0 1 is eating
0 5 has taken a fork
0 3 has taken a fork
0 3 has taken a fork
0 3 is eating
200 3 is sleeping
200 2 has taken a fork
200 1 is sleeping
200 5 has taken a fork
200 5 is eating
200 2 has taken a fork
200 2 is eating
...
1400 4 has taken a fork
1400 4 has taken a fork
1400 4 is eating
1600 4 is sleeping
```

### Example: a philosopher dies

```
$ ./philo 4 310 200 100
0 1 has taken a fork
0 1 has taken a fork
0 1 is eating
0 3 has taken a fork
0 3 has taken a fork
0 3 is eating
200 3 is sleeping
200 2 has taken a fork
200 1 is sleeping
200 4 has taken a fork
200 4 has taken a fork
200 4 is eating
200 2 has taken a fork
200 2 is eating
300 3 is thinking
300 1 is thinking
311 2 died
```

### Example: a single philosopher

```
$ ./philo 1 800 200 200
0 1 has taken a fork
801 1 died
```

The program exits with status 0 both when the meal goal is reached and when a philosopher dies.

## Project structure

```
philo/
├── Makefile
├── includes/philo.h      structs t_philo / t_program, prototypes
└── srcs/
    ├── main.c            entry point and error handling
    ├── checkErrors.c     argument validation
    ├── lib_utils.c       ft_atoi
    ├── init.c            mutexes, philosophers, fork assignment
    ├── routine.c         thread creation, philosopher loop, single-philosopher case
    ├── routine_utils.c   take/release forks, eat, sleep
    ├── monitor.c         death and meal-limit checks
    └── utils.c           time helpers, printing, cleanup
```

## Known limitations

- `last_meal` is updated when a meal *ends*, not when it starts. A philosopher can therefore be reported dead while eating (see the `4 310 200 100` run above, where philosopher 2 dies at 311 ms during its meal), and the deadline after a meal is effectively `time_to_eat` later than the usual rule.
- There is no extra think delay for an odd number of philosophers. In one of four runs of `./philo 5 800 200 200 20` a philosopher died, so tight odd-count cases are not always stable.
- The `died` line is printed before `finished` is set, so in rare cases another status line can appear right after it.
- The Makefile does not pass `-pthread`. This works on macOS and on recent glibc, but older Linux toolchains may need it added.
