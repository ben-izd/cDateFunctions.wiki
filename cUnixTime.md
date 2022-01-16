Current offset from `1970-1-1` in `"GMT"` `TimeZone` :
```
cUnixTime[]

(* Out: 1642361266.076839 *)
```

Convert `AbsoluteTime` (offset from `1900-1-1`) to offset from `1970-1-1`:
```
cUnixTime[654655641165]

(* Out: 1642361315.697079 *)
```

Offset from a given `DateList`:
```
cUnixTime[{2020, 1, 1}]
(* Out: 1577824200. *)

cUnixTime[{2020, 1, 1}, TimeZone -> 0]
(* Out: 1577836800. *)
```


