# canopy-spec

Language-neutral contracts for Canopy. These are the files every Canopy SDK and tool builds on, in any language. This repo holds data and tests only. Each language SDK implements the contracts itself and proves it does so by passing the conformance cases here.

## Layout

```
screen-ir/
  screen-ir.schema.json            the Screen IR document format (*.screen.json), JSON Schema 2020-12
  widget-definition.schema.json    the format of the files in widgets/
  color-scheme.schema.json         a facility color scheme: the roles a ColorRole names
  widgets/<type>.json              one file per IR widget type: its id and the props it accepts
conformance/
  case.schema.json                 the format of a conformance case
  screen-ir/validate/*.json        validation cases every implementation must pass
tools/check.py                     checks the spec against itself (run in CI)
```

**Not in this repo:** SDK code, editor metadata (palette icons, inspector layout, display names), converter mappings (`qtMapping`, `qtPropMap`), and widget component names. Those belong to the tools that use them: editor metadata and component names to `@slaclab/canopy-screen-widgets`, converter mappings to `pydm-converter-tool`.

## The Screen IR

The Screen IR (*intermediate representation*) is the `*.screen.json` format. The converter turns PyDM, EDM, Phoebus and caQtDM screens into it, the screen builder edits it, and the runtime renders it.

### Document schema

`screen-ir/screen-ir.schema.json` defines the document. The format version is `schemaVersion: "1.0"` or `"1.1"`. 1.1 is 1.0 plus color roles. A writer stamps the lowest version a document needs, so a document without a role stays 1.0 and older readers keep accepting it. A reader accepts both, and a `"1.0"` document that carries a role fails the semantic rule `color-role-version`.

The schema is read-tolerant by design:
- `props` is an open bag, so unknown keys are allowed.
- `metadata.source.type` accepts any string.
- A widget `type` can be any string.

### Color roles

A **ColorRole**, `{ "$role": "alarm.major", "fallback": "#ff0000", "fallbackDark": "#ff6666" }`, is a themeable color. It may appear as any prop value, at any depth (`foregroundColor`, `curves[].color`), and as a rule value (a condition's `value`, a conditional rule's `default`). A viewer applies it where it expects a color. `$role` is 1 to 64 characters; `fallback` and the optional `fallbackDark` are `#rrggbb` or `#rrggbbaa`. A viewer resolves the role through its color scheme and uses the fallback for the current mode when the scheme doesn't define the role.

`$role` is a reserved key. Any object in `props` that carries it, at any depth, is a ColorRole and must be well formed, with no other keys. That includes `unknown-widget`'s `originalProps`, so a converter that keeps source props must not write a `$role` key that isn't a role.

A formula rule's `default` can't be a ColorRole. A formula yields a scalar, so the value shown before it yields one is a scalar too.

### Color schemes

`screen-ir/color-scheme.schema.json` (`$id` `urn:canopy:color-scheme:1`) defines `canopy-color-scheme/1`, the format of a facility color scheme. A scheme is layered on `canopy-default`, the base scheme Canopy ships, which isn't in this repo yet. It holds role colors per mode, aliases (`@other.role`), and import maps from Phoebus and EDM color names to roles. A file may carry `"format": "canopy-color-scheme/1"`; a file without it is read as that format. A `$schema` key is allowed for editors.

A scheme is written by hand, so its colors also take the short `#rgb` form. A ColorRole in a screen takes only `#rrggbb` and `#rrggbbaa`, the forms flattening produces.

**Flattening** turns a scheme and `canopy-default` into one table of roles, each with a light and a dark color:
1. Roles merge onto the base per role and per mode. A string sets both modes; an object sets the modes it names and keeps the base's color for the others. A `phoebus` source color merges per role the same way.
2. After merging, every role needs both modes. A new role that sets only `light` is an error.
3. An alias, `@name`, takes that role's color in the same mode, following chains of aliases. An alias that names no role is an error, and so is a cycle, including a role that aliases itself (`{ "a": "@a" }`). The schema accepts both; flattening rejects them.
4. Colors are canonicalized: `#rgb` is expanded, hex digits are lowercased, and an `ff` alpha is dropped.
5. Import maps merge per source name. An entry replaces the inherited one whole, and `null` deletes it. Every role an import names, in each slot of a slot import too, must exist after merging.
6. The table lists the base's roles in the base's order, then the scheme's new roles sorted by name.

A reader that finds any error serves `canopy-default` alone and reports the errors. It never serves part of a scheme.

### Props every widget accepts

The schema types nineteen props on every widget.

Hover label and outline:
- `hoverLabel`: text shown while the pointer is on the widget. A widget shows it when its actions run on a click (a non-empty `props.actions` list and `actionsOn` `click`), and any widget shows it when `hoverLabelAlways` is set.
- `hoverLabelPlacement`: inside the widget's box at `bottom-left` (the default), `bottom-right`, `top-left`, `top-right` or `center`, or outside it `above`, `below`, `left-of` or `right-of`, drawn over the widget's neighbours. A viewer uses `bottom-left` for a value it doesn't recognize.
- `hoverLabelAlways`: `true` shows the `hoverLabel` on hover even in a viewer whose hover labels are switched off, for a label that is the only place its text or value appears. Default `false`.
- `outlineColor`: a CSS color or a ColorRole, for a resting outline drawn just inside the widget's box.
- `outlineWidth`: the outline's width in authored px, at least 0 (default 2).
- `outlineStyle`: `solid` (the default) draws the outline in one colour. `outset` draws two shades of the outline colour, which depend on the widget. A ColorRole is resolved to its colour first; a colour that can't be resolved is drawn `solid`.
  - On a `pv-button`, `regular-button`, `related-display-button` or `shell-command-button`: a Qt style-sheet `outset` border, as on caQtDM's push buttons. The top and left edges are the outline colour lightened (150%), the bottom and right edges the outline colour, so the button looks raised.
  - On any other widget: caQtDM's caLineEdit frame. The top and left edges are the outline colour darkened (200%), the bottom and right edges lightened (150%).

Hover text and hover displays:
- `hoverText`: authored hover text, such as a Qt `toolTip` or a Phoebus tooltip. A viewer shows it on hover even when its hover details are switched off. It is separate from `hoverLabel`, which keeps its meaning. Macros in it are expanded.
- `hoverShowsChannels`: `true` makes the widget show, on hover, the macro-expanded names of the channels it reads, one per line. They are its channel props and the channels its `visible` rule reads. A `loc://` channel is shown without its `?…` query. A `formula://` channel prop is shown as its formula's name. A `visible` rule's channels are its `pvs`, or its formula's bindings; a `formula://` pv in them is expanded to the channels its declaration binds, recursively. When `hoverText` is set, it follows them as `name: tip`. This follows the viewer's hover-details switch. Default `false`.
- `hoverDisplay`: `{ "file": ..., "macros": ..., "delayMs": ... }`, with `file` required. While the pointer is over the widget, the screen `file` is drawn next to the pointer, with `macros` (an object of strings), after `delayMs` milliseconds (absent or `0`: at once). `file` is resolved as an embedded screen's file is. The drawn screen follows the pointer, goes away when the pointer leaves, and takes no input.

Actions (see the list below):
- `actionsOn`: where the widget offers its actions. `click` (the default) runs them on a click. `menu` offers each action as a row at the top of the widget's right-click menu, above the viewer's own rows for the widget, and a click runs nothing. A row runs its one action exactly as a click would run it, under the same deployment gate and write confirmation. A container's menu rows are offered over its own area; a child's menu answers over the child.
- `actionsAsMenu`: `true`, with `actionsOn` `click` and two or more actions, makes a click open a menu of the actions; only the one picked runs. Default `false`: a click runs every action in order.

Alarm cue and writes:
- `alarmBorder`: `true` draws a border in the alarm severity of the widget's channel, and the disconnected cue while the channel is missing; `false` draws neither. A viewer picks the default for a widget that doesn't set it.
- `confirmWrites`: `true` asks the operator to confirm each write the widget makes, its own widget's and its actions'. Default `false`.
- `confirmText`: the sentence that confirmation shows. It opens no confirmation by itself.
- `enabled`: `false` disables the widget: it writes nothing, its actions don't run, and it is drawn faded. Default `true`.
- `writePasswordHash`: a password the viewer asks for before each of the widget's writes and before each of its actions, as `{ "algorithm": "sha-256", "salt": "...", "digest": "..." }`. For `sha-256`, `digest` is the lowercase hex SHA-256 of the UTF-8 bytes of `salt` followed by the password. The password itself never appears in a screen. A viewer hashes what the operator types and compares; a wrong password writes nothing. A right one lets the write go on as any other write goes, through the viewer's confirmation and approval. A viewer that does not know the `algorithm`, or cannot hash, writes nothing from the widget. Like Phoebus's password, it is a speed bump, not access control: anyone who can read the source screen knows the password.
- `writesBlockedReason`: a sentence saying why the widget can't write. The widget refuses every write with it, on any channel including `loc://`, ahead of any other reason (writes switched off, a password) and before any password prompt. It is drawn inert with the sentence as its hover text, stages nothing, and its write actions are refused with the same sentence. A [`selectsPage`](#pages) still selects its page. An empty sentence, or one of only spaces, blocks nothing: the widget writes as if the prop were absent.

Visibility:
- `visible`: `false` hides the widget and everything in it: it isn't drawn and takes no input. Default `true`. A string, after macro expansion, is read as Phoebus reads a boolean: `false`, `no` (either case) and `0` hide, after trimming spaces; any other text, the empty one included, shows. A rule targeting `visible` binds it to live data, and a string the rule gives is read in the same way. While such a rule has no answer, the widget is drawn as an outline only: nothing in it is drawn or takes input, and its box is drawn with an outline of its own, not the cue a lost channel draws, with the reason on hover. A rule has no answer while its input channel is lost or has never connected, while its formula reports a missing input, when the evaluator refuses it or fails on it, and before its first answer after the screen opens; for a short wait after the screen opens a viewer may draw nothing instead of the outline. When the answer comes, the widget is shown or hidden as the rule says; another rule on `visible` that has answered false hides it all the same.
- `opacity`: how transparent the widget is drawn, in percent: `0` (the default) is opaque, `100` invisible, as an EDM object marked invisible. A viewer clamps a value outside 0 to 100.

`hoverLabelPlacement`, `outlineWidth`, `confirmWrites`, `enabled` and `opacity` also accept a macro string, one that contains `$(` or `${`, such as `"$(W)"`. A viewer expands it before using the value.

`props.actions` is reserved for the list of actions a widget runs, in order, on a click (or offers in its right-click menu, with `actionsOn` `menu`). Each action has a `type`:
- `open_display`: `file`, `target` (`replace`, `tab` or `window`), and optional `macros`, an object of strings passed to the opened screen;
- `write_pv`: `pvName` and a string or number `value`;
- `execute`: `command` and an optional `description`;
- `open_webpage`: `url`;
- `open_file`: `file`;
- `run_script`: a script the source screen runs in its display program (a Phoebus script action), with an optional `file`, the script file it names (absent for a script kept inside the source screen), and an optional `description`;
- `close_display`;
- `reload_display`: re-reads the hosting screen from its source with its current macros, replaced ones included, and starts it fresh;
- `print_display`: prints the hosting screen;
- `maximize_display`: an optional boolean `fullScreen`. Shows the hosting screen's window or tile maximized, or full screen when `fullScreen` is `true`.

The schema doesn't check the list. A reader that finds a malformed entry ignores the whole list, not just that entry: the actions run as a sequence, and running part of it could do something the author didn't intend.

A runtime must refuse `execute`, `run_script` and `open_file` unless its deployment enables them, since opening a file with the system's default program can run a program. Before it opens an `open_webpage` URL, a runtime must expand its macros and parse it the way a browser does. It opens the URL only if it's relative or its scheme, compared case-insensitively, is `http` or `https`. A protocol-relative URL (`//host/path`) must be refused.

### One group of an embedded screen

An `embedded-display` with a `group` prop shows one group of the screen it loads. After macro expansion, and after any rule that targets `group`, a viewer looks among the embedded screen's top-level widgets (the root's children) for the first `group` or `group-box` whose `name` prop equals it. It then shows only that group's children, shifted so their bounding box starts at the top-left corner, with the screen sized to that box and drawn on the group's background color. When no top-level group has that name, or `group` is empty, it shows the whole screen. A walk that lists a screen's channels without live data follows the `group` as written, before rules, and lists only that group's channels.

### How an embedded screen fits its box

An `embedded-display`'s `resize` says how the screen it loads fits the box. These are the modes of a Phoebus embedded display:
- `crop` (the default, and what a viewer uses for a value it doesn't recognize): the screen at its own size, cut at the box.
- `scroll`: the screen at its own size, with scroll bars when it is larger than the box.
- `fit`: scaled to fit the box, keeping its aspect.
- `stretch`: scaled to fill the box, each axis on its own.
- `size-to-content`: the box takes the size of the screen.

### Macros, formulas and local channels

A `macros[]` entry declares a macro by `name`, with a `default` (required on a screen, forbidden on a template; see [Semantic rules](#semantic-rules)). Two optional fields say where its value comes from instead of the caller:
- `hostValue` makes the viewer fill the macro at run time. `file-name`, `file-path` and `file` are the base name, the directory and the whole of the screen's `metadata.source.sourceFile`; a converter stamps that with the source file's path relative to the converted tree. `start-time` and `start-date` are when the screen was opened, in caQtDM's formats. With `sourceFile` absent, the declaration's `default` is used. A viewer always fills a `hostValue` macro: a value passed for its name (in a URL, by `open_display`) is ignored, as caQtDM's built-in macros override passed ones. A hover display is a window of its own, as in caQtDM, and takes its own file macros and open time. In an embedded screen the file macros and the open time come from the top screen hosting it, as caQtDM's are per window. A reload resets the open time.
- `derivedFrom`, `{ "macro": ..., "pattern": ..., "replacement": ... }` with all three required, makes the macro's value the value the caller passes for `macro`, with every non-overlapping match of `pattern` (an ECMAScript regular expression) replaced by `replacement`, as Qt's `QString::replace` does. In `replacement`, `\N` is a back-reference and every other character, `$` included, is literal. `replacement` and `default` are macro-expanded with the screen's macros before use, as caQtDM expands plain macros first. When `macro` has no value, or `pattern` doesn't compile, the declaration's `default` is used. A converter sets that `default` to the form's `=default` text when one is written, else to the text as written.

A `formulas[]` entry may carry `initialValue`, a number or a string: the formula channel's value from the first frame until the formula's first answer of any kind. It shows only while nothing has answered for the formula in this screen instance, and only for a formula that resolves. An input without a value (a binding with none, or a lost channel; the Formula Engine's `formula_input_missing`) is such an answer: the formula has no current result, before its first computed answer as after it, so `initialValue` goes, the formula's readers show the disconnected cue, and the value comes when the input does. A refusal (an error that is not retryable) also ends it. Another error before the first answer, one that says nothing of the inputs (the service has no sample yet, or the link to it dropped), keeps `initialValue` on screen, with the error kept for the hover. Once `initialValue` has gone it never comes back, even when the channel is closed and reopened (on a tab page, a hidden node, an embedded screen drawn again). `initialValue` isn't an answer for write safety and isn't a fallback. It seeds a formula channel only: a `loc://` channel's `init` is that channel's value and answers rules as any value does.

#### Self-reading formulas

A formula can read its own previous answer and be evaluated on a period, as a caQtDM caCalc that reads its own variable counts at each soft-channel refresh:
- The token `{prev}` in `expression` is the formula's own last answer. It is reserved: no key of `bindings` is named `prev`. Until the first answer, `{prev}` is `initialValue`, or 0 without one.
- `periodMs` (an integer, at least 100) evaluates the formula every `periodMs` milliseconds. Either may come without the other: `{prev}` without `periodMs` is evaluated on binding updates only, and `periodMs` without `{prev}` evaluates again from the same inputs.

The viewer evaluates a formula with `{prev}` or `periodMs` itself, in the page, once per screen instance, from the screen's start for as long as the instance lives, whether or not a widget reading it is drawn (an embedded screen's formula pauses while the embed isn't mounted, as below). A reload starts it again from `initialValue`. It is evaluated:
- once for each update of a binding;
- once at each period tick, at t₀ + k × `periodMs` for k = 1, 2, …, where t₀ is the screen's start. The first tick is one period after the start, not at the start.

An evaluation needs a value for every binding. While a binding has no value yet, or its channel is lost, the formula isn't evaluated: it gives no current result, and `{prev}` keeps the last answer. Before its first answer, while some binding has not reported yet, nothing has answered yet and `initialValue` shows, as above. A binding that reports itself lost or refused before its first value ends `initialValue`: the formula has no current result, and its readers show the disconnected cue. When every binding has a value again, evaluation goes on from that answer. A formula with no bindings is evaluated at every tick. An evaluation that fails gives no answer and leaves `{prev}` as it was.

The ticks follow the page's clock. A tick that the browser delays, in a hidden or throttled page, is evaluated once when it fires, and missed ticks are not made up: a tab hidden for ten periods counts once on its return, not ten times. Under a test clock that the test advances by T from the start, with no binding updates, the formula is evaluated exactly ⌊T / `periodMs`⌋ times.

A formula declared by an embedded screen pauses while that embed isn't mounted, for example on a tab page that isn't selected: no timer runs for it and its bindings' updates aren't seen. When the same instance is drawn again it resumes from its last answer, not from `initialValue`, on the same t₀ grid, and the ticks missed while it was unmounted are not made up, as for a hidden page. A formula of the root screen keeps running when a tab page inside the root is switched.

`{prev}` and `periodMs` apply to a scalar formula (`kind` absent or `scalar`); a viewer treats another kind that carries them as not resolving. The answers are a formula channel's values as any other: read-only, and never a write.

`localChannels`, next to `formulas`, is a list of `loc://` addresses in the grammar `loc://<name>?type=<type>&init=<value>`, optionally followed by `&precision=<n>`, the display precision the channel reports (without it, the channel reports none of its own). A converter writes `&precision=3` on a caQtDM soft channel, whose precision caQtDM fixes at 3. The viewer declares each one when the screen starts, so its initial value holds before, and whether or not, any widget naming it is drawn.

### Colour mode

`metadata.colorMode` `light` draws the screen, and every colour it doesn't state, in the light mode of its colours whatever the viewer theme; the viewer's own chrome still follows the theme. An embedded screen's own `colorMode` governs its subtree. Without `colorMode`, a screen follows the viewer theme.

### Semantic rules

JSON Schema can't express these rules, so they're defined here. An implementation evaluates them only on documents that already pass the schema. Each rule id is part of the spec: implementations report it, and it won't be renamed.

| Rule id | Fails when | Reported at (`instancePath`) |
|---|---|---|
| `macro-default-required` | `kind` is `screen` and a macro has no `default` | `/macros/{i}` |
| `macro-default-forbidden` | `kind` is `template` and a macro declares a `default` | `/macros/{i}` |
| `formula-ref-unresolved` | A `formula://<name>` reference has no `formulas[]` entry named `<name>`. Checked in: top-level string prop values, a rule's `formula`, and a rule's `pvs[].name` | The prop, `.../rules/{j}/formula`, or `.../rules/{j}/pvs/{k}/name` |
| `color-role-version` | `schemaVersion` is `"1.0"` and a ColorRole appears in a widget's `props`, at any depth, or at a rule position | `/schemaVersion`, once per document |

A rule's `formula` may be written with or without the `formula://` prefix; either way it names a formula, it isn't an inline expression. Nested prop values, such as channels inside `waveform-plot` curves, aren't checked yet, and implementations must not report them.

### Text

The widgets that draw text (`text-label`, `pv-label`, `pv-text-input`, `pv-enum-combobox`, `pv-radio-group`, `pv-button`, `regular-button`, `related-display-button`, `shell-command-button`, `pv-byte-led`, `pv-checkbox`, `pv-spinbox`, `pv-meter`, `pv-tank`, `pv-multi-state-led` and, for its title, `group-box`) take, beside `fontSize`:
- `fontWeight`: `normal` (the default) or `bold`.
- `fontStyle`: `normal` (the default) or `italic`.

A screen doesn't name a font family. The viewer picks the face.

`pv-label` and `pv-text-input` take `fontFace`, which names the kind of face, not a family: `proportional` (the default) or `fixed-width`. The viewer picks a fixed-width face for `fixed-width`, so digits line up from one value to the next.

`text-label` also takes:
- `verticalAlign`: where the text block sits in the box: `top`, `middle` (the default) or `bottom`.
- `wordWrap`: `true` breaks lines at spaces to fit the box's width. Default `false`: lines break only where the text has a line break.
- `padding`: the text's inset from every edge of the box, in authored px (at least 0), as a Qt text edit's document margin; `align`, `verticalAlign` and `wordWrap` apply inside the inset. Absent, the text sits where the viewer places it.

`pv-label` takes `verticalAlign` with the same values; absent, the text sits where the viewer places it.

`arrayText` on a `pv-label` says how a value that is an array of strings is shown: `lines` (the default) writes each string on its own line, and `first` writes only the first string, as caQtDM's caLineEdit does. Any other value ignores it.

`text-label` and `pv-label` take `textDirection`: `horizontal` (the default), `up` (the text reads bottom to top) or `down` (top to bottom). The text is turned inside the box, and `align` runs along the text.

Text that doesn't fit the box is cut at the box.

`fitText` on a `pv-label`, `pv-text-input` or `pv-radio-group` fits the text to its box: it starts at `fontSize` and shrinks until it fits the box's width and height, on a `pv-radio-group` each button's label to its own button. A label the channel supplies is fitted again when it changes. Absent or `false`, the text is drawn at its size and cut.

`runs` on a `text-label` is rich text: a list of `{ "text": ..., "bold": ..., "italic": ..., "underline": ..., "color": ..., "fontSize": ... }`, drawn one after another in place of `text`. A run's absent field takes the widget's own (`fontWeight`, `fontStyle`, no underline, `foregroundColor`, `fontSize`). A newline in a run's `text` breaks the line. `text` stays required and holds the runs' plain text, for a viewer that doesn't draw runs.

### Number formats

`pv-label`, `pv-text-input`, `pv-spinbox`, `pv-meter` (its value text), `pv-slider` (its value text) and `pv-tank` (its scale labels and value text) write a number value in their `format`, with `precision` digits. The digits are the widget's `precision` when it is set and `precisionFromPV` is `false`, else the channel's:
- `decimal`: fixed decimals.
- `exponential`: one integer digit, the decimals, `E` and the exponent (`1.23E3`, `4.5E-7`).
- `engineering`: the same with an exponent that is a multiple of 3 (`12.3E3`). Zero is written as `exponential`.
- `compact`: `decimal` when the magnitude is above 0.0001 and below 10000, else `exponential`.
- `significant`: that many significant digits, as Java's `%g`.
- `hex`, `binary`: `0x` or `0b` and the integer part, padded with zeros to the digits; a negative value as its 64-bit two's complement.
- `octal` (on `pv-text-input`): `O` and the octal digits of the value truncated toward zero, unpadded; a negative value down to −2^31 as its 32-bit two's complement. With `entryBase` `hex`, `hex` takes the same form (see [Entries in a base](#entries-in-a-base)).
- `default` (or none) and `string` leave the text to the channel.

`pv-label`, `pv-meter` and `pv-tank` also take `formatTemplate`, a C-style template. When it is present it overrides `format` and `precision`. It holds exactly one conversion, `%[-+ 0#]*[0-9]*(\.[0-9]+)?(hh|h|l|ll)?[diuoxXeEfgG]` (flags, a width, a precision, a length, and the conversion), and `%%` for a literal percent. The text around the conversion is printed as written, so for 255 `"%.1f mA"` writes `255.0 mA` and `"0x%04x"` writes `0x00ff`. An integer conversion (`d`, `i`, `u`, `o`, `x`, `X`) prints the value truncated toward zero; on an enum channel the value is the state index. A template that doesn't parse, with no conversion, two, or an unknown one, is ignored, and the widget writes as if it were absent.

They also take `exponentForm`, the form of an exponent:
- `short` (the default) writes `1.23E3`: an upper-case `E` and the exponent's digits, with a sign only when it is negative. A viewer treats any value other than `printf` as `short`.
- `printf` writes as C's `printf` and caQtDM do: a lower-case `e`, a sign and at least two digits (`1.23e+03`). Under it `engineering` follows caQtDM's engineering form, and `compact` writes zero as a `decimal`.

Without `formatTemplate` and `exponentForm`, numbers are written as the `format` list above says.

`pv-tank` and `pv-meter` (the scale labels and the value text of each) also take `gaugeFormat`, caQtDM's gauge template, printed as caQtDM's reference build (Qt 6) prints a caLinearGauge, caCircularGauge, caThermo or caMeter `valueFormat`. When it is present it overrides `format`, `precision`, `formatTemplate` and `exponentForm` for those texts:
- A template with one conversion is applied as C's `printf` applies it, with the value as a double: `%.1f` writes `12.3`, `%e` and `%g` as `printf` writes them. An integer conversion prints the value truncated toward zero, as in `formatTemplate`: `%d` writes `12` for 12.7.
- A template that contains `eng` is printed as that reference build prints it: the conversion before `eng` is applied and `ng` follows as text, so for 12345.6 `%.2eng` writes `1.23e+04ng`; a negative value takes one more `-` in front, `--1.23e-03ng` for −0.00123.
- A template with no conversion writes its own text for every value.

A template with more than one conversion has no defined output: a viewer writes as without `gaugeFormat`. `formatTemplate` keeps its meaning above on every widget.

On a caQtDM thermometer, a `pv-tank` without `scaleDivisions` on a screen converted from caQtDM, these props write only the value text, as caThermo's own format does: its scale labels are always written as `%g`.

### Bit labels

A `pv-byte-led` draws `numBits` LEDs in a row, or in a column when `orientation` is `vertical`. Each LED has an equal cell: the widget's width divided by `numBits` in a row, its height in a column. The LED of the bit at `shift` comes first (left or top); with `bigEndian` the highest bit comes first. A `square` LED fills its cell. A round LED is a circle at the cell's top-left corner whose diameter is the cell's width in a row and its height in a column, but never more than the cell's other side.

`labels[k]` names the bit at `shift + k`. A label is drawn in `foregroundColor` and the widget's font, on one line, and text that doesn't fit is cut:
- On a square LED, the label is centred over the LED. In a row it reads bottom to top. When the label and the LED have a similar brightness, the label is drawn black on a bright LED and white on a dark one. With colour channels from 0 to 1, a colour's brightness is `299 R + 587 G + 114 B`; two brightnesses are similar when they differ by less than 350, and an LED is bright above 410.
- Beside a round LED, the label sits 4 px from the circle. In a column it is to the right of the circle, centred on it vertically. In a row it is below the circle and reads bottom to top, its end next to the circle.

`labelsChannel` (a `pv-channel`) names the bits from the state labels of that enum channel, by absolute bit: the LED of the bit at `shift + i` takes state label `shift + i`, where `labels[i]` would name it. The labels are drawn as `labels` are. A bit beyond the last state label shows its bit number, and a present but empty label shows empty. While the channel has never connected, every bit shows its number; a channel lost after it answered keeps its last labels. `labelsChannel` draws no disconnected cue of its own: the widget's cue follows `pv` alone. Where both are set, `labels` win.

`numBits` defaults to 8. `cellStyle` says how each bit's cell is drawn:
- `glow` (the default): as above.
- `outlined`: each LED in a 1 px black outline, as caQtDM's caByte draws its cells.
- `sunken`: each bit is a sunken panel 1 px wide, with its label inside it, as caQtDM's caBitnames draws it. While the channel is disconnected, the cells keep their last colours.

`labelAlignment` (`left`, `center` or `right`) places a label along its cell. Absent, a label sits as above.

### Group frames

A `group-box` or `group` with a `backgroundColor` fills its box with it. A `group-box`'s title is drawn in its `foregroundColor` and font, and its frame in `lineColor`, or in `foregroundColor` when there is no `lineColor`:
- `titleStyle` `frame` (the default): the frame's top line runs half the title's height below the box's top edge, and the title sits on that line, starting one title height from the left. The frame's left, right and bottom lines are at the box's edges.
- `titleStyle` `bar`: the frame is at the box's edge, and the title is drawn in a bar across its top, filled with `lineColor`.

An untitled `group-box`, or a `group`, with a `lineColor` draws a frame at the box's edge.

### Frames

A `frame` draws its `shape` with its `shadow` (`plain`, the default, `raised` or `sunken`):
- `box`, `panel` (the default), `styled-panel` and `win-panel` frame the box. They are Qt's frame shapes, as caQtDM's caFrame draws them: a `win-panel` is a raised or sunken panel two lines wide, as on Windows, and a `styled-panel` is a panel drawn in the viewer's own style.
- `horizontal-line` and `vertical-line` draw one line across the middle of the box.
- `no-frame` draws nothing.

`lineWidth` (default 1) and `midLineWidth` (default 0) are in authored px. `midLineWidth` is a third line between the light and dark lines of a raised or sunken `box` or line. `lineColor` is the edge colour: a `plain` shadow draws in it, and the shades of a raised or sunken one derive from it as caQtDM's caFrame palette does: the light shade is the colour lightened 150%, the dark one darkened 200%, and the mid line uses the viewer's mid shade. Without `lineColor`, the viewer draws its own bevels. `backgroundColor` fills the whole box, line frames included, as on a `group`.

### Pages

A `tabs` node's page can follow a channel, and a writing widget can select it.

A `tabs` node's `tabs` are its page titles, one string per child page, in order, and `activeTab` is the page shown at open, counting from 0 (default 0). Without `tabs` (or with an empty list) the node has no tab bar and draws its children as a `group` does.

`pageChannel` on a `tabs` node is `{ "channel": ..., "trigger": ..., "initialValue": ..., "axis": ... }`, with `channel` (a `pv-channel`) and `trigger` required. The page is the channel's value truncated toward zero. Only a sample that is connected and has a finite numeric value counts: a disconnected sample, or no sample yet, neither selects a page nor updates the trigger state. `initialValue` defaults to 0.
- `change`: at open, the page of `initialValue` is selected, and `lastInt` is `initialValue` truncated. On each value whose truncation `p` differs from `lastInt`, page `p` is selected (ignored when there is no such page), and `lastInt` becomes `p` whether or not the page exists. Operator tab clicks and `selectsPage` selections never change `lastInt`.
- `first`: at open, the page of `initialValue` is selected, and never again.
- `rise` and `fall`: as in a caQtDM calc, the previous value at open is `initialValue`, so a `rise` or `fall` trigger selects nothing at open. After that, a `rise` fires when the rounded previous and new values go from 0 to 1, and a `fall` when they go from 1 to 0. Values are rounded half away from zero. The page selected is the new value truncated toward zero, so a rise from 0 to 0.7 selects page 0.

The selected page of every `tabs` node, with or without a `pageChannel`, and the trigger state belong to the screen instance, not to the drawn container. So they survive the container, or an embedded screen holding it, being hidden or unmounted, for example on an inactive page. A value that arrives while an embedded screen holding the container is unmounted is not seen (caQtDM keeps embedded screens alive). The page channel doesn't count toward the container's connection cue.

`pageGrid` (`{ "columns": n }`, n at least 1) makes the pages a dense row-major grid on one merged tab bar, as a caQtDM double-tab container. A selection with `axis` `row` or `column` stores that coordinate and keeps the other, even when no page exists at the result. A page is shown only when (row, column) names one; while it names none, the page shown stays as it was. An operator click on page k of the bar sets (row, column) to (⌊k / columns⌋, k mod columns). `axis` `page`, or no `axis`, selects the page itself. On a `tabs` node without `pageGrid`, a selection with `axis` `row` or `column`, from `selectsPage` or `pageChannel`, is ignored: it selects no page and stores nothing.

`pageGrid.rowBar` `true` draws caQtDM's caDoubleTabWidget's two bars in place of the merged one: a horizontal bar with one tab per column, which selects the column, and a vertical bar with one tab per row, which selects the row. A click on a tab sets that coordinate and keeps the other, as a selection with `axis` `column` or `row` does, and the shown page follows the rules above. Column tab c is titled by the page at row 0, column c, and row tab r by the page at row r, column 0. Absent or `false`, there is one merged bar.

`pageGrid.rowTitles` (a list of strings) titles the row tabs of `rowBar`, as caDoubleTabWidget's `itemsVertical`: row tab r is titled `rowTitles[r]` when that entry exists, else by the page at row r, column 0, as above. Leading and trailing spaces are part of the title and are drawn. Without `rowBar` it changes nothing.

`selectsPage` on a `pv-radio-group`, `pv-enum-combobox` or `pv-button` is `{ "target": ..., "axis": ..., "offset": ..., "page": ... }`, with `target`, the id of a `tabs` node, required. Every operator activation (a click or a choice, including choosing the current item again) selects a page of `target`, at the act and before any write, confirmation or password step:
- the page is `page` when it is stated;
- otherwise, on a `pv-radio-group`, it is the clicked state's index plus `offset` (default 0);
- on a `pv-enum-combobox`, the chosen position plus `offset`: the number of offered states before the chosen state, counting states with an empty label though the dropdown doesn't show them;
- a `pv-button` selects its `page` at press (defined under [Writes](#writes)), and without `page` selects nothing. A `pv-button` with no channel stated (its `pv` is optional) still selects its `page` at press.

The page is selected whatever the write's outcome, including when writes are off, blocked by `writesBlockedReason`, or refused; the widget stays operable while its write is inert. No page is selected when the widget is disabled (`enabled` false) or its stated channel is not connected. A channel that denies writes does not stop the selection.

### Offered states and limits

`firstState` and `lastState` (integers) on a `pv-radio-group` offer and write only the channel states from `firstState` to `lastState`. A channel state outside the range selects no item. An absent end leaves that side unbounded.

`offeredStatesChannel` (a `pv-channel`) on a `pv-enum-combobox` offers state i when bit i of that channel's integer value is set. Until the channel has a value, the combobox offers what it offers without it. A current state that is not offered shows blank.

`minValue` and `maxValue` (numbers) on a `pv-text-input` limit what an operator can enter. The pair applies only when both are present. `limitsFromPV: true` uses the channel's display limits instead; absent, it is false (unlike `pv-spinbox`, where it defaults to true). Every numeric channel is checked, integer and floating-point alike: a connected number value with no enum choices. Enum and string channels, and `loc://` and `formula://` channels, are never checked. Equal limits mean no check. An entry out of range is neither staged nor written, and the reason shows beside the field.

`minSource` and `maxSource` (`channel` or `stated`) on a `pv-slider` say where each end of its range comes from. A `channel` end takes the channel's display limit when its lower and upper limits differ, and the stated value otherwise. A `stated` end takes the stated `min` or `max`. If either end is still missing, either source is absent, or the minimum is not below the maximum, the range is `min` to `max`, an end not stated taken from the channel, or the channel's display limits when that is no range, or 0 to 100.

### Writes

The widgets below carry caQtDM's writers. Each rule has an id (W-01 to W-61), and a widget writes exactly what its rule states: never another value, and nothing where the rule says nothing is written. Besides the cases a rule names, nothing is written while the widget is inert (disabled by `enabled` false, blocked by `writesBlockedReason`, or with writes off) or without write access. Inertness is read again at each gesture, at every repeat tick and at every wheel event.

A viewer refuses every new write, from any widget or action, to a machine channel it shows as not connected. A `loc://` channel stays writable. Before anything has written it, only a button (W-41, W-57), a control with `bit` (W-36, W-59, W-61) and an action write it. A release whose press was sent is not a new write (W-56).

A dialog, a password prompt or a pause can lie between the operator's act and the write, and the channel can have changed by then. The viewer reads the channel's kind and states again just before it sends:
- A control with `bit` sets or clears its bit, as asked at the act, in the word the channel holds then. W-36, W-59 and W-61 are judged by the kind and states of that moment.
- Any other write of one value is not sent when the channel holds another kind of value than at the act, when it is an enum channel by then and the value is none of its states, or when the value no longer names the state it named at the act. A state written by its label follows the label to its new number. W-56 says when a release is sent.

These terms have one meaning in every rule:
- **Channel kind**: the kind of value the widget's channel reports. A **scalar channel** reports a number, a **string channel** a string, and an **enum channel** a state with its state labels. Any other kind (a waveform, a table), or no kind known (a channel that is not connected, or one whose source states no kind), writes nothing in every rule, except on a `loc://` channel nothing has written yet, where W-41 and W-57 say what a button writes, and a control with `bit` reads the word as 0. A `pv-enum-combobox`, with or without `customItems`, and a `pv-radio-group` write nothing to a waveform, a table or a channel of no known kind either. The numeric writers (an entry's base reading, the spin box and the digit wheel, the slider) write only on a scalar channel. A control with `bit` (W-36, W-59, W-61) writes on a scalar channel, and on an enum channel only when the resulting number is that of one of the channel's states (0 to the number of states − 1), a state with an empty label included. On a string channel it writes nothing. On an enum channel that lists no states no control and no action writes anything, a toggle included; only the release of a whole value whose press was sent is not held back by this (W-56). A record with state values but no state names arrives that way, and so does an enum channel whose states could not be read. To an enum channel that lists states only one of its states is written, by a control or by an action: the number of a state, or a text that names one, its label or its number. Any other value is not sent, and a control whose next write would be one is inert. On an enum or a string channel a widget writes nothing except where its rule states a value for that kind. A state label is never read as a number: a label `ADD` is not hex 0xADD. Where a rule compares a text with the state labels, a text that equals a label exactly is that state; else one that equals a label once both are trimmed; else a state number. What is written for a label is the matched state's own, exactly as the channel states it: `On` sets a state named `"On "`, `1` one named `" 1"`, and with the states `On` and `"On "` the text `"On "` sets the second. A scalar channel's own type (integer or floating point) is not known to the viewer: it sends the value the rule states, and the control system converts it to the record's type.
- **Integer text**: after trimming, an optional sign and decimal digits only, within the signed 32-bit range.
- **Number text**: after trimming, the whole text is a finite decimal number (sign, digits, an optional point and fraction, an optional exponent), or `0x` or `0X` followed by hex digits only.
- **Number-like text**: blank text, or text that is not number text but starts, after an optional sign, with a digit or a decimal point: `0b101`, `0o17`, `12abc`, `1.5x`. It is never read as a number: where a rule reads a text as a value, number-like text writes nothing.
- **Shown value**: the value the widget draws from the readback, the channel's latest value, moved by the operator's steps where a rule says so (W-12). **Draft**: a value the operator set that is not yet written.
- **Control limits**: the channel's control limits (DRVL and DRVH), known only when both are numbers and the low one is below the high one.
- **Press** of a `pv-button`: the primary-button press when it is a push button with a `releaseValue` that W-41 reads as a value; for every other button the click, so a press released off the button does nothing.
- **Asks**: a write would open a dialog first: a confirmation (the deployment's, or `confirmWrites`) or a write password not yet given. A held button or trough makes one step per press while a write asks, so dialogs never queue.

Keyboard: Enter and Space activate a `pv-button` as a click does. So a bit cell, bit 31 included, writes from the keyboard (W-39), and so does a button whose press writes. A push button with a `releaseValue` is the exception: it writes from the pointer only, and a key writes neither value (W-56). A button with `writesOnPress` false never writes from the keyboard (W-35). A key selects the page of a `selectsPage` on every one of them.

### Decimal entries

- **W-55** Enter in a `pv-text-input` without `entryBase`, or with `decimal`, writes the typed text by channel kind. A scalar channel gets number text as that number, as typed: `0xFFFFFFFF` writes 4294967295, not a signed 32-bit word. Nothing is written there for any other text (`0b101`, `0o17`, `O17`, `12abc`) or for a number outside the entry's limits, also on a scalar channel whose value is not a number, such as a boolean: `true` and `false` write nothing. Only a field with `format` `binary`, which shows its value as `0b101`, also reads that form. A string channel gets the text as typed, never a number read from its start: `12:30:00` writes `12:30:00`. An enum channel gets text equal to a state label as that state's label, else integer text naming a state (0 to the number of states − 1) as that number, else nothing. Enter on untouched text writes nothing.

### Entries in a base

`entryBase` on a `pv-text-input` is the base typed text is read in: `decimal` (the default: the entry as without it), `octal` or `hex`. It is stated with the matching `format`: `octal` with `octal`, `hex` with `hex`. With `entryBase` `octal` or `hex`:
- **W-01** Enter writes the typed text read in base 8 as an unsigned number u. An `O` is stripped only when it is the very first character, upper case, and followed by at least one more character; then only octal digits may follow. Blanks before the digits, and trailing blanks or a trailing shown unit, are ignored. u below 2^31 writes u; u from 2^31 to below 2^32 writes u − 2^32, the signed 32-bit word. On a string channel Enter writes the typed text verbatim as a string, empty text included, with no base reading and no limit check. On a scalar channel nothing is written for empty text, a bare `O`, ` O17` or `o17`, a sign, any character that is not an octal digit, u of 2^32 or more, or a written value outside `minValue` and `maxValue` when they differ, or outside the channel's display limits with `limitsFromPV`. Nothing is written on an enum channel, or on Enter auto-repeat.
- **W-02** Enter on untouched text (no draft) writes the value the text shows (W-05), the readback truncated toward zero; on a string channel the shown text as a string. Nothing is written before the first readback, on an enum channel, or outside the limits as in W-01.
- **W-03** With `hex`, Enter writes the text read in base 16: an optional `0x` or `0X`, then hex digits of either case only, with W-01's blanks and 32-bit word; on a string channel as in W-01. Nothing is written as in W-01 for a character that is not a hex digit, and for empty text, a bare `0x` or `g1`.
- **W-04** Enter on untouched hex text writes as in W-02.
- **W-05** On a scalar channel the field shows `O` and octal digits, or `0x` and lower-case hex digits, unpadded, of the readback truncated toward zero. A negative readback down to −2^31 shows its 32-bit two's complement: −7 shows `0xfffffff9` and `O37777777771`, and typing `fffffff9` writes −7 by W-03. An enum channel shows its state label, a string channel its text. The `hex` format of a field without `entryBase` keeps its form in [Number formats](#number-formats).
- **W-06** ArrowUp and ArrowDown write nothing. They set the draft to the shown 32-bit word plus or minus 1 (10 with Shift), held within 0 to 2^32 − 1 and never wrapping, as text in the field's base. Only a following Enter writes it (W-01, W-03). On a string or an enum channel the arrows change nothing.
- **W-07** Dropping text on the field, leaving it, or Escape writes nothing; the field shows the readback text again.
- **W-40** A readback that changes while a draft is typed replaces the draft with the new readback's text, so a following Enter writes what is shown (W-02, W-04).
- **W-42** No context menu or input dialog writes.
- **W-43** No file dialog writes, on a string channel either.

### Digit wheels

`digitStepping` on a `pv-spinbox` draws a digit wheel in place of the spin box. `per-digit` draws the sign, each digit with an up and a down button, and the decimal point. `selected-digit` draws one row of digits and one pair of up and down buttons, which step the selected digit. Absent, it is a plain spin box. `integerDigits` and `decimalDigits` (integers, 0 or more), `maxChannelPrecision` (0 to 18, default 4) set the digits, and `writeOn` (`step`, the default, or `apply`) says when a step is written. `writeOn` applies only with `digitStepping`. The digits do too, except that a plain spin box with `integerDigits` writes only within W-11's range: a value outside is held to the nearer end, and nothing is written when the source's low end is above its high end.

The digits and the range:
- **W-08** With `integerDigits` and `decimalDigits` both stated, the digits are fixed: the integer digits held within 1 to 18, the decimals within 0 to 18 minus the integer digits.
- **W-09** With neither stated, the digits are sized from the channel, at connect, at reconnect and at every change of its limits or precision, from that change's values. The decimals are the channel's precision held within 0 to `maxChannelPrecision`. The integer digits are ⌊log10 M⌋ + 1 when M > 1, else 1, where M is the largest of \|range low\|, \|range high\| and \|value\| over W-11's limit source before the digit capacity applies. Both are then held as in W-08.
- **W-10** With only `decimalDigits` stated, the decimals are `decimalDigits` held within 0 to 18 minus the integer digits, and the integer digits are sized as in W-09.
- **W-11** The range is the limit source intersected with the digit capacity ±(10^int − 10^−dec). With `limitsFromPV` (the default) the source is the channel's display limits when they differ by more than 0.001, else ±100000; with `limitsFromPV` false it is `minValue` and `maxValue`. It is recomputed as in W-09. Limits are used as given and never swapped: a source whose low end is above its high end refuses every step and typed write.

`per-digit` gestures:
- **W-12** A primary click on a digit's up or down button writes the shown value plus or minus that digit's unit, computed in fixed point. The shown value is the last readback, rounded to the decimals and held within the capacity, then moved by each step or typed entry since: 99.96 at 2 integer digits and 1 decimal shows 99.9, and down writes 98.9. A changed readback, a reconnection or a write that was not confirmed sets it to the readback again. One write per click, with no auto-repeat. Nothing is written when the result is outside W-11's range, the source's low end is above its high end, the value does not fit the digits (shown as `*`), the click has a modifier key, there is no readback yet, or the channel is not a scalar channel.
- **W-13** A digit is selected by a mouse press on it (any button; never by hover, never by a press on a step button), or by ArrowLeft or ArrowRight key-up: from no selection both select the leftmost digit, then each moves one digit and stops at the ends. ArrowUp or ArrowDown key-up with keyboard focus then steps the selected digit as in W-12, one write per key-up, modifier keys ignored. Nothing is written with no digit selected, or as in W-12. The pointer leaving the widget clears the selection, keeping it for W-45, and shows the readback again.
- **W-14** A double-click on the sign, a digit, the point or the margin opens a typed entry; a double-click on a step button is two W-12 clicks. Enter writes the typed decimal number text, at most the digits plus 2 characters, rounded to the decimals. Nothing is written for text that is not decimal number text (`0x…`, number-like text), a value outside W-11's range or equal to the shown value, Escape or leaving the entry, a value shown as `*`, or as in W-12.
- **W-44** Space on a focused step button writes as in W-12, once per Space, modifier keys ignored. Enter writes nothing.

`selected-digit` gestures:
- **W-15** With a digit selected (as in W-13), a click on the up or down button writes on release over the button, never on press: the shown value plus or minus the selected digit's unit, as in W-12, the range checked on the shown value after each step. Nothing is written with no digit selected, on a release off the button (unless W-16's hold has started), or as in W-12. The pointer leaving the widget clears the selection, keeping it for W-45, and shows the readback again.
- **W-16** Holding the up or down button writes W-15's step at 500 ms, then every 200 ms, reading the selection again at each tick. A release over the button writes one more step, a release off it nothing more, and leaving the widget stops the ticks. While a write asks, a press makes one step only.
- **W-17** ArrowUp or ArrowDown key-up with a digit selected and keyboard focus writes as in W-15, one write per key-up, modifier keys ignored. Key-down writes nothing.
- **W-18** A double-click on the digits writes nothing; a double-click on a step button is two W-15 clicks.

Both:
- **W-19** The mouse wheel writes nothing.
- **W-45** Tab key-up arriving at the widget writes nothing; it restores the selection kept when the pointer last left, so a following arrow writes by W-13 or W-17.
- **W-48** No context menu changes the limits or precision, or writes.
- **W-53** The wheel writes only from the gestures above: no other widget sets its value.

`writeOn` `apply` (with `per-digit`):
- **W-20** The W-12, W-13, W-14 and W-44 gestures write nothing: they change the shown value, the draft, and while the widget is enabled the apply button's text turns red. An equal or out-of-range value changes nothing; without write access the gestures do not change the draft; leaving the widget keeps it.
- **W-21** An unmodified primary click on the apply button writes the shown value at the digit scale, once: the draft, or the readback when nothing was stepped. The red mark clears on every such click while the widget is not inert, whether or not the click writes. Nothing is written for a value shown as `*`, a click with a modifier key, a source whose low end is above its high end, a channel that is not a scalar channel, or a channel that is not connected. The screen asks no confirmation for it (`confirmWrites` is not read); a deployment that confirms every write still confirms it.
- **W-22** A readback update replaces the draft, but the red mark stays until an apply click, so a later click writes the readback.
- **W-46** A digit wheel with `enabled` false writes nothing; a converter states it for an apply wheel whose apply button is hidden.
- **W-47** Space or Enter on the focused apply button writes nothing.

### Two-state toggles

- **W-57** A click on a `pv-button` with `buttonType` `toggle`, or on a `pv-checkbox` that is not a three-state toggle, each without `bit`, writes 0 when it shows on and 1 when it shows off. It writes on a scalar channel and on an enum channel that lists states, where 0 and 1 are the numbers of the first two states: with one state, 1 is not written. A `pv-button` also writes them to a `loc://` channel nothing has written yet. A `pv-button` shows the state of its `readbackPV`; a toggle that states none always shows off, so each click writes 1. A toggle whose separate `readbackPV` is not connected is inert, because the current state is not known; a `loc://` readback nothing has written yet shows off instead.
- **W-61** A click on a `pv-checkbox` with `bit` that is not a three-state toggle writes the last readback word with that bit set when the box shows unchecked, and cleared when it shows checked, in the readback's own sign. Nothing is written before a machine channel's first readback, on a string channel, or on an enum channel when the resulting number names no state. Nothing is written either when the readback, cut to its whole part, is below −2^31 or above 2^32 − 1. A `loc://` channel nothing has written yet reads as 0.

### Three-state toggles

`onValue` and `offValue` (each a number or a string) on a `pv-checkbox`, both stated, make the box a three-state toggle: unchecked, partly checked and checked. With either absent the other has no effect, whatever the box's `kind`. The box state is the widget's own: each readback update while connected sets it (W-26), and each click steps it, so a click after a write that left the readback unchanged steps from the stepped state.
- **W-23** A click or Space on an unchecked box writes `onValue`, and the box becomes partly checked.
- **W-24** A click or Space on a partly checked box writes `onValue`, and the box becomes checked.
- **W-25** A click or Space on a checked box writes `offValue`, and the box becomes unchecked.
- **W-26** The values as stated on the widget are trimmed, on every kind of channel, and read at the click by channel kind. A number value is read as its text. A scalar channel gets integer text as that number, and nothing for any other value: 2.5 and 3000000000 write nothing, stated as a number or as a text. A string channel gets the text as a string, whatever it looks like (`10 Hz`, `2.5`, `12abc`). An enum channel gets text equal to a state label as that state's label, also when it starts with a digit (`10 Hz`), else integer text naming a state (0 to the number of states − 1) as a string, which the control system reads as the state's number. Any other text writes nothing there (`2.5`, `12abc`, `7` with three states, `foo`). Blank text writes nothing on any channel. When either value can't be written on the channel, the box writes nothing at all. At each readback update, on a scalar channel the box is checked when the readback equals `onValue` as a number, unchecked when it equals `offValue`, else partly checked. On an enum channel integer text that is no state's label is compared with the state's index and other text with its label, and `offValue` wins a tie. On a string channel the box is always partly checked.
- **W-50** The label has no mnemonic: no Alt key combination writes.

A `pv-checkbox`'s `backgroundColor` fills the whole widget, behind the box and its label. `disconnectedStyle` says how the box is drawn while its channel is disconnected:
- `toggle`: as caQtDM's caToggleButton, the box and its label white on white.
- `plain`: as a plain check box, drawn as when connected under the whole-widget disconnected cue.

Absent, the viewer picks the look.

A `pv-radio-group`'s `buttonBorderColor` draws each button's border, in place of the viewer's own fixed button border. `itemsReversed` (default false) lays its items out last first, as caQtDM's caChoice with RowInverse: the first item at the bottom of a column, or at the right end of a row. Which state an item stands for, what it writes and its `selectsPage` page don't change.

### Choices

- **W-60** A `pv-enum-combobox` without `customItems` writes the chosen state's label, or its number when two states have the same label. A `pv-radio-group` writes the chosen item's number, counted from 0; with `variant`, it writes the item's text on a string channel. On an enum channel that has fewer states than there are items, choosing an item that is no state writes nothing, and the widget is inert when no item is a state.

### Slider scale and value

`scalePosition` on a `pv-slider` draws a scale along the slider, in `foregroundColor`, as caQtDM's caSlider does:
- `leading`: below a horizontal slider, right of a vertical one.
- `trailing`: above a horizontal slider, left of a vertical one.

Absent, no scale is drawn. A `pv-slider` has no font props: the viewer picks the text size of the scale and of the value. The scale spans the slider's range. Its ticks are those of Qwt's linear scale engine: at most 5 major steps, each 1, 2 or 5 times a power of ten, with the two ends of the range added as major ticks, and at most 3 minor steps in each major step. A major tick is labelled with its value as C's `%g` writes it. With `showValue` true, only the two end labels are drawn.

`showValue` `true` writes the value as text, in `valueColor` (absent: `foregroundColor`), with `format`, `precision` and `precisionFromPV` as on `pv-label` (see [Number formats](#number-formats)). While the slider is dragged it shows the dragged value. On a horizontal slider it is centred above the slider with a `trailing` scale, and below it otherwise; on a vertical slider it sits at mid-height, on the right with a `leading` scale and on the left otherwise. Only a stated `true` draws it: absent or `false`, no value text is drawn, and nothing is drawn before the channel has a value.

### Slider steps

`increment` (a number above 0) on a `pv-slider` steps it by the rules below. Absent, the arrow keys step by 1 and a press on the trough jumps to the pointer. Every step writes only on a scalar channel.
- **W-27** The arrow keys along the slider (ArrowLeft and ArrowRight on a horizontal slider, ArrowUp and ArrowDown on a vertical one) step the shown value, the readback held within the slider's range, by `increment`, by 10 × `increment` with Ctrl (Cmd on macOS), with no multiplier for Shift, held within the range. They need keyboard focus, which only a click on the slider gives (never Tab) and the pointer leaving takes away. The value is written once, at key-up, with the steps since added up: readback 120 on 0 to 100, Down writes 99. A key step does not move W-28's base. Nothing is written for the other arrows, Home, End, PageUp or PageDown, without keyboard focus, or for a result equal to the shown value. While an earlier key or drag write is unanswered, the result is compared with the value that write sent instead, so ArrowRight then ArrowLeft writes both steps.
- **W-28** A primary-button press on the trough inside the slider, off the handle, writes the base value plus `increment` toward the pointer's side of the handle, never a jump to the pointer and never snapped to a grid. The base is the last readback, moved by each trough or wheel step since (never by a key step). Then a result above the high control limit writes the high control limit, one below the low control limit the low one, and a step that crosses a display limit from inside stops at it. A base outside the range is not held within it first: readback 120 on 0 to 100, a press below the handle writes 119. One write per step. Nothing is written when the control limits are not known, for a press on the handle (W-31) or outside the slider, or for any other button.
- **W-29** Holding the trough press repeats W-28 every 200 ms, the first time 200 ms after the press, in the direction fixed at the press, each step from the previous step's value, on past the pointer to the limit and not stopped by leaving the slider. The release ends it. While a write asks, a press makes one step only.
- **W-30** The mouse wheel, with no focus needed, writes W-28's base plus `increment` in the direction of the wheel's turn (up or away raises), held as in W-28, one write per wheel event. Nothing is written as in W-28, or for a turn of zero.
- **W-31** Dragging the handle writes the value under the pointer once, at release, not snapped to `increment`.
- **W-49** No context menu changes the increment or writes a value.
- **W-58** A `pv-slider`, with or without `increment`, and a `pv-spinbox`, with or without `digitStepping`, write only on a scalar channel. On a string or an enum channel they are read-only.

### Button writes

`writesOnPress` (boolean, default true) and `signedWord` (boolean, default false) on a `pv-button` say what a press writes and how the word of a button with `bit` is signed. `signedWord` has no effect on an enum channel. W-40 is the text entry's rule (see [Entries in a base](#entries-in-a-base)).

W-32 to W-35, W-41, W-51, W-52, W-56 and W-59 are for `buttonType` `push`. On a toggle `pressValue` and `releaseValue` have no effect, and with `writesOnPress` false it writes nothing.

Press and release values:
- **W-41** `pressValue` and `releaseValue` are read after macro expansion, by the channel's kind at the press, or at the release with `writesOnPress` false. A stated value that is empty or blank writes nothing, never the default press value 1. A string channel gets the text verbatim as a string. An enum channel gets text equal to a state label as that state's label, else integer text naming a state (0 to the number of states − 1) as that number, else nothing. A scalar channel gets number text as that number, and nothing for number-like or other text: `0b101` and a blank write nothing. A number value is read as its text. Without `pressValue` a press writes 1, on a scalar channel, an enum channel that has a state 1, or a `loc://` channel nothing has written yet. On an enum channel a press is not sent when its own value, or a `releaseValue` that is not blank, is no state of the channel. A `loc://` channel nothing has written yet reports no kind: it gets number text as that number, nothing for number-like text, and other text as a string.
- **W-56** A push button with a `releaseValue` that W-41 reads as a value writes `pressValue` at the primary-button press and `releaseValue` when that press ends, wherever the pointer is. When the write asks, the two are asked for once and sent together. A release whose press was sent is sent also when the channel is lost while the button is held, or when a state it names by number has another name by then, so that the press value doesn't stay. Four releases are not sent, and the press value then stands until the operator acts: one on a channel, lost or not, that denied writes when it last reported; one on a lost channel that writes one bit (W-59), because the rest of the word is not known there; one on a channel that has changed since the press, when W-59 writes nothing there, the channel holds another kind of value (not compared on a `loc://` channel, whose value exists only in the page), or it is an enum channel that lists states then and the release value is none of them; and one made while the viewer has no connection to its server. The end of a press that sent nothing writes nothing.

With `writesOnPress` false:
- **W-32** A primary-button press writes nothing; with `releaseValue` stated it arms the release.
- **W-33** The primary-button release that ends the armed press, wherever the pointer is, writes `releaseValue` read by W-41. Nothing is written without a press armed on this button by the same pointer, for a value that is empty or blank, for number-like text, or when the widget is inert at the press or at the release. The press sent nothing, so a channel lost while the button is held gets no release.
- **W-34** Without `releaseValue`, neither press nor release writes.
- **W-35** Space, Enter and a mnemonic write nothing: the release write is armed only by a pointer press.
- **W-51** A double-click writes `releaseValue` twice, as two W-33 releases, and nothing on press.
- **W-52** A middle-button press and drag writes nothing.
- **W-54** No other widget presses or releases the button.

Bit cells:
- **W-36** A click on a `pv-button` with `buttonType` `toggle` and `bit` b from 0 to 31 (31 with `signedWord` is W-37 and W-38) writes the last readback word with bit b flipped, in the readback's own sign, or as a signed 32-bit value with `signedWord`: 0 with bit 31 writes 2147483648. Nothing is written before a machine channel's first readback, on a string channel, or on an enum channel when the resulting number names no state: on a two-state channel at state 0, bit 0 writes 1 and bit 1 writes nothing. Nothing is written either when the readback, cut to its whole part, is below −2^31 or above 2^32 − 1. A `loc://` channel nothing has written yet reads as 0.
- **W-37** With `buttonType` `toggle`, `bit` 31 and `signedWord`, a click while bit 31 is clear writes the word with bit 31 set, as a negative signed 32-bit value: 0 writes −2147483648, 5 writes −2147483643. Nothing is written as in W-36.
- **W-38** With `buttonType` `toggle`, `bit` 31 and `signedWord`, a click while bit 31 is set writes the word with bit 31 cleared: −2147483648 writes 0, −2147483643 writes 5. Nothing is written as in W-36.
- **W-39** Enter and Space activate a toggle bit cell as a click does, bit 31 included, and write that click's W-36 to W-38 value.
- **W-59** With `buttonType` `push`, the press writes the last readback word with the bit set, or cleared when `pressValue` is 0, whatever the bit was, and a `releaseValue` sets or clears it in the same way at the release. A press or release value is read as a number here, never as a state, also on an enum channel: `pressValue` 5 on bit 0 of a two-state channel at state 0 writes 1. The word is written in the readback's own sign, or as a signed 32-bit value with `signedWord`. Nothing is written as in W-36. On an enum channel both words are checked at the press, and again just before the press is sent: when either names no state, neither is sent. With `writesOnPress` false only the release is checked, at the press and again at the release.

### Tanks

A `pv-tank` is a bar that fills with its channel's value. Its range is the channel's display limits when `limitsFromPV` is true (the default) and the channel's lower limit is below its upper limit, else `minValue` to `maxValue` (default 0 to 100).

The bar fills from the bottom (`orientation` `vertical`, the default) or from the left (`horizontal`). `fillReversed` (default false) fills from the top or from the right instead, so `orientation` and `fillReversed` give the four directions. `fillMode` says what part of the bar is filled, in `fillColor`, with the rest in `emptyColor`:
- `minimum` (the default): from the start of the range to the value.
- `zero`: from 0 to the value.
- `reference`: the same, from `reference` (a number) instead of 0.
- `center`: from the middle of the range to the value.
- `whole`: the whole bar, in its zone colours (see [Alarm zones](#alarm-zones)), with the value shown by a marker.
- `marker`: only a narrow band at the value.

`alarmSensitive` (default false) fills with the channel's alarm severity colour (normal, minor, major or invalid) in place of `fillColor`, and white while the channel is disconnected.

`scaleVisible` (default true) draws a scale beside the bar, and `oppositeScaleVisible` (default false) another on the opposite side, in `foregroundColor` and the widget's font; `logScale` makes the scale and the fill logarithmic. The scale labels are written with `format`, `precision` and `precisionFromPV` as on `pv-label` (see [Number formats](#number-formats)), or with `formatTemplate` and `exponentForm`, which override them. `backgroundColor` fills the box.

`scaleDivisions` (an integer, at least 1) cuts the scale into that many major steps, `scaleDivisions + 1` labelled ticks, and `scaleMinorDivisions` (at least 1) each major step into that many minor steps. Absent, the viewer picks the ticks. `gaugeFormat` writes the scale labels and the value text (see [Number formats](#number-formats), also for the scale labels of a caQtDM thermometer).

`barOutlineColor` draws a 1 px outline round the bar. `showReferenceMarker` `true` draws a marker across the bar at `reference`.

`showValue` `true` writes the channel's value on the bar, with the format props of the scale labels, in `foregroundColor` and the widget's font, as caQtDM's caThermo does with scaleValueEnabled.

`peakDecayTime` (seconds, above 0) on a vertical bar draws a peak line, as caQtDM's caThermo with decayOption: when the value falls, a line 2 px high stays at the value it fell from, then falls toward the value by a tenth of the range every 0.9 × `peakDecayTime` seconds, and is gone once it reaches the value. It is drawn in `foregroundColor`, lightened. A horizontal bar ignores it.

### Alarm zones

`zones` on a `pv-tank` colours its bar by alarm zone, and on a `pv-meter` its scale. From the low end, the five zones are alarm, warning, normal, warning and alarm:
- `none` (the default): no zone colours.
- `bands`: the bar or scale is drawn as the five zones, each in its colour.
- `blend`: the same colours as a gradient, with stops at the range ends and at the midpoint of each pair of neighbouring zone limits.
- `value`: the whole fill in the colour of the zone the value is in.

The zones are drawn in `normalZoneColor`, `warningZoneColor` and `alarmZoneColor`, or in the viewer's alarm palette where a colour is absent.

`zoneLimitsFrom` says where the four zone limits come from:
- `channel` (the default): the channel's alarm limits. The alarm pair (low alarm, high alarm) bounds the alarm zones, and the warning pair the warning zones.
- `stated`: `zoneLimits`, `{ "lowAlarm": ..., "lowWarning": ..., "highWarning": ..., "highAlarm": ... }`.
- `none`: the whole range is normal.

A pair whose low limit equals its high limit collapses both of its zones to the range ends; EPICS reports 0 and 0 for limits that are not set. After that, a missing or non-finite single limit collapses its zone to its end of the range.

### Meters

A `pv-meter` is a dial whose needle points at its channel's value between `min` and `max`. Its arc spans `sweepAngle` degrees (1 to 360, default 180), centred on the top.

`limitsFromPV` says where the range comes from, as on a `pv-tank`:
- `true`: the channel's display limits when its lower limit is below its upper limit, else `min` to `max` (default 0 to 100). Until the channel has limits, `min` to `max`.
- `false`: `min` to `max`, whatever the channel's limits.
- Absent: a stated `min` or `max` is that end, and an end left out is the channel's display limit when its lower limit is below its upper limit, else its default.

A range whose low end isn't below its high end is 0 to 100.

`scaleVisible` has no default. Absent, the dial has unlabelled ticks; `true` draws ticks with numeric labels in `foregroundColor`; `false` draws no ticks and no labels. `zones` colours the scale (see [Alarm zones](#alarm-zones)).

Its colours:
- `backgroundColor` fills the box, the surround around the dial.
- `faceColor` is the dial face.
- `foregroundColor` is the scale and the text.
- `valueColor` is the value and the label text. Without it, the text stays in `foregroundColor`.
- `needleColor` and `knobColor` are the needle and the knob it turns on.

`alarmSensitive` (default false) draws the face in the channel's alarm severity colour (normal, minor, major or invalid), and white while the channel is disconnected, with the surround in that colour darkened 150%. The needle keeps `needleColor`.

The value text is written with `format`, `precision` and `precisionFromPV` as on `pv-label` (see [Number formats](#number-formats)), or with `formatTemplate` and `exponentForm`, which override them.

`scaleDivisions` (an integer, at least 1) is the number of major steps of the scale, and `scaleMinorDivisions` (at least 1) the minor steps in each. Absent, the viewer picks them. `gaugeFormat` writes the value text and the scale labels (see [Number formats](#number-formats)).

`showReferenceMarker` `true` marks `reference` (a number) on the scale.

`faceFill` says what part of the dial `faceColor` fills: `sweep`, the sector the arc spans, as caQtDM's caCircularGauge, or `circle`, the whole dial circle, as caQtDM's caMeter. Absent, it is the sector, as `sweep`.

`scalePlacement` `outside` draws the ticks outward from a smaller ring and the labels outside them, in a smaller font, as caQtDM's caCircularGauge with externalScale; `inside` draws them inward from the ring. Absent, they are drawn inward too, except that with `faceFill` `circle` the whole scale sits inside the face.

### Image frames

An `image-view` whose image has several frames shows one of them:
- `frameChannel` (a `pv-channel`, or a `formula://` channel for a calc) picks the frame: its value rounded to the nearest integer, counting from 0. An index past the last frame keeps the frame shown before. A negative index, or a calc that fails, draws the box solid black with no image. A lost channel, or a lost input of its calc, clears the box to white with no image, as caQtDM does, under the disconnected cue other channel widgets show. When `frameChannel` is present, `framePeriodMs` is ignored.
- `framePeriodMs` (a number, at least 0) above 0 cycles the frames, one per period, back to the first after the last. `0` shows the first frame only.
- With neither, the file plays at its own timing.

A single-frame image looks the same with either field.

An `image-view` shows an image file. Live camera data, an image carried in an array channel, is a `live-image` (see [Live images](#live-images)).

`stretchMode` says how an `image-view`'s image fills its box: `none` at its own size; `fit` (the default, and what a viewer uses for a value it doesn't recognize) scaled to fit, keeping its aspect; `fill` scaled to cover the box, keeping its aspect, and cut at the box; `stretch` scaled to fill the box, each axis on its own. The Phoebus front end writes `stretch` for a picture whose `preserve_ratio` is false. A viewer reads `stretchMode` and ignores the older `fit`, which no converter writes.

### Content rotation

`contentRotation` on an `image-view`, `rectangle`, `ellipse`, `polygon` or `line` turns the drawing clockwise by that many degrees (0 to 360, default 0), inside its box. The box doesn't move or change size, and the drawing is clipped to it:
- An image turns about the point half the source image's height from its top-left corner, on both axes, in source pixels, mapped into the box. For a square image that is the centre.
- A shape's turned outline is scaled down evenly until it fits the box, and centred in it.

An `arc` doesn't take it. `contentRotation` is not the viewer's own rotation of a whole box, which it leaves as it is.

### Strip charts

A `strip-chart` plots each of its `traces` against a time axis that ends now and spans `timeRange` seconds (60 when it isn't a positive number). Each trace is `{ "pv": ..., "name": ..., "axis": ..., "traceType": ..., "lineWidth": ..., "color": ..., "visible": ... }`:
- `pv` is the trace's channel, `name` its name in the legend, and `axis` the index into `yAxes` of the value axis it is drawn against (default 0).
- `traceType`: `line` (the default), `step` (each value held until the next) or `none` (the samples without a line between them). `lineWidth` defaults to 2.
- `visible` `false` leaves the trace out.

Each of `yAxes` is `{ "title", "autoscale", "minimum", "maximum", "logScale", "grid", "visible", "color" }`. An axis with `autoscale` false (the default) spans `minimum` to `maximum`. An absent `minimum` is 0 (on a `logScale` axis, where 0 has no place, a thousandth of the high end) and an absent `maximum` is 100, but where that default would leave the low end equal to or above the high end, the absent end follows the data instead: the high end for a `minimum` of 200 alone, the low end for a `maximum` of 0 alone. Two stated ends are kept as stated, inverted ones included. A chart without `yAxes`, or with an empty list, has one value axis, which follows its data. `grid` draws grid lines on that axis and `showGrid` on every axis. `visible` false hides the axis, not its traces. `showLegend` draws the legend.

The chart's colours:
- `backgroundColor` is the plot area, inside the axes.
- `surroundColor` fills the band around the plot area, behind the axes and the title. Without it, the band is drawn in `backgroundColor` too.
- `foregroundColor` is the axes and their labels, and an axis's `color` overrides it for that axis.

`gridColor` draws the grid lines dashed in that colour. Without it, the grid takes the axes' colour. `xTitle` titles the time axis. A trace's `traceType` `fill` fills between the trace and 0 in the trace's colour, as on an `xy-plot`. `showXAxis` `false` hides the time axis, its labels and its title (default `true`).

`timeAxis` says how the time axis is labelled:
- `clock` and `clockFixed`: clock-time labels at the whole multiples of `timeRange` / `xTicks`; the ticks move with time. A viewer draws the two alike.
- `elapsed`: plain numbers from −`timeRange` to 0, counted in `elapsedUnit` (`millisecond`, `second` or `minute`); `timeRange` stays in seconds.

With neither `timeAxis` nor `xTicks`, the viewer picks the ticks and labels of the time axis.

An axis's `minSource` and `maxSource` (`channel` or `stated`) say, for each end, where the axis's range comes from when its `autoscale` is false. A `channel` end is the display limit of the axis's channel, the `pv` of the first trace whose `axis` is that axis; a `stated` end, or one whose source is absent, is `minimum` or `maximum`. When both ends are given in this way, by the channel or as stated, and are equal, the axis spans 0 to 10, as caQtDM does. An end that neither gives is absent, and the defaults above apply to it after the sources. The ends apply only on an axis that carries `minSource` or `maxSource`; an axis with neither spans `minimum` to `maximum`, and an axis no trace uses ignores both. Until the channel connects, a `channel` end is the stated value.

### XY plots

An `xy-plot` plots each of its `curves`, a Y channel against an X channel, or against the sample index when `x_channel` is absent or `null`. A curve is open: a converter may pass a PyDM curve's own keys through (`barWidth`, thresholds, `redraw_mode`, `buffer_size`), and a viewer ignores the ones it doesn't use. A curve with only an X channel is legal. The keys a viewer reads:
- `y_channel`, `x_channel`: `pv-channel` strings or `null`. `name` is the curve's legend entry, `color` its colour, and `yAxisName` the `name` of the Y axis it is drawn against.
- `yElementChannels`, `xElementChannels`: lists of `pv-channel` strings or `null`, as a `waveform-table`'s `elementChannels`. The viewer composes the array of `y_channel` (or `x_channel`) from them, element i from entry i, NaN while that member has not reported, is lost or has no number; a NaN element draws no point. That channel then names the composed array, caQtDM's soft variable, and is not subscribed. While a member is lost the plot shows the disconnected cue. The plot writes nothing to a composed channel.
- `traceType`: `line`, `none` (the points only), `sticks` (a vertical line from 0 to each point), `horizontalSticks` (a horizontal line from 0 to each point), `step` (each value held until the next) or `fill` (filled between the curve and 0 in the curve's colour, outlined 2 px in `foregroundColor`). Absent: a line, unless `lineStyle` is 0.
- `lineStyle`, a Qt pen style (0 none, 1 solid, 2 dash, 3 dot, 4 dash-dot, 5 dash-dot-dot), and `lineWidth` (default 1).
- `symbol` and `symbolSize`: the marker at each point. `symbol` is any string or `null`; `null` and `none` draw none. A viewer draws `circle`, `square`, `diamond`, `triangle`, `triangleDown`, `triangleLeft`, `triangleRight`, `cross`, `hline`, `vline`, `star1`, `star2` and `hexagon`, and a name it doesn't know as it would without it.

`xAxis` and each of `yAxes` are `{ "name", "label", "minRange", "maxRange", "autoRange", "logMode", "grid", "visible" }`, with `color` on a Y axis (its line, labels and grid). An axis that doesn't autoscale spans `minRange` to `maxRange`; `minRange` above `maxRange` inverts it. `logMode` (default false) makes it logarithmic. Axes are open too.

On `xAxis`, `timeScale` `true` reads the X values as milliseconds since the epoch and labels them in local time as `hh:mm:ss` over `dd-MM-yy`. `ticks` (at least 1) sets the ticks. A time axis is cut into that many equal parts, both ends ticked. A linear axis is ticked at the whole multiples of (range / `ticks`) inside it: −30 to 30 with 5 ticks −24, −12, 0, 12 and 24. An autoscaled axis first rounds its bounds outward, as Qwt's linear autoscale does. A logarithmic axis ignores `ticks`, and without it the viewer picks the ticks.

`rangeFromChannel` `true` on an axis shows `minRange` to `maxRange` (autoscaling when neither is present) until `curves[0]` first connects, then takes that curve's channel's display limits, `x_channel`'s for `xAxis` and `y_channel`'s for a Y axis. When they are equal, absent or both 0, the axis autoscales from then on, and a later connect doesn't move it back. `minChannel` and `maxChannel` (`pv-channel`s) set one end of the axis each from their values, as they change; the other end stays where it is.

The plot's colours are `backgroundColor` (the plot area), `surroundColor` (the band around it, behind the axes and title; without it, `backgroundColor`), `foregroundColor` (the axes and their labels) and `gridColor` (the grid lines, dashed; without it, they take the axes' colour). `showLegend` `true` draws the legend (default false).

How it acquires, as caQtDM's caCartesianPlot:
- `triggerChannel`: the curves are redrawn only when it updates, with the latest data of each.
- `eraseChannel` clears every curve's points when it updates with a value that is not 0, truncated toward zero (`eraseMode` `ifNotZero`, or no `eraseMode`), or that is 0 (`ifZero`).
- `count`, or the value of `countChannel` rounded when it is at least 0.5, caps the points of each array curve. A curve whose X and Y are both scalars collects that many points: with `plotMode` `stopAtCount` it stops adding points once it has them, with `lastCount` (or no `plotMode`) it drops the oldest point for each new one. Without either, a scalar curve shows its one latest point.
- `alignGroup` (at least 1): the `xy-plot` nodes of one window that share the number give their left Y axes one width, the widest of them, so their plot areas line up.

### Multi-state LEDs

A `pv-multi-state-led` is an LED whose colour and label come from the state its channel's value matches. `states` lists `{ "value", "label", "color" }`; the first state whose `value` equals the integer part of the channel's value is shown, so 1.7 shows the state of 1. A value that matches no state shows `fallbackColor` (default `#ff00ff`) and `fallbackLabel` (default `Err`). Without `pv`, `severity_channels` makes it show the highest alarm severity of those channels, as Phoebus's LED does. A node with neither shows the fallback.

`square` draws a square LED, otherwise round, outlined in `lineColor`; the label is drawn in `foregroundColor` and the widget's font. `gradient` `true` shades the LED with a highlight, as caQtDM's caLed with gradientEnabled; absent or `false`, it is one flat colour. `gradientStyle` says how, as caLed's linearGradient does:
- `radial` (the default): from a highlight near the centre out to the LED's colour at its edge.
- `linear`: along the diagonal, from the top-left corner of the LED's box to the bottom-right corner.

Without `gradient` `true`, `gradientStyle` changes nothing.

### Button icons

`icon` on a `regular-button` draws an image on the button, a file resolved as an `image-view`'s `src` is. A `regular-button` doesn't need a `label`: without one it draws no text.

`showIcon` on a `related-display-button` draws caQtDM's file-open icon at the left of the button, before the label when there is one, as caQtDM's caRelatedDisplay draws it (in Menu stacking, a label that doesn't start with `-`). `false` draws no icon. Absent, a button with a label has no icon, and on one without a label the viewer decides.

`foregroundColor` (the label) and `backgroundColor` (the face) colour a `related-display-button` and a `shell-command-button` as they colour a `regular-button`; the caQtDM front end writes them from caRelatedDisplay's and caShellCommand's foreground and background.

### Widgets without a channel

`pv` is optional on `pv-enum-combobox`, `pv-checkbox`, `pv-radio-group`, `pv-text-input`, `pv-spinbox`, `pv-byte-led`, `pv-tank` and `pv-meter`, as on `pv-button`. A converter writes them without one when the source widget names no channel. Such a widget keeps its normal look, without the disconnected cue, and writes nothing. A `pv-multi-state-led` needs no `pv` either; without one it is drawn as [Multi-state LEDs](#multi-state-leds) says. An `image-view` without `src` draws an empty frame.

`customItems` on a `pv-enum-combobox` lists the items it offers, in order, in place of the channel's own states, as the items of a plain Qt combo box; choosing one writes its text, and nothing on an array channel, on one of no known kind, or on an enum channel when the text names no state. Empty or absent, the channel's states are offered. Without `pv`, the field shows the first item.

`labelItem` (a string) on a `pv-enum-combobox` adds a fixed first item, as caQtDM's caMenu with labelDisplay; a converter writes the text caMenu shows there. Macros in it are expanded, and an empty one is an item shown blank. The field always shows `labelItem`, whatever the channel's state. Choosing it writes nothing and selects no page. Choosing any other item writes and selects as without `labelItem`, and the field then shows `labelItem` again. It isn't counted in the position a `selectsPage` reads. Absent, there is no such item.

### Macro choosers

A `macro-chooser` chooses the value of one of the screen's macros, as caQtDM's caMacroControl does, and as a line edit wired to caReplaceMacro does with `entry` `typed`. Its props:
- `macroName`: the macro it chooses.
- `entry`: `list` picks one of `choices`; `channel` offers the states of the enum channel `pv`; `typed` edits the value of the fixed `macroName`, committed on Enter.
- `choices`: the list's entries, exactly caQtDM's combobox entries, including the leading blank one.
- `reloadOnChange`: `true` makes selecting an entry whose index is above 0 reload the hosting screen with the macro replaced. The blank entry never reloads.
- `addsMissingMacro`: whether a key the screen doesn't have is added. A key the screen has is one the caller passed or one replaced since, never a declared default. It governs only keys the screen doesn't have.
- `nameChannel`, `valueChannel` and `indexChannel`: `pv-channel` props. A bound channel acts only on a change after the first value it delivers; that first value, a `loc://` init included, is never a choice. `nameChannel` sets the macro key and never reloads. `valueChannel` (with `entry` `list`) selects its value's entry when `choices` already holds it, without appending; otherwise it appends the value, or replaces the entry it appended before, and selects it. `indexChannel` *i* selects entry *i* of the list as shown, counted from 0: `choices`, or the channel's states with `entry` `channel`, then the appended entry. An index outside the list does nothing.

At start the selected entry is the value of `macroName` when it was passed or replaced, appended when `choices` doesn't hold it. When `macroName` wasn't passed, the start selection is the blank entry and nothing is appended. The start selection is never a choice and never reloads.

### Tables

A `pv-table` shows its `channels` read-only, as caQtDM's caTable does: one row per channel, in order, and three columns, the name, the value and the units. Its look:
- Numbered column and row headers, as Qt draws them; alternating row colours; rows 20 px high.
- `columnWidths` sets the widths of the three columns, in that order.
- The name column shows `names[i]` for the channel `channels[i]`, and the channel as given when `names` has no entry for it. A converter states in `names` the name caQtDM shows: macros expanded, and a soft variable's own name rather than its `loc://` address.

A row's value:
- A double is written with its channel's precision at connect, or with `precision` when `precisionFromPV` is false. Precision is capped at 17, and a negative one writes the value in exponential form.
- An enum or string channel shows its text.
- A row whose channel is lost shows `NC` in its value and units cells. One row's channel never stands for the table: a lost or unconnected row doesn't put the whole-widget disconnected cue on it.

Without `alarmSensitive` no cell is coloured. With it, the value **and** units cells of each row take that row's alarm colour:
- A numeric row takes its channel's severity, or, when `minValue` and `maxValue` are both stated, User limits: major outside `minValue` to `maxValue`, NO_ALARM inside, whatever the channel reports.
- An enum or string row always takes its channel's severity.
- NO_ALARM is green, and INVALID is the viewer's purple. An unconnected or lost row's `NC` takes the table's normal text colour.

The table writes nothing, and a double-click runs nothing.

### Waveform tables

A `waveform-table` shows the elements of the one array channel `pv` in a grid of cells, as caQtDM's caWaveTable does. Element *i* is in the cell at `row * columns + col`, filled row by row from the top-left cell. `rows` and `columns` size the grid; `columns` 0 adapts the grid to the array's length, as caQtDM does. Its look:
- `rowLabels` and `columnLabels` replace the numbered headers, one entry per row or column; a row or column without an entry keeps its number.
- `alignment` (`left`, `center` or `right`) aligns the cell text.
- The columns share the table's width equally, as caQtDM's do. `columnWidth` is caWaveTable's `columnSize`, the default width of a column in px (80 when absent); caQtDM stretches the columns to fill the table, so it does not change the width they are drawn at.

A cell's text:
- `format` is `decimal`, `exponential`, `compact`, `hex` (written `0x…`), `octal` (written `O…`) or `string`. An array whose elements are all integers, on a channel whose precision is 0 or absent, is written with caQtDM's integer forms; any other array with its double forms, at the channel's precision, or at `precision` when `precisionFromPV` is false.
- `string` shows a character array (a readback with `charArray: true`) as its characters. On any other array it writes each element as a number: an integer as `%d`, and a non-integer as a double.
- A character element shows its value, 0 to 255.
- A channel that never connects, or is lost, shows `NC` in every cell; connected with no data yet, every cell shows `????`. Either way the grid and its labels are drawn, under the whole-widget disconnected cue.

With `alarmSensitive` the cells take the channel's alarm colour.

`editable` absent, or false, makes the table read-only: no cell can be edited and nothing is pasted. With `editable` true, Enter or leaving the cell commits its text, which writes the whole array with that one element replaced, and a paste writes the clipboard's comma-separated values, filled row by row from the first cell. Typed text is read in the table's base: `hex` in base 16, `octal` in base 8, any other format in base 10. Text with `0x` is read in base 16 in every format but `octal`. A fraction or an exponent is taken only in a base 10 table whose readback holds a number that is not whole. A number typed without either writes nothing at a magnitude of 2^31 or more. In a paste of more than one line, a first line that caQtDM takes for a header is dropped. A paste without a comma writes nothing. A table with `format` `string` takes no edits and no paste, and a string or enum array is never edited. The table's context menu offers "Copy Data as CSV" always, and "Paste Data as CSV" only while the table can write. A converter carries a caWaveTable that caQtDM would not write to as a table without `editable`, with its reason in `writesBlockedReason`.

`elementChannels` (a list, at least one entry, of `pv-channel` strings or `null`) makes the viewer compose the table's array as caQtDM's vector caCalc does. Element i is the current value of `elementChannels[i]` as a number: an enum channel's state index, a boolean as 0 or 1. It is NaN, shown `nan`, while that channel has not reported, has lost its connection or has no number (text, an array, empty), and always for a `null` entry. The array has one element per entry. Until the first member reports, the table shows no value. `pv` then names the composed array, caQtDM's soft variable, and is not subscribed. The array has no alarm severity or precision of its own, and the table writes nothing.

### Live images

A `live-image` draws the image held in the array channel `pv`, as caQtDM's caCamera does, or, in scan mode, builds it a row at a time, as caQtDM's caScan2D does.

As a camera, `pv` carries the whole frame, `widthChannel` and `heightChannel` its size; nothing is drawn until both are above 0.
- `encoding` says how the samples are laid out: `mono`, `mono8`, the packed `mono10p`, `mono12p` and `mono10packed`, `rgb1` to `rgb3`, the eight `bayer-*` patterns, `rgb8`, `bgr8`, `rgba8`, `bgra8` and `yuv444`, `yuv422`, `yuv411`, `yuv421`. A `yuv421` frame isn't decoded: the box shows caQtDM's "specified format not supported" panel. `packing` (`none`, `msb12`, `lsb12`, `reversed`) says how 12-bit samples are packed.
- `colorMap` (`as-is`, `grey`, `wavelength`, `hot`, `heat`, `jet` or `custom`) colours the intensities; `custom` uses `customColors`, blended between them or, with `discreteCustomColors`, in steps.
- `levels` gives the two levels the colours are scaled between: `auto` the frame's minimum and maximum; `fixed` `minLevel` and `maxLevel`, or the values of `minLevelChannel` and `maxLevelChannel` when they are set. A lost level channel falls back to auto. Under `as-is` and `grey` a mono frame is scaled by (maximum − minimum) without subtracting the minimum. A colour frame is scaled by its maximum alone.
- `fit` scales the frame to the box. `simpleView` false (the default) adds zoom and the x, y and intensity readout of the pointer.

A region of interest (ROI):
- `roiReadChannels` (`pv-channel` items, macro-expanded) give a region drawn over the image as `roiReadType` and `roiReadMarker` say. A read region is hidden while its x or y is at most 0.
- `roiWriteChannels` and `roiWriteType` make a mouse drag write the region dragged. A camera with `simpleView` true writes nothing. `roiWriteType` `corners`, `upper-left-lower-right` and `center-size` each write four channels, in image coordinates, as one write that every channel takes or none does: nothing is written while any of them is lost or not writable, or when the confirm is declined. While the write asks for no confirmation, the region is also written during the drag, at most every 200 ms when it changed, and again at the release. When it asks, it is written once, at the release. With `upper-left-lower-right`, a drag with no width or no height writes nothing, at the release or during the drag. A drag that had a size and ends with none leaves the last region it wrote. `none` or `point`, a blank entry, or a channel count other than the type's writes nothing. The region written stays drawn with `roiWriteMarker` until the next drag. A converter writes `roiWriteType` only on a caCamera whose setup caQtDM writes, and records why on one it doesn't.

In scan mode (`rowChannel` set), each update of `pv` is one row, placed at the row index `rowChannel` gives; a row already filled stays until the image is cleared. `newScanChannel` going to 0 clears the image for a new scan. The image is scaled between its own minimum and maximum before the levels and colour map are applied. A drag on a scan writes nothing.

### Waterfall plots

A `waterfall-plot` draws each update of the array channel `pv` as one row of coloured cells, as caQtDM's caWaterfallPlot does. Rows fill from the top, and the last `rows` are kept, oldest first. `count`, or the value of `countChannel` when it is set, says how many elements of each array are drawn (0: the array's length); nothing is drawn before the count is known.
- `updateMode` `monitor` adds a row for every update. `period` adds the latest array once every `periodMs` ms (at least 100), and adds it again when nothing new came.
- `colorMap`, `customColors` and `discreteCustomColors` colour the intensities as on a `live-image`, with a colour bar titled "Intensity".
- The intensity range is `intensityMin` to `intensityMax`; `intensityFromPV` (`none`, `min`, `max` or `both`) takes that end, or both ends, from the channel's limits instead.
- `title`, `xTitle` and `yTitle` title the plot and its axes; `showGrid`, `showXAxis` and `showYAxis` draw the grid and the axes.

A prop left out takes caQtDM's default: `updateMode` `period`, `periodMs` 200, `rows` 200, `count` 0, `colorMap` `wavelength`, `intensityMin` 0, `intensityMax` 1000, `intensityFromPV` `both`, the titles empty, `showXAxis` and `showYAxis` true, and the grid as caQtDM draws it at start.

### Clocks

An `analog-clock` is a 12-hour clock face with hour, minute and second hands, as caQtDM's caClock does. `timeSource` says which time it shows:
- `local` (the default): the browser clock, redrawn every 1000 ms, or every 200 ms with `fastUpdate`.
- `receive`: the browser time at the moment each update of `pv` arrives, not the record's timestamp. It changes only when an update arrives.

`baseColor` colours the clock, its face drawn darker, and `scaleColor` the hour and minute marks. With `alarmSensitive` the clock takes alarm colours instead: it is green at start in either mode, and in `receive` mode it then follows the severity of each update of `pv`. In `local` mode it stays green. A lost `pv` shows the whole-widget disconnected cue in either mode.

### Widget definitions

Each file in `screen-ir/widgets/` defines one IR widget type:
- **`id`** is the IR `type` value and must equal the filename.
- **`version`** is a semver string. Bump the major version on an incompatible `propSchema` change and the minor version on a compatible one, such as a new optional prop.
- **`description`** says what the widget is.
- **`supportsPv`**, **`supportsRules`** and **`supportsChildren`** say whether the widget binds a PV through a top-level `pv-channel` prop, whether rules can target it, and whether its node can have `children`. `waveform-plot` and `xy-plot` bind PVs only inside their `curves` and, on an `xy-plot`, its acquisition and axis channels, `strip-chart` only inside its `traces`, `pv-table` only inside its `channels`, and `tabs` only inside its `pageChannel`, so their `supportsPv` is false.
- **`propSchema`** is a JSON Schema (draft-07, `"$schema": "http://json-schema.org/draft-07/schema#"`) describing the node's `props`.

**`format: "pv-channel"`** marks a string prop whose value is a PV address, such as `DEMO:A`, `ca://DEMO:A` or `pva://DEMO:A`, or a `formula://<name>` reference to a screen formula. A rule's `targetProperty` can't name a `pv-channel` prop.

**The list of IR widget types is the set of files in this directory.** No separate list is kept, so there's nothing to fall out of sync. `absolute-canvas` is the document root, and `unknown-widget` is the converter's placeholder for source classes it has no definition for. Both are real types and have files here.

**The prop schemas are enforced.** A node's `props` must satisfy its type's `propSchema`, checked as plain draft-07 with nothing special-cased. `tools/check.py` checks every node of every valid conformance case that way. The schemas are written so that every screen a converter writes passes:
- every colour prop, nested ones included (`curves[].color`, `states[].color`), takes a colour string or a ColorRole;
- every number or integer prop, nested ones included, also takes a macro string, which a viewer expands before use;
- a `required` list names only keys every converter writes for that type.

The schemas are open: a prop they don't name is allowed. A type with no file here isn't checked.

## Conformance

Each case in `conformance/` is self-contained (format: `conformance/case.schema.json`):

```json
{
  "description": "On a screen every macro needs a default.",
  "valid": false,
  "errors": [{ "rule": "macro-default-required", "instancePath": "/macros/0" }],
  "screen": { "...": "the document under test" }
}
```

An implementation runs its validator on `screen` and compares:
- **Level 1:** whether the screen counts as valid matches `valid`.
- **Level 2:** level 1, and every expected error appears among the reported errors with the same `rule` and `instancePath`. Extra reported errors are allowed.

Each invalid case breaks exactly one rule. Schema-error locations were chosen to be the same in ajv and Python `jsonschema`.

### Current implementations

| Implementation | Result | Notes |
|---|---|---|
| `tools/check.py` (reference) | Level 2, 156/156 | Also checks every node's props against its widget's `propSchema` |
| `@slaclab/canopy-screen-ir` `validate()` | Level 1, 22/22 | Schema error paths match. Semantic errors are returned as plain strings without a rule id or path |
| `pydm-converter-tool` `validate_screen_json` | 16/22 | Schema only: it accepts the six semantically invalid cases, so the converter can emit screens that `validate()` rejects |

## Using the spec from an SDK

1. Copy the files you need into the SDK, pinned to a release tag of this repo, and record the tag.
2. In the SDK's CI, check that the copied files are byte-identical to that tag, and run the conformance cases.
3. When this repo releases, open a PR in each SDK that bumps the pin. The SDK's CI shows whether it still conforms.

Don't edit copied files in an SDK. Change the spec here first. Keep a copy of [LICENSE.md](LICENSE.md) next to them: the license requires redistributed source to keep its notice.

## Versions

- **Release tags** (`vMAJOR.MINOR.PATCH`) version the whole repo. A major bump means some consumer must change.
- **`schemaVersion`** in a document changes only when the document format changes. It isn't tied to the release number.
- **A widget definition's `version`** tracks that type's `propSchema`.

## Changing the spec

1. Open a PR here. Update the schema or definitions, add conformance cases for the change, and run `uv run tools/check.py`.
2. Note the change in `CHANGELOG.md` and tag a release.
3. Bump the pin in each consumer.

## Known gaps

- **`pv-toggle` has no definition.** Both the screen builder and the runtime accept it.
- **Prop schemas check what is declared, nothing more.** This release enforces each `propSchema` as plain draft-07 (see [Widget definitions](#widget-definitions)), and every screen the caQtDM, PyDM, Phoebus and EDM converters write passes. They don't check:
  - props a schema doesn't name, since the schemas are open, or any prop of a type with no definition (`pv-toggle`);
  - macro strings in string, enum or boolean props, which pass or fail as the text they are before expansion;
  - consistent key naming: `pv-slider` uses `min`/`max` while `pv-spinbox` uses `minValue`/`maxValue`.

  They do reject a screen-builder text label with only `label`, because `text-label` requires `text`.

  Conformance cases are all valid for their props: the SDK validators run them with no prop layer, so there are no invalid-prop cases.
- **The root type and `supportsChildren` aren't enforced.** `absolute-canvas` belongs at the root and nowhere else, and only types with `supportsChildren: true` should have `children`, but no semantic rule checks either yet. A document with a `pv-label` root, or a `pv-led` with children, passes validation.
- **Implementation results below the reference row are against the 22 cases of v0.1.0.**
- **Mixed drafts.** The prop schemas are draft-07 and the document schema is 2020-12.
- **No conformance cases for macro expansion, rule evaluation or `props.actions` handling yet.** Today only the runtime implements them.
- **No conformance cases for color schemes or flattening.** `tools/check.py` checks `color-scheme.schema.json` only as a schema, and `canopy-default` isn't in this repo yet.

## Where the initial content came from

- `screen-ir/screen-ir.schema.json`: copied from `slaclab/canopy-sdk-js` `packages/screen-ir/schema/` at `74fc229` (package version 0.1.2). In 0.1.0 only `description` strings differed from it: they named the TypeScript package as the owner and `validate()` as the place the semantic rules live. The structure was identical; later changes are in [CHANGELOG.md](CHANGELOG.md).
- `screen-ir/widgets/*.json`: the IR fields (`id`, `version`, `description`, `propSchema`, `supportsPv`, `supportsRules`, `supportsChildren`) taken from `slaclab/canopy` `widget-registry-data/widgets/*.json` at `01bcd7d`. In 0.1.0 the values were unchanged (checked field by field), with two exceptions:
  - The `pv-button` and `absolute-canvas` prop schemas come from `pydm-converter-tool`'s bundled registry at `019ee4e`, which adds the props the converter has emitted since 1.0.6 (nine on `pv-button`, `backgroundColor` on `absolute-canvas`). Both definitions became version 1.1.0, so they aren't confused with Beaver's 1.0.0.
  - Every `propSchema.$schema` is the draft-07 meta-schema's identifier, `http://json-schema.org/draft-07/schema#`. Beaver used `https://json-schema.org/draft-07/schema`, which ajv and Python `jsonschema` don't recognize.

  The files are not byte-identical: the other fields were dropped and the JSON was reformatted. `unknown-widget.json` is new; it describes what `pydm-converter-tool` emits.
- `conformance/screen-ir/validate/*.json`: new. They cover the cases in `canopy-sdk-js`'s `validate.test.ts` and the semantic rules in its `validate.ts`.

Background: slaclab/canopy-sdk-js#4 and slaclab/canopy-screen-runtime#6.

## Contributing and license

See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md). canopy-spec is distributed under the terms in [LICENSE.md](LICENSE.md).
