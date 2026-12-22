# EXPLAIN: tracelite in plain words

This file is for Martin Muskov, so every part of the project can be explained and defended without notes. Claude Code (an AI assistant) wrote the code under Martin's direction. The goal of this file is that you can open any file, say what it is for, and answer "why did you do it that way?" honestly.

## The one-minute version

CAN and I2C are two ways small chips talk to each other (cars use CAN, sensors on a board use I2C). When something goes wrong, engineers record a log: one text line per message. tracelite reads such a log, turns each line into a typed object (an "event"), and checks the events against rules: "this message should come every 10 ms", "nobody answered this address", "too many error frames in a row".

It reads text files only. It was never connected to a real bus. The logs it was tested on come from my own simulator (canlite), a Linux virtual CAN interface, and one trace I wrote by hand.

## The picture

```
a text line
    |  parse_line (parse.cpp)
    v
an Event: CanFrame, CanError, NodeStateNote or I2cEvent
    |  Checker feeds it to every rule (checker.hpp, rules.cpp, stats.cpp)
    v
Findings (info, warning, error, critical)
    |  report.cpp
    v
text or JSON, plus an exit code
```

## File by file

| File | What it is for | One thing to be able to say |
|---|---|---|
| `events.hpp`, `events.cpp` | The event types: a CAN frame, a CAN error frame, a note that a node changed state, an I2C event. `Event` is a `std::variant` of those four. | A variant holds exactly one of a fixed list of types. The compiler knows the list, so there are no base classes and no allocation. |
| `result.hpp` | `Result<T>`: a value or a `ParseError`. | C++20 has no `std::expected`, so this is a small copy of the idea. Errors are returned, not thrown, so one bad line cannot stop the run. |
| `parse.hpp`, `parse.cpp` | Turn a line into an event. | Uses `std::from_chars` (fast, no allocation, no locale) and `std::string_view` (look at the text without copying it). A whole token must be a number: `12x` is rejected. |
| `ring_buffer.hpp` | `RingBuffer<T, N>`: the last N items in a fixed array. | When full, the oldest item is dropped. Used for "the last N timestamps". It works at compile time (`constexpr`) and the tests prove it with `static_assert`. |
| `finding.hpp` | A finding (severity, time, rule name, message) and the list of them. | The list is sorted by time at the end, because some rules only report at the end of the log. |
| `rules.hpp`, `rules.cpp` | The checks (below). | A rule is anything with a `name`, `on_event` and `finish` (a C++20 concept called `Rule`). No base class. |
| `stats.hpp`, `stats.cpp` | Counts and timing per CAN id and per I2C address. | Uses Welford's method for mean and spread: one pass, no stored samples, and it stays accurate. |
| `checker.hpp` | Holds the rules in a `std::tuple` and gives each event to each rule. | No virtual calls: the compiler knows every rule type. Adding a rule is one line in a list. |
| `report.hpp`, `report.cpp` | Prints findings and statistics as text or JSON. | JSON is written by hand; the tests contain a strict JSON checker so bad quoting would fail a test. |
| `cli.hpp`, `cli.cpp`, `main.cpp` | The command line. | `run_cli` is a plain function taking streams, so tests can call it without starting a process. `main` is three lines. |
| `tests/` | 78 doctest test cases. | Includes a round-trip test (5,000 random frames printed and parsed back) and a test that feeds 20,000 damaged lines and checks nothing crashes. |
| `bench/bench.cpp` | Timing of the parser, the parser with rules, and ring buffer vs `std::deque`. | Reports the CPU and compiler, takes the best of 5 runs, prints a checksum so the compiler cannot delete the work. |
| `fuzz/fuzz_parse.cpp` | A libFuzzer target: random bytes go through the parser and every rule. | It aborts if the parser breaks its own promises (for example a classic frame with more than 8 bytes). |

## The rules, one by one

- **`time-order`**: a timestamp earlier than the one before it. Logs from two sources merged badly look like this.
- **`can-rate`**: you say "id 0x100, at most 10 frames in 50 ms". It keeps the last 11 timestamps in a ring buffer and compares the oldest with the newest.
- **`can-period`**: you say "id 0x100 every 10 ms, 20% tolerance". A gap more than 12 ms is "late" (and says how many frames are probably missing); less than 8 ms is "early". At the end of the log it also reports an id that never appeared or that stopped.
- **`can-bus-off`**: reads the Linux error-frame ids and canlite's state notes. Reports the first error frame, an error storm (10 error frames within 5 ms by default), error-passive, bus-off (critical) and how long recovery took.
- **`can-duplicate-id`**: a heuristic. It cannot see who sent a frame, so it learns which ids are periodic, then reports a change in data length or frame format, or many frames far earlier than usual ("suspected two senders"). It is the weakest rule and the README says so.
- **`i2c-ack`**: an address that nobody ACKed (error), a write byte refused, a master that keeps reading after a NACK, a master that ACKs the last byte of a read (it should NACK it).
- **`i2c-protocol`**: a data byte with no START, an empty START/STOP pair, a log that ends inside a transaction.
- **`i2c-timing`**: bytes closer together than 9 clocks at 400 kHz allow (the limit is an option), and a byte much slower than the typical one, which hints at clock stretching.

## Words you might be asked about

- **CAN error frame / bus-off.** A CAN node counts its own errors. Too many and it goes "error-passive", then "bus-off", where it stops sending until it recovers. canlite simulates this; Linux reports it as special frames whose id has the top bits set (`0x20000000` and a class).
- **ACK / NACK in I2C.** After each byte, the receiver pulls the line low (ACK) to say "got it". Staying high is a NACK. A NACK on the address byte means no device lives at that address.
- **Clock stretching.** An I2C slave may hold the clock line low to say "wait". In a log it shows up only as a slow byte, which is why the rule is a guess.
- **`std::variant` vs inheritance.** A variant is a closed list of types known at compile time and stored inline. Inheritance is open (anyone can add a subclass) and needs pointers and virtual calls. Here the event kinds are a fixed list, so a variant fits.
- **RAII.** Resources (memory, files) are owned by objects and released by their destructors. Here: `std::vector`, `std::string` and `std::ifstream` own everything, there is no `new` or `delete`, and the sanitizer runs found no leaks.
- **Concepts.** A named requirement on a template type. `Rule` and `RingItem` say what a type must offer, and the compiler gives a short error if it does not.
- **Why `-Werror` and sanitizers?** Warnings become errors so none are left to rot. AddressSanitizer finds memory mistakes and UBSan finds undefined behaviour while the tests run.

## How to answer honestly

- "Did you test it on a real car or board?" No. Only simulated and hand-made logs. The README and LIMITS.md say so.
- "How do you know the rules are right?" They match the written definitions and the tests check each one on small examples. They have not been compared with real captures, and `can-duplicate-id` in particular would need real data to tune.
- "Is 3 M lines per second good?" It is fine for log files. The figure is for synthetic lines on one laptop and is not a claim about any other machine.
- "Did AI write this?" Yes, Claude Code wrote it with direction and review, and the README says so. What you can show is that you understand it, which is what this file is for.
- "What would you do next?" Run it on a real candump capture and tune the rules, add a DBC file reader so ids get names, and add SocketCAN live input. None of those is done.

## Try it yourself in ten minutes

1. Build and run the tests (commands in the README).
2. `build/tracelite check --period 0x100:10ms tests/data/canlite-bus-demo.log`. Find the bus-off line and the "late" line. Open the log and find the same moment.
3. `build/tracelite check examples/i2c-faults.trace`. Open the file and match each finding to the line that causes it.
4. Edit `examples/i2c-faults.trace`: change a `NACK` to `ACK`, run again, and see the finding disappear.
5. Open `include/tracelite/rules.hpp`, find `CanPeriodRule`, then `src/rules.cpp`, and read `CanPeriodRule::on_event`. It is about 30 lines.
