# Cooker contract

## Purpose
Prepares the orders it receives and reports each one to the Logbook.

## Incoming messages
| Command (exact string) | Payload type | What happens |
|---|---|---|
| Burgers | I32: number of burgers | Prepares the burgers, then logs "<n> burgers ordered". |
| Meal | none | Prepares one meal, then logs "Meal ordered". |
| Stop | none | Leaves the loop and releases the Cooker queue. |
| (any other command) | any | Logs `"<command>" = unknown command`. |

## Outgoing messages
| Destination | Command (exact string) | Payload type | When sent |
|---|---|---|---|
| Logbook | Log Message | Log Message Type.ctl {time, emitter: "Cooker", msg} | After each Burgers or Meal order, and for each unknown command. |

Use `Send Log Message.vi` to send to the Logbook.
