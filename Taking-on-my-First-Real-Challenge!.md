Today on 9/5/2026, I will be taking on my first real challenge.

### Project Overview

Building a virtual traffic light controller in Wokwi that handles a 4-way intersection, pedestrian crossings, emergency overrides, and light sensing—all without pausing the code.

---

### What I'm Building

* **Inputs:** 2 pushbuttons (Pedestrian Walk, Emergency Vehicle) and 1 potentiometer (Day/Night light sensor).
* **Outputs:** 8 LEDs (6 for intersection traffic, 2 for pedestrian signal) and 1 buzzer (audio cue for pedestrian walk).

---

### Key Requirements

* **No-Pause Timing:** Use `millis()` instead of `delay()` so the microcontroller keeps reading inputs constantly.
* **State Machine:** Track the intersection's status using custom `enum` states and a `switch/case` loop.
* **Day vs. Night Mode:**
* Potentiometer value high: Normal timed green/yellow/red light cycle.
* Potentiometer value low: Night mode (flashing yellow in main direction, flashing red in cross direction).


* **Pedestrian Walk Request:** Button press sets a walk request flag. The system finishes its current green light safely before stopping all car traffic and enabling the pedestrian walk signal and buzzer.
* **Emergency Vehicle Override:** Button press immediately forces the lights to cycle to yellow, stop cross traffic, and clear a green lane for the emergency vehicle within half a second.
* **Debounce & Fault Guard:** Filter button bounces so false presses don't trigger emergency modes or lock up the state machine.

---

### Documentation Specs

* **Allowed:** C/C++ reference guides, Wokwi documentation, syntax lookups, and code snippets for single tasks (like reading analog values or debouncing buttons).
* **Not Allowed:** Copy-pasting full traffic light projects.
* **Goal:** Design the system logic, write the state transitions, and configure the circuit yourself.

---

### Estimated Time Breakdown

I should expect 9-15 hours total for me to finish, broken across multiple days.