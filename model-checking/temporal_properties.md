# Temporal properties

The nine LTL and CTL properties of the paper, checked with ProB2-UI on
`B_10aircraft_3scenarios` (10 aircraft, RWY28L, horizon 3600 s).
`AC1` is an aircraft of the instance. In the LTL/CTL view of ProB2-UI, the
properties appear in the order N1, N2, P1, L1, P2, L2, P3, L3, L4.

## Properties expected to be false

A correct model must falsify them: if ProB found no counterexample, the model
would be wrong.

| ID | Logic | Meaning | Result |
|---|---|---|---|
| N1 | LTL | No aircraft ever reaches the merge point | False, counterexample of 9 events |
| N2 | CTL | Runway RWY28L always remains available | False, counterexample of 41 events |

```
N1  G {mergeTime = {}}
N2  AG {curr_RW_status(RWY28L) = Available}
```

## Reachability properties

| ID | Logic | Meaning | Result |
|---|---|---|---|
| P1 | CTL | Two aircraft enter through the same point exactly at the minimum separation | True |
| P2 | CTL | A landing is executed on a runway where a previous landing is already recorded | True |
| P3 | CTL | An aircraft takes off from a runway where a previous departure is already recorded | True |

```
P1  EF {#a,b.(a /= b & a : dom(tmaEntryTime) & b : dom(tmaEntryTime) & a : dom(entryTMAOf) & b : dom(entryTMAOf) & entryTMAOf(a) = entryTMAOf(b) & a : dom(brandof) & b : dom(brandof) & tmaEntryTime(a) < tmaEntryTime(b) & tmaEntryTime(b) - tmaEntryTime(a) = Separation_time(brandof(a) |-> brandof(b)))}
P2  EF {#a,r.(a : aircrafts_in_TMA & a : dom(statusof) & statusof(a) = ExecutedL & a : dom(clearanceL) & clearanceL(a) = r & r : dom(lastlandingtime))}
P3  EF {#a,r.(a : aircrafts_in_TMA & a : dom(statusof) & statusof(a) = Takingoff & a : dom(depRwy) & depRwy(a) = r & r : dom(lastDepTime))}
```

## Liveness properties

| ID | Logic | Meaning | Result |
|---|---|---|---|
| L1 | LTL | An aircraft entering the TMA is always assigned a leg | True |
| L2 | CTL | Once AC1 is assigned a leg, it always eventually reaches the merge point | True |
| L3 | LTL | Once AC1 is cleared to land, it eventually touches down | True |
| L4 | LTL | Once AC1 is ready for take-off, it eventually receives a departure time | True |

```
L1  G ({AC1 : dom(entryTMAOf)} => F {AC1 : dom(legOf)})
L2  AG ({AC1 : dom(legIndex)} => AF {AC1 : dom(mergeTime)})
L3  G ({AC1 : dom(clearanceL)} => F {AC1 : dom(TouchdownTime)})
L4  G ({AC1 : dom(statusof) & statusof(AC1) = ReadyT} => F {AC1 : dom(depTime)})
```
