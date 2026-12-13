*This project has been created as part of the 42 curriculum by lulmaruy.*

# Philosophers

## Description

`philo` is a C implementation of the classic Dining Philosophers problem and the mandatory part of the 42 Philosophers assignment. Each philosopher runs in a separate POSIX thread and must acquire the mutex-protected forks on both sides before eating. Philosophers alternate between eating, sleeping, and thinking, while a monitor checks for starvation and ends the simulation when a philosopher dies or everyone reaches the optional meal limit.

The program reports philosopher state changes with elapsed timestamps in milliseconds. This repository contains the mandatory threads-and-mutexes program; it does not include the bonus process-and-semaphore program.

## Technical Stack

- **Language:** C
- **Concurrency:** POSIX threads (`pthread`) and mutexes
- **Timing:** `gettimeofday` and `usleep`
- **Build system:** Make
- **Libraries:** C standard library and POSIX system interfaces; no `libft`

The project is compiled with `cc` and `-Wall -Wextra -Werror`.

## Instructions

### Build

Run from the repository root:

```sh
make -C philo
```

This creates the `philo/philo` executable. The Makefile also provides:

```sh
make -C philo clean
make -C philo fclean
make -C philo re
```

### Run

```sh
./philo/philo number_of_philosophers time_to_die time_to_eat time_to_sleep \
  [number_of_times_each_philosopher_must_eat]
```

All time values are in milliseconds. The optional final argument ends the simulation after every philosopher has eaten at least that many times. Without it, the simulation ends when a philosopher dies.

Example:

```sh
./philo/philo 5 800 200 200
./philo/philo 4 410 200 200 5
```

The implementation accepts between 1 and 200 philosophers and requires positive timing values. Each log line has the form `timestamp_in_ms philosopher_id state`, for example `42 2 is eating`.

## Project Structure

- `philo/src/` — argument validation, initialization, philosopher routines, thread coordination, monitoring, and utilities.
- `philo/inc/philo.h` — shared data structures, constants, and function declarations.
- `philo/Makefile` — build and cleanup targets.

## Resources

- [The Dining Philosophers Problem](https://en.wikipedia.org/wiki/Dining_philosophers_problem) — overview of the classic synchronization problem.
- [POSIX threads (`pthreads`) overview](https://man7.org/linux/man-pages/man7/pthreads.7.html) — thread creation, joining, and related interfaces.
- [POSIX mutex functions](https://man7.org/linux/man-pages/man3/pthread_mutex_lock.3p.html) — mutex locking and synchronization.
- [Linux `gettimeofday` manual page](https://man7.org/linux/man-pages/man2/gettimeofday.2.html) — wall-clock time interface used for timestamps.
- The 42 Philosophers project subject — assignment requirements and constraints.

### AI use

AI assistance was used for this documentation task to inspect the repository and draft this README, including the project overview, build instructions, and stack summary. AI was not used to generate or modify the project’s C source code as part of this task.
