# Proposal: structured styled text for scripts

Status: draft for discussion.

This proposal replaces AML strings with a structured representation of
styled text that scripts read and write as data. It keeps AML working as
a legacy input format. The current format and its problems are described
in [AML](AML.md).

## Problem

Scripts format output by building AML strings, which leads to four
problems:

- **Escaping.** Scripts concatenate server and user text into markup.
  A stray `<` or `&` changes the formatting, and some malformed input
  throws and stops the script.
- **Lossy round trips.** `event.script.lineAML` loses 256-color and
  truecolor text, highlight colors, carriage returns, tooltips containing
  `<` or `>`, and line properties set after the first character.
- **Surprising semantics.** AML looks like HTML but behaves like a stream
  of state commands. Tags are switches rather than nested elements,
  `<color -1>` depends on earlier tags, and unknown tags vanish.
- **Unclear contracts.** Line properties can appear anywhere in the
  string. Output, line replacement, and status text start from different
  defaults and handle the trailing newline differently.

Most of these come from the API taking a string. A better syntax alone
wouldn't remove the escaping problem.

## Goals

- Scripts can read a line, change it, and write it back with no loss of
  anything Atlantis displays.
- Inserting arbitrary text needs no escaping and can't change formatting.
- Malformed input never throws. It produces the best result available and
  reports what was wrong.
- One documented model is shared by JavaScript, Perl, Lua, spawn output,
  line replacement, and status text.
- Existing AML scripts keep working.

## Non-goals

- Arbitrary rich text such as fonts, sizes, images, or layout.
- Changing how the ANSI filter interprets server escape codes, beyond
  recording which kind of color it applied.
- Replacing the HTML output path (`appendHTMLToSpawnInWorld`).

## Model

A styled line has text, a list of styled spans, and line properties.
Its JSON form, which all scripting languages share, looks like this:

```json
{
  "version": 1,
  "text": "Loot: 3 gold & a rope",
  "spans": [
    { "start": 0, "end": 5, "fg": { "ansi": 11 }, "bold": true },
    { "start": 17, "end": 21, "underline": true,
      "link": "https://wiki.example/rope" }
  ],
  "line": {
    "class": "loot",
    "tooltips": ["Picked up at 14:02"],
    "omit": ["log"]
  }
}
```

### Text and offsets

`text` is the visible text without the line terminator. Atlantis adds the
terminator when it displays or stores the line. This removes the current
trap where a line replacement without `\n` runs into the next line.

`start` and `end` are UTF-16 code unit offsets, with `end` exclusive.
They match JavaScript string indexes and `NSString` ranges. The Perl and
Lua helpers convert from their native string positions.

### Spans

| Key | Value |
| --- | --- |
| `fg`, `bg` | A color, described below |
| `bold`, `italic`, `underline`, `strikethrough` | `true` or `false` |
| `link` | A URL string |

A key that a span omits leaves the property unchanged. Spans may overlap
on input. Later spans win where they set the same property. Text outside
every span uses the destination's defaults.

When Atlantis produces a styled line, such as the event line, it
normalizes the spans into sorted, non-overlapping runs. That makes the
output predictable to compare and edit.

### Colors

A color records what kind of color it is, so it survives a round trip:

| Form | Meaning |
| --- | --- |
| `"default"` | The destination's default color |
| `{ "ansi": 0–15 }` | An entry in the world's ANSI palette, which follows the user's theme |
| `{ "palette": 0–255 }` | An xterm 256-color index |
| `{ "rgb": "#RRGGBB" }` | An exact color |

The ANSI filter currently records a palette index only for colors 0–15.
It would also need to record 256-color indexes and exact colors on each
run.

### Line properties

| Key | Value |
| --- | --- |
| `class` | The line class used by the **Line class** condition and HTML logs |
| `tooltips` | An array of hover text lines |
| `omit` | Any of `"log"` and `"screen"` |

Line properties apply to the whole line and are independent of the
text, so a line with no text can still carry them.

### Unknown keys and invalid values

Unknown keys at any level are kept when a styled line passes through
Atlantis unchanged. A newer script's data then survives an older Atlantis
build. Invalid values are ignored and reported as warnings. Offsets
outside the text are clamped.

## Script API

The new API takes structured data instead of a string.

| Purpose | JavaScript |
| --- | --- |
| Read the event line | `AtlantisState["event.styledLine"]` |
| Replace the event line | `ScriptBridge.replaceEventLineStyledInSession(line, session)` |
| Append to a spawn | `ScriptBridge.appendStyledToSpawnInWorld(line, spawn, world)` |
| Set status bar text | `ScriptBridge.setStatusBarStyledForSpawnInWorld(line, spawn, world)` |
| Plain-text status bar | `ScriptBridge.setStatusBarPlainTextForSpawnInWorld(text, spawn, world)` |

JavaScript passes objects directly. Perl and Lua pass hashes or tables
through helper functions in `Atlantis.pm` and `Atlantis.lua`. Those
helpers encode them as JSON for the bridge.

Each call returns a result with any warnings. The bridge also logs
warnings to the console, so scripts that ignore the result still surface
problems.

### Builder

A small builder covers the common case of writing new output:

```js
const line = Atlantis.styled()
  .text("Loot:", { fg: { ansi: 11 }, bold: true })
  .text(" 3 gold & a ")
  .link("rope", "https://wiki.example/rope", { underline: true })
  .lineClass("loot")
  .tooltip("Picked up at 14:02");

ScriptBridge.appendStyledToSpawnInWorld(line, "loot", AtlantisState["world.name"]);
```

`text()` treats its argument as literal text, so server text can be
passed through without escaping. Perl and Lua get equivalent helpers.

### Destination defaults

All destinations resolve `"default"` and unstyled text the same way,
from the world's font, default colors, and paragraph style. The status
bar's current black text and small system font become documented
exceptions of that destination, or are aligned with the world's defaults.
See [open questions](#open-questions).

## Implementation

### Internal representation

Atlantis stores display text as `NSAttributedString` with string keys
such as `RDLineClass` and `RDAnsiForegroundColor`. The model maps onto
these keys, with a few new ones for 256-color and exact-color origins.

Swift's `AttributedString` with a custom `AttributeScope` is a good way
to give those keys types. It's available on macOS 12 and later, within
the 13.5 deployment target. Custom keys can use the existing names, so
conversion to and from `NSAttributedString` keeps working with the log
writers, event conditions, and Lemuria.

The JSON schema above is Atlantis's own format. Don't rely on
Foundation's built-in `Codable` encoding of `AttributedString` as the
interchange format. Its shape isn't designed for scripts, and Atlantis
doesn't control it.

### Components

1. **Model and conversion.** Swift types for the schema, plus conversion
   to and from attributed strings and JSON. Validation that clamps and
   reports instead of throwing.
2. **Bridge methods.** The new `ScriptBridge` entry points. The existing
   AML methods are reimplemented as AML → model → attributed string.
3. **AML adapter.** A hardened AML parser that targets the model and never
   throws. It keeps today's documented behavior for valid input.
4. **ANSI filter provenance.** Record the color kind and value on each
   run so the event line can report it.
5. **Script helpers.** The builder and the Perl and Lua wrappers.

## Text syntax

A compact text form is still useful for Perl one-liners, settings, and
documentation. It's deferred until the structured API exists. If it's
added, it should:

- Be a separate, versioned format rather than a change to AML.
- Have a written grammar with real nesting, quoted attributes, and one
  escaping rule applied everywhere. Pango markup is a reasonable model.
  MXP is the precedent in MUD clients but is much larger than needed.
- Parse into the structured model, and be defined in terms of it.
- Never throw, and report problems with their positions.
- Come with an `Atlantis.escape(text)` helper.

## Migration

The work can ship in phases. Each phase is useful on its own.

| Phase | Work | Result |
| --- | --- | --- |
| 0 | Harden the current AML parser and serializer: never throw, escape tooltips, handle `<BR/>`, initialize style flags. Add `Atlantis.escapeAML(text)`. Add hosted tests. | Fixes the [known issues](AML.md#known-issues) and [#20](https://github.com/jimcheng256/Atlantis/issues/20) without new APIs |
| 1 | Model, JSON schema, conversion, and round-trip tests | Foundation for later phases |
| 2 | ANSI filter color provenance | 256-color and truecolor survive round trips |
| 3 | Structured script API, builder, and `event.styledLine` | Scripts stop building markup by hand |
| 4 | Update scripting docs. Mark AML string APIs as legacy. Resolve [#21](https://github.com/jimcheng256/Atlantis/issues/21) with a plain-text status call. | One documented path |
| 5 | Optional text syntax | Compact form for hand-written markup |

Phase 0 is worth doing even if nothing else is adopted.

AML stays supported as an input format. Removing it isn't proposed.

## Testing

- **Round trip.** For generated styled lines, converting to an attributed
  string and back gives the same normalized line. The same holds for
  JSON.
- **Robustness.** Random and malformed input to the AML adapter and the
  JSON validator never throws and always returns text.
- **Compatibility.** Characterize today's AML behavior for valid input
  before replacing the parser, and keep those assertions passing.
- **Exact output.** Compare log output and displayed attributes for
  representative lines, including 256-color and truecolor server text.
- **Script surface.** Hosted tests drive each bridge method from
  JavaScript. Perl and Lua need at least smoke coverage of their helpers.

## Security

- Inserted text is data and can't change formatting. That addresses
  markup injection, but not code injection through `%{…}` expansion in
  script actions ([#24](https://github.com/jimcheng256/Atlantis/issues/24)).
- Links from scripts should go through the same scheme allowlist proposed
  for server links
  ([#32](https://github.com/jimcheng256/Atlantis/issues/32)).
- HTML logs should escape line classes, which they currently insert into
  an attribute unescaped.

## Open questions

- Should the status bar use the world's defaults, or keep its own?
- Should the event line expose ANSI attributes that the display resolves
  away, such as inverse video, or only the resolved colors?
- Is the line terminator ever meaningful to scripts, for example for
  prompts without a newline in MUD worlds?
- How much Perl and Lua investment is warranted, given current usage?
- Should phase 0 ship first as a standalone fix?
