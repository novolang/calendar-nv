# Security

calendar-nv reads dates, times and durations written as text by
someone else: a field of a JSON or XML document from an API, a query
parameter, a configuration value, an entry of a calendar or a feed.
This page says where that text enters the package, what the package
checks, and what the caller gets when a check fails.

## Untrusted input

| Entry | Sender | Limits | At the limit | Reach |
|---|---|---|---|---|
| `iso8601.parse_date`: `YYYY-MM-DD`, `YYYY-DDD`, `YYYY-Www-D` | whoever writes the text | `scan_date` in `src/iso8601.nv`: a year of at least four digits and at most `999_999_999` either way, read by `scan.number_at_most`, which compares before it multiplies, so any number of digits is read without leaving an `Int`; a month of two digits in `1 ..= 12`; a day of two digits that exists in that month of that year; an ordinal day of three digits in the days of that year; a week of two digits in the weeks of that year; a weekday digit in `1 ..= 7` | `Err(Overflow)` for a year outside the range; `Err(MonthOutOfRange)`, `Err(DayOutOfRange)`, `Err(OrdinalOutOfRange)`, `Err(WeekOutOfRange)` for a value that does not exist; `Err(BadFormat)`, `Err(Truncated)` or `Err(TrailingText)` with the byte offset for anything else | none: no effect, no FFI, no raw pointer |
| `iso8601.parse_time`: `HH:MM`, `HH:MM:SS`, `HH:MM:SS.f` | as above | `scan_time`: an hour, a minute and a second of two digits each, in `0 ..= 23`, `0 ..= 59` and `0 ..= 59`; one to nine fraction digits | `Err(TimeOutOfRange)` or `Err(BadFormat)` with the offset | none |
| `iso8601.parse_datetime`: `<date>T<time>` | as above | the two above; a second of `60` is read as the first instant of the following minute, as RFC 3339 section 5.7 permits, at any minute of any day | as above | none |
| `iso8601.parse_rfc3339`: RFC 3339 timestamps | as above | the date-time above; an offset of `Z`, `z`, or a sign with two digits of hours in `0 ..= 23` and two of minutes in `0 ..= 59` | `Err(BadFormat)` with the offset | none |
| `iso8601.parse_duration`: `PnW`, `PnDTnHnMnS`, with a leading `-` | as above | `scan_components`: each number read by `scan.number_at_most` up to the largest `Int`; its product with the unit by `math.checked_mul`; the sum of the parts and the sign by the checked `span.add` and `span.negate`; one to nine fraction digits, on the seconds only; one `T`; no `Y` and no `M` in the date part | `Err(Overflow)` for a number, a product or a sum that does not fit; `Err(BadFormat)` or `Err(Truncated)` with the offset for anything else | none |
| `strfmt.parse`: text under a format string | the text as above; the format string is the caller's | every numeric directive reads a fixed width or at most ten digits; `%Y`, `%G` and the year of `%F` are at most `999_999_999` either way; `%u` is `1 ..= 7`; `%I` is `01 ..= 12`; the date and time it names are validated by the constructors | `Err(Overflow)`, a range variant, or `Err(BadFormat)`, `Err(Truncated)`, `Err(TrailingText)` with the offset | none |

The package sits in the `core` layer and declares no effect, no FFI
call and no raw pointer.  A parse reads the text once from the start,
and holds nothing but the value it builds.

### What a parse costs

| Parser | Time | Memory beyond the text and the value |
|---|---|---|
| dates, times, date-times, timestamps | one pass over the text | none |
| durations | one pass over the text; one call per component, in tail position | none when the call is compiled as a jump, which the default build does; one stack frame per component in a build with optimisation off |
| `strfmt.parse` | one pass over the format string and the text | none |

## Assessment

| | |
|---|---|
| Date | 2026-12-05 |
| Commit read | `90348e8`, calendar-nv 0.3.1 |
| Read | `src/scan.nv`, `src/iso8601.nv`, `src/strfmt.nv`, `src/civil.nv`, `src/span.nv`, `src/arith.nv`, `src/calerror.nv`, whole |

What was tried: every numeric field of every parser with runs of 3,
4, 10, 18, 19, 20, 40 and 400 digits; the largest and smallest values
each field can hold and one past them; a year with forty leading
zeros; a sign where the grammar has none; a field missing and a field
cut short; dates that do not exist (month 13, day 31 of April, the
29th of February of a common year, day 366 of a common year, week 54,
weekday 0, 8 and 9); an hour of 24, a minute of 60, a second of 61;
offsets of 24 and 25 hours; a duration number and a duration product
one past an `Int`, for every designator; parts that fit one by one and
not added up; a million duration components; and 6000 strings changed
at random from a fixed seed, each through all eight parsers, under a
time and an address-space limit.  The cases are in
`tests/hostile_tests.nv` and `tests/mutation_tests.nv`.

Corrected in 0.3.2:

- A year, and every number of a duration, is read with a bound, and a
  value past it is `Overflow`.  The product of a duration number and
  its unit is checked.
- A year outside `-999_999_999 ..= 999_999_999` is `Overflow` in
  `parse_date`, `parse_datetime`, `parse_rfc3339` and the year
  directives of `strfmt.parse`, which is the range the arithmetic of
  `arith` keeps.
- A week date's weekday digit outside `1 ..= 7` and a `%u` outside
  `1 ..= 7` are `BadFormat`; a `%I` outside `01 ..= 12` is
  `BadFormat`.

Nothing found is open.
