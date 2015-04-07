Thinking of a console UI, perhaps implemented in Haskell with [vty-ui](https://jtdaugherty.github.io/vty-ui/).

- log formats
  - `{json}\n`
  - `{json}\r\n`
  - `RS+{json}*` a la https://tools.ietf.org/html/rfc7464
  - `timestamp {json}\n`
  - etc

- pinning
  - interactively select a log entry to "pin", so that it remains on-screen. That is, when it would normally scroll off the top or bottom of the screen, it will instead remain on screen at the top or bottom positions.
  - when multiple entries are pinned, they "stack", so that they maintain their order.

- filters
  - and/or around multiple filters
  - choose keys to render per-filter, i.e. so you can say "show me fields A and B when entry matches X=1 and Y=BAR"
  - optionally allow filters to auto-pin matches messages
  - support nested queries etc, likely with "JSONPath" (Haskell implementation at [jspath](https://hackage.haskell.org/package/jspath)).
  - persistence: filters and groups of filters should be persisted between sessions.
  - filters can be disabled without deleting them.
  - filters and groups of filters can have names
  - negation

- tailing
  - continuously read the tail of a file and apply filters to new data