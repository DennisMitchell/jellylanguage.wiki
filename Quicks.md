# Quicks

From the Tutorial:
> Jelly link definitions are composed, at the lowest level, of tokens, and the Jelly parser pushes them to a list of chains when parsing your program. Certain tokens, however, have a very special meaning: they’re commands to the parser itself, either pushing a special value to the current chain, or operating on the links most recently pushed to the chain being parsed – somewhat like _parse-time postfix operators_.

For easy copying:

- Link references: `ß¢ÇçÑñ£Ŀŀ¦`
- Control flow: `¡¿?#ÐLÐĿÐḶÐ¡Ð¿`
- Link modifiers: `/\@⁺"'{}`
- Mapping & filtering: `€Ð€ÐfÐḟ`
- String manipulation: `“”`
- Chain separators: `¤$¥øµð`

For now this is just a list of quicks, an explanation will be added later.

| Symbol | Description | Syntax
|--------|-------------|-------
| `©` | Copy link result to register (`®` atom to retrieve). | `<link>©`
| `ß` | This link, with the same arity. | `ß`
| `¢` | Last link as a nilad. | `¢`
| `Ç` | Last link as a monad. | `Ç`
| `ç` | Last link as a dyad. | `ç`
| `Ñ` | Next link as a monad. | `Ñ`
| `ñ` | Next link as a dyad. | `ñ`
| `£` | Link at index n as a nilad. | `<index>£`
| `Ŀ` | Link at index n as a monad. | `<index>Ŀ`
| `ŀ` | Link at index n as a dyad. | `<index>ḷ`
| `¦` | Apply link to items at specific indices. | `<link><indices>¦`
| `¡` | Repeat n times. | `<link><repetitions>¡`
| `¿` | While loop. | `<body><condition>¿`
| `/` | Reduce or n-wise reduce. | `<dyad>/` or `<dyad><nilad>/`
| `\` | Cumulative reduce or n-wise overlapping reduce. | `<dyad>/` or `<dyad><nilad>/`
| `¤` | Nilad followed by links as a nilad. |
| `$` | Last two links (if not part of an LCC) as a monad |
| `¥` | Last two links (if not part of an LCC) as a dyad |
| `ø` | End the current chain, start a new niladic chain |
| `µ` | End the current chain, start a new monadic chain |
| `ð` | End the current chain, start a new dyadic chain |
| `#` | Find first n matches. | `<condition><amount>#`
| `?` | Ternary if. | `<if-clause><else-clause><condition>?`
| `⁺` | Duplicates the previous link.
| `@` | Swaps operands. | `<dyad>@`
| `"` | Vectorize/zipwith. | `<dyad>"`
| `'` | For monads, flat. For dyad, spawn. | `<monad/dyad>'`
| `“` | Start a string (string can include newlines). | `“<string>”`
| `”` | Quote the next character, or end a string (not needed at the end of the file). | `“<string>”`, `”<character>`
| `{` | Turn a monad into a dyad. Uses the left argument. | `<monad>{`
| `}` | Turn a monad into a dyad. Uses the right argument. | `<monad>}`
| `€` | Each. Map a link over its left argument. | `<monad/dyad>€`
| `Ð€` | Each. Map a link over its right argument. | `<dyad>Ð€`
| `Ð¡` | Like `¡`. Collects all intermediate results.
| `Ð¿` | Like `¿`. Collects all intermediate results.
| `Ðf` | Filter. Keep all items that satisfy a condition. | `<condition>Ðf`
| `Ðḟ` | Filter. Discard all items that satisfy a condition. | `<condition>Ðḟ`
| `ÐL` | Loop. Repeat until the results are no longer unique. | `<link>ÐL`
| `ÐĿ` | Like `ÐL`. Collects all intermediate results.
| `ÐḶ` | Like `ÐL`. Collects all results in the loop.
