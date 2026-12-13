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

The Screen IR (*intermediate representation*) is the `*.screen.json` format. The converter turns PyDM and EDM screens into it, the screen builder edits it, and the runtime renders it.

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

The schema types fifteen props on every widget.

Hover label and outline:
- `hoverLabel`: text shown while the pointer is on the widget. A widget shows it when its actions run on a click (a non-empty `props.actions` list and `actionsOn` `click`), and any widget shows it when `hoverLabelAlways` is set.
- `hoverLabelPlacement`: inside the widget's box at `bottom-left` (the default), `bottom-right`, `top-left`, `top-right` or `center`, or outside it `above`, `below`, `left-of` or `right-of`, drawn over the widget's neighbours. A viewer uses `bottom-left` for a value it doesn't recognize.
- `hoverLabelAlways`: `true` shows the `hoverLabel` on hover even in a viewer whose hover labels are switched off, for a label that is the only place its text or value appears. Default `false`.
- `outlineColor`: a CSS color or a ColorRole, for a resting outline drawn just inside the widget's box.
- `outlineWidth`: the outline's width in authored px, at least 0 (default 2).

Actions (see the list below):
- `actionsOn`: where the widget offers its actions. `click` (the default) runs them on a click. `menu` offers each action as a row at the top of the widget's right-click menu, above the viewer's own rows for the widget, and a click runs nothing. A row runs its one action exactly as a click would run it, under the same deployment gate and write confirmation. A container's menu rows are offered over its own area; a child's menu answers over the child.
- `actionsAsMenu`: `true`, with `actionsOn` `click` and two or more actions, makes a click open a menu of the actions; only the one picked runs. Default `false`: a click runs every action in order.

Alarm cue and writes:
- `alarmBorder`: `true` draws a border in the alarm severity of the widget's channel, and the disconnected cue while the channel is missing; `false` draws neither. A viewer picks the default for a widget that doesn't set it.
- `confirmWrites`: `true` asks the operator to confirm each write the widget makes, its own widget's and its actions'. Default `false`.
- `confirmText`: the sentence that confirmation shows. It opens no confirmation by itself.
- `enabled`: `false` disables the widget: it writes nothing, its actions don't run, and it is drawn faded. Default `true`.
- `writePasswordHash`: a password the viewer asks for before each of the widget's writes and before each of its actions, as `{ "algorithm": "sha-256", "salt": "...", "digest": "..." }`. For `sha-256`, `digest` is the lowercase hex SHA-256 of the UTF-8 bytes of `salt` followed by the password. The password itself never appears in a screen. A viewer hashes what the operator types and compares; a wrong password writes nothing. A right one lets the write go on as any other write goes, through the viewer's confirmation and approval. A viewer that does not know the `algorithm`, or cannot hash, writes nothing from the widget. Like Phoebus's password, it is a speed bump, not access control: anyone who can read the source screen knows the password.
- `writesBlockedReason`: a sentence saying why the widget can't write. The widget refuses every write with it, on any channel including `loc://`, ahead of any other reason (writes switched off, a password) and before any password prompt. It is drawn inert with the sentence as its hover text, stages nothing, and its write actions are refused with the same sentence. A [`selectsPage`](#pages) still selects its page.

Visibility:
- `visible`: `false` hides the widget and everything in it: it isn't drawn and takes no input. Default `true`. A string, after macro expansion, is read as Phoebus reads a boolean: `false`, `no` (either case) and `0` hide, after trimming spaces; any other text, the empty one included, shows. A rule targeting `visible` binds it to live data.
- `opacity`: how transparent the widget is drawn, in percent: `0` (the default) is opaque, `100` invisible, as an EDM object marked invisible. A viewer clamps a value outside 0 to 100.

`hoverLabelPlacement`, `outlineWidth`, `confirmWrites` and `enabled` also accept a macro string, one that contains `$(` or `${`, such as `"$(W)"`. A viewer expands it before using the value.

`props.actions` is reserved for the list of actions a widget runs, in order, on a click (or offers in its right-click menu, with `actionsOn` `menu`). Each action has a `type`:
- `open_display`: `file`, `target` (`replace`, `tab` or `window`), and optional `macros`, an object of strings passed to the opened screen;
- `write_pv`: `pvName` and a string or number `value`;
- `execute`: `command` and an optional `description`;
- `open_webpage`: `url`;
- `open_file`: `file`;
- `run_script`: a script the source screen runs in its display program (a Phoebus script action), with an optional `file`, the script file it names (absent for a script kept inside the source screen), and an optional `description`;
- `close_display`.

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

The widgets that draw text (`text-label`, `pv-label`, `pv-text-input`, `pv-enum-combobox`, `pv-radio-group`, `pv-button`, `regular-button`, `related-display-button`, `shell-command-button`, `pv-byte-led`, `pv-checkbox` and `pv-meter`) take, beside `fontSize`:
- `fontWeight`: `normal` (the default) or `bold`.
- `fontStyle`: `normal` (the default) or `italic`.

A screen doesn't name a font family. The viewer picks the face.

`text-label` also takes:
- `verticalAlign`: where the text block sits in the box: `top`, `middle` (the default) or `bottom`.
- `wordWrap`: `true` breaks lines at spaces to fit the box's width. Default `false`: lines break only where the text has a line break.

Text that doesn't fit the box is cut at the box.

### Number formats

`pv-label`, `pv-text-input` and `pv-spinbox` write a number value in their `format`, with `precision` digits. The digits are the widget's `precision` when it is set and `precisionFromPV` is `false`, else the channel's:
- `decimal`: fixed decimals.
- `exponential`: one integer digit, the decimals, `E` and the exponent (`1.23E3`, `4.5E-7`).
- `engineering`: the same with an exponent that is a multiple of 3 (`12.3E3`). Zero is written as `exponential`.
- `compact`: `decimal` when the magnitude is above 0.0001 and below 10000, else `exponential`.
- `significant`: that many significant digits, as Java's `%g`.
- `hex`, `binary`: `0x` or `0b` and the integer part, padded with zeros to the digits; a negative value as its 64-bit two's complement.
- `default` (or none) and `string` leave the text to the channel.

### Bit labels

A `pv-byte-led` draws `numBits` LEDs in a row, or in a column when `orientation` is `vertical`. Each LED has an equal cell: the widget's width divided by `numBits` in a row, its height in a column. The LED of the bit at `shift` comes first (left or top); with `bigEndian` the highest bit comes first. A `square` LED fills its cell. A round LED is a circle at the cell's top-left corner whose diameter is the cell's width in a row and its height in a column, but never more than the cell's other side.

`labels[k]` names the bit at `shift + k`. A label is drawn in `foregroundColor` and the widget's font, on one line, and text that doesn't fit is cut:
- On a square LED, the label is centred over the LED. In a row it reads bottom to top. When the label and the LED have a similar brightness, the label is drawn black on a bright LED and white on a dark one. With colour channels from 0 to 1, a colour's brightness is `299 R + 587 G + 114 B`; two brightnesses are similar when they differ by less than 350, and an LED is bright above 410.
- Beside a round LED, the label sits 4 px from the circle. In a column it is to the right of the circle, centred on it vertically. In a row it is below the circle and reads bottom to top, its end next to the circle.

### Group frames

A `group-box` or `group` with a `backgroundColor` fills its box with it. A `group-box`'s title is drawn in its `foregroundColor` and font, and its frame in `lineColor`, or in `foregroundColor` when there is no `lineColor`:
- `titleStyle` `frame` (the default): the frame runs half the title's height inside the box, and the title sits on its top line, starting one title height from the left.
- `titleStyle` `bar`: the frame is at the box's edge, and the title is drawn in a bar across its top, filled with `lineColor`.

An untitled `group-box`, or a `group`, with a `lineColor` draws a frame at the box's edge.

### Pages

A `tabs` node's page can follow a channel, and a writing widget can select it.

`pageChannel` on a `tabs` node is `{ "channel": ..., "trigger": ..., "initialValue": ..., "axis": ... }`, with `channel` (a `pv-channel`) and `trigger` required. The page is the channel's value truncated toward zero. Only a sample that is connected and has a finite numeric value counts: a disconnected sample, or no sample yet, neither selects a page nor updates the trigger state. `initialValue` defaults to 0.
- `change`: at open, the page of `initialValue` is selected, and `lastInt` is `initialValue` truncated. On each value whose truncation `p` differs from `lastInt`, page `p` is selected (ignored when there is no such page), and `lastInt` becomes `p` whether or not the page exists. Operator tab clicks and `selectsPage` selections never change `lastInt`.
- `first`: at open, the page of `initialValue` is selected, and never again.
- `rise` and `fall`: seeded as a caQtDM calc, with a previous value of 0 and `initialValue` applied as the first value. So a `rise` selects page 1 at open when `initialValue` rounds to 1, and a `fall` never selects at open. After that, a `rise` selects page 1 when the rounded previous and new values go from 0 to 1, and a `fall` selects page 0 when they go from 1 to 0. Values are rounded half away from zero.

The selected page and the trigger state belong to the screen instance, not to the drawn container, so they survive the container, or an embedded screen holding it, being unmounted on an inactive page. A value that arrives while an embedded screen holding the container is unmounted is not seen (caQtDM keeps embedded screens alive). The page channel doesn't count toward the container's connection cue.

`pageGrid` (`{ "columns": n }`, n at least 1) makes the pages a dense row-major grid on one merged tab bar, as a caQtDM double-tab container. A selection with `axis` `row` or `column` stores that coordinate and keeps the other, even when no page exists at the result. A page is shown only when (row, column) names one; while it names none, the page shown stays as it was. An operator click on page k of the bar sets (row, column) to (⌊k / columns⌋, k mod columns). `axis` `page`, or no `axis`, selects the page itself.

`selectsPage` on a `pv-radio-group`, `pv-enum-combobox` or `pv-button` is `{ "target": ..., "axis": ..., "offset": ..., "page": ... }`, with `target`, the id of a `tabs` node, required. Every operator activation (a click or a choice, including choosing the current item again) selects a page of `target`, at the act and before any write, confirmation or password step:
- the page is `page` when it is stated;
- otherwise, on a `pv-radio-group`, it is the clicked state's index plus `offset` (default 0);
- on a `pv-enum-combobox`, the chosen position plus `offset`: the number of offered states before the chosen state, counting states with an empty label though the dropdown doesn't show them;
- a `pv-button` selects its `page` at press, and without `page` selects nothing. A `pv-button` with no channel stated (its `pv` is optional) still selects its `page` at press.

The page is selected whatever the write's outcome, including when writes are off, blocked by `writesBlockedReason`, or refused; the widget stays operable while its write is inert. No page is selected when the widget is disabled (`enabled` false), when its stated channel is disconnected, or, for a `pv-enum-combobox` or `pv-button`, when its channel reports that it is not writable. A `pv-radio-group` ignores write access, as caQtDM's does.

### Offered states and limits

`firstState` and `lastState` (integers) on a `pv-radio-group` offer and write only the channel states from `firstState` to `lastState`. A channel state outside the range selects no item. An absent end leaves that side unbounded.

`offeredStatesChannel` (a `pv-channel`) on a `pv-enum-combobox` offers state i when bit i of that channel's integer value is set. Until the channel has a value, the combobox offers what it offers without it. A current state that is not offered shows blank.

`minValue` and `maxValue` (numbers) on a `pv-text-input` limit what an operator can enter. The pair applies only when both are present. `limitsFromPV: true` uses the channel's display limits instead; absent, it is false (unlike `pv-spinbox`, where it defaults to true). Every numeric channel is checked, integer and floating-point alike: a connected number value with no enum choices. Enum and string channels, and `loc://` and `formula://` channels, are never checked. Equal limits mean no check. An entry out of range is neither staged nor written, and the reason shows beside the field.

`minSource` and `maxSource` (`channel` or `stated`) on a `pv-slider` say where each end of its range comes from. A `channel` end takes the channel's display limit when its lower and upper limits differ, and the stated value otherwise. A `stated` end takes the stated `min` or `max`. If either end is still missing, either source is absent, or the minimum is not below the maximum, the slider finds its range as it does without them.

### Widget definitions

Each file in `screen-ir/widgets/` defines one IR widget type:
- **`id`** is the IR `type` value and must equal the filename.
- **`version`** is a semver string. Bump the major version on an incompatible `propSchema` change and the minor version on a compatible one, such as a new optional prop.
- **`description`** says what the widget is.
- **`supportsPv`**, **`supportsRules`** and **`supportsChildren`** say whether the widget binds a PV through a top-level `pv-channel` prop, whether rules can target it, and whether its node can have `children`. `waveform-plot` binds PVs only inside its `curves`, and `tabs` only inside its `pageChannel`, so their `supportsPv` is false.
- **`propSchema`** is a JSON Schema (draft-07, `"$schema": "http://json-schema.org/draft-07/schema#"`) describing the node's `props`.

**`format: "pv-channel"`** marks a string prop whose value is a PV address, such as `DEMO:A`, `ca://DEMO:A` or `pva://DEMO:A`, or a `formula://<name>` reference to a screen formula. A rule's `targetProperty` can't name a `pv-channel` prop.

**The list of IR widget types is the set of files in this directory.** No separate list is kept, so there's nothing to fall out of sync. `absolute-canvas` is the document root, and `unknown-widget` is the converter's placeholder for source classes it has no definition for. Both are real types and have files here.

**The prop schemas describe props but aren't enforced yet.** They're carried over from the Beaver registry, and some of their constraints would reject real screens:
- `"type": "number"` rejects macro values like `"$(PREC)"`;
- several `required` lists don't match what the builder writes.

Conformance doesn't test props against them yet; see [Known gaps](#known-gaps).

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
| `tools/check.py` (reference) | Level 2, 68/68 | |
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
- **Don't validate props against the prop schemas yet, in CI or anywhere else.** In particular, don't enforce their `required` lists. Some don't match real screens: `text-label` requires `text`, but the builder also imports text labels that only have `label`. Enforcing them first needs:
  - a rule that number props also accept macro strings;
  - `required` lists reconciled against what the converter and the builder actually write;
  - consistent key naming. `pv-slider` uses `min`/`max` while `pv-spinbox` uses `minValue`/`maxValue`.
- **The root type and `supportsChildren` aren't enforced.** `absolute-canvas` belongs at the root and nowhere else, and only types with `supportsChildren: true` should have `children`, but no semantic rule checks either yet. A document with a `pv-label` root, or a `pv-led` with children, passes validation.
- **Implementation results below the reference row are against the 22 cases of v0.1.0.**
- **Mixed drafts.** The prop schemas are draft-07 and the document schema is 2020-12.
- **No conformance cases for macro expansion, rule evaluation or `props.actions` handling yet.** Today only the runtime implements them.
- **No conformance cases for color schemes or flattening.** `tools/check.py` checks `color-scheme.schema.json` only as a schema, and `canopy-default` isn't in this repo yet.

## Where the initial content came from

- `screen-ir/screen-ir.schema.json`: copied from `slaclab/canopy-sdk-js` `packages/screen-ir/schema/` at `74fc229` (package version 0.1.2). Only `description` strings have changed since: they named the TypeScript package as the owner and `validate()` as the place the semantic rules live. The structure is identical.
- `screen-ir/widgets/*.json`: the IR fields (`id`, `version`, `description`, `propSchema`, `supportsPv`, `supportsRules`, `supportsChildren`) taken from `slaclab/canopy` `widget-registry-data/widgets/*.json` at `01bcd7d`. The values are unchanged (checked field by field), with two exceptions:
  - The `pv-button` and `absolute-canvas` prop schemas come from `pydm-converter-tool`'s bundled registry at `019ee4e`, which adds the props the converter has emitted since 1.0.6 (nine on `pv-button`, `backgroundColor` on `absolute-canvas`). Both definitions are version 1.1.0, so they aren't confused with Beaver's 1.0.0.
  - Every `propSchema.$schema` is the draft-07 meta-schema's identifier, `http://json-schema.org/draft-07/schema#`. Beaver used `https://json-schema.org/draft-07/schema`, which ajv and Python `jsonschema` don't recognize.

  The files are not byte-identical: the other fields were dropped and the JSON was reformatted. `unknown-widget.json` is new; it describes what `pydm-converter-tool` emits.
- `conformance/screen-ir/validate/*.json`: new. They cover the cases in `canopy-sdk-js`'s `validate.test.ts` and the semantic rules in its `validate.ts`.

Background: slaclab/canopy-sdk-js#4 and slaclab/canopy-screen-runtime#6.

## Contributing and license

See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md). canopy-spec is distributed under the terms in [LICENSE.md](LICENSE.md).
