# Logbook contract

## Purpose
Writes every log message it receives as one line in a text file on the user's Desktop: `logbook.txt`.

## Incoming messages
| Command (exact string) | Payload type | What happens |
|---|---|---|
| Log Message | Log Message Type.ctl {time: timestamp, emitter: string, msg: string} | Appends one line `HH:MM:SS : [emitter] msg` to `logbook.txt`. The file is created if it does not exist. |
| Stop | none | Leaves the loop and releases the Logbook queue. |

## Outgoing messages
None.

Other modules send to the Logbook with `subs\Send Log Message.vi`.
