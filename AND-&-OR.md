# AND & OR
The AND operator is represented with a ` ` (space) character and the OR operator is represented with a `|` (pipe) character.

PQL | SQL | Comments
--- | --- | ---
`id > 5 id < 10` | `id > 5 AND id < 10`
`id > 5 | id < 10` | `id > 5 OR id < 10`
`id>5|"5" -4|-` | `id > 5 OR '5' AND -4 OR NULL`