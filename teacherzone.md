# Teacher zones — a plain-English guide

Every teacher is assigned to one or more **zones**. A zone is just a group of
countries that share a similar working time. Assigning a zone does two things
automatically:

1. **Sets the countries** the teacher is eligible to teach.
2. **Sets the daily shift** (their working hours).

So instead of setting countries and shift timing separately, ops makes **one
decision** — pick the zone(s) — and everything else follows.

Two zones can be combined on the same teacher **only if their working hours
overlap by at least 8 hours a day**. That guarantees the teacher has a real block
of time that serves both regions. There is one deliberate exception -
**Europe + Americas** - explained at the end of this guide.

---

## The eight zones

All times are in **IST** (India time). Some zones run past midnight — that's
normal for regions in very different time bands (Middle East, Africa, Europe,
Americas).

| Zone        | Region                               | Working hours (IST) | Length |
| ----------- | ------------------------------------ | ------------------- | ------ |
| **Zone 1**  | Oceania, East Asia & South-East Asia | 05:30 – 17:30       | 12h    |
| **Zone 2a** | India & surrounding regions          | 08:00 – 23:00       | 15h    |
| **Zone 2b** | Pakistan                             | 09:30 – 22:30       | 13h    |
| **Zone 2c** | Bangladesh                           | 08:30 – 22:30       | 14h    |
| **Zone 2d** | Middle East (GCC)                    | 10:30 – 00:30       | 14h    |
| **Zone 3**  | Africa                               | 13:30 – 02:30       | 13h    |
| **Zone 4**  | Europe & UK                          | 14:30 – 03:30       | 13h    |
| **Zone 5**  | North & South America                | 20:30 – 09:30       | 13h    |

---

## Where the hours fall

This shows each zone's working hours across a single 24-hour IST day. Zones whose
bars sit close together can be combined; the Americas sits almost opposite
everyone else, which is why it pairs only with Europe - and only as a special
exception.

```mermaid
gantt
    title Zone working hours across an IST day (00.00 to 24.00)
    dateFormat HH:mm
    axisFormat %H.%M
    todayMarker off

    section Zone 1 · Oceania/E-Asia
    Working window : z1, 05:30, 17:30

    section Zone 2a · India
    Working window : z2a, 08:00, 23:00

    section Zone 2b · Pakistan
    Working window : z2b, 09:30, 22:30

    section Zone 2c · Bangladesh
    Working window : z2c, 08:30, 22:30

    section Zone 2d · Middle East
    Working window : z2d, 10:30, 23:59

    section Zone 3 · Africa
    Working window : z3, 13:30, 23:59

    section Zone 4 · Europe
    Working window : z4, 14:30, 23:59

    section Zone 5 · Americas
    Working window : z5, 20:30, 23:59
```

> The bars for Zones 2d, 3, 4 and 5 are drawn only up to midnight for
> readability — in reality they continue a little past midnight into the next
> morning (Middle East to 00:30, Africa to 02:30, Europe to 03:30, the Americas
> all the way to 09:30). That "after midnight" tail is exactly why the Americas
> overlaps so little with the daytime zones.

---

## Which zones can be combined

A green tick means those two zones can be assigned to the same teacher. A dash
means their hours don't overlap enough (less than 8 hours). A tick marked with a
star (✅\*) is the one special exception - see the note below the table.

| Pair with → | Z1  | Z2a | Z2b | Z2c | Z2d | Z3  | Z4   | Z5   |
| ----------- | --- | --- | --- | --- | --- | --- | ---- | ---- |
| **Z1**      | –   | ✅  | ✅  | ✅  | ✖️  | ✖️  | ✖️   | ✖️   |
| **Z2a**     | ✅  | –   | ✅  | ✅  | ✅  | ✅  | ✅   | ✖️   |
| **Z2b**     | ✅  | ✅  | –   | ✅  | ✅  | ✅  | ✅   | ✖️   |
| **Z2c**     | ✅  | ✅  | ✅  | –   | ✅  | ✅  | ✅   | ✖️   |
| **Z2d**     | ✖️  | ✅  | ✅  | ✅  | –   | ✅  | ✅   | ✖️   |
| **Z3**      | ✖️  | ✅  | ✅  | ✅  | ✅  | –   | ✅   | ✖️   |
| **Z4**      | ✖️  | ✅  | ✅  | ✅  | ✅  | ✅  | –    | ✅\* |
| **Z5**      | ✖️  | ✖️  | ✖️  | ✖️  | ✖️  | ✖️  | ✅\* | –    |

> **✅\* Europe + Americas is a special exception.** Their hours overlap only
> 7 hours - one hour under the usual 8-hour bar - but the pairing is allowed
> anyway. It is the only sub-8-hour pair that is permitted.

**In one line:** the subcontinent, Middle East, Africa and Europe all mix
freely with each other; Oceania/East-Asia mixes only with the subcontinent; and
the Americas mixes only with Europe (a special exception).

---

## All 19 valid pairs

Every allowed two-zone assignment, with how many hours the two shifts share
(more shared hours = more comfortable combination). The last row is the
Europe + Americas exception, the only pair allowed below 8 hours.

| Pair                        | Shared hours |
| --------------------------- | ------------ |
| India + Bangladesh          | 14.0h        |
| India + Pakistan            | 13.0h        |
| Pakistan + Bangladesh       | 13.0h        |
| India + Middle East         | 12.5h        |
| Pakistan + Middle East      | 12.0h        |
| Bangladesh + Middle East    | 12.0h        |
| Africa + Europe             | 12.0h        |
| Middle East + Africa        | 11.0h        |
| Middle East + Europe        | 10.0h        |
| Oceania/E-Asia + India      | 9.5h         |
| India + Africa              | 9.5h         |
| Oceania/E-Asia + Bangladesh | 9.0h         |
| Pakistan + Africa           | 9.0h         |
| Bangladesh + Africa         | 9.0h         |
| India + Europe              | 8.5h         |
| Oceania/E-Asia + Pakistan   | 8.0h         |
| Pakistan + Europe           | 8.0h         |
| Bangladesh + Europe         | 8.0h         |
| _Europe + Americas_ \*      | _7.0h_       |

\* Special exception - below the usual 8-hour bar (see above).

---

## The bigger picture — two "families"

You can assign more than two zones to a teacher. Every valid combination — and
there are 65 in total, from simple pairs up to a six-zone group — either falls
inside one of these two families or is the single Europe + Americas exception
pair. **A teacher's zones must all sit within a single family** (the lone
exception is a pair on its own, and can't be extended — see below).

### Family A — the "westward" group

**India · Pakistan · Bangladesh · Middle East · Africa · Europe**

Any mix of these six works. This is the big one: a teacher here can serve
anything from the subcontinent through to Europe. All six together is the
largest possible single assignment (the combined shift is capped at 18 hours).

### Family B — the "eastward" group

**Oceania / East Asia / SEA · India · Pakistan · Bangladesh**

Oceania and East Asia only reach as far as the subcontinent — they don't line up
with the Middle East, Africa or Europe.

### The exception — the Americas pairs only with Europe

**North & South America (Zone 5)** doesn't fit either family. Its hours (evening
to next morning, IST) barely touch any other zone. The one region close enough is
**Europe**, and even there the overlap is only 7 hours — just under the usual
8-hour bar — so **Europe + Americas** is allowed as a deliberate exception. That
pairing gives the teacher the widest shift the system allows (about 18 hours, from
mid-afternoon IST through to the next morning). Beyond this single pair the
Americas can't be combined with anything: you can't add a third zone to a
Europe + Americas teacher, and the Americas can't pair with any zone other than
Europe.

---

## A couple of things worth knowing

- **"Can pair" isn't fully chain-able.** A teacher can be India + Europe, and
  another can be Bangladesh + Europe — but you _can't_ do Oceania + Europe. A
  group is only valid when **every** pair inside it clears 8 hours, which is
  exactly why the two families above stay separate.

- **Assigning a zone resets the shift.** When you set a teacher's zone(s), their
  working hours are recalculated from the zone windows. For a teacher who was on
  an older, custom shift, this will change their hours — that's expected, and
  keeps hours in sync with the countries they serve.

- **The Europe + Americas exception is a one-off, not a lower bar.** Every other
  pairing still needs a full 8 hours of overlap. No other 7-hour pair is allowed —
  for example Oceania + Middle East also overlaps 7 hours but still can't be
  combined.

- **Every teacher applies**, including premium (Apollo) teachers — there's no
  exemption from zone-based mapping.

---

## Changing a teacher's zones

Zones aren't only a label - a teacher's **ongoing and upcoming trial classes** are
tied to the zones they were booked under. When you change a teacher's zones, the
system checks every trial class they are still due to teach and **blocks the change
if it would leave the teacher on a trial with a student in an incompatible zone**.

For example, a Zone 1 (Oceania) teacher who has an upcoming Zone 5 (Americas) trial
can't be switched to a set that doesn't work with the Americas - the save is
rejected with an error naming the student and the trial class. To make the change,
first cancel or reassign those trial classes.

This is a hard rule with no override. It exists to stop a teacher being quietly
moved between incompatible zones around a booking (assign a foreign zone, complete
the booking, then revert). Only **trial** classes are checked - paid course classes
are not part of this guard.

---

## Adding a student to a trial batch

The same idea applies from the other direction. A trial batch is taught in one
sitting, so everyone in it has to fit inside one shared block of hours. When you
add a student through the **Add student to trial batch** tool, two things are
checked before the student goes in.

```mermaid
flowchart TD
  A["Joining student's zone"] --> B{"combinable with every other<br/>student in the batch?"}
  B -->|no| R1["Blocked"]
  B -->|yes| C{"one of the teacher's<br/>own zones?"}
  C -->|no| R2["Blocked"]
  C -->|yes| D["Added to the trial batch"]
```

**1. Against the other students.** The joining student's zone has to be
combinable with the zone of everyone already in the batch — the same 8-hour rule
and the same table above. If you add several students at once, they are also
checked against each other, so one submission can't quietly build a batch that
doesn't work.

_Example:_ an India student and a US student can't share a trial batch. The
Americas only pairs with Europe.

**2. Against the teacher.** The joining student's zone has to be **one of the
teacher's own zones**. Note this is a stricter test than the one above: being
merely combinable is not enough, because the teacher has to actually serve that
market.

_Example:_ a teacher assigned only to India can't take a UK student — even though
India + Europe is a perfectly valid _pairing_ for a teacher, this teacher hasn't
been given Europe.

Either failure blocks the student with an error naming who clashes with whom, so
you can see straight away whether to pick a different batch or a different
teacher.

**Two cases are skipped**, because there's nothing to compare:

- A student whose country isn't mapped to any zone.
- A teacher who has no zones set yet. Until a teacher's zones are filled in, check
  2 simply doesn't run for them.

---

_Times are in IST. Two zones are combinable when their daily working windows
overlap by at least 8 hours, plus the single Europe + Americas exception. Zones
are combinable between students, but a student must sit inside one of the
teacher's own zones. This guide reflects the current zone configuration._
