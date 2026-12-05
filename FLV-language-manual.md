# FLV Language User Manual

## 1. About

FLV is the script language of FLAP. You write a script one time, and FLAP applies it to each flight log that you open.

A script tells FLAP three things:

- Which data to read from the flight log.
- Which calculations to do on the data.
- How to show the results: as a graph, as a table, as a flag, or as lines of text.

This manual describes version 1 of the language.

## 2. TLDR: Questions and Answers

Each example is a question in English, the FLV script that answers it, and the result. Copy a script into a `.flv` file and open it with a flight log.&#32;

The examples start simple. Each one adds a new part of the language.

**Show me the roll against the commanded roll, with the error on the right axis.**

```
graph(ATT.Roll, ATT.DesRoll, ATT.DesRoll - ATT.Roll:2);
```

<img width="1916" height="937" alt="image" src="https://github.com/user-attachments/assets/a0465b3e-3f2b-4843-b00a-3a424e9a3e3b" />

**How long was the aircraft armed and ****how much of that was in each automatic mode?**

```
write(
    "Armed %.1t s   AUTO %.1t s   LOITER %.1t s   RTL %.1t s",
    duration(armed), 
    duration(mode(AUTO)), 
    duration(mode(LOITER)), 
    duration(mode(RTL))
);
```

<img width="461" height="55" alt="image" src="https://github.com/user-attachments/assets/70a1e079-ac1c-483f-a2fa-31bd994c74de" />

**Each time the aircraft was in AUTO: when did it start, how long did it last, and how high did it go?**

```
write(
    "%d periods in AUTO", 
    count(mode(AUTO))
);
write(
    mode(AUTO), 
    "AUTO  from %7.1t s  to %7.1t s   %6.1t s   highest %.0f m",
    start(range), 
    end(range), 
    duration(range), 
    max(BARO[0].Alt)
);
```

<img width="460" height="308" alt="image" src="https://github.com/user-attachments/assets/401c192a-5e09-41e4-85ad-9a84fa475c58" />

**Flag every moment the bank angle went past 45 degrees while armed, and tell me the worst case.**

```
Steep_Bank {
    if (armed) {
        write(
            "Highest bank %.1f deg   time past 45 deg %.1t s",
            max(abs(ATT.Roll)), 
            duration(abs(ATT.Roll) > 45)
        );
        graph(ATT.Roll, ATT.DesRoll);
        flag(abs(ATT.Roll) > 45, "Bank past 45 deg");
    }
}
```

<img width="1914" height="933" alt="image" src="https://github.com/user-attachments/assets/0590a2d9-8da2-40a8-a3d4-3b58bfd42b96" />

**This log has many take-offs. Find each flight (airborne for 3 s or more, short drops joined), count them, and give one line for each.**

```
var up     = (BARO[0].Alt > 5) & (GPS[0].Spd > 12);
var flight = close_gaps(drop_short(up, 3s), 2s);

Flights {
    write(
        "%d flights in this log", 
        count(flight)
    );
    write(
        flight, 
        "Flight %7.1t s to %7.1t s   %5.1t s   top %4.0f m   fastest %4.1f m/s",
        start(range), 
        end(range), 
        duration(range), 
        max(BARO[0].Alt), 
        max(GPS[0].Spd)
    );
    graph(BARO[0].Alt, GPS[0].Spd:2);
    flag(flight, "Flight");
}
```

<img width="1916" height="930" alt="image" src="https://github.com/user-attachments/assets/8f6b49df-1ce7-477d-9d62-852152ecbb1c" />

**For each take-off, how long was the ground roll? For each landing, how far from the land point did it touch down, and how long was the rollout?**

```
var up      = (BARO[0].Alt > 3) & (GPS[0].Spd > 12);
var flight  = close_gaps(drop_short(up, 3s), 2s);
var moving  = (GPS[0].Spd > 2) & !flight;
var takeoff = before(moving, flight);
var landing = after(moving, flight);

Take_Off_And_Landing {
    write(
        takeoff, 
        "Take-off at %.1t s   ground roll %.1f m",
        start(range), 
        tail(GPS[0].Dist) - head(GPS[0].Dist)
    );
    write(
        landing, 
        "Landing at %.1t s   %.1f m from the land point   rollout %.1f m",
        start(range),
        sqrt(head(GPS[0].N) * head(GPS[0].N) + head(GPS[0].E) * head(GPS[0].E)),
        tail(GPS[0].Dist) - head(GPS[0].Dist)
    );
    graph(GPS[0].Spd, BARO[0].Alt:2);
    flag(takeoff, "Ground roll");
    flag(landing, "Rollout");
}
```

<img width="1915" height="939" alt="image" src="https://github.com/user-attachments/assets/221e6b75-4932-4448-b4e4-ff72d6d385a5" />

**Show me every message from the autopilot that mentions GPS or EKF.**

```
GPS_And_EKF_Messages {
    if (
        contains(MSG.Message, "GPS") || 
        contains(MSG.Message, "EKF")
    ) {
        table(MSG);
    }
}
```

<img width="1897" height="940" alt="image" src="https://github.com/user-attachments/assets/5340138f-152f-4f88-97cd-3508dc8c1c7a" />

**Which parameters were changed while the aircraft was armed, from what value, to what value?**

```
Parameter_Changes {
    write(
        "%d parameter changes while armed",
        length(PARM.Value[armed][PARM.Value != PARM.Prev])
    );

    if (armed) {
        table(
            PARM.Name, 
            PARM.Prev, 
            PARM.Value
        );
    }
}
```

<img width="1901" height="938" alt="image" src="https://github.com/user-attachments/assets/d6511a76-187d-4dba-902f-d7fc26284e63" />

**What was SID\_AXIS at the start and at the end of the log, and how many times was it changed?**

```
write(
    "SID_AXIS at the start %.0f   at the end %.0f   changed %d times",
    head(PARM.Value[PARM.Name == "SID_AXIS"]),
    tail(PARM.Value[PARM.Name == "SID_AXIS"]),
    length(PARM.Value[PARM.Name == "SID_AXIS"]) - 1
);
```
<img width="383" height="38" alt="image" src="https://github.com/user-attachments/assets/64fbe9c3-974b-46d5-a10f-e419758ff82f" />

**Is the vibration a problem? Tell me in one line, and show the detail only when there is a problem.**

```
Vibration {
    var peak = max(VIBE[0].VibeZ[armed]);

    if (peak > 30) {
        write(
            "VIBRATION HIGH: Z peaked at %.1f m/s/s. Examine the mounts.", 
            peak
        );

        graph(
            VIBE[0].VibeX, 
            VIBE[0].VibeY, 
            VIBE[0].VibeZ
        );
    } else {
        write(
            "Vibration fine: Z peak %.1f m/s/s", 
            peak
        );

        graph(
            rolling_max(VIBE[0].VibeZ, 5s)
        );
    }
}
```

<img width="1915" height="944" alt="image" src="https://github.com/user-attachments/assets/0041c9d1-4812-4a3b-b8e4-10531f1380b1" />

**Draw a band at 4 standard deviations around the roll error, calculated from this flight only, and flag each moment outside it.**

```
var err = ATT.DesRoll - ATT.Roll;

Roll_Error_Band {
    var mu = mean(err[armed]);
    var sd = stddev(err[armed]);
    var hi = ATT.Roll * 0 + mu + 4 * sd;
    var lo = ATT.Roll * 0 + mu - 4 * sd;

    write(
        "Roll error  mean %+.2f deg   sd %.2f deg", 
        mu, 
        sd
    );

    graph(err[armed], hi, lo);
    flag(
        armed & ((err > mu + 4 * sd) || (err < mu - 4 * sd)), 
        "Outside 4 sigma"
    );
}
```

<img width="1916" height="931" alt="image" src="https://github.com/user-attachments/assets/72eaf157-8249-4a3a-aa7b-9b1c3efb2a24" />

**Show three orders of one signal - altitude, climb rate and vertical acceleration - and how well the climb rate follows the TECS demand.**

```
var climb = rolling_mean(rate(BARO[0].Alt), 1s);
var accel = rolling_mean(rate(climb), 1s);

Climb {
    if (armed) {
        write(
            "Climb  best %+.2f m/s   worst %+.2f m/s   mean error to demand %.2f m/s",
            max(climb), 
            min(climb), 
            mean(abs(climb - TECS.dhdem))
        );

        graph(BARO[0].Alt, climb:2);
        graph(accel, TECS.dhdem - climb:2);
    }
}
```

<img width="1910" height="928" alt="image" src="https://github.com/user-attachments/assets/ade7988e-8068-48dd-bd9d-20a0d5544647" />

**Do the two IMUs agree, and was IMU 0 still warming up in the first 10 minutes?**

```
var acc_split = rolling_mean(IMU[0].AccZ - IMU[1].AccZ, 1s);
var warm_rate = rolling_mean(rate(rolling_mean(IMU[0].T, 10s)), 10s) * 60.0;

IMU_Check {
    write(
        "Largest Z split %.2f m/s/s   IMU 0 warmed %.1f deg C in the first 10 min",
        max(abs(acc_split)), 
        tail(IMU[0].T[..10m]) - head(IMU[0].T[..10m])
    );

    graph(acc_split);
    graph(
        IMU[0].T[..10m], 
        warm_rate[..10m]:2
    );

    flag(
        abs(acc_split) > 0.75, 
        "IMUs disagree on Z acceleration"
    );
}
```

<img width="1916" height="933" alt="image" src="https://github.com/user-attachments/assets/47025d9b-a3b7-4cec-861f-a48269399c8b" />

**Which flights had weak GPS, and how weak was it?**

```
var up       = (BARO[0].Alt > 5) & (GPS[0].Spd > 12);
var flight   = close_gaps(drop_short(up, 3s), 2s);
var weak_gps = (GPS[0].NSats < 8) | (GPS[0].HDop > 1.5);
var bad      = touching(flight, weak_gps);

Weak_GPS {
    write(
        "%d of %d flights had weak GPS", 
        count(bad), 
        count(flight)
    );
    write(
        bad, 
        "Flight at %.1t s   lowest %d satellites   worst HDop %.2f",
        start(range), 
        min(GPS[0].NSats), 
        max(GPS[0].HDop)
    );

    graph(GPS[0].NSats, GPS[0].HDop:2);
    flag(bad, "Flight with weak GPS");
}
```

<img width="1915" height="932" alt="image" src="https://github.com/user-attachments/assets/bc7c51fe-213b-4e14-b285-0b746cb2e667" />

**Give me a dashboard: attitude across the top, and power and vibration side by side under it.**

```
Attitude {
    graph(ATT.Roll, ATT.DesRoll);
    graph(ATT.Pitch, ATT.DesPitch);
}

Systems {
    Power { 
        graph(BAT[0].Volt, BAT[0].Curr:2); 
    }

    Vibration { 
        graph(
            VIBE[0].VibeX, 
            VIBE[0].VibeY, 
            VIBE[0].VibeZ
        ); 
    }
}
```

<img width="1916" height="970" alt="image" src="https://github.com/user-attachments/assets/38fbc3a3-c90b-4482-ae68-4fec2bea216a" />

**Keep my flight phases and limits in one file, and use them in each report.**

```
// phases.flv - no display statements, so FLAP shows nothing for it
var up         = (BARO[0].Alt > 5) & (GPS[0].Spd > 12);
var flight     = close_gaps(drop_short(up, 3s), 2s);
var cruise     = flight & mode(AUTO) & (rolling_mean(abs(ATT.Roll), 2s) < 5);
var volt_floor = 21.0;
```

```
// cruise_power.flv
import phases;

Cruise_Power {
    write(
        "Cruise %.1t s   mean %.1f A   mean %.0f W",
        duration(cruise), 
        mean(BAT[0].Curr[cruise]),
        mean((BAT[0].Volt * BAT[0].Curr)[cruise])
    );

    graph(
        BAT[0].Volt[cruise], 
        BAT[0].Curr[cruise]:2
    );

    flag(
        flight & (BAT[0].Volt < volt_floor), 
        "Battery below its floor"
    );
}
```

<img width="1913" height="935" alt="image" src="https://github.com/user-attachments/assets/ef42ca80-363c-4a1a-bfa8-9d2c3aba6fc6" />

**Give me one verdict for the whole flight.**

```
var roll_track = mean(abs(ATT.DesRoll - ATT.Roll)[armed]);
var vibe_peak  = max(VIBE[0].VibeZ[armed]);
var volt_low   = min(rolling_mean(BAT[0].Volt, 5s)[armed]);

Verdict {
    write(
        "Roll tracking %.2f deg   vibration peak %.1f   lowest battery %.2f V",
        roll_track, 
        vibe_peak, 
        volt_low
    );

    if (vibe_peak > 30) {
        write(
            "VERDICT: MECHANICAL. Examine the propeller and the mounts."
        );

        flag(armed, "VERDICT MECHANICAL");
    } else if (volt_low < 21.0) {
        write(
            "VERDICT: POWER. The battery went below its floor."
        );

        flag(armed, "VERDICT POWER");
    } else if (roll_track > 5) {
        write(
            "VERDICT: TUNING. The roll loop tracks badly."
        );

        flag(armed, "VERDICT TUNING");
    } else {
        write("VERDICT: CLEAN");
        flag(armed, "VERDICT CLEAN");
    }
}
```

<img width="514" height="270" alt="image" src="https://github.com/user-attachments/assets/a2f8b6ce-61b3-46d2-b36c-1fa499152a7c" />

The sections after this one tell you how each part of these scripts works.

## 3. The Basics

### 3.1 Statements, blocks and comments

- A statement is one instruction. End each statement with a semicolon (`;`).
- A block is a group of statements between `{` and `}`.
- A comment starts with `//` and continues to the end of the line. FLAP ignores comments.
- Spaces and empty lines have no effect. Use them to make the script easy to read.
- Names are sensitive to letter case. `ATT` and `att` are different names.

### 3.2 Numbers and durations

Write a number with digits, and with a decimal point if it is necessary: `45`, `0.5`, `14.8`. For a negative number, put a minus sign before it: `-10`.

A duration is a number with a time unit. Do not put a space between the number and the unit.

| Unit | Meaning | Example |
| --- | --- | --- |
| `us` | microseconds | `500us` |
| `ms` | milliseconds | `250ms` |
| `s` | seconds | `1.5s` |
| `m` | minutes | `2m` |
| `h` | hours | `1h` |

### 3.3 Variables

A variable gives a name to a value. Use `var` to make a variable:

```
var roll_limit = 45;
var roll_error = ATT.DesRoll - ATT.Roll;
var in_auto    = mode(AUTO);
```

Then use the name where you would write the value:

```
graph(roll_error);
flag(abs(roll_error) > roll_limit, "Roll error high");
```

Obey these rules:

- Make the variable before the line that uses it.
- Do not make two variables with the same name in the same block.
- You can use a variable in the block where you make it, and in the blocks inside that block.
- A variable cannot hold a full message. Give it a field: `var r = ATT.Roll;`, not `var a = ATT;`.

### 3.4 Text

Text between double quotation marks is a string: `"Battery voltage low"`. You can use a string in these places only:

- As the label of a `flag`, after the condition (section 7.3).
- As the format of a `write` (section 7.4).
- To compare with a text field: `MSG.Message == "Mission complete"` or `contains(MSG.Message, "GPS")` (section 5.2).

Do not put an apostrophe (`'`) in a string.

## 4. Flight data

### 4.1 Messages, fields and series

A flight log contains messages. Each message has a name and a set of fields.

- A **message** is one type of record. Example: `ATT` (attitude).
- A **field** is one value in that record. Example: `Roll`.
- A **series** is all the values of one field, in time sequence. Each value has its time.

To get a series, write the message name, a period, and the field name:

```
ATT.Roll
GPS.Spd
BAT.Volt
```

A series is the primary type of data in FLV. You do calculations on a full series at one time. You do not write a loop.

### 4.2 Instances

Some messages come from more than one sensor. Each sensor is an instance. Put the instance number in square brackets after the message name:

```
BAT[0].Volt     // first battery
BAT[1].Volt     // second battery
```

The first instance is `0`. Write the instance number as digits. If you do not give an instance, the series contains the records of all instances.

### 4.3 The three types of value

| Type | What it is | Example |
| --- | --- | --- |
| Series | Many values, each with a time | `ATT.Roll` |
| Single value | One number or one duration | `45`, `2s`, `max(ATT.Roll)` |
| Selection | A set of time ranges | `armed`, `mode(AUTO)` |

A condition on a series, such as `ATT.Roll > 30`, gives a series of true and false values. This manual calls it a condition.

### 4.4 Text fields

Some fields contain text, not numbers. Examples are `MSG.Message` and `PARM.Name`. With a text field you can:

- Show it as a column of a table.
- Compare it with a string, with `==` or `!=`: `PARM.Name == "SID_AXIS"`.
- Find a string in it: `contains(MSG.Message, "EKF")`.

You cannot use a text field in a calculation or in a graph.

### 4.5 Data that is not in a flight log

A script can use a message that one of your flight logs does not contain. For that flight, FLAP shows the result as missing. The other results and the other flights continue as usual.

### 4.6 Columns that FLAP adds

When FLAP converts a BIN file, it adds some columns to the flight log. A script reads them in the same way as a logged field, and they are as fast.

| Column | Added to | It contains |
| --- | --- | --- |
| `N` (m) | Each message that has `Lat` and `Lng`, for example `GPS`, `POS`, `CMD` | The distance north of the origin |
| `E` (m) | The same messages | The distance east of the origin |
| `Dist` (m) | The same messages | The total distance moved since the start of the log |
| `Prev` | `PARM` | The value of the parameter before this record |

The origin is the position of the first `NAV_LAND` command of the mission. If the mission has no land command, the origin is the first 3D GPS fix. Thus `sqrt(GPS.N * GPS.N + GPS.E * GPS.E)` is the distance from the land point.

The distance moved between two times is the difference of `Dist`: `tail(GPS.Dist) - head(GPS.Dist)`.

A `PARM` record is a change when `PARM.Value != PARM.Prev`.

`MSG`, `PARM`, `MODE` and `EV` are ordinary messages. You can use their fields in the same way as the fields of a sensor.

## 5. How to select data

To select a part of a series, put square brackets after it. The brackets can contain a time range, a condition, or a selection.

### 5.1 Select by time

Write the start time, two periods, and the end time. FLV measures the times from the start of the flight.

```
ATT.Roll[10s..20s]     // from 10 seconds to 20 seconds
ATT.Roll[..30s]        // from the start of the flight to 30 seconds
ATT.Roll[5m..]         // from 5 minutes to the end of the flight
```

Each time must have a unit.

### 5.2 Select by condition

A condition compares a series with a number or with a different series. The result keeps only the samples where the condition is true.

```
ATT.Roll[ATT.Roll > 30]       // roll, only where roll is more than 30
ATT.Roll[GPS.Spd > 15]        // roll, only while the speed is more than 15
```

The second line uses a condition from a different message. FLV finds the times when the condition is true and applies them to `ATT.Roll`.

The comparison operators are `<`, `<=`, `>`, `>=`, `==` (equal) and `!=` (not equal).

To join two conditions, use `&&` (and) or `||` (or). To invert a condition, put `!` before it.

```
ATT.Roll[ATT.Roll > 30 && ATT.Pitch > 10]
```

A condition can also match text. Compare a text field with a string, or find a string in it:

```
PARM.Value[PARM.Name == "SID_AXIS"]        // the values of one parameter
MSG.Message != ""                          // each message that has text
contains(MSG.Message, "EKF")               // each message that has EKF in it
```

A text match selects the rows of its own message exactly. On a different message, it gives the times of those rows.

### 5.3 Select by flight state

A selection is a set of time ranges that has a meaning. FLV gives you three sources of selections:

| You write | It contains |
| --- | --- |
| `armed` | The times when the vehicle was armed |
| `mode(NAME)` | The times when the vehicle was in that flight mode, for example `mode(AUTO)` |
| `event(number)` | The times that the flight log records for that event number |

Use a selection in brackets, the same as a condition:

```
ATT.Roll[armed]
ATT.Roll[mode(AUTO)]
```

To join selections, use `&` (and) or `|` (or). To invert a selection, put `!` before it. You can also join a selection and a condition.

```
mode(AUTO) | mode(RTL)              // in AUTO or in RTL
armed & !mode(LOITER)               // armed, but not in LOITER
mode(AUTO) & (GPS.Spd > 20)         // in AUTO and faster than 20
```

The mode names that you can use are the modes of the vehicle type in your flight logs. Section 11.5 gives the full list.

### 5.4 Use more than one selection

You can put one pair of brackets after a different pair. Each pair makes the result smaller.

```
ATT.Roll[armed][2m..]     // armed, and after the first 2 minutes
```

### 5.5 Select for a full block

When many statements use the same selection, put them in an `if` block. Give the `if` a condition or a selection. Each statement in the block then uses only the data that agrees with it.

```
if (mode(AUTO)) {
    graph(ATT.Roll, ATT.DesRoll);
    flag(GPS.Spd < 12, "Speed low in AUTO");
}
```

You can put an `if` block in a different `if` block. The data must then agree with the two conditions.

**Note:** In version 1, an `if` block that selects data cannot have an `else` part.

**Note:** When you give a selection directly to `flag`, `duration`, `count`, `start` or `end`, the selection of the `if` block does not apply to it. Join the two selections yourself: write `flag(armed & mode(RTL))`, not `flag(mode(RTL))` in an `if (armed)` block. A condition, such as `flag(GPS.Spd < 12)`, does use the selection of the block.

### 5.6 Tools for selections

These functions make a new selection from one or two selections. Each one is a part of the work that you otherwise do by hand when you read a log.

| Function | It keeps |
| --- | --- |
| `drop_short(a, duration)` | The ranges of `a` that are as long as the duration, or longer |
| `close_gaps(a, duration)` | The ranges of `a`, with each gap that is shorter than the duration filled in |
| `touching(a, b)` | The ranges of `a` that touch or overlap a range of `b` |
| `before(a, b)` | The ranges of `a` that start before a range of `b` and end at it or in it |
| `after(a, b)` | The ranges of `a` that start in a range of `b`, or at its end, and continue after it |

You can give a condition where these functions need a selection. FLV changes it into a selection.

```
var up      = (BARO[0].Alt > 5) & (GPS[0].Spd > 12);
var flight  = close_gaps(drop_short(up, 3s), 2s);   // airborne 3 s or more, short drops joined
var moving  = (GPS[0].Spd > 2) & !flight;           // on the ground and moving
var takeoff = before(moving, flight);              // the ground roll before each flight
var landing = after(moving, flight);               // the rollout after each flight
var bad     = touching(flight, GPS[0].NSats < 8);  // each flight that had weak GPS
```

The order of `drop_short` and `close_gaps` is important. `drop_short` first removes the short spikes. `close_gaps` then joins the parts of one flight that a short drop cut.

## 6. How to calculate

### 6.1 Arithmetic

The arithmetic operators are `+`, `-`, `*`, `/` and `%` (remainder). You can use them between two series, or between a series and a number.

```
ATT.DesRoll - ATT.Roll        // the error between two series
BAT.Volt * BAT.Curr           // electrical power
BARO.Alt * 3.281              // metres to feet
```

FLV does the calculation for each sample. The result is a new series.

Multiplication and division come before addition and subtraction. Use parentheses to change the sequence: `(a + b) * c`.

### 6.2 Series from different messages

Different messages have different sample rates and different times. You can still use them in one calculation:

```
GPS.Spd - ARSP.Airspeed
```

FLV uses the times of the message that has more records. For the other message, FLV uses its most recent value at each of those times. You do not have to align the data.

### 6.3 Functions that give a single value

These functions change a series into one number.

| Function | Result |
| --- | --- |
| `mean(series)` | The mean of the values |
| `min(series)` | The smallest value |
| `max(series)` | The largest value |
| `sum(series)` | The sum of the values |
| `stddev(series)` | The standard deviation of the values |
| `length(series)` | The number of samples |
| `head(series)` | The first value |
| `tail(series)` | The last value |

A single value is useful in a calculation with a series:

```
ATT.Roll - mean(ATT.Roll)     // roll, measured from its mean
```

A single value is also useful as the condition of an `if` statement. Refer to section 8.3.

To show a single value, use `write` (section 7.4). A graph or a table cannot show a single value.

### 6.4 Functions that give a series

These functions change a series into a new series.

| Function | Result |
| --- | --- |
| `abs(series)` | Each value without its sign |
| `diff(series)` | The change from the sample before |
| `rate(series)` | The change for each second |
| `rolling_mean(series, duration)` | The mean of the values in the time window before each sample |
| `rolling_min(series, duration)` | The smallest value in that time window |
| `rolling_max(series, duration)` | The largest value in that time window |
| `sqrt(series)` | The square root of each value |

```
rate(BARO.Alt)                     // climb rate
rolling_mean(VIBE.VibeZ, 5s)       // vibration, made smooth across 5 seconds
```

Write the time window directly as a duration, such as `5s` or `500ms`.

`abs` and sqrt also operate on a single value: sqrt(n \* n + e \* e).

### 6.5 Measure a selection

These functions give one value for a selection.

| Function | Result |
| --- | --- |
| `duration(selection)` | The total time of all its ranges |
| `count(selection)` | The number of ranges |
| `start(selection)` | The time at which the first range starts |
| `end(selection)` | The time at which the last range ends |

```
duration(mode(AUTO))            // total time in AUTO
count(mode(AUTO))               // number of times that the aircraft went into AUTO
duration(ATT.Roll > 45)         // total time with more than 45 deg of roll
start(armed)                    // the time of the first arming
```

A time is measured from the start of the log. Write a duration or a time with `%t` (section 7.4). You can compare it with a duration: `duration(mode(RTL)) > 30s`.

### 6.6 Functions and selections together

A function uses only the data that you selected. Thus you can ask accurate questions:

```
max(BAT.Curr[mode(AUTO)])          // largest current in AUTO
mean(GPS.Spd[armed][1m..])         // mean speed, armed, after the first minute
```

## 7. How to show results

A display statement tells FLAP to show a result. There are four display statements: `graph`, `table`, `flag` and `write`.

### 7.1 graph

`graph` draws one curve for each series that you give it. Put a comma between the series.

```
graph(ATT.Roll, ATT.DesRoll);
```

The label of each curve is the text that you wrote for it. Thus the curve for `ATT.DesRoll - ATT.Roll` has the label `ATT.DesRoll - ATT.Roll`. Give a calculation a short name with a variable, and the label is that name.

A graph has two vertical axes. Each curve uses axis 1 unless you tell it to use axis 2. To use axis 2, write `:2` after the series:

```
graph(BAT[0].Volt, BAT[0].Curr:2);       // volts on axis 1, amperes on axis 2
```

Use axis 2 when two curves have very different ranges.

Each `graph` statement makes one graph. Two `graph` statements in one analysis make two graphs, one above the other:

```
Attitude {
    graph(ATT.Roll, ATT.DesRoll);
    graph(ATT.Pitch, ATT.DesPitch);
}
```

Put not more than two graphs in one analysis. More graphs are difficult to read. To show four graphs, use two analyses side by side (section 7.6).

Where a selection removes data, the curve has a gap. The gap shows you where data is not included.

### 7.2 table

`table` shows the samples as rows. There are two ways to use it.

To show all the fields of a message, give the message name only:

```
table(GPS);
```

To show only some columns, give the fields. All the fields must come from the same message. A column can be a calculation or a text field.

```
table(ATT.Roll, ATT.DesRoll, ATT.DesRoll - ATT.Roll);
table(PARM.Name, PARM.Prev, PARM.Value);
```

To show only some rows, put the `table` statement in an `if` block:

```
if (contains(MSG.Message, "EKF")) {
    table(MSG);
}
```

### 7.3 flag

`flag` finds the time ranges where a condition or a selection is true. Give it the condition, and then a label.

```
flag(BAT[0].Volt < 14.0, "Battery voltage low");
flag(mode(RTL), "Return to launch");
```

For each flight, FLAP records these three things:

- If the flag occurred.
- The number of time ranges.
- The total duration of the time ranges.

The label is optional. If you do not give a label, FLAP uses the text of the condition.

To see the flags on a graph, right-click the tab header and turn on "Show Flags On Graph". Each flag is then a lane along the bottom of the graph.

A flag needs a condition or a selection. To flag a full flight from a single value, put the flag in an `if` statement:

```
if (max(VIBE[0].VibeZ) > 30) {
    flag(armed, "Vibration high in this flight");
}
```

### 7.4 write

`write` shows a line of text above the graph or the table of the analysis. It is the only way to show a single value.

```
write("Battery  %.2f V at arm   lowest %.2f V", head(BAT[0].Volt[armed]), min(BAT[0].Volt[armed]));
```

The first item is the format. Each `%` conversion in the format takes the next value:

| Conversion | Writes | Example | Result |
| --- | --- | --- | --- |
| `%d` or `%i` | A whole number | `%d` | `12` |
| `%f` | A decimal number | `%.2f` | `14.83` |
| `%t` | A duration or a time, in seconds | `%.1t` | `431.6` |
| `%m` | A mode number, as the mode name | `%m` | `AUTO` |
| `%%` | One percent sign | `%%` | `%` |

Between the `%` and the letter, you can give a width (`%6.1f`), a precision (`%.3f`), and the flags `-` (align left), `+` (always a sign), `0` (fill with zeros) and space. A value that is missing in a flight is written as `-`.

Each value must be a single value or a duration. The number of values must be the same as the number of conversions.

**One line for each range.** Put a selection before the format. FLAP then writes one line for each range of the selection. In the values, `range` is the range of that line, and each function uses only the data in it:

```
write(mode(AUTO), "AUTO from %.1t s to %.1t s   highest %.0f m",
      start(range), end(range), max(BARO[0].Alt));
```

A variable is calculated with the selections of the place where you make it. To make a variable that changes for each line, use `range` in it:

```
var n = head(GPS[0].N[range]);    // use n only in a write that has ranges
```

### 7.5 Rules for display statements

- One analysis can contain graphs or one table, but not the two together.
- One analysis can contain only one `table` statement.
- One analysis can contain more than one `graph` statement. Each makes its own graph.
- One analysis can contain as many `flag` and `write` statements as you want, with a graph, with a table, or alone.

To show a graph and a table, or two tables, put each one in its own scope. Section 8 tells you how.

### 7.6 How FLAP arranges the results

FLAP arranges the scopes of a script in rows and columns. The direction changes at each level of a group:

- The scopes at the top of the file go one above the other.
- The scopes in a group go side by side.
- The scopes in a group that is in a group go one above the other again.

```
Attitude { ... }             // top, full width
Systems {
    Power     { ... }        // bottom left
    Vibration { ... }        // bottom right
}
```

To change the size of a result, drag the boundary between two results. FLAP keeps the size for that view.

### 7.7 Results from the command line

The FLAP command line runs the same scripts with no window. It converts each BIN file to FLI when it is necessary, and runs each script on each flight. It writes each graph, table and flag to a file, and the `write` lines of an analysis to one text file. It skips work when the result file is newer than the flight log and the script.

## 8. How to organise a script

### 8.1 Scopes

A scope is a block with a name. Write the name, and then the block:

```
Roll {
    graph(ATT.Roll, ATT.DesRoll);
}
```

A scope name can contain letters, digits and the underscore (`_`). It cannot contain spaces. The name is optional. If you do not give a name, FLAP uses a number as the title.

There are two types of scope:

- An **analysis** is a scope that contains display statements. FLAP shows each analysis as one result, with the scope name as its title.
- A **group** is a scope that contains other scopes. FLAP uses the groups to arrange the results on the screen.

A scope cannot be an analysis and a group at the same time.

```
Attitude {
    Roll  { graph(ATT.Roll, ATT.DesRoll); }
    Pitch { graph(ATT.Pitch, ATT.DesPitch); }
}

Power {
    graph(BAT.Volt, BAT.Curr:2);
}
```

This script makes three results: `Roll`, `Pitch` and `Power`. `Roll` and `Pitch` are together in the group `Attitude`.

A script that has no scopes is one analysis. Many of the examples in section 2 are written that way.

### 8.2 if blocks that select data

Section 5.5 showed an `if` block in an analysis. You can also put an `if` block around scopes. The selection then applies to each analysis in the block.

```
if (armed) {
    Roll  { graph(ATT.Roll, ATT.DesRoll); }
    Power { graph(BAT.Volt, BAT.Curr:2); }
}
```

### 8.3 If Statements That Make a Decision

When the condition of an `if` statement is a single value, FLV makes a decision. FLV does the first block if the condition is true. If there is an `else` block, FLV does it when the condition is false.

```
Vibration {
    if (max(VIBE.VibeZ) > 30) {
        graph(VIBE.VibeX, VIBE.VibeY, VIBE.VibeZ);
    } else {
        graph(VIBE.VibeZ);
    }
}
```

FLV makes the decision for each flight. Thus a flight with high vibration gets the full graph, and a flight with low vibration gets the simple graph.

You can add more decisions with `else if`. Use this type of `if` statement only in an analysis.

Use `write` in each branch to give the decision in words, and `flag(armed, "...")` to mark the flight. The last example in section 2 does this.

**Caution:** Use each variable that holds a single value one time before the first `if` statement, for example in a `write`. A variable that you use for the first time in a branch can be incorrect in the branches after it.

| The condition is | The `if` statement | `else` |
| --- | --- | --- |
| A condition on a series, or a selection | Selects data for the block | Not available |
| A single value | Makes a decision | Available |

### 8.4 Variables and Scopes

A variable that you make outside the scopes is available in all the scopes. Use this to write a calculation one time.

```
var roll_error = ATT.DesRoll - ATT.Roll;

Error  { graph(roll_error); }
Alerts { graph(ATT.Roll); flag(abs(roll_error) > 10, "Roll error high"); }
```

**Note:** A variable that holds a single value uses the selections of the place where you make it. For example, make `var m = mean(ATT.Roll);` outside an `if (armed)` block. Then `m` is the mean of the full flight, also when you use it in the block.

### 8.5 import

`import` gets the variables of a different script file. Write the file name without the `.flv` extension.

```
import limits;
```

FLAP looks for `limits.flv` in the folder of your script first. The variables of that file are then available in your script. FLAP does not show the display statements of an imported file.

Put all `import` statements at the top of the file, before all other statements.

Use `import` to keep limits and common calculations in one file. All your scripts can then use the same values.

## 9. Examples of Scripts

Each example is a full script. The message names and the limits are examples. Change them to agree with your vehicle.

### 9.1 How well does the vehicle follow commands in AUTO?

```
var in_auto    = mode(AUTO);
var roll_error = ATT.DesRoll - ATT.Roll;

Tracking {
    if (in_auto) {
        graph(
            ATT.Roll, 
            ATT.DesRoll, 
            rolling_mean(abs(roll_error), 2s):2
        );

        flag(
            abs(roll_error) > 10, 
            "Roll error more than 10 degrees"
        );
    }
}
```

<img width="1024" height="501" alt="image" src="https://github.com/user-attachments/assets/c0e46098-745f-47b3-933f-3fd6958b5389" />

The graph shows the roll, the commanded roll, and a smooth error curve on axis 2. All three curves use only the time in AUTO. The flag tells you which flights had a large error. Five lines replace a manual procedure that you would do again for each flight.

### 9.2 Is the airspeed sensor correct?

```
Speed {
    if (armed & (GPS.Spd > 10)) {
        graph(
            GPS.Spd, 
            ARSP.Airspeed, 
            GPS.Spd - ARSP.Airspeed:2
        );

        flag(
            abs(GPS.Spd - ARSP.Airspeed) > 8, 
            "Airspeed and GPS speed are different"
        );
    }
}
```

<img width="1024" height="501" alt="image" src="https://github.com/user-attachments/assets/b99dbf0c-6cf8-4ac5-8844-aa54e3393003" />

`GPS` and `ARSP` have different sample rates. FLV aligns them, and thus you can subtract one from the other. The `if` line removes the time on the ground and the time at low speed.

### 9.3 Does the battery voltage decrease too much under load?

```
var high_load = BAT[0].Curr > 40;

Sag {
    graph(
        BAT[0].Volt, 
        BAT[0].Volt[high_load], 
        BAT[0].Curr:2
    );

    flag(
        BAT[0].Volt[high_load] < 14.0, 
        "Voltage low under high load"
    );
}
```

<img width="1024" height="501" alt="image" src="https://github.com/user-attachments/assets/252e8fb4-98fc-4060-97ff-228009e782fd" />

The second curve shows the voltage only while the current is high. The flag ignores low voltage on the ground, where it is not important.

### 9.4 A different report for a different flight

```
Vibration {
    if (max(VIBE.VibeZ[armed]) > 30) {
        graph(
            VIBE.VibeX[armed], 
            VIBE.VibeY[armed], 
            VIBE.VibeZ[armed]
        );

        flag(VIBE.VibeZ > 30, "Vibration high");
    } else {
        graph(rolling_max(VIBE.VibeZ[armed], 5s));
    }
}
```

<img width="1024" height="501" alt="image" src="https://github.com/user-attachments/assets/daa0b187-d161-43bb-83f4-ec5991722bb7" />

The script examines the largest vibration of each flight and then makes a decision. A flight with a problem gets three curves and a flag. A flight with no problem gets one simple curve.

### 9.5 Find the bad records

```
Bad_GPS {
    if (armed & ((GPS.NSats < 6) | (GPS.HDop > 2.0))) {
        table(GPS);
    }
}
```

<img width="1024" height="130" alt="image" src="https://github.com/user-attachments/assets/a743c715-8d58-401f-b2ed-332f53a678c8" />

The table shows the full GPS records, but only for the moments when the GPS was bad during flight. You do not search through thousands of rows.

### 9.6 Climb performance

```
Climb {
    if (mode(AUTO)) {
        graph(
            BARO.Alt, 
            rolling_mean(rate(BARO.Alt), 1s):2
        );

        flag(rate(BARO.Alt) < -5, "Fast descent");
    }
}
```

<img width="1024" height="501" alt="image" src="https://github.com/user-attachments/assets/a6cee308-2e6a-43f3-8980-39518548a83e" />

`rate` changes altitude into climb rate. `rolling_mean` removes the noise. The log does not contain a climb rate field, but the script makes one.

### 9.7 A full flight report

This example puts all the ideas together. First, a file of limits that all your scripts use:

```
// limits.flv
var roll_limit = 10;
var volt_low   = 14.0;
var vibe_limit = 30;
```

Then the report:

```
// report.flv - one report for each flight
import limits;

var in_flight  = armed & (mode(AUTO) | mode(LOITER) | mode(RTL));
var roll_error = ATT.DesRoll - ATT.Roll;

if (in_flight) {
    Control {
        Roll {
            graph(ATT.Roll, ATT.DesRoll);
            flag(
                abs(roll_error) > roll_limit, 
                "Roll error high"
            );
        }

        Error {
            graph(
                rolling_mean(abs(roll_error), 2s)
            );
        }
    }

    Power {
        graph(
            BAT.Volt, 
            BAT.Curr:2
        );

        flag(
            BAT.Volt < volt_low, 
            "Battery voltage low"
        );
    }

    Vibration {
        graph(
            VIBE.VibeX, 
            VIBE.VibeY, 
            VIBE.VibeZ
        );

        flag(
            VIBE.VibeZ > vibe_limit, 
            "Vibration high"
        );
    }
}
```

<img width="1024" height="517" alt="image" src="https://github.com/user-attachments/assets/c3082c4d-b141-4156-9d12-1d7532f77e9b" />

This script gives you these results for each flight that you open:

- Four graphs in a constant layout, with the names `Roll`, `Error`, `Power` and `Vibration`.
- Three flags that tell you immediately if the flight is good.
- Data from the automatic flight modes only, because of one `if` line.
- Limits that come from one file, and thus are the same in all your reports.

Open a folder of flights, and you have the same report for each one.

## 10. Errors and how to correct them

When a script has an error, FLAP shows a message in this form:

```
report.flv:12:15: ATT has no field "roll"; did you mean "Roll"?
```

The message gives the file name, the line number, the column number, and the problem. Go to that line and that column, and correct the script.

This table gives the most common messages.

| Message | Cause | Correction |
| --- | --- | --- |
| `unknown name "x"` | The name is not a variable, a function or a message in your flight logs. | Examine the spelling and the letter case. Make the variable before you use it. |
| `MSG has no field "x"` | The message does not contain that field. | Use a field name from the flight log. |
| `a message type is not a value; use a field (MSG.Field)` | You used a message where a series is necessary. | Add a field: write `ATT.Roll`, not `ATT`. |
| `range bounds must be times with a unit` | A time range has a number without a unit. | Write `[10s..20s]`, not `[10..20]`. |
| `unknown unit` | The unit of a duration is not correct. | Use `us`, `ms`, `s`, `m` or `h`. |
| `an analysis can hold only one of graph, table or text` | One scope contains a graph and a table. | Put each one in its own scope. |
| `an analysis can hold only one table` | One scope contains two tables. | Put each table in its own scope. |
| `a scope cannot hold both display statements and child scopes` | A scope is an analysis and a group at the same time. | Move the display statements into a new scope. |
| `... are different streams` | The columns of a table come from two messages. | Make one table for each message. |
| `else on a filter if (series) is not supported in version 1` | An `if` block that selects data has an `else` part. | Write a second `if` block with the opposite condition. |
| `a branch if (scalar) is only legal inside an analysis` | An `if` statement with a single value is around scopes. | Move the `if` statement into the scope. |
| `&& \|\| & \| need boolean series` | One side of the operator is not a condition. | Compare each side with a value first. |
| `string fields cannot be used in expressions` | You used a text field in a calculation. | Use the text field only as a table column. |
| `a string literal is only legal as the second argument of flag() and as the format of write()` | A label is in the incorrect position. | Use a string only as the format of a write, or after the condition of a `flag`. |
| `axis must be 1 or 2` | The number after the colon is not 1 or 2. | Write `:1` or `:2`. |
| `a rolling window must be a duration literal` | The time window is a variable or a calculation. | Write the duration directly, for example `5s`. |
| `redeclaration of "x"` | Two variables in one block have the same name. | Change one of the names. |
| `import must be at the top of the file` | An `import` statement is after a different statement. | Move it to the top of the file. |
| `cannot find import "x"` | FLAP did not find `x.flv`. | Put the file in the same folder as your script. |
| `import cycle through ...` | Two files import each other. | Remove one of the `import` statements. |
| `a write format takes the conversions d, i, f, t and m` | The format has a conversion that FLV does not know, for example %s. | Use %d, %i, %f, %t or %m. Write %% for one percent sign. |
| `the write format has N conversions and write has M values` | The number of values is not the number of % conversions. | Give one value for each conversion. |
| `a write argument must be a single value` | A value of a write is a series. | Use a function that gives a single value, for example max(x) or tail(x). |
| `write takes a format string, alone or after its ranges` | The format is not the first item, or the second item after a selection. | Put the format first, or after the selection of a write that has ranges. |
| `the ranges of a write must be a selection or a boolean series` | The item before the format is not a selection or a condition. | Give a selection, for example mode(AUTO), or a condition. |
| `range is the range of a row, in a write that has ranges` | You used range outside the values of a write that has ranges. | Use range only in write(selection, "...", ...). |
| `a string literal is compared with a string field, by == or !=` | A string is compared with a number field, or with < or >. | Compare a string only with a text field, with == or !=, or use contains. |
| `a string field is matched on its own message, and this expression runs on another one` | A text match is in a calculation on a different message. | Put the text match in an if block, or in \[ \] after a field of the same message. |
| `graph() takes a series, and this argument is a single value` | You gave graph a single value, for example max(x). | Show a single value with write. |
| `no matching overload of x for these arguments` | The items that you gave the function are of the wrong type. | Examine the function in section 11.4. |

## 11. Quick reference

### 11.1 Statements

| Statement | Form |
| --- | --- |
| Comment | `// text` |
| Variable | `var name = value;` |
| Graph | `graph(series, series:2, ...);` |
| Table of a message | `table(MSG);` |
| Table of fields | `table(MSG.Field, MSG.Field, ...);` |
| Flag | `flag(condition, "label");` |
| Scope | `Name { ... }` |
| Select data for a block | `if (condition or selection) { ... }` |
| Make a decision | `if (single value) { ... } else { ... }` |
| Import | `import file_name;` |
| Write a line of text | `write("format", value, ...);` |
| Write a line for each range | `write(selection, "format", value, ...);` |

### 11.2 How to get data

| You write | You get |
| --- | --- |
| `MSG.Field` | The series of a field |
| `MSG[0].Field` | The series of a field, for one instance |
| `series[10s..20s]` | The samples in a time range |
| `series[..20s]`, `series[10s..]` | The samples before a time, or after a time |
| `series[condition]` | The samples where a condition is true |
| `series[selection]` | The samples in a selection |

### 11.3 Operators

The table shows the operators in sequence. The operators at the top come first in a calculation.

| Operators | Use |
| --- | --- |
| `-x`, `!x` | Negative value; inverted condition or selection |
| `*`, `/`, `%` | Multiplication, division, remainder |
| `+`, `-` | Addition, subtraction |
| `<`, `<=`, `>`, `>=` | Comparison |
| `==`, `!=` | Equal, not equal |
| `&` | And, for selections and conditions |
| `\|` | Or, for selections and conditions |
| `&&` | And, for conditions |
| `\|\|` | Or, for conditions |

If you are not sure of the sequence, use parentheses.

### 11.4 Functions

| Function | You give | You get |
| --- | --- | --- |
| `mean`, `stddev` | A series of numbers | A single value |
| `min`, `max`, `sum` | A series of numbers | A single value |
| `head`, `tail`, `length` | A series | A single value |
| `abs` | A series or a single value | The same type |
| `diff`, `rate` | A series of numbers | A series |
| `rolling_mean`, `rolling_min`, `rolling_max` | A series of numbers and a duration | A series |
| `mode` | A mode name | A selection |
| `event` | An event number, written as digits | A selection |
| `duration` | A selection | A duration |
| `sqrt` | A series or a single value | The same type, as decimal numbers |
| `contains` | A text field and a string | A condition |
| `drop_short, close_gaps` | A selection and a duration | A selection |
| `touching, before, after` | Two selections | A selection |
| `count` | A selection | A whole number |
| `start, end` | A selection | A time |

### 11.5 Names that FLV gives you

`armed` is the selection of the times when the vehicle was armed.

`range` is the range of the line, in the values of a write that has ranges (section 7.4).

FLAP also adds the columns `N`, `E` and `Dist` to each message with a position, and `Prev` to `PARM` (section 4.6).

The mode names are different for each vehicle type.

| Vehicle | Mode names |
| --- | --- |
| Plane | `MANUAL`, `CIRCLE`, `STABILIZE`, `TRAINING`, `ACRO`, `FBWA`, `FBWB`, `CRUISE`, `AUTOTUNE`, `AUTO`, `RTL`, `LOITER`, `TAKEOFF`, `AVOID_ADSB`, `GUIDED`, `INITIALISING`, `QSTABILIZE`, `QHOVER`, `QLOITER`, `QLAND`, `QRTL`, `QAUTOTUNE`, `QACRO`, `THERMAL`, `LOITER_ALT_QLAND` |
| Copter | `STABILIZE`, `ACRO`, `ALT_HOLD`, `AUTO`, `GUIDED`, `LOITER`, `RTL`, `CIRCLE`, `LAND`, `DRIFT`, `SPORT`, `FLIP`, `AUTOTUNE`, `POSHOLD`, `BRAKE`, `THROW`, `AVOID_ADSB`, `GUIDED_NOGPS`, `SMART_RTL`, `FLOWHOLD`, `FOLLOW`, `ZIGZAG`, `SYSTEMID`, `AUTOROTATE`, `AUTO_RTL`, `TURTLE` |

### 11.6 Words that you cannot use as names

`import`, `if`, `else`, `var`, `graph`, `table`, `write`, `flag`

Do not use `armed`, `range`, a function name or a mode name as the name of a variable.

### 11.7 Limits of version 1

- An `if` block that selects data cannot have an `else` part.
- The columns of one table must come from one message.
- You cannot join a condition and a single true or false value with `&&`, `||`, `&` or `|`.
- The `? :` operator is not available.
- A `flag` needs a condition or a selection. To flag a full flight from a single value, put `flag(armed, "...")` in an `if` statement.
- `flag`, `duration`, `count`, `start` and `end` do not use the selection of an `if` block when you give them a selection directly (section 5.5).
- The window of a rolling function must be a duration that you write directly, such as `5s`.
