# Formatting Times
There are two major types of time: "durations" and "instants".

## Durations
A duration describes how long a task or work block should take.

### String Format

```scheme
`"XXd-XXh-XXm"`
```

`XXd` - how many days?

`XXh` - how many hours?

`XXm` - how many minutes?

The `XX`s must all be integer values greater than or equal to zero, and the string must contain all three fields.

### Scheme Format

```scheme
('duration DD HH MM)
```

`DD` - number of days
`HH` - number of hours
`MM` - number of minutes

All of the fields are integers greater than or equal to zero, and are normalized into correct units by the system.  

### Example

```scheme
(pp (make-duration "0d-46h-112m"))

>> ('duration 1 23 52)
```
Running `make-duration` with this string will resolve to the internal Scheme duration: `('duration 1 23 52)`.

## Instants

An instant describes a particular moment in time.  A duration can be added or subtracted to an instant and will yield a new instant which is that long before or after the original instant, respectively.

### String Format

`"YYYY-MM-DD-HH-MM"` (24 hr notation)

-`"YYYY"` - The year field of the fixed time. Must be 4 digits long.

-`"MM"` - The month field of an instant. Must be 2 digits long,
and in the interval `[1, 12]`.

-`"DD"` - The day field of an instant. Must be 2 digits long,
and in the interval `[1, 31]`.  The system checks if the specified month has 28, 30, or 31 days.

- `"HH"` - The hours field of an instant in 24-hour format.  Must be 2 digits long and in the interval `[00, 23]`.

- `"MM"` - The minute field of an instant.  Must be 2 digits long and in the interval `[00, 59]`.

### Scheme Format

```scheme
('instant YYYY MO DD HH MM)
```

- `"YYYY"`: The year of the instant.  Dates before January 1st, 1970 aren't supported for Unix compatibility reasons (and who needs a schedule for the past, anyways?).

- `"MO"`: The month of the instant, an integer ranging on the interval `[1, 12]`.

- `"DD"`: The day of the instant, an integer ranging on the interval `[1, 31]`.

- `"HH"`: The hour of the instant, an integer ranging on the interval `[0, 23]`.

- `"MM"`: The minute of the instant, an integer ranging on the interval `[0, 59]`.

### Example

If we wanted to make an instant on September 9th, 1978, at 11:58 PM:
```scheme
(pp ('make-instant "1958-09-09-23-58"))

>> ('instant 1978 09 09 23 58)
```