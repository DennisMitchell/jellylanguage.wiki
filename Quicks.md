# Quicks

From the Tutorial:
> Jelly link definitions are composed, at the lowest level, of tokens, and the Jelly parser pushes them to a list of chains when parsing your program. Certain tokens, however, have a very special meaning: they’re commands to the parser itself, either pushing a special value to the current chain, or operating on the links most recently pushed to the chain being parsed – somewhat like _parse-time postfix operators_.

For now this is just a list of quicks, an explanation will be added later.

| Symbol | Description |
|:---:|:---:|
| `©` | Copy link result to register (`®` atom to retrieve) |
| `ß` | This link |
| `¢` | Last link as a nilad |
| `Ç` | Last link as a monad |
| `ç` | Last link as a dyad |
| `Ñ` | Next link as a monad |
| `ñ` | Next link as a dyad |
| `¦` |
| `¡` |
| `¿` |
| `/` |
| `\` |
| `¤` | Nilad followed by links as a nilad |
| `$` | Last two links (if not part of an LCC) as a monad |
| `¥` | Last two links (if not part of an LCC) as a dyad |
| `#` |
| `?` | If last link produced a truthy output, thirdtolast link, else secondtolast link |
| `⁺` | Duplicates the previous link
| `@` | Swaps the operands for the previous link
| `Ð¡` |
| `Ð¿` |
| `Ðf` |
| `Ðḟ` |
| `ÐL` |
| `ÐĿ` |
| `ÐḶ` |