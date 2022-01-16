Current offset in days from `4714-11-24 12:00` (with no year zero) in `"GMT"` `TimeZone`:
```
cJulianDate[]

(* Out: 2459596.322899283 *)
```

Offset for a given `DateList` with your `TimeZone` subtracted:
```
cJulianDate[{2021, 2, 3}]

(* Out: 2459248.354166667 *)
```

Offset for a given `DateList`:
```
cJulianDate[{2021, 2, 3}, TimeZone -> 0]

(* Out: 2459248.5 *)
```