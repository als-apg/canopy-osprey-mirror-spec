# Changelog

## 0.4.0

The README and the widget definitions say what the new props do, and the conformance cases (156, from 49 in 0.3.0) use them. A screen that doesn't state a new prop draws as it did.

### Every widget

- `visible` (a boolean, or a string read as Phoebus reads a boolean: `false`, `no` and `0` hide, also as the output of a rule; default true) and `opacity` (transparency in percent, default 0; a number or a macro string, a value outside 0 to 100 clamped) are typed. Converters already write them (`visible` the Phoebus converter, `opacity` the EDM converter for an invisible object) and viewers already read them. A widget whose `visible` rule has no answer is drawn as an outline only, which is not the cue of a lost channel, with the reason on hover; nothing in it is drawn or takes input.
- `writesBlockedReason` (string) is typed: the widget refuses every write, and its write actions, with this sentence, ahead of any other reason, while a `selectsPage` still selects its page. An empty or blank one blocks nothing.
- `outlineStyle` (`solid`, the default, or `outset`) is typed: `outset` draws the resting outline as caQtDM's caLineEdit frame, the top and left edges darkened and the bottom and right lightened. On a `pv-button`, `regular-button`, `related-display-button` or `shell-command-button` it is a Qt style-sheet outset border instead, the top and left edges lightened and the bottom and right in the outline colour. A colour that can't be resolved draws `solid`.
- `hoverText` (string) and `hoverShowsChannels` (boolean) are typed: `hoverText` is authored hover text, shown even with the viewer's hover details off and separate from `hoverLabel`; `hoverShowsChannels` shows on hover the macro-expanded names of the channels the widget and its `visible` rule read, with `hoverText` after them.
- `hoverDisplay` (`file`, optional `macros` and `delayMs`) is typed: while the pointer is over the widget, the screen `file` is drawn next to the pointer, follows it and takes no input.
- `props.actions` takes `reload_display` (re-reads the hosting screen with its current macros and starts it fresh), `print_display` (prints the hosting screen) and `maximize_display` (optional `fullScreen`: the hosting screen's window or tile maximized, or full screen). The README lists them; the schema doesn't check the list.
- Every widget's `propSchema` is enforced: `tools/check.py` checks each node of each valid conformance case against its type's schema as plain draft-07, with nothing special-cased.
- So that every screen the caQtDM, PyDM, Phoebus and EDM converters write passes, every colour prop of every definition, nested ones included (`curves[].color`, `states[].color`, `yAxes[].color`, `customColors[]`), takes a colour string or a ColorRole, and every number or integer prop, nested ones included, also takes a macro string. Definitions that change only in this way are `absolute-canvas` 1.2.0 and `pv-progress-bar` 1.1.0. The others are named with their widgets below.
- `pv` is no longer required on `pv-enum-combobox`, `pv-checkbox`, `pv-radio-group`, `pv-text-input`, `pv-spinbox`, `pv-byte-led`, `pv-button` or `pv-meter`, nor `numBits` on `pv-byte-led` (default 8), `label` on `regular-button`, `src` on `image-view` or `tabs` on `tabs`: a converter writes them without these keys, and viewers draw them.

### Screens, macros and formulas

- `metadata.colorMode` (`light`) draws the screen, and every colour it doesn't state, in the light mode of its colours whatever the viewer theme; an embedded screen's own `colorMode` governs its subtree.
- A screen takes `localChannels`, a list of `loc://` addresses the viewer declares when the screen starts, so their initial values hold whether or not a widget names them. An address may end in `&precision=<n>`, the display precision the channel reports; without it the channel reports none.
- A macro declaration takes `hostValue` (`file-name`, `file-path`, `file`, `start-time` or `start-date`): the viewer fills the macro from the screen's `metadata.source.sourceFile` or the time it was opened, ignoring a passed value, and uses `default` when `sourceFile` is absent. The README says how it reads `sourceFile`: its base name, its directory or the whole path, which the converter stamps relative to the converted tree.
- A macro declaration takes `derivedFrom` (`macro`, `pattern`, `replacement`): the macro's value is the value passed for `macro` with every match of `pattern` replaced, as Qt's `QString::replace` does, and `default` when `macro` has no value or `pattern` doesn't compile.
- A formula declaration takes `initialValue` (a number or a string): the formula channel's value until its first answer of any kind, never again after it, and not an answer for write safety. An input without a value is such an answer: the formula has no current result, and its readers show the disconnected cue. On a self-reading formula, a binding that reports itself lost or refused before its first value is such an answer too; one that has not reported yet is not.
- A formula can read its own previous answer through the reserved token `{prev}`, `initialValue` until its first answer (0 without one), and `periodMs` (an integer, at least 100) evaluates it again every period from the screen's start, besides on each binding update. Either may come without the other, and no binding is named `prev`. The README says how the viewer evaluates such a formula in the page: the ticks, a lost binding, a failed evaluation, a hidden page, an embedded screen that isn't mounted and a test clock.

### Pages, groups and frames

- `tabs`:
  - 1.1.0 takes `tabDirection`, `tabHeight`, `tabWidth`, `tabSpacing`, `selectedColor`, `deselectedColor`, `backgroundColor` and `fontSize` for its headers and page area. The Phoebus converter already writes them and viewers already read them.
  - 1.2.0 takes `pageChannel` (`channel`, `trigger` `change`, `first`, `rise` or `fall`, optional `initialValue` and `axis`): its page follows a channel, the value truncated toward zero. Only a connected sample with a finite number counts, and the triggers are seeded as caQtDM's calc: the previous value at open is `initialValue`, so a `rise` or `fall` selects nothing at open.
  - 1.2.0 takes `pageGrid` (`columns`): its pages are a dense row-major grid on one merged tab bar, a caQtDM double-tab container, and a `row` or `column` selection sets one coordinate. Without `pageGrid` such a selection is ignored.
  - 1.3.0 declares `tabs` as a list of strings and `activeTab`, as every converter writes them and viewers read them, in place of `{label}` items and `activeIndex`, which nothing wrote; three conformance cases that used the old items now use strings. It takes `pageGrid.rowBar`: caQtDM's caDoubleTabWidget's two bars, one selecting the column and one the row.
  - 1.4.0 takes `pageGrid.rowTitles`, drawn with their leading and trailing spaces.
- `embedded-display` 1.2.0 takes `resize`: `crop` (the default), `scroll`, `fit`, `stretch` or `size-to-content`, the modes of a Phoebus embedded display. The Phoebus converter already writes it and viewers already read it.
- `group-box` 1.2.0 takes `foregroundColor` (the title, and the frame without a `lineColor`), `lineColor`, `backgroundColor`, `fontSize`, `fontWeight`, `fontStyle` and `titleStyle` (`frame`, the default, or `bar`); `group` 1.2.0 takes `lineColor` (a frame at its edge) and `backgroundColor`. The Phoebus converter already writes them and viewers already read them. The README says where a group's title and frame go. Both are 1.3.0 with colour roles and macro numbers.
- `frame` 1.1.0 takes the shapes `styled-panel` and `win-panel`, `lineWidth` (default 1), `midLineWidth` (default 0), `lineColor` (the edge colour, from which raised and sunken shades derive) and `backgroundColor` (fills the whole box). It is 1.2.0 with colour roles and macro numbers.

### Text and entry

- `text-label`:
  - 1.2.0 takes `textDirection` (`horizontal`, the default, `up` or `down`): the text turns inside the box.
  - 1.3.0 takes `runs`, rich text drawn in place of `text`.
  - 1.4.0 takes `padding`.
- `pv-label`:
  - 1.2.0 takes `precisionFromPV`, and its `format` also takes `decimal`, `engineering`, `compact` and `significant`.
  - 1.3.0 takes `textDirection`, as `text-label`; `verticalAlign`, as on `text-label` (without it the placement is that of 0.3.0); `fontFace` (`proportional`, the default, or `fixed-width`), a kind of face, not a family; and `formatTemplate` and `exponentForm`, as on `pv-meter` and `pv-tank`. No `format` value changes meaning.
  - 1.4.0 takes `fitText`: the text starts at `fontSize` and shrinks to fit its box.
  - 1.5.0 takes `arrayText` (`lines`, the default, or `first`).
- `pv-text-input`:
  - 1.2.0 takes `format`, `precision`, `precisionFromPV`, `showUnits`, `foregroundColor` and `backgroundColor`, and its `writeOnEnter` says that leaving the field writes nothing and shows the channel's value again.
  - 1.3.0 takes `minValue` and `maxValue` (numbers) and `limitsFromPV` (boolean, absent means false, unlike `pv-spinbox`): an entry outside the limits is neither staged nor written on a numeric channel, and the reason shows beside the field. The stated pair applies only when both are present.
  - 1.4.0 takes `fontFace`, as `pv-label`.
  - 1.5.0 takes `entryBase` (`decimal`, the default, `octal` or `hex`), and its `format` also takes `octal`: with `octal` or `hex` the field reads typed text in that base as a signed 32-bit word, Enter on untouched text writes the shown value, and the field shows the value unpadded in that base (`O17`, `0xfffffff9`). These are the write rules W-01 to W-07, W-40, W-42 and W-43; W-55 is the decimal entry's.
  - 1.6.0 takes `fitText`, as `pv-label`.
- `pv-spinbox`:
  - 1.1.0 takes `format`, `increment`, `buttonsOnLeft`, `fontSize`, `foregroundColor` and `backgroundColor`.
  - 1.2.0 takes `fontWeight` and `fontStyle`, as the other text widgets; `digitStepping` (`per-digit` or `selected-digit`), a digit wheel; `integerDigits` and `decimalDigits`, fixed digits, sized from the channel when absent; `maxChannelPrecision` (0 to 18, default 4); and `writeOn` (`step`, the default, or `apply`: only the apply button writes, with no screen-requested confirmation). These are the write rules W-08 to W-22, W-44 to W-48, W-53 and W-58.
  - 1.3.0 takes colour roles and macro numbers.
- The Phoebus and EDM converters already write the props that `pv-label` 1.2.0, `pv-text-input` 1.2.0 and `pv-spinbox` 1.1.0 take, and viewers already read them.

### Writes

- The README states the write rules of the widgets that carry caQtDM's writers (W-01 to W-61), with the terms they share: channel kind, integer text, number text, number-like text, shown value, draft and control limits.
- No widget or action writes to a machine channel shown as not connected; a `loc://` channel stays writable. A held button whose press was sent still sends its release when its channel is lost, unless the release writes one bit or the channel denied writes before.
- Nothing is written to a channel whose kind of value is not stated, and no control that writes one value, a drop-down with `customItems` included, writes to an array channel.
- A decimal `pv-text-input` writes the typed text unchanged on a string channel, only one of the channel's states on an enum channel, and only number text on a numeric channel, where `0b101` and `0o17` are not numbers.
- A `pv-slider` and a `pv-spinbox` are read-only on a string or an enum channel. A two-state toggle writes 1 and 0 on an enum channel.

### Buttons and choices

- `pv-button`:
  - 1.3.0 takes `bit` (the bit of the value it shows and writes, -1 for the whole value), `onImage`, `offImage` and `transparent`. The Phoebus and EDM converters already write them and viewers already read them.
  - 1.4.0 takes `selectsPage` (`target`, optional `axis`, `offset` and `page`): each operator activation selects a page of the `tabs` node `target`, before any write and whatever the write's outcome. Without `page` a button selects nothing. `pv` is no longer required, so a button with no channel can select its page.
  - 1.5.0 takes `writesOnPress` (default true; false: a press writes nothing and a pointer press arms the release) and `signedWord` (default false; with `bit` the write sends the signed 32-bit word). Every press and release value is read strictly by channel kind: an empty or blank value, or number-like text on a number channel, writes nothing. These are the write rules W-32 to W-39, W-41, W-51, W-52, W-54, W-56, W-57 and W-59.
  - 1.6.0 takes colour roles and macro numbers.
- `regular-button` 1.2.0 takes `transparent`, `foregroundColor` and `backgroundColor`, which the Phoebus and EDM converters already write and viewers already read; 1.3.0 takes `icon`, an image on the button.
- `related-display-button` 1.2.0 and `shell-command-button` 1.2.0 take `foregroundColor` and `backgroundColor`, which converters already wrote and viewers already read, with colour roles and macro numbers; `related-display-button` 1.3.0 takes `showIcon`.
- `pv-checkbox`:
  - 1.1.0 takes `bit`, as `pv-button`, and `foregroundColor`, `fontSize`, `fontWeight` and `fontStyle` for its label. The Phoebus converter already writes them and viewers already read them.
  - 1.2.0 takes `onValue` and `offValue` (a number or a string): with both stated the box is a three-state toggle that writes them, its state set by each readback. These are the write rules W-23 to W-26 and W-50; W-57 is the two-state box's, and W-61 the box's with `bit`.
  - 1.3.0 takes `backgroundColor` (behind the box and its label) and `disconnectedStyle` (`toggle` or `plain`).
- `pv-radio-group`:
  - 1.2.0 takes `variant` (`buttons` or `radio`), `items`, `itemsFromPV`, `selectedColor`, `foregroundColor` and `backgroundColor`. The Phoebus and EDM converters already write them and viewers already read them.
  - 1.3.0 takes `selectsPage`, as `pv-button`, and `firstState` and `lastState` (integers): only channel states in that range are offered and written, and a channel state outside it selects no item.
  - 1.4.0 takes `fitText`, as `pv-label`, and `buttonBorderColor`.
  - 1.5.0 takes `itemsReversed`.
- `pv-enum-combobox`:
  - 1.2.0 takes `foregroundColor` and `backgroundColor`. The Phoebus and EDM converters already write them and viewers already read them.
  - 1.3.0 takes `selectsPage`, as `pv-button`, and `offeredStatesChannel` (a `pv-channel`): bit i of its value offers state i, and a current state that is not offered shows blank.
  - 1.4.0 takes `customItems`, the items it offers in place of the channel's states, which converters already wrote and viewers already read, with colour roles and macro numbers.
  - 1.5.0 takes `labelItem`, a fixed first item the field always shows.
- `pv-slider`:
  - 1.1.0 takes `foregroundColor` and `backgroundColor`. The Phoebus and EDM converters already write them and viewers already read them.
  - 1.2.0 takes `minSource` and `maxSource` (`channel` or `stated`): each end of the range comes from the channel's display limits or from the stated `min` or `max`.
  - 1.3.0 takes `increment` (a number above 0): the arrow keys, a press on the trough and the mouse wheel step by it, trough and wheel held within the channel's control limits. These are the write rules W-27 to W-31, W-49 and W-58.
  - 1.4.0 takes colour roles and macro numbers.
  - 1.5.0 takes `scalePosition` (`leading` or `trailing`), and `valueColor`, `format`, `precision` and `precisionFromPV` for its value text. Its `showValue` defaults to false, as viewers have always drawn it: only a stated true writes the value.
- `macro-chooser` 1.0.0 is defined: it chooses the value of one of the screen's macros from `choices`, an enum channel `pv` or typed text (`entry`), named by `macroName` or `nameChannel`, and reloads with `reloadOnChange`; `addsMissingMacro`, `valueChannel` and `indexChannel` complete caQtDM's caMacroControl.

### Indicators

- `pv-led` 1.1.0 takes `bit`, as `pv-button`. The Phoebus converter already writes it and viewers already read it. It is 1.2.0 with colour roles and macro numbers.
- `pv-byte-led`:
  - 1.1.0 takes `labels`, one per bit from the bit at `shift`; `square`; `bigEndian`, already read by viewers, to draw the highest bit first; and `foregroundColor`, `fontSize`, `fontWeight` and `fontStyle` for the labels. The README says where a label sits on a square or round LED, in a row or a column.
  - 1.2.0 takes `labelsChannel` (a `pv-channel`): the bits are named by that enum channel's state labels by absolute bit, the bit at `shift + i` taking label `shift + i`; `labels` win where both are set.
  - 1.3.0 takes `cellStyle` (`glow`, the default, `outlined` or `sunken`) and `labelAlignment`.
- `pv-multi-state-led` 1.0.0 is defined, with every key the converters write and viewers read. It needs no `pv`, and takes `gradient`. 1.1.0 takes `gradientStyle` (`radial`, the default, or `linear`).
- `pv-meter`:
  - 1.1.0 takes `foregroundColor`, `backgroundColor`, `needleColor`, `knobColor`, `fontSize`, `fontWeight` and `fontStyle`. The Phoebus and EDM converters already write them and viewers already read them.
  - 1.2.0 takes `sweepAngle`, `scaleVisible` (labelled ticks, or none; absent keeps the unlabelled ticks), `faceColor` and `valueColor`; `alarmSensitive` (the face in the alarm severity colour); `zones`, `zoneLimitsFrom`, `zoneLimits`, `normalZoneColor`, `warningZoneColor` and `alarmZoneColor` for its scale; and `format`, `precision`, `precisionFromPV`, `formatTemplate` and `exponentForm` for its value text. The fields it shares with `pv-tank` keep their shape and meaning there.
  - 1.3.0 takes `scaleDivisions` and `scaleMinorDivisions`, `reference` and `showReferenceMarker`, `faceFill` (`sweep` or `circle`), `scalePlacement` (`inside` or `outside`) and `gaugeFormat`, caQtDM's gauge template, printed as caQtDM's reference build prints it, an integer conversion truncating toward zero; `formatTemplate` keeps its meaning.
  - 1.4.0 takes `limitsFromPV` (the channel's display limits, with `min` and `max` as the fallback, as on `pv-tank`).
- `pv-tank`:
  - 1.0.0 is defined, with the props the Phoebus and caQtDM converters already write and viewers already read: `pv`, `minValue`, `maxValue`, `limitsFromPV`, `orientation`, `logScale`, `fillColor`, `emptyColor`, `scaleVisible`, `oppositeScaleVisible`, `foregroundColor`, `backgroundColor`, `fontSize`, `fontWeight`, `fontStyle` and `alarmBorder`.
  - It also takes `fillReversed`, `fillMode` and `reference` (where the fill starts, or a marker at the value); `zones`, `zoneLimitsFrom`, `zoneLimits`, `normalZoneColor`, `warningZoneColor` and `alarmZoneColor` (alarm zones from the channel's or stated limits); `alarmSensitive` (the fill in the alarm severity colour); and `format`, `precision`, `precisionFromPV`, `formatTemplate` and `exponentForm` for its scale labels and value text.
  - 1.1.0 takes `scaleDivisions`, `scaleMinorDivisions`, `showReferenceMarker` and `gaugeFormat`, as `pv-meter`; `barOutlineColor`, `showValue` (the value written on the bar) and `peakDecayTime` (a falling peak line).
- `analog-clock` 1.0.0 is defined: a 12-hour clock face, as caQtDM's caClock, showing the browser clock (`timeSource` `local`, redrawn every 200 ms with `fastUpdate`) or the time each update of `pv` arrives (`receive`), drawn in `baseColor` and `scaleColor`; with `alarmSensitive` it is green at start and follows the severity of `pv` only in `receive` mode. It is 1.1.0 with colour roles and macro numbers.

### Plots

- `strip-chart`:
  - 1.0.0 is defined, with the props the Phoebus and caQtDM converters already write and viewers already read: `title`, `timeRange`, `traces`, `yAxes`, `showLegend`, `showGrid`, `foregroundColor` and `backgroundColor`. It also takes `surroundColor`, the band around the plot area, behind the axes and title; `backgroundColor` is the plot area.
  - 1.1.0 takes `timeAxis` (`clock`, `clockFixed` or `elapsed`), `elapsedUnit` and `xTicks` for its time axis, `gridColor`, `xTitle`, `showXAxis`, the trace type `fill`, and `minSource` and `maxSource` (`channel` or `stated`) on each axis, per end, applied only on an axis that carries one of them.
- `xy-plot`:
  - 1.0.0 is defined, with every key the converters write and viewers read. Its curves and axes are open, so a PyDM curve passes through with its own keys, and no curve needs a channel; `symbol` is any string or `null`.
  - It also takes caQtDM's caCartesianPlot looks, axes and acquisition: `backgroundColor`, `foregroundColor`, `surroundColor` and `gridColor`; `curves[].traceType` `sticks`, `horizontalSticks`, `step` and `fill` beside `line` and `none`, and any `curves[].symbol`; `xAxis.timeScale` and `xAxis.ticks`; `rangeFromChannel`, `minChannel` and `maxChannel` on its axes; `triggerChannel`, `eraseChannel`, `eraseMode`, `count`, `countChannel` and `plotMode`; and `alignGroup`.
  - 1.1.0 takes `yElementChannels` and `xElementChannels` on a curve: the viewer composes the curve's `y_channel` or `x_channel` array from member channels, as a `waveform-table`'s `elementChannels`, so a plot draws the array of caQtDM's vector caCalc. While a member is lost the plot shows the disconnected cue, and it writes nothing to the composed channel.
- `waterfall-plot` 1.0.0 is defined: it draws each array of its channel `pv` as a row of coloured cells, as caQtDM's caWaterfallPlot: `rows`, `count`, `countChannel`, `updateMode`, `periodMs`, the colour props of `live-image`, `intensityMin`, `intensityMax`, `intensityFromPV`, `title`, `xTitle`, `yTitle`, `showGrid`, `showXAxis` and `showYAxis`. It is 1.1.0 with colour roles and macro numbers.

### Tables, images and shapes

- `pv-table` 1.0.0 is defined: a read-only table of `channels`, one row each with its name, value and units, as caQtDM's caTable; `names` gives the name-column text, `precision` and `precisionFromPV` the precision of doubles, `alarmSensitive` colours the value and units cells by severity or, with `minValue` and `maxValue`, by User limits, a lost row shows `NC`, and `columnWidths` sets the column widths. It is 1.1.0 with colour roles and macro numbers.
- `waveform-table`:
  - 1.0.0 is defined: it shows the elements of its array channel `pv` in a grid of cells, as caQtDM's caWaveTable: `rows`, `columns`, `rowLabels`, `columnLabels`, `alignment`, `columnWidth`, `format` (with `hex`, `octal` and `string`), `precision`, `precisionFromPV` and `alarmSensitive`. It is read-only unless `editable` is true, and then a committed cell or a paste writes the whole array, except with `format` `string`, which takes no edits.
  - 1.1.0 takes `elementChannels`, an array the viewer composes from member channels as caQtDM's vector caCalc does.
- `live-image` 1.0.0 is defined: it draws the frame its array channel `pv` carries, as caQtDM's caCamera, from `widthChannel`, `heightChannel`, `encoding` and `packing`, coloured by `colorMap`, `customColors`, `discreteCustomColors` and `levels` (`minLevel`, `maxLevel`, `minLevelChannel`, `maxLevelChannel`), with `fit`, `simpleView` and regions of interest read (`roiReadChannels`, `roiReadType`, `roiReadMarker`) and written by a drag (`roiWriteChannels`, `roiWriteType`, `roiWriteMarker`). With `rowChannel` and `newScanChannel` it builds the image a row at a time, as caQtDM's caScan2D. It is 1.1.0 with colour roles and macro numbers.
- `image-view`:
  - 1.1.0 takes `frameChannel` (a `pv-channel` whose value, rounded, picks the frame of a multi-frame image; when the channel is lost, the box is cleared to white) and `framePeriodMs` (the frames cycle at that period; 0 shows the first frame), and its `supportsPv` is true.
  - 1.2.0 takes `stretchMode` (`none`, `fit`, `fill` or `stretch`), which converters already wrote and viewers already read, with colour roles and macro numbers.
- `image-view`, `rectangle`, `ellipse`, `polygon` and `line` 1.1.0 take `contentRotation`, degrees clockwise that turn the drawing inside its unchanged box. The four shapes are 1.2.0 with colour roles and macro numbers.
- `opacity` on `arc` 1.1.0, `rectangle`, `ellipse`, `polygon` and `line` 1.2.0 takes any number, no longer only 0 to 100: a viewer clamps it. `arc` 1.1.0 also takes colour roles and macro numbers.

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
