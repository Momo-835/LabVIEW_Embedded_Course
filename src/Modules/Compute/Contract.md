# Compute contract

## Purpose
Computes the magnitude |a| of each acceleration vector it receives and reports it to the Logbook.

## Incoming messages
| Command (exact string) | Payload type | What happens |
|---|---|---|
| Accel Vector | cluster {X-Axis, Y-Axis, Z-Axis} (DBL) | Computes abs(a) = sqrt(x² + y² + z²), then logs "|a| = <value> g". |
| Stop | none | Leaves the loop and releases the Compute queue. |
| (any other command) | any | Logs `"<command>" = unknown command`. |

## Outgoing messages
| Destination | Command (exact string) | Payload type | When sent |
|---|---|---|---|
| Logbook | Log Message | Log Message.ctl {time, emitter: "Compute", msg} | After each Accel Vector message, and for each unknown command. |