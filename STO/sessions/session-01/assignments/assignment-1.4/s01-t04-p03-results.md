# Assignment 1.4 – Button counter

**Pair:** 03

## Prediction

Ten presses should produce ten counts. Each accepted press should toggle the LED once. Releasing the button should leave the count and LED state unchanged. The heartbeat interval for pair 03 is 1000 ms + 100 ms × 3 = **1300 ms**.

## Three fixes

| Problem | Fix | How it works |
|---|---|---|
| Ghost presses | External 10 kΩ pull-up on GPIO32 | The resistor holds GPIO32 HIGH when the button is released. Pressing the button connects the input to GND and pulls it LOW. |
| Double counts | Require a stable input for 20 ms | A level change is accepted only after it stays stable for 20 ms. The count increases only when the accepted level becomes LOW. An accepted release leaves the count unchanged. |
| Missed presses | Use non-blocking timing with `millis()` | The loop keeps checking the button between heartbeat messages. It prints `alive` every 1300 ms without using `delay()`. The LED toggles in the accepted-press branch. |

## Test observations

| Check | Observation |
|---|---|
| Raw edge capture | [Record whether the dump shows extra transitions clustered around a press or release. Note the falling edge count and overflow.] |
| Debounced count | [Record the final count after ten presses and whether the count stayed the same on release.] |
| Heartbeat during the button test | Consecutive `alive` timestamps were reported 1300 ms apart. [Verify that the submitted log shows this during the presses.] |
| LED | [Record whether it toggled once per press and stayed unchanged on release.] |
