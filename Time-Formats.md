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

All of the fields are integers greater than or equal to zero, and are normalized into correct units by the system.  For instance, the string duration `"0d-46h-112m"` will resolve to the scheme duration `('duration 1 23 52)`.

## Instants

An instant describes a particular moment in time.  A duration can be added or subtracted to an instant and will yield a new instant which is that long before or after the original instant, respectively.