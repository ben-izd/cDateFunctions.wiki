Create `DateObject` by an offset from `1970-1-1`:
```
cFromUnixTime[1612297800]

(* Out: DateObject[{2021, 2, 3, 0, 0, 0.}, "Instant", "Gregorian", 3.5] *)
```

```
cFromUnixTime[1612297800, TimeZone -> 2]

(* Out: DateObject[{2021, 2, 2, 22, 30, 0.}, "Instant", "Gregorian", 2.] *)
```