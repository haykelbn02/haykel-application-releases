# BenNasr RTU Simulator: Scripting Guide

A device can run its own logic, like the program in a real RTU or PLC: calculations, conditions, copying registers, loops, timers and counters.
The logic is written in **Structured Text (ST)**, the text language of the IEC 61131-3 standard used by most PLCs and RTUs.

The simulator runs each enabled script on a fixed cycle, the **scan period** (for example once per second). On every scan the script reads point values, works out new ones and writes them.
Masters (SCADA, PLC, test tool) see the results like any other value change. In DNP3 the changes also create events.

---

## 1. Quick start with an example

1. Open the web page (`http://localhost:8080`).
2. In the left panel, under a protocol, click **+ Example**. A ready-made device is added with its points and a commented script, and its **Script** tab opens:

   | Protocol | Example device | What the script shows |
   |---|---|---|
   | Modbus TCP | `pump_station` | Pump start/stop on tank level, start counter, delayed high-level alarm, loop that scales 4 raw inputs |
   | ROC Plus | `well_pad` | Flow calculation, volume totalizer, high-pressure shut-in, °C to °F conversion, status code |
   | DNP3 | `feeder` | Breaker with 2 s operating time, average current and power, mode switch with `CASE`, overcurrent trip counter |

3. Click **Apply** (top right). The status next to the scan period shows `Running · N scans`.
4. Open the **All** tab to watch the values change, then go back to **Script** and read the comments.

To use an example script on your own device, open its **Script** tab and click **Load example**, then change the point names to yours.

---

## 2. Add a script to your own device

1. Select the device in the left panel and open the **Script** tab, the last tab above the point table.
2. Write the script in the editor, or:
   - **Load example**: puts this protocol's example script in the editor. It uses the example device's point names, so change them to yours.
   - **Open .st**: loads a script file from your computer.
3. Click **Check**. Errors are shown in red with their line, and the line number is highlighted in the editor.
4. Switch **Enabled** on and set the **Scan period** in seconds (smallest: 0.05 s).
5. Click **Apply** to start the script.
6. Click **Save** (or **Save all**, Ctrl+S) to keep it. The script is stored with the device in the protocol's data file.

**Download .st** saves the script as a file, for backup or to reuse it on another device.

### Status line

| Status | Meaning |
|---|---|
| `Running · 120 scans · 0.2 ms` | The script runs. The time is how long the last scan took. |
| `Not running (disabled)` | **Enabled** is off. |
| `Not running yet: click Apply` | The script is enabled in the editor but not yet applied. |
| Red `line 7: ...` after **Check** | Syntax or name error. Fix it before Apply. |
| Red `Runtime error: line 12: ...` | The script failed while running (for example division by zero). It keeps running and the error clears once a scan succeeds. |

A script with an error cannot be applied: **Apply** reports the device and the line, and the previous configuration keeps running.

---

## 3. Script layout

```
(* Optional comment block *)
VAR
  i : INT;                  // local variables, declared first
  limit : REAL := 80.0;     // with a start value
  t1 : TON;                 // a timer
END_VAR

// statements, run from top to bottom on every scan
IF level > limit THEN
  alarm := TRUE;
END_IF;
```

- Keywords and names are not case-sensitive (`if` = `IF`). Point names are matched exactly first, then ignoring case.
- Every statement ends with `;`.
- `:=` assigns a value. `=` compares.
- Comments: `(* ... *)`, `/* ... */` or `// to the end of the line`.
- A `PROGRAM name ... END_PROGRAM` wrapper is accepted but not needed.

---

## 4. Names: points, registers and variables

| You write | It means |
|---|---|
| `level` | Point `level` of this device. |
| `meter2.flow` | Point `flow` of device `meter2` (same protocol only; protocols do not share points). |
| `holding[40001]` | The point mapped at that address of this device (see the table below). |
| `i`, `t1`, ... | Local variables declared in `VAR ... END_VAR`. |

Any name that is not a point must be declared in `VAR`, otherwise **Check** reports `unknown name`.

### Registers and objects by address

Address access lets loops run over registers. The address is written the same way as in the point table.

| Protocol | Tables | Example |
|---|---|---|
| Modbus TCP | `coils`, `discrete`, `input`, `holding` | `holding[40001]`, `input[30001 + i]`, `coils[1]` |
| DNP3 | `bi`, `bo`, `ci`, `ai`, `ao` | `ai[0]`, `bo[2]`, `ci[i]` |
| ROC Plus | none: ROC parameters (T.L.P) have no single address | use point names |

- An address must belong to a point of this device. Otherwise the script stops that scan with `holding[40020] is not mapped to a point`.
- In Modbus, a 32-bit point (`int32`, `uint32`, `float32`) uses 2 registers and a `float64` uses 4. Only its first address is valid, so step by 2 (or 4) in loops: `holding[40010 + i * 2]`.
- In Modbus `offset` address mode, use the 0-based addresses shown in the table (`holding[0]`).

### Writing points

- A script may write any point of its protocol, including points that are read-only for masters. It acts as the RTU's own logic.
- Values are converted to the point type: integers are rounded and clamped to the type's range (an `int16` stays within -32768..32767), and `bool` points take TRUE/FALSE (any non-zero number is TRUE).
- A value written by the script and a value written by a master end up in the same point. The last writer wins, as in a real RTU.
- Points with a **Simulation** mode are also changed by the simulator. Don't write the same point from both.

### Local variable types

| Type | Holds |
|---|---|
| `BOOL` | TRUE / FALSE |
| `SINT`, `INT`, `DINT`, `LINT`, `USINT`, `UINT`, `UDINT`, `ULINT`, `BYTE`, `WORD`, `DWORD`, `LWORD` | Whole numbers (not range-limited inside the script) |
| `REAL`, `LREAL` | Decimal numbers |
| `TIME` | A duration in seconds, written `T#5s` |
| `STRING` | Text (local use only; points cannot hold text) |
| `TON`, `TOF`, `TP`, `CTU`, `CTD`, `R_TRIG`, `F_TRIG` | Function blocks (section 7) |

Local variables keep their value from one scan to the next. They start again from their start value after **Apply**.

---

## 5. Statements

```
x := a + b;                                   // assignment

IF a > 10 THEN ...                            // conditions
ELSIF a > 5 THEN ...
ELSE ...
END_IF;

CASE mode OF                                  // choose by number
  0:      state := 10;
  1, 2:   ...                                 // several values
  3..9:   ...                                 // a range
ELSE      ...
END_CASE;

FOR i := 0 TO 9 DO ... END_FOR;               // counted loop (BY 2 for a step, may be negative)
WHILE level > 0 DO ... END_WHILE;             // loop while true
REPEAT ... UNTIL done END_REPEAT;             // loop at least once

EXIT;                                         // leave the innermost loop
RETURN;                                       // end this scan
```

- `CASE` labels must be whole numbers (negative numbers are allowed).
- The `FOR` variable must be a declared local variable. The end value and the step are evaluated once, when the loop starts.
- One scan may execute at most **100 000 steps**. A loop that never ends stops with `more than 100000 steps in one scan (endless loop?)` instead of freezing the simulator.
- A loop runs completely within one scan. To wait for something, use a timer (section 7), not a loop.

---

## 6. Values, operators and functions

### Literals

| Write | Value |
|---|---|
| `42`, `-7`, `1_000` | Whole numbers |
| `3.14`, `2.5e3` | Decimal numbers |
| `16#FF`, `2#1010`, `8#17` | Hex, binary, octal |
| `TRUE`, `FALSE` | Booleans |
| `T#500ms`, `T#5s`, `T#1m30s`, `T#2h` | Durations (in seconds) |
| `'text'` | Text |

### Operators, highest priority first

| Operators | Meaning |
|---|---|
| `( )` | Grouping |
| `**` | Power |
| `-x`, `NOT x` | Negation, logical NOT (bitwise NOT on whole numbers) |
| `*`, `/`, `MOD` | Multiply, divide, remainder |
| `+`, `-` | Add, subtract |
| `<`, `>`, `<=`, `>=` | Compare |
| `=`, `<>` | Equal, not equal |
| `AND` (or `&`), `XOR`, `OR` | Logic on TRUE/FALSE, bitwise on whole numbers |

- Dividing two whole numbers gives a whole number (`7 / 2` = 3). Write `7.0 / 2` to get 3.5.
- Division or `MOD` by zero is a runtime error.

### Functions

| Function | Result |
|---|---|
| `ABS(x)`, `SQRT(x)`, `EXP(x)`, `LN(x)`, `LOG(x)`, `EXPT(x, y)` | Absolute value, square root, e^x, natural log, base-10 log, x to the power y |
| `SIN(x)`, `COS(x)`, `TAN(x)`, `ASIN(x)`, `ACOS(x)`, `ATAN(x)` | Trigonometry (radians) |
| `MIN(a, b, ...)`, `MAX(a, b, ...)` | Smallest, largest |
| `LIMIT(mn, x, mx)` | x clamped between mn and mx |
| `SEL(g, a, b)` | a if g is FALSE, b if g is TRUE |
| `MUX(k, a, b, c, ...)` | The k-th value (0-based) |
| `TRUNC(x)`, `ROUND(x)`, `ROUND(x, n)`, `FLOOR(x)`, `CEIL(x)` | Rounding |
| `SHL(x, n)`, `SHR(x, n)` | Bit shift left, right |
| `RANDOM(lo, hi)` | Random decimal between lo and hi (simulator extra, not IEC) |
| `INT_TO_REAL(x)`, `REAL_TO_INT(x)`, `TO_BOOL(x)`, `TO_DINT(x)`, ... | Type conversion. Any `<type>_TO_<type>` or `TO_<type>` works. |

---

## 7. Timers, counters and edges (function blocks)

Declare an instance in `VAR`, call it on every scan with its inputs, then read its outputs with `name.OUTPUT`.

```
VAR
  delay : TON;
END_VAR

delay(IN := pressure > 900.0, PT := T#10s);
high_alarm := delay.Q;          // TRUE after 10 s above 900
```

| Block | Inputs | Outputs | Behaviour |
|---|---|---|---|
| `TON` (on-delay) | `IN`, `PT` | `Q`, `ET` | `Q` turns TRUE when `IN` has been TRUE for `PT`. |
| `TOF` (off-delay) | `IN`, `PT` | `Q`, `ET` | `Q` stays TRUE for `PT` after `IN` turns FALSE. |
| `TP` (pulse) | `IN`, `PT` | `Q`, `ET` | A rising `IN` gives a `Q` pulse of length `PT`. |
| `CTU` (count up) | `CU`, `R`, `PV` | `Q`, `CV` | `CV` adds 1 on each rising `CU`. `R` resets it. `Q` = `CV >= PV`. |
| `CTD` (count down) | `CD`, `LD`, `PV` | `Q`, `CV` | `LD` loads `PV`. `CV` subtracts 1 on each rising `CD`. `Q` = `CV <= 0`. |
| `R_TRIG` | `CLK` | `Q` | TRUE for one scan when `CLK` goes FALSE→TRUE. |
| `F_TRIG` | `CLK` | `Q` | TRUE for one scan when `CLK` goes TRUE→FALSE. |

- Timers run on real time, so their accuracy is about one scan period. A 5 s timer in a 1 s scan reports `Q` between 5 and 6 s.
- Call each block once per scan, also when its input is FALSE, so it sees the change.

---

## 8. Recipes

**Scale a raw value (0..4095 → 0..100 %)**
```
level_pct := raw_level * 100.0 / 4095.0;
```

**Copy a block of registers with a loop**
```
VAR i : INT; END_VAR
FOR i := 0 TO 9 DO
  holding[40101 + i] := input[30001 + i];
END_FOR;
```

**Copy a value to another device of the same protocol**
```
meter2.setpoint := setpoint;
```

**Alarm with hysteresis (on at 90, off at 85)**
```
IF level >= 90.0 THEN
  high_alarm := TRUE;
ELSIF level <= 85.0 THEN
  high_alarm := FALSE;
END_IF;
```

**Command and feedback with operating time (for example a breaker or valve)**
```
VAR travel : TON; END_VAR
travel(IN := open_cmd, PT := T#3s);
IF travel.Q THEN
  is_open := TRUE;
ELSIF NOT open_cmd THEN
  is_open := FALSE;
END_IF;
```

**Totalizer (scan period 1 s, flow per hour)**
```
total := total + flow / 3600.0;
```

**Count events**
```
VAR trips : CTU; END_VAR
trips(CU := trip, R := reset_cmd, PV := 3);
trip_count := trips.CV;
lockout := trips.Q;              // TRUE after 3 trips
```

**Pack 16 booleans into one register**
```
VAR i : INT; w : WORD; END_VAR
w := 0;
FOR i := 0 TO 15 DO
  IF coils[1 + i] THEN
    w := w OR SHL(1, i);
  END_IF;
END_FOR;
status_word := w;
```

**Average over DNP3 analog inputs**
```
VAR i : INT; sum : REAL; END_VAR
sum := 0.0;
FOR i := 0 TO 2 DO
  sum := sum + ai[i];
END_FOR;
i_avg := sum / 3.0;
```

---

## 9. Troubleshooting

| Message | Cause and fix |
|---|---|
| `unknown name 'x': not a point of this device and not declared in VAR ... END_VAR` | Typo in a point name, or a local variable that is not declared. Check the point table for the exact name. |
| `expected END_IF but found ...` | A block is not closed, or a `;` is missing on the line before. |
| `unexpected ';'` | Something is missing before the `;`, for example `x := a * ;`. |
| `unknown table input (this device has: holding, coils)` | The device has no point in that table. ROC devices have no tables. |
| `holding[40020] is not mapped to a point` | No point starts at that address. Remember that 32-bit points take 2 registers. |
| `more than 100000 steps in one scan (endless loop?)` | A `WHILE` or `REPEAT` condition never becomes FALSE. |
| `division by zero` | Guard the division: `IF b <> 0 THEN x := a / b; END_IF;` |
| `TON has no input X` | Wrong input name. See the table in section 7. |
| A value written by the script is overwritten | The point also has a **Simulation** mode, or a master writes it. |
| The script runs but nothing changes | Check that **Enabled** is on and that you clicked **Apply**. The status must say `Running`. |

---

## 10. Limits

- Arrays, structures, user-defined functions and function blocks are not supported. Use address access (`holding[...]`) instead of arrays.
- ROC Plus scripts use point names only (no address access).
- A script reaches the points of its own protocol only. Protocols have separate data and never share points.
- Scripts run in the simulator, not on the master. Values written by a script are not saved unless you click **Save**.
