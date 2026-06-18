Scan the entire repository for `ponytail:` comments using the pattern `(#|//) ?ponytail:`. These mark deferred simplifications.

For each marker found, output a ledger entry:

`[path:line] <what was simplified> | ceiling: <stated limit> | upgrade: <trigger to revisit>`

Flag entries as **no-trigger** if the comment lacks an explicit upgrade path — those risks may be forgotten indefinitely.

End with: total markers found, how many lack upgrade triggers. If no markers: "No ponytail: debt. Clean ledger."
