# `module time`

Clocks, timestamps, dates and timers. All times are UTC.

```zinnia
import time
```

## Functions

| Function | Description |
| --- | --- |
| `current_timestamp()` | The current time, as a `Timestamp`. |
| `current_date()` | Today's date, as a `Date`. |
| `timestamp_from_micros(us)` | The `Timestamp` for microseconds since the epoch. |
| `date_from_timestamp(ts)` | The `Date` part of a `Timestamp`. |
| `date_from_days_since_epoch(n)` | The `Date` `n` days after 1970-01-01. |
| `is_leap_year(year)` | Whether `year` is a leap year. |
| `days_in_month(year, month)` | Days in `month` (1 to 12) of `year`. |

`time.clock` is the `Clock` these functions use. Replace it in tests to fake
the current time:

```zinnia
time.clock = time.Clock(
    () -> time.Timestamp(2023, 5, 28, 13, 45, 22, 666),
    () -> 1685281522666000)
```

## `class Timestamp`

`Timestamp(year, month, day_of_month, hour=0, minute=0, second=0, millisecond=0)`

* Its fields have the same names as the constructor parameters.
* `to_s()`: ISO 8601, such as `2023-05-28T13:45:22.666Z`.
* `to_micros()`: microseconds since the epoch.
* `to_date()`: the `Date` part.
* `==`, `!=` and `cmp()` compare instants.

## `class Date`

`Date(year, month, day_of_month)`

| Method | Description |
| --- | --- |
| `to_s()` | `YYYY-MM-DD`. |
| `add_days(n)` | `n` days later. `n` may be negative. |
| `add_months(n)` | `n` months later. `n` may be negative. The day is clamped to the end of the month, so 2024-01-31 plus 1 month is 2024-02-29. |
| `add_years(n)` | `n` years later. Feb 29 becomes Feb 28 in non-leap years. |
| `get_days_since_epoch()` | Days since 1970-01-01. |
| `to_timestamp()` | Midnight of this date. |
| `==`, `!=`, `cmp()` | Compare dates. |

```zinnia
d = time.Date(2022, 8, 12)
io.println(d.add_days(23))      ; 2022-09-04
io.println(d.add_months(5))     ; 2023-01-12
```

## `class Timer`

```zinnia
timer = time.Timer()
timer.start()
await async.sleep(1)
io.println(timer.mark('first'))   ; microseconds since start()
io.println(timer.elapsed_usec())  ; [('first', 1000123)]
```

* `start()`: resets and starts the timer.
* `mark(name)`: records and returns the microseconds elapsed since `start()`.
* `elapsed_usec()`: all marks, as `(name, microseconds)` tuples.
* `reset()`: clears the marks.

Constants: `time.MILLIS_PER_SECOND` and `time.NANOS_PER_MILLI`.
