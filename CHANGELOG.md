# Changelog

## 0.4.0

- `pv-byte-led` 1.1.0 takes `labels`, one per bit from the bit at `shift`; `square`; `bigEndian`, already read by viewers, to draw the highest bit first; and `foregroundColor`, `fontSize`, `fontWeight` and `fontStyle` for the labels. The README defines where a label sits on a square or round LED, in a row or a column. One conformance case uses them (50 in all).
- `group-box` 1.2.0 takes `foregroundColor` (the title, and the frame without a `lineColor`), `lineColor`, `backgroundColor`, `fontSize`, `fontWeight`, `fontStyle` and `titleStyle` (`frame`, the default, or `bar`); `group` 1.2.0 takes `lineColor` (a frame at its edge) and `backgroundColor`. The Phoebus converter already writes them and viewers already read them. The README says where a group's title and frame go. One conformance case uses them (51 in all).
- `pv-button` 1.3.0 takes `bit` (the bit of the value it shows and writes, -1 for the whole value), `onImage`, `offImage` and `transparent`; `regular-button` 1.2.0 takes `transparent`, `foregroundColor` and `backgroundColor`. The Phoebus and EDM converters already write them and viewers already read them. One conformance case uses them (52 in all).
- `pv-led` 1.1.0 and `pv-checkbox` 1.1.0 take `bit`, as `pv-button`; `pv-checkbox` also takes `foregroundColor`, `fontSize`, `fontWeight` and `fontStyle` for its label. The Phoebus converter already writes them and viewers already read them. One conformance case uses them (53 in all).
- `pv-enum-combobox` 1.2.0 and `pv-slider` 1.1.0 take `foregroundColor` and `backgroundColor`; `pv-radio-group` 1.2.0 takes `variant` (`buttons` or `radio`), `items`, `itemsFromPV`, `selectedColor`, `foregroundColor` and `backgroundColor`. The Phoebus and EDM converters already write them and viewers already read them. One conformance case uses them (54 in all).
- `pv-label` 1.2.0 takes `precisionFromPV`, and its `format` also takes `decimal`, `engineering`, `compact` and `significant`; `pv-text-input` 1.2.0 takes `format`, `precision`, `precisionFromPV`, `showUnits`, `foregroundColor` and `backgroundColor`, and its `writeOnEnter` says that leaving the field writes nothing and shows the channel's value again; `pv-spinbox` 1.1.0 takes `format`, `increment`, `buttonsOnLeft`, `fontSize`, `foregroundColor` and `backgroundColor`. The README defines the formats. The Phoebus and EDM converters already write them and viewers already read them. One conformance case uses them (55 in all).
- `pv-meter` 1.1.0 takes `foregroundColor`, `backgroundColor`, `needleColor`, `knobColor`, `fontSize`, `fontWeight` and `fontStyle`. The Phoebus and EDM converters already write them and viewers already read them. One conformance case uses them (56 in all).
- `embedded-display` 1.2.0 takes `resize`: `crop` (the default), `scroll`, `fit`, `stretch` or `size-to-content`, the modes of a Phoebus embedded display, defined in the README. The Phoebus converter already writes it and viewers already read it. One conformance case uses it (57 in all).
- `tabs` 1.1.0 takes `tabDirection`, `tabHeight`, `tabWidth`, `tabSpacing`, `selectedColor`, `deselectedColor`, `backgroundColor` and `fontSize` for its headers and page area. The Phoebus converter already writes them and viewers already read them. One conformance case uses them (58 in all).
- `visible` (a boolean, or a string read as Phoebus reads a boolean: `false`, `no` and `0` hide; default true) and `opacity` (transparency in percent, 0 to 100, default 0) are typed on every widget. Converters already write them (`visible` the Phoebus converter, `opacity` the EDM converter for an invisible object) and viewers already read them. Two conformance cases cover them (60 in all).
- `tabs` 1.2.0 takes `pageChannel` (`channel`, `trigger` `change`, `first`, `rise` or `fall`, optional `initialValue` and `axis`): its page follows a channel, the value truncated toward zero. Only a connected sample with a finite number counts, and the triggers are seeded as caQtDM's calc. One conformance case uses it (61 in all).
- `tabs` 1.2.0 takes `pageGrid` (`columns`): its pages are a dense row-major grid on one merged tab bar, a caQtDM double-tab container, and a `row` or `column` selection sets one coordinate. One conformance case uses it (62 in all).
- `pv-radio-group` 1.3.0, `pv-enum-combobox` 1.3.0 and `pv-button` 1.4.0 take `selectsPage` (`target`, optional `axis`, `offset` and `page`): each operator activation selects a page of the `tabs` node `target`, before any write and whatever the write's outcome. A `pv-button` without `page` selects nothing. `pv` is no longer required on a `pv-button`, so a button with no channel can select its page. One conformance case uses it (63 in all).
- `writesBlockedReason` (string) is typed on every widget: the widget refuses every write, and its write actions, with this sentence, ahead of any other reason, while a `selectsPage` still selects its page. One conformance case uses it (64 in all).
- `pv-radio-group` 1.3.0 takes `firstState` and `lastState` (integers): only channel states in that range are offered and written, and a channel state outside it selects no item. One conformance case uses them (65 in all).
- `pv-text-input` 1.3.0 takes `minValue` and `maxValue` (numbers) and `limitsFromPV` (boolean, absent means false, unlike `pv-spinbox`): an entry outside the limits is neither staged nor written on a numeric channel, and the reason shows beside the field. The stated pair applies only when both are present. One conformance case uses them (66 in all).
- `pv-enum-combobox` 1.3.0 takes `offeredStatesChannel` (a `pv-channel`): bit i of its value offers state i, and a current state that is not offered shows blank. One conformance case uses it (67 in all).
- `pv-slider` 1.2.0 takes `minSource` and `maxSource` (`channel` or `stated`): each end of the range comes from the channel's display limits or from the stated `min` or `max`. One conformance case uses them (68 in all).

## 0.3.0

- `hoverLabelPlacement` also takes the outside placements `above`, `below`, `left-of` and `right-of`, which a viewer draws over the widget's neighbours. One conformance case uses `above` (35 in all).
- `hoverLabelAlways` (boolean, default false) is typed on every widget: its `hoverLabel` shows on hover even in a viewer whose hover labels are switched off. Two conformance cases cover it (37 in all).
- `regular-button` 1.1.0 takes `readbackPV`, a state channel the button never writes: its alarm border, its disconnected cue and its right-click channel menu follow it. `supportsPv` is true.
- `actionsOn` (`click`, the default, or `menu`) is typed on every widget: with `menu`, each of the widget's actions is a row at the top of its right-click menu, run exactly as a click would run it, and a click runs nothing.
- `actionsAsMenu`, `alarmBorder`, `confirmWrites`, `confirmText` and `enabled`, which converters already write and viewers already read, are typed on every widget and documented.
- `embedded-display` 1.1.0 takes `group`: it shows only the children of the embedded screen's first top-level `group` or `group-box` with that `name`, or the whole screen when there is none. `group` and `group-box` 1.1.0 take `name`.
- The README no longer says only a widget with actions shows its `hoverLabel` (`hoverLabelAlways` shows it on any widget), and lists the outside hover label placements. Seven conformance cases cover the new props (44 in all).
- `writePasswordHash` (`algorithm`, `salt`, `digest`) is typed on every widget: a password the viewer asks for before the widget's writes and actions, as a salted hash, so the password itself never appears in a screen. `algorithm` `sha-256` is defined. Two conformance cases cover it (46 in all).
- `fontWeight` (`normal` or `bold`) and `fontStyle` (`normal` or `italic`) beside `fontSize` on the nine widgets that draw text; each of them takes a minor version. One conformance case uses them (47 in all).
- `text-label` takes `verticalAlign` (`top`, `middle` or `bottom`, default `middle`) and `wordWrap` (boolean, default false). One conformance case uses them (48 in all).
- The `run_script` action: a script the source screen runs (a Phoebus script action), with an optional `file` and `description`. A runtime refuses it unless its deployment enables it, like `execute`. A reader that doesn't know it ignores the whole action list it is in. One conformance case uses it (49 in all).

## 0.2.0

- Screen IR `schemaVersion` 1.1: 1.0 plus color roles. `schemaVersion` accepts `"1.0"` and `"1.1"`; the schema `$id` is `urn:canopy:screen-ir:1.1`. A writer stamps the lowest version a document needs.
- `ColorRole` (`$role`, `fallback`, `fallbackDark`), allowed as any prop value, at any depth, and at rule positions (a condition's `value`, a conditional rule's `default`). `$role` is a reserved key in `props`.
- The semantic rule `color-role-version`: a `"1.0"` document that carries a ColorRole fails it.
- `hoverLabel`, `hoverLabelPlacement`, `outlineColor` and `outlineWidth` are typed on every widget. `hoverLabelPlacement` and `outlineWidth` also take a macro string. The reserved `props.actions` list is documented, with `open_display.macros` an object of strings and the same deployment gate for `open_file` as for `execute`.
- `screen-ir/color-scheme.schema.json` (`urn:canopy:color-scheme:1`), the format of a facility color scheme, with an optional `format` and `$schema`. The README defines flattening.
- `screen-ir/widget-definition.schema.json`'s `$id` is `urn:canopy:screen-ir:1.1:widget-definition`. `regular-button` 1.0.1 describes its actions with the reserved list's types.
- 12 conformance cases for roles, the version rule, the common props and actions (34 in all). `tools/check.py` checks the color-scheme schema on its own.

## 0.1.0

Initial import:
- `screen-ir/screen-ir.schema.json`, Screen IR `schemaVersion` 1.0, from `@slaclab/canopy-screen-ir` 0.1.2 (descriptions updated, structure unchanged).
- 32 widget definitions in `screen-ir/widgets/`: 31 carried over from the Beaver widget registry (IR fields only; the `pv-button` and `absolute-canvas` prop schemas from `pydm-converter-tool`'s bundled copy, which has the props the converter emits, so both are version 1.1.0), plus `unknown-widget`. Prop schemas declare the canonical draft-07 `$schema`, `http://json-schema.org/draft-07/schema#`.
- `screen-ir/widget-definition.schema.json` and `conformance/case.schema.json`.
- Each schema's `$id` is a URN that names the contract without pointing at a host: `urn:canopy:screen-ir:1.0`, `urn:canopy:screen-ir:1.0:widget-definition` and `urn:canopy-spec:conformance-case`. Nothing resolves through them; every `$ref` is local.
- The `pv-channel` prop format, documented in the README.
- 22 validation conformance cases, with the semantic rule ids `macro-default-required`, `macro-default-forbidden` and `formula-ref-unresolved`.
- `tools/check.py` reference checker, run in CI.
- Formula references use the `formula://` prefix and the `formula-ref-unresolved` rule id, renamed from `fox://` and `fox-ref-unresolved` when Canopy renamed its Fox service to the Formula Engine. There are no aliases: `fox-ref-unresolved` is not a rule id, and `fox://<name>` is not a formula reference. Validators treat a `fox://` value as an ordinary string, like any other unrecognized scheme, so one in a prop or a rule's `pvs[].name` passes validation; rewrite it to `formula://`.
