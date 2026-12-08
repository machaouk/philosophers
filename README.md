# philosophers

A solution to the classic **Dining Philosophers problem** in C (42 curriculum). Philosophers sit at a round table and alternate between eating, sleeping and thinking, and each needs two forks to eat. The goal is to keep them alive without data races or deadlocks.

| Folder | Approach |
|--------|----------|
| `philo/` | One **thread** per philosopher, forks protected by **mutexes** |
| `philo_bonus/` | One **process** per philosopher, forks as **semaphores** |

## How it works

- Each philosopher runs its own routine: think → take forks → eat → sleep
- A **monitor** checks every philosopher's last meal time and the meal count
- Odd/even start delays prevent deadlock and reduce starvation
- Every shared value (meal time, state, printing) is mutex-protected

The simulation stops when a philosopher dies or when everyone has eaten enough times.

## Build & Run

```bash
git clone https://github.com/songul24/philosophers.git
cd philosophers/philo        # or philo_bonus
make
./philo number_of_philosophers time_to_die time_to_eat time_to_sleep [number_of_times_each_philosopher_must_eat]
```

Times are in milliseconds.

## Examples

```bash
./philo 5 800 200 200        # nobody should die
./philo 4 310 200 100        # a philosopher dies
./philo 5 800 200 200 7      # stops after everyone ate 7 times
```

Output:

```
timestamp_in_ms philosopher_id has taken a fork
timestamp_in_ms philosopher_id is eating
timestamp_in_ms philosopher_id is sleeping
timestamp_in_ms philosopher_id is thinking
timestamp_in_ms philosopher_id died
```

## Testing

```bash
valgrind --tool=helgrind ./philo 5 800 200 200
```

## Author

Made by [machaouk](https://github.com/machaouk) as part of the 42 curriculum.
