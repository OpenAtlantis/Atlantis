# AML: Atlantis Markup Language

AML is a small tag language for formatted text. Scripts use it to write
styled output to spawns, set a spawn's status bar, and read or replace the
line that triggered an event. AML looks like HTML but is not parsed as
HTML. Read the rules below before assuming any HTML behavior carries over.

Atlantis 0.9.7 added AML in February 2007. The `<class>`, `<tooltip>`, and
`<gag>` tags and status bar support came later in 2007. Until this page
was written, the only documentation was the changelog and comments in the
Perl and Lua modules.

The implementation is a category on `NSAttributedString` in
[`Extensions/NSAttributedStringAdditions.m`](../../Extensions/NSAttributedStringAdditions.m):

- `initWithAML:forWorld:` and
  `initWithAML:forWorld:withFont:withDefaultFG:withDefaultBG:` parse AML
  into an attributed string.
- `stringAsAML` converts an attributed string back to AML.

A [design proposal](StyledTextProposal.md) describes a structured
replacement for script use.

## Where AML is used

| Purpose | JavaScript | Perl | Lua |
| --- | --- | --- | --- |
| Append to a spawn | `ScriptBridge.appendAMLToSpawnInWorld(aml, spawn, world)` | `Atlantis::DisplayOnSpawn($spawn, $aml)`, `$spawn->output($aml)` | `Atlantis:displayText(spawn, aml)` |
| Replace the event line | `ScriptBridge.replaceEventLineInSession(aml, session)` | `Atlantis::ReplaceEventLine($aml)` | `Atlantis:replaceLine(aml)` |
| Set status bar text | `ScriptBridge.setStatusBarTextForSpawnInWorld(text, spawn, world)` | `Atlantis::SetStatusbarText($spawn, $aml)`, `$spawn->setStatusbarText($aml)` | `Atlantis:setStatusText(spawn, text)` (broken, see [Known issues](#known-issues)) |
| Read the event line | `AtlantisState["event.script.lineAML"]` | `$Atlantis::StateData{'event.script.lineAML'}` | `AtlantisState["event.script.lineAML"]` |

All three write paths parse AML. The JavaScript guide describes the status
bar call as taking text, but its argument is AML too
([#21](https://github.com/jimcheng256/Atlantis/issues/21)).

The paths differ in their defaults:

- **Spawn output and line replacement** start from the world's font
  (`atlantis.formatting.font`), default text color
  (`atlantis.colors.default`), background (`atlantis.colors.background`),
  and paragraph style.
- **Status bar text** starts from the small system font, black text, and no
  background.
- **Spawn output** adds a trailing newline if the result doesn't end with
  one, and timestamps the line.
- **Line replacement** timestamps the line but adds no newline. Server
  lines reach events with their trailing `\n`, and `event.script.lineAML`
  includes it. Keep the newline when you build a replacement; without it,
  the replaced line runs into the next one.
- A replacement that parses to no text is ignored, and the original line
  stays.

`event.script.lineAML` is set when an event starts and updated whenever the
line is replaced. It's available only to scripts.

## Syntax

AML is plain text with tags in angle brackets. Text outside tags is copied
through with these five entities decoded:

| Entity | Character |
| --- | --- |
| `&lt;` | `<` |
| `&gt;` | `>` |
| `&amp;` | `&` |
| `&quot;` | `"` |
| `&apos;` | `'` |

No other entity is recognized. `&nbsp;`, `&#65;`, and the like stay as
literal text. A bare `>` in text is fine. A bare `<` always starts a tag,
so escape it as `&lt;`. Newlines in text are kept as-is.

A tag runs from `<` to the next `>`. There are no quoted attributes, so a
tag's argument can't contain `>`. The tag name is case-insensitive.

The argument starts after **exactly one space**. Two spaces give an empty
argument, and a tab makes the tag unrecognized. Unknown tags, including
`<br>`, `<br/>`, and `<p>`, are dropped silently. The text around them
still appears.

Tags don't nest. Each one changes the current formatting state, which
applies to all following text until another tag changes it. Nothing needs
to be closed at the end of the string.

## Tag reference

### Text color

| Tag | Effect |
| --- | --- |
| `<ansi N>` | Text color from the world's 16-color ANSI palette, where N is 0–15 (8–15 are the bright colors). `-1` restores the default text color. Out-of-range values are ignored. Non-numeric values read as 0. |
| `<ansi_bg N>` | Background from the ANSI palette, with the same rules. `-1` restores the default background. In status bar text there's no default background, so `-1` leaves the current one. |
| `<color #RRGGBB>` | Text color from a six-digit hex code. The `#` is optional. |
| `<color -1>` | Restores the last `<ansi>` palette color. It throws if no `<ansi>` tag came first. |
| `<bg #RRGGBB>` | Background from a hex code. |
| `<bg -1>` | Restores the last `<ansi_bg>` palette color, or the default background if none was set. |

Hex codes must have six digits. Three-digit codes like `#fff` and color
names like `red` throw an exception. A six-letter name like `orange`
parses as garbage hex. Characters that aren't hex digits count as 0.

### Style

| Tag | Effect |
| --- | --- |
| `<b>`, `</b>` | Bold on or off |
| `<i>`, `</i>` | Italic on or off |
| `<u>`, `</u>` | Single underline on or off |

These are switches, not counted nesting. `<b><b>x</b>y` leaves `y`
unbold. A closing tag when the style is already off does nothing. Bold
and italic use the base font's bold and italic variants, so they only
show if the font has them.

### Links

`<link URL>` makes the following text a link, and `</link>` ends it. The
URL is everything after the first space, including any later spaces. It
isn't entity-decoded, so write `&` directly. `<link>` with no URL ends any
open link. The link is stored as a string, and the spawn's normal link
handling opens it.

### Whole-line tags

These tags set properties of the entire result, wherever they appear in
the string. They take effect only if the result contains at least one
character. AML that is only line tags produces nothing.

| Tag | Effect |
| --- | --- |
| `<class NAME>` | Sets the line class (`RDLineClass`). The **Line class** event condition matches on it. HTML logs add it as a CSS class on the line's `<div>`. If several appear, the last one wins. The value isn't entity-decoded. |
| `<tooltip TEXT>` | Adds a hover tooltip line. Repeat the tag for more lines. Tooltips appear under the line's timestamp. TEXT is entity-decoded, so write `&gt;` for `>`. |
| `<gag log>`, `<gag screen>`, `<gag log screen>` | Omit the line from logs, from the screen, or from both. Words can appear in any order and in any case. Unknown words are ignored. |

Atlantis uses the line classes `console` for its own status messages and
`localEcho` for echoed input. Log replay skips `console` lines, and HTML
logs already put every line in the `mushText` class. Avoid those three
names for your own classes.

## Example

```js
const aml =
  "<class loot><tooltip Picked up at 14:02>" +
  "<ansi 11><b>Loot:</b><ansi -1> 3 gold &amp; a " +
  "<link https://wiki.example/rope><u>rope</u></link>\n";

ScriptBridge.appendAMLToSpawnInWorld(aml, "loot", AtlantisState["world.name"]);
```

This prints a bright yellow, bold `Loot:` followed by default-colored text
with an underlined link. The line gets the `loot` class and a tooltip.

## Converting text to AML

`stringAsAML` produces the AML that `event.script.lineAML` holds. It
writes:

- `<class>`, `<gag>`, and `<tooltip>` tags first, taken from the first
  character's attributes only.
- `<ansi N>` and `<ansi_bg N>` wherever the stored palette index changes,
  with `-1` for no index.
- `<b>`, `<i>`, and `<u>` switches.
- `<link URL>…</link>` around each linked run.
- Text with the five entities escaped. Each `\r` becomes `<BR/>`.

The round trip isn't lossless. Expect these differences when you modify
`lineAML` and pass it back:

- **Colors:** only the 16 ANSI palette colors survive. Server text in
  256-color or truecolor, and text colored with `<color>` or `<bg>`,
  comes back in the default color. Highlights that change color without
  setting a palette index are dropped too.
- **Carriage returns:** `\r` is written as `<BR/>`, which the parser drops.
- **Tooltips:** tooltip text is written unescaped. A tooltip containing
  `>` or `<` is cut short when it's parsed again, and its remainder
  appears in the line as text.
- **Links:** a URL containing `>` breaks the tag.
- **Line properties:** whole-line properties set only on later characters
  are lost.
- **Other attributes:** fonts other than the world font, underline styles
  other than single, strikethrough, and other attributes don't survive.

## Known issues

The parser and serializer have no hosted test coverage. The cases below
were checked with a standalone probe that compiles the production
`NSAttributedStringAdditions.m` against a stub world.

| Input or call | Result |
| --- | --- |
| Unterminated tag, such as `hello <b` | Throws `NSInvalidArgumentException` ([#20](https://github.com/jimcheng256/Atlantis/issues/20)) |
| `<ansi>`, `<ansi_bg>`, `<color>`, `<bg>` with no argument, including `</ansi>` | Throws `NSRangeException` |
| `<color -1>` before any `<ansi>`, or after an out-of-range `<ansi>` | Throws `NSRangeException` |
| `<color>` or `<bg>` with fewer than six characters after an optional `#` | Throws `NSInvalidArgumentException` |
| `stringAsAML` on text with no font attribute | Emits stray `<b>` or `<i>` tags from uninitialized flags |
| Lua `Atlantis:setStatusText` | Calls `setStatusBarText_forSpawn`, which `ScriptBridge` doesn't implement. The bridge selector is `setStatusBarText:forSpawn:inWorld:`. Found by code inspection. |

A script that hits one of these exceptions stops at that call. Until the
parser is hardened, build AML from trusted fragments and escape any server
or user text you insert into it.
