# Diagram Scene Protocol

Format version 0.1. Every document and edit in this version carries `"schemaVersion": "0.1"`.

The Diagram Scene Protocol (DSP) is a JSON format for diagrams that programs keep and edit over time. A scene document describes one diagram: its elements, their styles and constraints, and where its nodes are. An operation envelope describes one edit: a list of typed operations, applied to a named version of a document.

Two JSON Schemas, both draft 2020-12, define the shape of these documents:

| File | `$id` | Defines |
|---|---|---|
| `schemas/scene.schema.json` | `https://zindex.ai/schemas/scene.schema.json` | Scene documents |
| `schemas/ops.schema.json` | `https://zindex.ai/schemas/ops.schema.json` | Operation envelopes |

The schemas are the machine-readable contract. This text says what the fields mean and states the rules a schema can't express. Where this text and a schema disagree about a document's shape, the schema is right, and the disagreement is a bug in this text.

## 1. Scope

This spec defines:

- the scene document: its fields, the diagram families and the element kinds;
- element IDs, and how documents and edits refer to elements;
- the operation envelope and every operation;
- versions: base versions, conflicts, retries with `requestId`, and edits that change nothing;
- constraints;
- what stored positions and sizes mean;
- extensions;
- the diagnostic format the schemas carry, and the rules a valid document follows beyond its shape.

It doesn't define how to place nodes, route edges, place labels or draw a diagram. Those algorithms belong to each implementation, and two implementations can draw the same document differently. It doesn't define an API either: how documents are stored, sent, listed and rendered is up to the implementation.

## 2. Conventions

The words MUST and MUST NOT are used as described in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) and [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174) when they appear in capitals. This spec uses them only for rules that the schemas enforce or that the reference engine enforces. Text without them describes what fields mean, or what the reference engine does.

The reference engine is Zindex's implementation of DSP, and the reference service is the hosted API around it (section 14). Where this spec describes their behavior, the sentence names them. Another implementation can behave differently in those places and still read and write the same documents.

Paths such as `/elements/0/layout` are JSON Pointers into a document. "Absent" means the property isn't in the object.

## 3. Scene documents

### 3.1 Top-level fields

| Field | Required | Meaning |
|---|---|---|
| `schemaVersion` | Yes | The string `"0.1"`. |
| `scene` | Yes | The diagram's ID, title, brief, language and canvas (3.2). |
| `elements` | Yes | The diagram's elements, in order (section 5). |
| `diagramFamily` | No | The kind of diagram (3.3). |
| `layoutStrategy` | No | How to place nodes that have no position (3.4). |
| `palette` | No | Colors for elements without their own (3.5). |
| `theme` | No | The look the document is drawn in: `clean` (the default), `dark`, `blueprint` or `sketch` (3.5). |
| `styles` | No | Named styles (3.5). |
| `assets` | No | Images that `image` elements use (3.6). |
| `constraints` | No | Spatial rules between elements (section 7). |
| `extensions` | No | Data the schemas don't define (section 8). |
| `computed` | No | Output of a layout, not input (section 13). |

Most objects in the schemas reject properties they don't list. `metadata` and `extensions` objects accept any properties, for data the schemas don't define, and `computed` accepts any value (section 13).

### 3.2 The scene object

| Field | Meaning |
|---|---|
| `id` | The diagram's ID: 1 to 256 characters from `A-Z a-z 0-9 . _ : -`. |
| `title` | A title for people. |
| `description` | A longer description. |
| `brief` | Up to 1,000 characters for the next editor: what the diagram shows, conventions to keep, decisions made. It belongs to the document, so each version has its own. |
| `lang` | The language the text is in: a BCP 47 language tag, such as `ja`, `ko`, `zh-Hans`, `zh-Hant` or `zh-HK`. When it names Chinese, Japanese or Korean, it decides the letterforms of Chinese characters; another language leaves them to the text, as without `lang`. |
| `units` | `"px"`, the only unit. |
| `canvas` | `width`, `height`, `background` (the canvas's CSS color, which doesn't choose the theme; 3.5), `grid` and `snap`. |
| `viewport` | `originX`, `originY` and `zoom` (above 0). |
| `defaults` | `fontFamily`, `fontSize`, `strokeWidth` and `router`. |
| `metadata` | `createdBy`, `createdAt` and `updatedAt` (RFC 3339 date-times), `tags` and `provenance` (any object). |
| `extensions` | An open object. |

A service that stores documents can assign `scene.id` itself. The reference service does: it gives each new diagram its own ID and ignores the one sent.

`canvas.width` and `canvas.height` are a minimum. The reference engine grows the drawing to fit its content, and on a layout that places every node it writes into `canvas` the x of the drawing's right edge and the y of its bottom edge, margins included. That leaves out the room the step list and the legend take: every layout adds it again. The part of the canvas left of or above 0, where a line or label reaches there, isn't stored either (13). When `canvas` has no size, the reference engine uses 800 by 600.

Where the size it writes differs from the size the layout was given, the reference engine keeps both in `extensions.layoutCanvas` (8). The next layout that places every node starts from the size given, on each axis where `canvas` still holds the size written, so the same version of the engine, laying out a document nobody has changed, gives the same drawing. An axis that holds another size has been set since, and the layout starts from that.

The reference engine keeps `units`, `canvas.grid`, `canvas.snap`, `viewport` and `defaults`, but doesn't use them to lay out or draw. It doesn't keep `scene.extensions`: put extension data at the document's top level or on an element.

Without `lang`, or with a `lang` other than Chinese, Japanese or Korean, the reference engine infers the language of the Chinese characters from the diagram's text, its title included:

- Any kana: Japanese.
- Otherwise, any Hangul: Korean.
- Otherwise, the list that has the most of the Chinese characters, each character counting for every list that has it, from the Unicode Han Database. The lists are the PRC's Table of General Standard Chinese Characters (Simplified Chinese), Big5 (Traditional Chinese), and the Jōyō and Jinmeiyō kanji (Japanese). A tie that takes in the PRC's list, or no listed character, is Simplified Chinese; a tie of Big5 and the Japanese lists is Traditional Chinese.
- No kana, Hangul or Chinese character: no language.

Hong Kong forms are never inferred: they need `zh-HK`.

### 3.3 Diagram families

`diagramFamily` names the kind of diagram. It decides which conventions an implementation applies: the family's node and edge types, its validation warnings, and how the reference engine lays the diagram out and draws it.

| Family | Node types | Edge types |
|---|---|---|
| `architecture` | The generic types (5.2) | `default` |
| `flowchart` | The generic types (5.2) | `default` |
| `workflow` | `workflow.*` | `workflow.sequenceFlow`, `workflow.messageFlow` |
| `entityRelationship` | `er.*` | `er.relationship`, `er.identifying` |
| `sequence` | `sequence.*` | `sequence.message`, `sequence.reply`, `sequence.create`, `sequence.async`, `sequence.destroy` |
| `network` | `network.*` | `network.dataFlow`, `network.controlFlow` |
| `orgchart` | `org.*` | `org.directReport`, `org.dottedLine` |
| `uiflow` | `uiflow.*` | `uiflow.navigate`, `uiflow.back`, `uiflow.action` |

Workflow diagrams use `pool` and `lane` frames for swimlanes, and sequence diagrams use `fragment` frames for combined fragments and other frames for participant boxes and highlight bands (5.5). The table shows each family's own types. The schemas don't tie a type to a family: any node type, edge type and frame type is valid in any document.

`diagramFamily` is optional. Without it, the reference engine lays the diagram out and draws it as an architecture diagram, and applies no family's validation warnings. Declare it on every document that has a family.

### 3.4 Layout strategy

`layoutStrategy` guides where an implementation places the nodes that have no position (6.4). It has `direction` (`TB`, `BT`, `LR` or `RL`: top to bottom, bottom to top, left to right, right to left), `nodeSpacing` (pixels between nodes in the same rank) and `rankSpacing` (pixels between ranks). The schema accepts other keys in `layoutStrategy`, and implementations ignore them.

The reference engine chooses its placement method from `diagramFamily`, not from `layoutStrategy`. Its layered layout, used for architecture, flowchart, workflow, entity-relationship and UI flow diagrams and for diagrams without a family, reads all three fields, and a field left out takes its default: `LR` (`TB` for flowcharts) for `direction`, 30 for `nodeSpacing`, and 80 (50 for flowcharts) for `rankSpacing`. The spacings are what it aims for, not minimums: when it lays out every node it also tries tighter and wider spacings and keeps the layout that scores best, and it opens a gap wider where a label lacks room on its line. In a rank, nodes and frames stand in an order chosen to cut crossings, not always to the fewest, and an `order` constraint holds between its two nodes (7). When it lays out every node it also tries an order meant to keep edges from passing a frame that holds neither of their ends, which can cross more edges, and keeps the layout that scores best. A pool counts as such a frame; a lane, a frame inside a pool, a spanning frame, and any other frame with its own `layout` don't. In an `entityRelationship` document in `LR` or `RL`, an edge that ends at a table's row counts at that row, and the rows keep the order the document gives them. Lanes and layers keep the order they are listed in (5.5). When it places two nodes side by side in one rank and one frame, and an edge joins them, it keeps the room the edge needs. With a label, that is the label and a stretch of line at each end. Without one, it is at least 30 px, and further for two arrowheads, crow's feet or a `strokeWidth` over 2. A smaller `nodeSpacing` in the document lowers the 30 px, but not past the room the edge's ends need: 24 px for one `triangle`, 40 px for two. In a layout of every node, two in different frames keep the label's room between the frames, except in two lanes of one pool, which share a border. Nodes that already have a position keep their gap, unless a node that grows narrows it (6.5). An edge without a label gets no such room where it ends on a table's row in `LR` or `RL`, nor at a node an edit adds to an AWS or Google Cloud diagram (5.5), except in a stack of layers. Org charts (a tree, top to bottom), network diagrams (placed by forces) and sequence diagrams (placed from their messages) don't read `layoutStrategy`. The document's `extensions.layoutHints.primaryDirection` turns an org chart's tree, and wins over `direction` in the layered layout (section 8).

In an org chart whose tree runs top to bottom or bottom to top, the reference engine stands a wide team's reports that have no reports of their own in two columns on a spine, called a block. When the row of a manager's reports would run wider than 1,200 px (the widths of the reports' subtrees plus 30 px between them; a row of exactly 1,200 px stays a row), it gives those reports to the block, if there are at least three. Reports that have reports stay in the row. The block stands where the first of those reports stood. Its cards fill it row by row in the order their nodes are written: the first on the left, the second on the right, the left column right-aligned to the spine and the right column left-aligned, each 24 px off it, the rows 20 px apart and the two cards of a row level on the manager's side (in a tree that runs bottom to top the rows climb away from the manager). The manager's line runs down the spine, which is the manager's own center line when the block holds all its reports, and enters each card by the face that looks at the spine, only where that run keeps clear of nodes, frame borders and frame titles. A block, or a subtree with a block anywhere under it, stands 60 px from the subtree beside it, where two subtrees with no block stand 30 px apart; the 1,200 px test still counts 30 px between them. A tree that runs left to right or right to left stacks nothing. A frame that holds nothing (6.4), with an `org.directReport` edge from a manager, counts as a report with none of its own and comes after the nodes.

The engine reads a block from the boxes alone, so a document laid out again keeps every placed card, and its lines follow from where the cards stand: reports an author placed in the block's shape get the spine's lines too. A report added under a block takes the right slot of its last row when only its left slot is filled, else the left slot of a new row, and a row an edit makes wide isn't stacked until a layout of every node (6.4).

### 3.5 Styles and the palette

An element's `style` is either the name of an entry in the document's `styles`, or an inline style object. A style object can have:

| Property | Value |
|---|---|
| `fill`, `stroke`, `textColor`, `labelBackground`, `accentColor` | CSS colors |
| `strokeWidth`, `cornerRadius`, `fontSize` | Numbers, 0 or more |
| `fontFamily` | `sans` or `mono` |
| `fontWeight` | 100 to 900 in steps of 100, or `normal`, `bold`, `lighter`, `bolder` |
| `dash` | A dash pattern: numbers, 0 or more, such as `[6, 4]` |
| `opacity` | 0 to 1 |
| `color` | Another name for `textColor` |
| `forceLabel` | Edges only (5.3) |
| `multiple` | `true` or `false`: several instances of one thing (below) |
| `legend` | A label for what the style means, listed in the drawing's legend (below): a string with at least one character other than whitespace |

`accentColor` colors:

- the header and PK badges of an `er.entity` or `er.weakEntity` with columns;
- the stripe of an `org.person` or `org.role`;
- the title bar of a `uiflow.screen` or `uiflow.modal`;
- the border and title of a frame, where `stroke` and `textColor` override it and it doesn't change the frame's own fill.

A pool, a fragment, an `aws.*` group, a frame with an `aws:*` icon and no preset, and a `gcp.*` group other than a zone keep their own title color, and their borders take the accent. A Google Cloud zone's strips ignore it. The reference engine's `dark` and `sketch` themes draw a `generic` or `layer` frame as a tier when its `accentColor` names blue, violet, jade or cyan and its style sets no `fill` (https://zindex.ai/docs/reference/rendering/#tints names the hues). A tier is a panel in that tint, titled in the tint, with no border, and the nodes in it take the tint. Any other accent draws the border and title there too. It changes nothing on any other element. The reference engine returns the warning `ACCENT_COLOR_NOT_DRAWN` when it checks or stores a document that sets it on one, or on a Google Cloud zone. To fix it, remove it from a zone, color a node with `fill` and `stroke`, a line with `stroke`, or text with `textColor`.

`multiple: true` says a node stands for several instances of one thing. The reference engine draws it only on a Google Cloud product card, its drawing of a node with a `gcp:` icon. A node that is an `externalSystem`, or has a `workflow.*`, `sequence.*`, `er.*`, `org.*` or `uiflow.*` node type, draws no card.

On a card it draws one gray (`#BDC1C6`) copy of the card behind it, 4 px to the right and 4 px down. The node's box holds both, so it is 4 px wider and 4 px taller. It draws no count, and every other node ignores `multiple`.

`legend` names what a style means. Labels match after trimming whitespace at either end, so styles that share a label share an entry. The reference service stores the label trimmed.

When a drawn node, frame, text element or edge uses a style with a label, the reference engine draws a legend below the drawing, at its left. It grows the canvas to hold it, and nothing drawn moves. The legend lists each label once, in the order elements first use it. Images, guides and groups add no entry, and a document without labels draws no legend.

Each label's entry shows:

- "Aa" in the style's text color and weight, when the style of the first element under the label sets none of `fill`, `stroke`, `strokeWidth` or `dash`, or when only text elements use the label;
- otherwise a box in the style of the first node under the label (the first frame when no node uses it), and a line in the style of the first edge, each when there is one.

Checking or storing the document returns the warning `LEGEND_STYLES_DIFFER` for a label whose entry doesn't show one of its elements: one that differs from its sample in a field the sample draws, or one the entry has no sample for. A colored diff draws the later version's legend of labeled styles, faded as unchanged elements are.

The reference engine draws text in Inter for `fontFamily` `sans`, the default, and in a monospace font for `mono`. It draws any other `fontFamily` as `sans`, and checking or storing the document returns the warning `FONT_FAMILY_UNKNOWN`; the schema accepts any string. A fallback font draws each character the font lacks: Latin, Cyrillic, Greek, Armenian and Georgian letters, Chinese, Japanese and Korean, digits, punctuation and most signs. Emoji are drawn in their own colors. In `sans`, `->` is drawn as an arrow. Any other character, such as a letter of another script, is drawn as an empty box, and checking or storing the document returns the warning `CHARACTER_NOT_DRAWN`. A character no SVG can hold (a control character below U+0020 other than a tab, line feed or carriage return, or U+FFFE or U+FFFF) is left out of the drawing: the text is measured and drawn without it, and the stored document keeps it.

`styles` maps names (the characters an element ID allows) to style objects. A style name that an element uses MUST be in `styles`.

`palette` sets colors for elements that don't set their own: `background`, `foreground` (the text of nodes and frames), `nodeFill`, `nodeStroke`, `edgeStroke`, `accentPrimary` (the `accentColor` of nodes that set none), `accentSecondary` (no effect: nothing draws a second accent yet), `mutedForeground` (no effect on an edge's label), `containerFill` and `containerStroke` (frames and groups). In the reference engine an element's style wins over the palette, and the palette wins over the theme's own colors, except a tinted panel's tint in `dark` and `sketch` and the emphasis color. The schema accepts other keys in `palette`, and implementations ignore them.

`theme` names the look the document is drawn in: `clean`, `dark`, `blueprint` or `sketch` (hand-drawn, in `dark`'s colors). Leaving it out means `clean`. A theme never changes the layout or a text size. The canvas is `palette.background`, else `scene.canvas.background`, else the theme's own, and neither color chooses the theme. In the reference engine:

- Every drawing of a document uses its theme: its stored image, a preview and a diff.
- Under `dark`, `blueprint` and `sketch`, a design made for a light canvas is adapted to read on the theme's canvas, keeping each hue. Any other design is drawn as written, except a frame or group, other than an `aws.*` or `gcp.*` preset, whose fill the theme's text reads on below 4.5:1 (https://zindex.ai/docs/reference/rendering/#adaptive-colors).
- Under `clean`, a design made for a dark canvas gets the warning `DARK_DESIGN_ON_LIGHT_THEME`. To fix it, set `theme` to `dark`, or use light colors.

### 3.6 Assets

`assets` maps asset IDs to image entries: `kind` (`"image"`), `mimeType`, `uri`, and optional `integrity` and `metadata`. An `image` element names its asset with `assetRef`, and that asset MUST be in `assets`.

The reference engine warns about an asset whose `uri` is an `http` or `https` URL, and doesn't fetch it. Give images as `data:` URIs.

## 4. Element IDs

Every element has an `id`: 1 to 256 characters from `A-Z a-z 0-9 . _ : -`, compared exactly, case included. Element IDs MUST be unique within a document, across all element kinds.

The author chooses each ID, and it stays with its element. Edges, groups, frames, relative layouts, constraints and operations all refer to elements by ID, and versions are compared element by element by ID. The reference engine never assigns, changes or reuses an element ID by itself: an element keeps its ID in every version until an operation deletes it. After a delete, a later operation can create a new element with the same ID.

Constraint IDs (section 7) use the same characters. They are optional, and a constraint ID MUST be unique among the document's constraints.

## 5. Elements

`elements` is an array. Each element has a `kind`: `node`, `edge`, `group`, `frame`, `text`, `image` or `guide`.

### 5.1 Fields every element has

| Field | Meaning |
|---|---|
| `id` | The element's ID (section 4). Required. |
| `kind` | The element kind. Required. |
| `name` | A name for people and programs. The reference engine doesn't draw it. |
| `zIndex` | An integer paint order: higher draws on top. |
| `locked`, `visible` | Booleans. |
| `style` | A style name or an inline style object (3.5). |
| `metadata` | Any object, for provenance and annotations. |
| `extensions` | An open object (section 8). |
| `x`, `y`, `width`, `height` | Shorthand for an absolute layout (6.2). |

When `zIndex` is absent, the reference engine assigns one by kind, counting up in array order within each kind: frames from 0, groups from 100, edges from 200, nodes from 300, text from 400, images from 500 and guides from 600. So frames draw behind edges, and edges behind nodes. In a sequence diagram, the reference engine draws messages over participants and activation bars whatever their `zIndex`; `zIndex` still orders notes and every other element.

`visible: false` hides an element. The reference engine still lays it out, so it keeps its space, but doesn't draw it, or any edge with an end at it. A hidden frame hides only its box and title, and a hidden group only its SVG `<title>` (5.4), not their members.

The reference engine places, moves, edits and draws an element the same whatever its `locked`, so a node with `locked: true` still changes under operations and `autoLayout`. On a node, the reference service also records who chose the position. It sets `true` when an operation gives the node an absolute layout anywhere but `x` 0, `y` 0, or a created document gives it a placed absolute layout. It sets `false` when a layout at `x` 0, `y` 0, `autoLayout`, an added `order` or `align` constraint or a new layout setting leaves the placing to the engine. A node the engine moves to make room keeps its value, and a document saved before this was recorded has `false` on every node whose author sent no value. A value an operation or a created document names is kept until one of those places the node again. A sequence diagram's nodes and every other kind of element keep the value as written, with no effect.

### 5.2 Nodes

A node is a shape with a label. Required fields: `id`, `kind` and `nodeType`.

| Field | Meaning |
|---|---|
| `nodeType` | What the node is (below). |
| `shape` | `rect`, `roundedRect`, `ellipse`, `diamond`, `cylinder`, `bucket`, `pill`, `hexagon`, `parallelogram`, `cloud`, `box3d`, `textBox`, `iconBox`, `document` (a box with a wavy bottom) or `subroutine` (a predefined process: a box with a line inside each side). Every shape is valid in every family. |
| `label` | The text. `\n` starts a new line, and a `<br>` is saved as one (11). |
| `description` | Optional. What the node does, drawn under its label (below). |
| `technology` | Optional. What the node is built with, such as `Go`, drawn between its label and its description (below). |
| `layout` | Position and size (section 6). |
| `icon` | A `family:id` key, such as `lucide:database`, or an image as a `data:` URI. An image URL stays a link in the SVG that most viewers don't load, and PNGs leave it out. |
| `textStyle` | `wrap` (`auto`, `none`, `word` or `character`), `align` (`left`, `center` or `right`) and `verticalAlign` (`top`, `middle` or `bottom`). |
| `emphasis` | Optional. `true` marks the node as part of the one path a reader should follow (5.3). `false` is the same as absent. |

A `description` and a `technology` are plain text: `\n` starts a new line, a `<br>` is saved as one, and a value that is empty or only white space isn't saved (11). The reference engine draws them in an architecture diagram or one without a family:

- The label is drawn bold, then `[technology]` smaller, a blank line and the description, in the label's color and alignment, and the node grows to hold them.
- Under an AWS icon the label stays regular, `(technology)` follows on its own line in the label's font, and the description is italic.
- On a Google Cloud card, `(technology)` goes under the label and the description under a divider.
- Other families, a node drawn as an ellipse or a cloud, and the nodes that lay out their own text (org chart cards, UI flow screens, modals and entry and exit points, ER tables with columns, sequence nodes, BPMN events and gateways) keep the fields undrawn, and a check warns `DESCRIPTION_NOT_DRAWN`.

Generic node types: `generic`, `service`, `database`, `queue`, `actor`, `note`, `decision`, `document`, `process`, `container`, `externalSystem`, `storage`, `objectStorage`, `event` and `iconNode`.

Family node types:

- `workflow.start`, `workflow.end`, `workflow.task`, `workflow.decision`, `workflow.gateway`, `workflow.gatewayParallel`, `workflow.gatewayInclusive`, `workflow.gatewayEvent`, `workflow.subprocess`, `workflow.timer`, `workflow.error`, `workflow.intermediateTimer`, `workflow.intermediateMessage`, `workflow.intermediateError`, `workflow.intermediateThrowMessage`, `workflow.terminate`, `workflow.messageStart` and `workflow.messageEnd`;
- `er.entity`, `er.weakEntity`, `er.attribute` and `er.relationship`;
- `sequence.lifeline`, `sequence.actor`, `sequence.boundary`, `sequence.control`, `sequence.entity`, `sequence.database`, `sequence.collections`, `sequence.queue`, `sequence.activation` and `sequence.note`;
- `network.server`, `network.router`, `network.switch`, `network.firewall`, `network.cloud` and `network.client`;
- `org.person`, `org.role` and `org.department`;
- `uiflow.screen`, `uiflow.modal`, `uiflow.entry` and `uiflow.exit`.

The first eight `sequence.*` types are a sequence diagram's participants: each heads a column, and a message runs from one to another. Six of them say what a participant is, as UML's stereotypes do (`boundary`, `control`, `entity`, `database`, `collections`, `queue`). The reference engine draws each type's head and foot differently and treats them alike in every other way.

When `shape` is absent, the reference engine sets it from `nodeType` and stores it:

| Shape | Node types |
|---|---|
| `roundedRect` | `service`, `queue`, `actor`, `process`, `externalSystem`, `workflow.task`, `workflow.subprocess`, `org.person`, `org.role`, `uiflow.screen`, `uiflow.modal` |
| `cylinder` | `database`, `storage` |
| `bucket` | `objectStorage` |
| `ellipse` | `event`, `er.attribute`, `uiflow.entry`, `uiflow.exit`, and the workflow events: `workflow.start`, `workflow.end`, `workflow.timer`, `workflow.error`, `workflow.intermediate*`, `workflow.terminate`, `workflow.messageStart`, `workflow.messageEnd` |
| `diamond` | `decision`, `workflow.decision`, `workflow.gateway*`, `er.relationship` |
| `cloud` | `network.cloud` |
| `iconBox` | `iconNode` |
| `document` | `document` |
| `rect` | Every other type |

When `textStyle` or one of its fields is absent, a node's text has `wrap: "auto"`, `align: "center"` and `verticalAlign: "middle"`. `auto` keeps a label on one line while its node is at most 250 px wide, or 400 px for a diamond (the reference engine's widths), and wraps a longer one there, in lines of even length; a node whose `layout` is wider keeps the line up to its own width. `none` keeps one line however long. A text element's default is `none` (5.6). The reference engine breaks lines by the Unicode line breaking rules (UAX #14), with Korean kept whole between spaces; `character` also breaks a piece wider than the line between its characters.

The reference engine reads `wrap` on every node but those that draw their own text: UI flow screens and modals, ER tables with columns, sequence participants, activations and notes, BPMN events and gateways, UI flow entry and exit points, and Google Cloud product cards. It returns the warning `TEXT_WRAP_IGNORED` when it checks or stores a document that sets `word` or `character` on one; `auto` and `none` draw no warning.

The reference engine draws an `org.person` or `org.role` node as a card with its own text: the first line of `label` is the name, every later line that isn't empty is title text, and it draws them all. A card is at most 250 px wide, which holds 218 px of text, or 170 px beside an icon, and wraps a longer line inside it, growing taller. There `wrap` sets the width limit: `auto` lets a wider `layout` raise it, `word` takes the `layout`'s width (180 px at least), `character` also breaks a piece wider than the card, and `none` keeps every line as written, the card as wide as the longest. The engine keeps a stored card's size when it lays the document out again, and draws the card taller where its lines need more height. A card that `autoLayout` places again is sized afresh: `auto` limits it to 250 px, and `word` and `character` keep its `layout` width as the limit.

The reference engine has its own icon registry. An icon key it doesn't know is kept, and the node draws nothing in the icon's place.

#### ER tables

An `er.entity` or `er.weakEntity` node lists its columns in `extensions.columns`. Each column has a `name` (required) and can have `type`, `pk`, `fk`, `unique`, `nullable` and `comment`. `key: "PK"` and `key: "FK"` are other ways to write `pk: true` and `fk: true`; a column that is both needs `pk` and `fk`. The reference engine draws each column as a row, and stores `key` as `pk` or `fk`.

### 5.3 Edges

An edge connects two elements. Required fields: `id`, `kind`, `from` and `to`.

| Field | Meaning |
|---|---|
| `from`, `to` | The two ends (below). |
| `edgeType` | `default` when absent, or a family edge type (3.3). |
| `label` | The text. `\n` starts a new line, and a `<br>` is saved as one (11). |
| `textStyle` | Optional. `wrap` alone: `auto`, `none`, `word` or `character`. Absent is `auto`. |
| `endpoints` | `startArrow` and `endArrow`: `none`, `triangle`, `diamond`, `circle`, `bar`, `openTriangle`, `openCircle` or `cross` (an X on the line just short of the node). |
| `router` | `straight` (one line between the nodes' centers, ending on each outline), `orthogonal` (right-angle segments routed around nodes), `curved` (one bowed arc between the nodes, ending on each outline) or `polyline` (drawn as `orthogonal`). `straight` and `curved` aren't routed around nodes; one that runs through a node gets the warning `EDGE_CROSSES_NODE`. Sequence messages ignore `router`. |
| `waypoints` | Points (`x`, `y`) kept with the edge. |
| `step` | Optional. A numbered step, an integer from 1 to 99. |
| `stepText` | Optional. The edge's line in the step list. It needs `step`. A `<br>` in it is saved as `\n` (11). |
| `emphasis` | Optional. `true` marks the edge as part of the one path a reader should follow (below). `false` is the same as absent. |

The reference engine wraps an edge's label that is wider than 200 px, counting 4 px of padding on each side. Its lines are at most that wide and break where a node's label breaks (5.2). A `\n` starts a line in every mode, and in every mode but `none` each line you write wraps by itself.

`auto` and `word` keep a piece wider than the line whole. `character` also breaks it between its characters. `none` keeps each line as written, however wide. A label that fits is drawn as written. Where the engine finds no clean place for a label beside its line, it wraps the label narrower, in at most three lines (or the lines written, if more), at the widest width that has one. `none`, a sequence message's label and a label that can't break keep their lines. Where the nodes keep their positions and no width gives a label on a horizontal or vertical straight line a clean place, the reference engine stands it beside the two nodes the line joins, level with the line, and draws a thin dashed line from it to its line. It moves a node for a label only when an edit asks for the room (6.4), and a label whose text lies over a node gets the warning `EDGE_LABEL_OVER_NODE`. The 200 px isn't a field, and an edge's `textStyle` takes no `align` or `verticalAlign`: a label is centered on its line.

In a Google Cloud diagram the reference engine arranges, a label also wraps where its place would break the label floor (5.5).

A label is plain text in every diagram, in one size and color, whatever it holds: a slash or a bracket, as in `submit [valid] / save` or `Yes / No`, is part of its words.

An end has an `elementId` (required) and can have:

- `anchor`, where the end meets its node: a `side` (`top`, `right`, `bottom` or `left`), and optionally an `offset` along that side from 0 to 1, from its top (left and right sides) or its left (top and bottom sides). An `offset` is a fraction of the side as drawn (6.5).
- `column`, the name of a column of that entity (ER tables only).
- `cardinality`: `one`, `many`, `zero-or-one`, `zero-or-many` or `one-or-many`.

`elementId` MUST name an element in the document. An edge connects nodes, frames or groups. The reference engine draws no edge with an end at a group, which has no box, and warns about none. An end at a text, image, guide or edge element is valid, and the reference engine warns about it: it draws the line to a text's or an image's box, and no edge with an end at a guide or an edge. An edge from an element to itself is valid too, and the reference engine warns about it, except in a sequence or entity-relationship diagram (a self-message, a table's self-reference), where it draws the loop on purpose.

When an arrowhead is absent, it comes from `edgeType`: `workflow.messageFlow` has `openCircle` at the start and `openTriangle` at the end; `sequence.async` and `sequence.reply` have none at the start and `openTriangle` at the end; `er.relationship`, `er.identifying` and `org.directReport` have none at either end; every other type has none at the start and `triangle` at the end. In a document with a frame whose `containerType` is an `aws.*` or `gcp.*` one, or a node whose `icon` is an `aws:` or `gcp:` key, an edge whose `edgeType` is absent, `default`, a `network.*` type or `org.dottedLine` has `openTriangle`, the open arrow AWS and Google Cloud draw, at the end instead; `workflow.sequenceFlow`, `sequence.message`, `sequence.create`, `sequence.destroy` and the `uiflow.*` types keep `triangle`. The reference engine stores only arrowheads that differ from these, and works the rest out from `edgeType` and the document each time it draws the edge, so changing an edge's `edgeType`, or adding or removing a document's AWS or Google Cloud groups and icons, changes the arrowheads that weren't set. An arrowhead equal to its type's (or the document's) is treated as absent.

The reference engine routes every edge itself. It draws `polyline` like `orthogonal` and keeps `waypoints` without drawing through them. An `anchor` places its end: with a `side` alone the end meets that side and the engine picks the place on it (where the two sides face each other and their faces overlap it lines the ends up so the line is straight, it spreads ends that share the side, far enough for both arrowheads where the side has room, the outer ones as near as about 8 px to a corner, and it slides a straight line past the title of a frame it enters, and in `architecture` and `workflow` documents out of the way of an edge that would cross it), and with an `offset` it meets that place, a fraction of the side as drawn (6.5), at least 8 px from a corner, and past a rounded one's arc where the side has room, and the engine doesn't move it to line it up with another end. A BPMN sequence flow or UI flow transition into a node enters at the target's center, or beside it where another end shares the side, so a side alone fixes only the face, and its line is straight only where the ends are less than 16 px off center. The engine keeps other edges off an anchored end where the side holds all its ends 12 px apart (13.6 px in a Google Cloud diagram). Three cases are exceptions: edges meet at a diamond's vertex, an org chart's direct reports leave their manager at one point, and in a `flowchart`, `workflow`, `uiflow` or `orgchart` document an anchored exit can start where other exits fork. The edge's other end can share a trunk. On a shorter side, in an `architecture`, `entityRelationship` or `network` document or one without a family, neighboring ends drawn alike can share a place, with a dot where their lines join. An exit and an entry never share one. A straight line that leaves anchored ends too little room beside it takes a step. The engine doesn't move nodes for an anchor. It ignores, with the warning `EDGE_ANCHOR_IGNORED`, an anchor on a sequence message, on a self-loop, or on an end that names a `column`.

An edge with an end at a frame ends on the frame's border. Where an orthogonal one would end there on top of an edge between other elements, the reference engine draws the two side by side if the side has room. One node's edge to a frame and its edge to something inside that frame are drawn as two lines too, whichever way they point. They can still share a line at a decision's or gateway's vertex, on a side of the node too short for all its ends, or where the frame's edge is `straight` or has an end placed by an `offset`.

Where it can, the reference engine parts two edges whose join would show a connection the document doesn't have. Take edges from `a` to `t` and `u` that share their start, and one from `b` to `t`, with none from `b` to `u`: if `b`'s line joined the one from `a` to `t`, `b` would seem to lead to `u`. The engine starts or ends one of the two elsewhere, on another side of its node or at another place on the same side, if a way there is clear and adds at most one crossing. Otherwise the two join. An end keeps its side where an `anchor`, a table's row or the family's arrangement sets it, and a `straight` or `curved` edge isn't rerouted. Lines still join at a decision's vertex, on a table's row, and where edges into one node have one label, drawn once for them all.

A `step` MUST be an integer from 1 to 99, and an edge with `stepText` MUST have a `step`. Numbers may repeat. The reference engine draws a numbered badge for each step beside the start of its edge's line, one for the edges with that step and one source, in every family. It lists the steps whose edges have `stepText` beside the drawing, in number order, each edge's text under its step's badge in document order. It draws the numbers as given: it doesn't number edges or check their order, apart from `autonumber` (below). It draws no badge for a hidden edge or one with a hidden end. Badges and the list are worked out each time the document is drawn, and none of them is stored.

In a `sequence` document the badge is centered on the start of the message's arrow, or on the axis of the activation bar the arrow leaves, and the document's `extensions.autonumber` (8) numbers the messages that have no `step`.

Only nodes and edges have `emphasis`; the schema refuses it on any other element. The reference engine draws an emphasized edge's line, arrowheads and label, and an emphasized node's border, in its theme's emphasis color, an amber, in every theme. An emphasized edge also marks the node at each of its ends; an end that isn't a node isn't marked. An element's own `stroke` and `strokeWidth` win over it. A colored diff draws none.

Emphasis moves and resizes no node, except in the Google Cloud case below, and marking a node changes no route. The reference engine joins no emphasized edge with unmarked edges on one trunk or shared port where it can part them, so marking an edge can change its route and theirs. In a Google Cloud diagram, marking some but not all of a global load balancer's lines into two Regions widens the gap between the Regions. The nodes past the gap move, as they do for an edit that needs room (6.4).

#### ER edges

On an edge with an end at an ER table, the reference engine works out more for each such end, every time it lays the document out, and stores none of it:

- An end with `column` meets that column's row. A `column` that names no column of the entity is a warning, and the end meets the entity's side instead.
- An edge between a column's row and a frame beside the entity runs straight across from the row, where the frame's side reaches that far.
- An edge whose `label` is exactly the name of a column of either end's entity anchors that end at the column. The label isn't drawn then, unless the edge's style has `forceLabel: true`.
- An end with no column meets the entity's only primary-key column, when it has exactly one.
- An end without `cardinality` that names a column (with `column`, or a label naming it) gets one from the column. An end that names no column gets the cardinality of its entity's only primary-key column when the other end names a foreign-key column; any other end gets none and draws no marker.
- A foreign-key column gives `zero-or-one` when it is unique and nullable, `one` when it is unique, `zero-or-many` when it is nullable, and `many` otherwise. A column is unique when it has `unique: true` or is its entity's only primary-key column. A primary-key column that isn't a foreign key gives `one` when it is the only one, and `many` when the key has several columns.

A `cardinality` the author sets always wins.

### 5.4 Groups

A group gathers elements. Required fields: `id`, `kind` and `children`, an array of element IDs. A group can also have a `title` and a `layout` with `padding`, `titleBar` and `autoResize`.

Each ID in `children` MUST name an element in the document. An element MUST NOT be in more than one group. A group MUST NOT contain itself, directly or through other groups and frames, and a guide MUST NOT be a child of a group.

The reference engine draws nothing for a group (no box, border or title) and doesn't use a group's `layout`. In an SVG, a group's `title` is written as the group's `<title>` element, which isn't drawn. For a visible box with a title, use a frame (5.5). Moving a group moves its members (10.5).

### 5.5 Frames

A frame is a container drawn with a title. Required fields: `id`, `kind`, and `children` or `spans`.

| Field | Meaning |
|---|---|
| `children` | IDs of the elements inside the frame. MAY be empty: the frame holds nothing (6.4). |
| `spans` | IDs of the nodes and frames a spanning frame is drawn around (below), at least one. |
| `title` | The text drawn on the frame. A `\n` starts a new line, and a `<br>` is saved as one (11), except in a `fragment` frame's title, which is drawn on one row (8). |
| `layout` | Optional. With one, the frame keeps that box, unless a member that grew or was pushed would cross its border (6.6). Without one, it fits around its members. |
| `containerType` | `generic` when absent, or `pool`, `lane`, `subprocess`, `partition`, `package`, `boundary`, `fragment` or `layer`, or one of AWS's groups: `aws.cloud`, `aws.region`, `aws.az`, `aws.vpc`, `aws.subnet.public`, `aws.subnet.private`, `aws.securityGroup`, `aws.autoScalingGroup`, `aws.account` or `aws.corporateDataCenter`, or one of Google Cloud's: `gcp.cloud`, `gcp.project`, `gcp.region`, `gcp.vpc`, `gcp.zone`, `gcp.subnet`, `gcp.tier`, `gcp.instanceGroup` or `gcp.onPremises`. |
| `icon` | Optional. An icon in the frame's header: a `family:id` key, or an image as a `data:` URI, as on a node. |
| `laneDirection` | `vertical` or `horizontal`: how a pool's lanes stack. `vertical` stacks them top to bottom (BPMN's horizontal pool), `horizontal` side by side (a vertical pool). |

Each ID in `children` MUST name an element in the document. An element MUST NOT be in more than one frame. To nest frames, list the inner frame in the outer frame's `children`. A container MUST NOT contain itself, directly or through other containers, and a guide MUST NOT be a child of a frame.

A frame with `spans` is a spanning frame: it is drawn around the elements it names, outside the containment tree, as AWS draws an Auto Scaling group across Availability Zones and Google a VPC network across Regions. A spanning frame's `spans` MUST list at least one element. Each ID in `spans` MUST name an element in the document, and that element MUST be a node or a frame that isn't a spanning frame. It holds nothing: a spanning frame's `children`, if present, MUST be empty, and a spanning frame MUST NOT be in any group's or frame's `children`. Spanning frames don't count toward membership: each target keeps its one frame. The reference engine ignores a spanning frame's `layout` and draws it, with no fill, around the union of its targets, in `architecture` documents and documents without a family; in other families it draws nothing and warns (`SPAN_NOT_DRAWN`). It keeps room for the frame's header around its targets, breaks the frame's border where it runs through another frame's title or icon, and warns when the box covers a node it doesn't span (`SPAN_COVERS_NODE`).

The `aws.*` container types are AWS's groups, as the AWS Architecture Icons draw them: the reference engine draws each in AWS's color and line with its corner icon, no fill, and its title in the node label's size, and a frame's `style` overrides the preset. A frame's `icon` replaces its preset's. An AWS icon is drawn in the frame's top-left corner with the title beside it; any other icon, before the title. A frame drawn the generic way is dashed unless its `style.dash` is `[]` (solid) or another pattern; a preset takes its own pattern. The reference engine warns about a preset inside a preset AWS doesn't nest it in (`AWS_GROUP_NESTING`), about a frame that holds AWS icons, has no preset and is titled with an AWS group's own name, alone or with one identifier (a letter, or a word with a digit), such as `VPC` or `Private subnet 2` (`AWS_GROUP_UNTYPED`), and about a generic frame inside a Region, VPC, Availability Zone or subnet that hides presets from the arrangement below (`AWS_FRAME_HIDES_GROUPS`). In an `architecture` document, or one without a family, it also lays `aws.cloud`, `aws.region`, `aws.vpc`, `aws.az`, `aws.subnet.public` and `aws.subnet.private` frames out as AWS's reference diagrams arrange them: a VPC's Availability Zones as columns in the order of its `children`, subnets as rows shared by every zone (public before private), a gateway the VPC holds on its border, on the side facing the gateway's neighbors outside the VPC when its lines inside stay in the zone nearest that side, or reach the row above the zones or an item beside a lone zone on that side, else on the top, a Region's other members in a column beside its VPCs, and AWS Cloud's above its Regions. Their `layout` is a minimum: they grow to hold their members. A Region holding zones or subnets directly lays them out as a VPC it doesn't draw. A `generic` frame around whole VPCs of a Region, around all of a VPC's zones (the VPC listing no zone or subnet beside it), or around subnets next to each other in one zone's rows, is read through: the presets inside keep the arrangement, and the frame is fitted around them. Any other frame between a Region and its VPC, or a VPC and its zones, is laid out as a generic frame is, with the presets inside it; one between a zone and its subnets is placed in the zone's row after its subnets, everything in it on that row. A node an edit adds takes a free place in its row or column; when there is none, the row or column grows and what lies past it moves. A spanning frame around subnets, or around what they hold, deepens the row it starts in for its header, in every zone.

In a document whose `layoutStrategy.direction` is `LR`, the reference engine lays these frames out as AWS's left-to-right reference diagrams draw them instead:

- a VPC's zones as rows, one above another;
- subnets as columns shared by every zone, public first;
- a gateway on the VPC's left border, or its right for what follows the VPC, when its lines inside reach the nearest column or an item the VPC holds directly, else on the top or bottom when they stay in the first or last zone, otherwise on the left;
- a Region's VPCs side by side, and AWS Cloud's Regions one above another;
- AWS Cloud's and a Region's other members in a column before or after what they hold, by the direction of their edges;
- on an edit, a node added to a subnet stacks in it, a zone added becomes a new row below the last, and a service added takes a free place in its column;
- room kept in every zone, between its title and its subnets, for the header of a tier or a spanning frame around them, and in the lane under the subnets' headers for one around what they hold.

A document with no `direction`, or with `TB`, `BT` or `RL`, keeps the zones as columns. So does one whose positions already stand that way, until it is laid out again.

The `gcp.*` container types are Google Cloud's groups, as Google's Architecture Center diagrams draw them. The reference engine draws each in Google's colors on every canvas, with rounded corners and no icon. A frame's `style` overrides the preset, except on a zone, whose strips ignore it. `gcp.cloud` is a blue boundary. When it has no `icon` of its own and its `title` is absent or `Google Cloud` (in any letter case or spacing), it draws Google's "Google Cloud" wordmark in its corner; otherwise it draws its title in white.

`gcp.project` is a light gray panel with its title at the top center, or at the top left where the layout moves it; `gcp.region` a gray box; `gcp.subnet` a dashed box; `gcp.tier` and `gcp.instanceGroup` white boxes; `gcp.onPremises` a beige box.

`gcp.vpc` is a spanning frame around its subnets, drawn dashed across their Regions with a bold title. `gcp.zone` is a spanning frame around the nodes in one zone of a Region, drawn as a strip under each node it spans with its title in it, colored by its order among the Region's zones; each node it spans is 30 px taller for its strip. `gcp.instanceGroup` names its kind in its other top corner: `Regional MIG` when zones put its nodes in two or more zones, `Zonal MIG` in one.

In a document with `gcp.*` frames or nodes with `gcp:` icons, and no `aws.*` frames or nodes with `aws:` icons, the reference engine draws every edge as Google's connector (5.3). The connector is `#202124` at 2 px with rounded bends, and its `openTriangle` arrowheads are Google's open chevron. An edge's `style.stroke`, `style.strokeWidth` and `style.dash` apply as on any edge. Where `#202124` reads below 3:1 on the canvas, the line outside Google's filled groups takes the edge color the document's `palette` or the reference engine's theme gives it.

Where an edge's line runs on the blue of a `gcp.cloud` frame, outside the filled frames it holds, and reads below 3:1 there, the reference engine draws that stretch darker. It keeps the hue and goes only as far as 3:1 against the blue needs. On a `gcp.cloud` whose `style` sets `fill`, the line stays as written.

The reference engine warns about:

- a preset inside a preset Google doesn't nest it in, a `gcp.vpc` written with `children` or spanning anything but subnets, or a `gcp.zone` spanning anything but nodes of one Region (`GCP_GROUP_NESTING`);
- a frame that holds `gcp:` icons, has no preset and is titled with a Google Cloud group's own name, alone or with one identifier (a letter, or a word with a digit), such as `VPC network` or `Region: us-east1` (`GCP_GROUP_UNTYPED`);
- a generic frame inside a Region or subnet that hides presets from Google's arrangement (`GCP_FRAME_HIDES_GROUPS`).

In an `architecture` document, or one without a family, the reference engine also lays `gcp.cloud`, `gcp.region` and `gcp.subnet` frames out as Google's reference diagrams arrange them, top to bottom:

- each zone is a column through every tier of its Region, in the order the document lists the Region's zones;
- a subnet's tiers and other members are rows, in the order their edges run;
- Regions stand side by side in the order their parent lists them, their matching rows level;
- a `gcp.vpc` is one band across its Regions; its margin before the first Region holds its title and a lane for each line between an item above the band and one below it, and for each line from a global item or an item outside the boundary, above the Regions, into a card past the bands' first row, and from one below the Regions into a card before the last row, unless the line has a lane through the tiers; a line between two items of one Region, or between two items outside the boundary, has none;
- a line from an item outside the boundary, or from a global item over the Regions, into a tier past another tier of its Region takes a lane through the Region where the item qualifies:
  - every line the item has goes into a tier, a card or a node of a subnet's own row past another tier, all into one Region, and none is drawn curved; a line between the item and an item outside the boundary doesn't count, and a global item takes a lane only into a tier;
  - the lane is a gap between zone columns where the Region has two or more columns with every card in a zone, else a run down the right of the tiers; the item stands over the lane where its row has room, and the line lands on the top of the tier, card or node it enters;
  - each item takes one gap, in the order the document lists its first line, and beside the tiers the lane serves one item;
  - only a top-to-bottom flow, or a bottom-to-top one for an item a top-to-bottom flow would stand below the boundary, gives a lane;
  - a line of an item that has no lane is drawn as without lanes;
- the other members of the boundary or of a Region stand in rows above or below, by their edges;
- an item outside the boundary stands above or below it, by its edges. In `LR` above becomes left and below right, `RL` is the reverse of `LR`, and `BT` swaps above and below. One an edit adds takes the side of the placed outside items it is joined to, or else the side a new layout gives it;
- a dashboard service the boundary or a project lists (a node with the `gcp:looker`, `gcp:looker-studio` or `gcp:looker-studio-pro` icon, or the alias `gcp:data-studio`) stands in the row below the Regions when two things hold:
  - the lines the Regions send it equal its lines into the Regions plus the calls from outside;
  - every card that feeds it ends its Region's flow, meaning it stands in the row below the subnets or, in a Region with no subnet, has no line to another card of the Region;
- a user whose every line with the boundary reaches such a dashboard service stands below the boundary under it;
- a project's own members stand over or under its own Regions, and its box holds them and its Regions;
- a project's title stands at its top center, or after its `icon` at the left when it has one; without an `icon`, it moves to its top left when a line between an item above it and a card under it would run down closer than 16 px to the title and the top left is clear of such lines;
- in a new layout, the boxes of sibling projects, and of a project and a Region beside it, don't overlap;
- the cards a Region with a subnet lists directly stand in one row above its subnets and one below them, each while the row runs no wider than 1,400 px, a frame it lists directly standing as one block;
- when one row of the cards a Region with a subnet lists directly would run wider than 1,400 px, they stand in rows by flow, each card one row below the lowest card with an edge into it, and a row wider than 1,400 px wraps onto a further row;
- the cards of a row by flow stand in an order chosen to cut the crossings between rows, not always to the fewest, a row that wraps being ordered whole, and cards whose lines don't decide their order standing as the Region lists them;
- in a new layout and after an `autoLayout` without `elements`, cards that stand together are drawn at one width, the widest card's, when their labels need nearly the same width:
  - those in one row of a subnet, of the boundary or of a project;
  - those a Region lists directly above its subnets, and those below them, whichever row by flow they stand in;
  - those in one frame, such as a GKE cluster;
  - those outside the boundary, on one side;
- a card in a zone column, whose width the zone column sets, and a stacked card (`style.multiple`), which keeps the width its copy needs, are left out of the one width;
- an edge label keeps a floor where the drawing leaves room: 10 px from every other line and from every card but its edge's ends, at least twice as near its own line as any other, and out of a frame's title row.

Their `layout` is a minimum. A project, or a `generic` frame around whole Regions, is read through for its Regions, and its box is fitted around them and the members it lists itself. Any other frame between the presets is laid out as a generic frame is, with the presets inside it. A generic frame around cards, such as a GKE cluster or a service perimeter, keeps a lane beside or under its cards for a line from one of its cards to a card outside it when another card of the frame is in the line's way, in a top-to-bottom diagram, and the lane over its cards for a second such line that would cross the first in one lane, which runs 16 px under the frame's title. A line that ends on such a frame, from an item above it, lands on the frame's top 16 px clear of its title where it can drop straight under the item and the item has no other line down. The lane opens in a new layout and after an `autoLayout` without `elements`; a saved frame keeps its box and its cards. A node an edit adds takes its place in its row or zone column, and what lies past the growth moves. A line an edit adds between an item above a `gcp.vpc` band and one below it, not between two items of one Region or between two items outside the boundary, grows the band and the frames around it on the side of its first Region. No node moves. A Region with no subnet widens on its title's side when the lines into a card from a global item above the Regions leave the card's top no place clear of the title; what lies past the growth moves.

In the reference engine, lanes run along the flow and stack across it, in the order the pool's `children` list them, and every node a lane lists is placed inside it. A pool's `laneDirection` sets the flow: left to right for `vertical`, top to bottom for `horizontal`, winning over the document's direction when the two disagree. Without `laneDirection`, lanes stack across the document's direction. A pool's or lane's `layout` is a minimum: they grow to hold their members. A `fragment` frame is a sequence diagram's combined fragment: its `extensions.operator` (such as `alt`, `loop` or `opt`) is drawn in its corner, and `ref` is drawn when it is absent. Its `children` are the messages and notes it holds, and the fragments nested in it. In a sequence diagram the reference engine lays a fragment out with its rows, from its first message or note to its last, and ignores its `layout`. Each operand after the first starts at a message or note in the fragment, after its first row (`extensions.operands`, 8), and is drawn as a dashed line above that row with its guard under it, for every operator.

A `layer` frame is one row of a stack. In an `architecture` document, or one without a family, the reference engine stacks the `layer` frames one frame lists, or at the root those no frame lists, as rows in the order listed, top to bottom (columns left to right with `layoutStrategy.direction` `LR`, `RL` for right to left, `BT` for bottom to top), draws each with a solid border unless its `style` sets a dash (in its `dark` and `sketch` themes, as a filled panel), and arranges them as follows:

- each card a layer lists, and each card in a frame the layer lists, stands in the layer's row, whatever its lines say; a frame the layer lists stays whole in its row, laid out by its own lines;
- the cards of a layer stand in an order chosen to cut the crossings between layers, not always to the fewest; a layer whose row would run wider than 1,400 px wraps into rows of near-equal count;
- the layers of a stack share one width, the widest's, and each gap between layers holds the lines that bend in it;
- a line between layers crosses the border of each layer between its ends at a right angle; a line between two cards of one layer with another card of its row between them runs in a lane past the row, on the side toward the next layer, and in a layout of every node the layer grows there for the line's label. A label wider than the space between other lines that cross the lane can still lie across the layer's border, and a stored stack's layer grows for a label only where the next one leaves room;
- cards that no layer holds stand before the stack in a new layout when more of their lines run into it than out, and after it otherwise.

Only the first stack of a document is arranged. A `layer` frame with a `layout` of its own keeps that box and is placed as a `generic` frame; the reference validator notes it at info level (`LAYER_HAS_LAYOUT`). A `layer` frame inside a pool, lane or fragment, inside a frame a cloud preset arranges, in a second stack, or in a document of another family is placed as a `generic` frame, with the warning `LAYER_NOT_ARRANGED`. One inside another `layer` is a sub-group of it. The layers' order is the listing's, never the lines'. A card an edit adds to a stored stack, or moves into a layer, stands in that layer's row. A layer that grows for a card an edit adds (a new row, a taller card) moves the layers after it along by the growth, and a layer that is added moves them by its depth and a gap. A card that grows wider moves the cards after it in its row over, and so does a sub-group that grows wider for a card added to it. A card in no layer that stands after the stack moves along with them, and the other stored cards keep their places among themselves. `autoLayout` with `elements` places those cards in their layers' rows; without `elements` it arranges the stack again.

In a sequence diagram the reference engine draws a frame of any other `containerType` by what its `children` hold, at any depth, and ignores its `layout`. One that holds participants (5.2) is a participant box: a bordered rectangle around their columns, from above their heads to below their feet, with its `title` centered above the heads. One that holds messages, notes, `fragment` frames or other bands is a highlight band: a filled rectangle behind those rows, from its first row to its last, with its `title` at its top-left. A band's `style.fill` is its color, and without one it takes a faint tint. A frame that holds both, or neither, isn't drawn (`FAMILY_SEQ_FRAME_MIXED`, `FAMILY_SEQ_EMPTY_FRAGMENT`). Participant boxes don't nest or overlap: of two that share a lifeline, the one that holds the other is drawn, or else the earlier in `elements` (`FAMILY_SEQ_BOX_NESTED`). Bands and fragments nest in each other.

### 5.6 Text

A text element is a block of text. Required fields: `id`, `kind`, `text` and `layout`. A `\n` in `text` starts a new line, and a `<br>` is saved as one (11). It can have a `textStyle`, as nodes do. When `textStyle` or one of its fields is absent, the text has `wrap: "none"`, `align: "left"` and `verticalAlign: "top"`.

### 5.7 Images

An image element draws an asset. Required fields: `id`, `kind`, `assetRef` and `layout`. `fit` says how the image fills its box: `contain`, `cover`, `stretch` or `original`. The reference engine draws `original` like `contain`.

### 5.8 Guides

A guide is a horizontal or vertical line across the canvas. Required fields: `id`, `kind`, `orientation` (`horizontal` or `vertical`) and `position`, the guide's y coordinate when it is horizontal and its x coordinate when it is vertical.

### 5.9 The order of elements

The order of `elements` matters in two places. In a sequence diagram, participants (5.2) appear from left to right, and messages (edges whose `edgeType` starts with `sequence.`, and the edges described below) and notes from top to bottom, in array order. Among elements with the same `zIndex`, the reference engine draws in a fixed order of kinds. Operations that create elements add them at the end of the array unless `after` or `before` places them, and `after` or `before` on an update moves an element (10.3, 10.4).

In a sequence diagram (`diagramFamily` `sequence`) the reference engine also reads an edge between two participants whose `edgeType` is absent, `default` or another family's as a message. Its line says the kind:

- a `sequence.reply` when `style.dash` gives it a pattern, whatever its arrowheads;
- a `sequence.async` when it is solid, its `endArrow` is `openTriangle` and its `startArrow` is `none` or absent;
- otherwise a `sequence.message`.

Only `style.dash` and `endpoints` count, not an `edgeType`'s own dash or arrowheads. The reference engine works out the kind each time it draws the diagram and doesn't change the stored edge. An edge with an end that isn't a participant is no message. A create or a destroy is never read this way: set `sequence.create` or `sequence.destroy`.

In the reference engine, a participant whose first row is a `sequence.create` message arriving at it begins at that row, and one that a `sequence.destroy` message arrives at ends at that row, with no foot bar. Only the first such message counts, and one from a lifeline to itself counts as neither. A lifeline that a message or note uses above its create message, or below its destroy message, is drawn the full height on that side, and the reference engine warns (`FAMILY_SEQ_USED_BEFORE_CREATE`, `FAMILY_SEQ_USED_AFTER_DESTROY`).

## 6. Positions and sizes

### 6.1 Coordinates

Positions and sizes are in pixels. x grows to the right and y grows down. A box's `x` and `y` are its top-left corner.

### 6.2 Absolute layout and the shorthand

An absolute layout is `{ "mode": "absolute", "x", "y", "width", "height" }`, with optional `rotation` and `autoSize`. `width` and `height` are 0 or more.

On a node or a frame, `x`, `y`, `width` and `height` are shorthand for an absolute layout. When the element has a `layout`, the reference engine ignores the shorthand. Otherwise it turns the shorthand into a layout, and fills any of the four that is missing: `x` and `y` with 0, `width` with 150 and `height` with 60. The schema accepts the shorthand on every element, and the reference engine ignores it on the other kinds.

`autoSize` is `none` (the default) or `content`; section 6.5 says what `content` does. The reference engine keeps `rotation` but doesn't rotate anything.

### 6.3 Relative layout

A relative layout places an element next to another: `{ "mode": "relative", "place": { ... } }`, with optional `preferredSize` (`width` and `height`) and `rotation`. `place` has exactly one of `above`, `below`, `leftOf`, `rightOf` and `inside`, each naming an element, and can have a `gap`, `alignX` (`left`, `center` or `right`) and `alignY` (`top`, `center` or `bottom`).

The element `place` names MUST exist, and MUST NOT be the element itself. Relative layouts MUST NOT form a cycle. `inside` MUST name a group, a frame or a node whose `nodeType` is `container`. The reference engine draws no element placed against one without a box of its own, and warns with `RELATIVE_NOT_PLACED`. A group, an edge and a guide have none. Nor does a frame without a `layout` (for every side but `inside`), a spanning frame or a sequence diagram's frame. It ignores the relative layout of a pool, a lane, and a sequence diagram's frames and `sequence.*` nodes, and warns with `RELATIVE_PLACE_CHANGED`.

`inside` a frame without a `layout`, the reference engine makes a node or a frame a member of it, except in a sequence diagram: it adds the element to the end of the frame's `children` and stores an absolute layout for it, a node's with the position the engine chose (6.4). An element that another frame lists stays in that frame. Its relative layout is replaced the same way, with the warning `RELATIVE_PLACE_CHANGED`. A text or image element isn't made a member, and isn't drawn.

A node or a frame that a lane lists is drawn in that lane. Placed against an element of another lane, it keeps its position along the pool's flow. Across the flow, it stands level with its own lane's elements, or as near its place as its lane reaches. The engine warns with `RELATIVE_PLACE_CHANGED` where its side, its gap or its line-up is lost. Placed against an element in no lane, a pool or a lane, or `inside` a node of another lane, its relative layout is replaced by an absolute one in its own lane, with the same warning. A text or an image that a lane lists is drawn at its place, and the lane doesn't grow to hold one that stands outside it. A constraint can take an element from its place too (section 7).

Any other relatively placed element follows the element it names. The reference engine never stores a position for it, `autoLayout` doesn't move it, `moveElement` refuses it, and `resizeElement` sets its `preferredSize` (10.5). When the element it names is deleted, it gets an absolute layout where it was drawn (10.4).

### 6.4 Stored positions

A document stores where its nodes are. A node is placed when it has an absolute layout that isn't at exactly `x` 0, `y` 0 and whose `width` or `height` is above 0. Any other node with an absolute layout is unplaced, and a node with no `layout` counts as an absolute layout at `x` 0, `y` 0.

The reference engine places each unplaced node when it lays the document out: around the placed nodes, or every node when none is placed. It moves a placed node only in the cases listed below.

When it lays out every node, it keeps the drawing clear of each text, image and frame that has its own absolute `layout`, except a frame's own members. Where the drawing would cover one, the engine moves the whole drawing right or down, by the least distance that leaves `nodeSpacing` between the drawing (frames fitted around its nodes included) and that element. A pool, a lane, a fragment and a cloud group the cloud layout arranges are part of the drawing, not obstacles. It doesn't move the drawing in a diagram with a pool or lane that has a `layout` of its own, or when some nodes keep their positions.

A sequence diagram stores no node positions, so it stores one offset for its drawing instead. When the reference engine lays out a sequence diagram that has a text or an image with an absolute `layout` and no `extensions.sequenceOffset` (8), it moves every box it draws right or down, as one, by the least distance that leaves 30 px between the drawing and that element, and stores the distance as `extensions.sequenceOffset`. The boxes are the lifelines with their heads and foot bars, the messages with their labels, and the notes, activation bars, fragments, highlight bands and participant boxes. A drawing that already clears the element is stored as `{ "x": 0, "y": 0 }`. Every later layout draws with the stored offset, so an operation that adds a participant, a message or a text, or moves a text, moves nothing, and a text or an image placed onto the drawing afterward is drawn over it. A frame in a sequence diagram is never such an element, since the engine lays out its box. A text or an image never lengthens the lifelines, wherever it is.

When it stores the document, it writes each box it chose into the node's `layout`, with the numbers exactly as computed. From then on the node keeps that position. It moves only when:

- an operation moves it (`updateNode` with a new `layout`, `moveElement`, `resizeElement`, `autoLayout`, `addConstraint` with an `order` constraint or an `align` across the flow, `updateScene` with a new `layoutStrategy`, `diagramFamily` or `extensions.layoutHints`, or `restoreRevision`);
- an edit changes what it shows, or a node that grows pushes it (6.5);
- a node an edit adds needs room: for its edge label, its column and what lies past it move along the flow; in a pool, a new task grows its lane or opens a column (6.6);
- an edit adds a lane to a pool, which moves the pools after that pool, or a pool grows toward a node beside it (6.6);
- a node an edit adds with lines to placed nodes takes a column of its own between two placed columns, or opens both gaps of the column it joins for its labels, and what lies past it moves along the flow (below);
- an edit adds a line between two placed nodes, changes what a placed line's label needs, or changes the content of a node the line ends at, or makes that node bigger, or `autoLayout` lists the line's ID in `elements`, and the label has no room on its line: the nodes past the line's two nodes move (below);
- in a flowchart, nodes an edit inserts between two placed nodes go on the first one's line, and what lies past them moves along the flow. On an exit that turns aside (one labeled with a negative answer, such as `no`, or, where each negative answer leads to the next question, one labeled with an affirmative answer), a new node goes beside its decision. One inserted there with no room goes on the line of the node it leads to, and what lies past it moves along the flow. In a flowchart with a frame laid out with its members, the node takes a column of its own between the two instead (below);
- in the layered layout (3.4), outside AWS's and Google's arrangements and a stack of layers (5.5), a node an edit adds to a crowded frame without a `layout` grows the frame, and what lies past the frame moves across the flow (6.6);
- in the layered layout (3.4), outside AWS's and Google's arrangements and a stack of layers (5.5), an `align` across the flow or a `sameRank` holds a node in a rank (7) where its frame, without a `layout`, would reach over a neighbor: the frame moves across the flow with all it holds, or, where it can't clear the neighbor alone, the frame around it does. In a pool the lane grows instead, and what lies past it moves (6.6);
- in a stack of layers (5.5), a layer grows for a card an edit adds to it or moves into it, or an edit adds a layer, and what lies after it moves along by the growth; the card stands in that layer's row;
- in an AWS diagram, a node, or an empty subnet or Availability Zone, an edit adds grows its row or column or makes one, and a spanning frame an edit adds grows every zone for its header (5.5);
- in an AWS diagram with the zones as columns, the room around a tier frame (a `generic` frame around subnets next to each other in one zone's rows) narrows a gap around the VPC's zones, and the gap gets back what the tier took, up to the room a fresh layout keeps there (5.5);
- in an AWS diagram with the zones as columns, an edit that places nodes in or joined to a Region's column, or adds an edge into it, can move the column right to keep a labeled line into it clear (5.5);
- in a Google Cloud diagram, what an edit adds, or a group title it widens, grows a row, a zone column, a Region or a project's box, or opens a gap between two Regions, two projects or two zone columns, and what lies past the growth moves (5.5);
- in a Google Cloud diagram, a card an edit adds to a Region's rows of cards joins a row, and the cards after it in that row move along when its place is too small (5.5);
- in a Google Cloud diagram, an edit to a diagram saved with the boxes of sibling projects overlapping moves the project listed later, and what lies right of it, right until the boxes clear each other by the gap a new layout keeps (5.5);
- in a Google Cloud diagram, a line an edit adds can move an item in its row aside;
- in a Google Cloud diagram, a line an edit adds past a tier to an item the Region lists below its subnets opens the gap between zone columns where they take it, and otherwise the inset beside the tiers and the gap between two tiers; the item moves under the line, what lies past the opening moves by it, and the reference engine draws any other line past a tier without opening room, except one from an item outside the boundary, which the next item describes (5.5);
- in a Google Cloud diagram, an item outside the boundary that an edit adds with its line into a tier past another tier opens the same room and stands over the line where its row has room, and a saved item outside moves only as far as what lies past the opening moves (5.5);
- an edit changes its frame, as when it moves a task to another lane (6.6).

In a Google Cloud diagram, an edit adds no row of a Region's cards, doesn't reorder them and doesn't arrange them by flow again; a layout of every node, such as `autoLayout` without `elements`, arranges them by flow again.

Room for a label on an edit works as follows. An edit asks for the room when it adds a line between two nodes that already have a position, changes what a placed line's label needs (its `label`, `textStyle`, `step`, `stepText`, `endpoints`, `edgeType`, `from` or `to`), or changes a node's content (its `label`, `description`, `technology`, `shape`, `nodeType`, `icon`, an entity's `columns`, its `textStyle`, or its `style`'s `fontSize` or `fontWeight`) or makes that node bigger (`resizeElement`, or an `updateNode` whose new box contains the old one), which asks for each labeled line at that node. A node that gets smaller costs no line its room. Any other edit, such as a recolor, a move, any other change to a node, or a change to another node, moves no node for a label. An edit that leaves a line and its nodes alone doesn't repair its label: it stays until `autoLayout` lists the line.

- The room opens only for a label with no clean place without the move: one that stands beside its nodes with a dashed line, or lies over a node (5.3). A label with a clean place moves no node for the label, though a node that grows still pushes the nodes in its way (6.5).
- The nodes whose center lies past the line's two nodes move along the direction the line runs, by the room the label lacks and no further, so rows and columns stay aligned. A frame with its own `layout` moves with its members or grows on its far side, and a frame fitted to its members follows them.
- It applies in architecture, flowchart, workflow, entityRelationship and uiflow diagrams, and in diagrams without a family; not in AWS or Google Cloud, sequence, org chart or network diagrams. AWS and Google Cloud keep their own room rules (5.5).
- It applies to a line whose two nodes face each other: one after the other along the flow, or side by side in one rank, with some overlap across the line. A line with a bend between its ends, the ends apart on both axes, keeps the place it has.
- The reference engine declines, and moves nothing, in a document with pools, lanes or `layer` frames, when another node lies between the two ends, when the move would shift more than 40 nodes, and when the move would not give the label a clean place or would leave the picture worse: another label would lose its place, a new warning would appear, or a line would take a much longer way around.

When it declines, the label keeps the place it has, and the reference service returns the `info` note `LABEL_ROOM_NOT_OPENED` for the line. An edit gets the note for those reasons. An `autoLayout` that lists the line gets one of three results: the room opens and the nodes move, nothing changes because the label has a clean place, or the note with its reason. The note also covers a line with a bend, no label, an end that isn't a placed node, a self-loop, and a layout the feature doesn't apply to.

A node an edit adds with lines to placed nodes stands in a column (a row, when the flow runs top to bottom or bottom to top), never in the space between two columns. The reference engine does this in architecture, flowchart, workflow, entityRelationship and uiflow diagrams, and in diagrams without a family. It doesn't in AWS or Google Cloud, sequence, org chart or network diagrams, and a node `autoLayout` lists in `elements` doesn't get it: that node is placed among the others where they stand, since only a node an edit adds moves placed ones.

- Fed by a node in one column and feeding a node in the next, it gets a column between them. What lies past it moves once along the flow, by the node's size plus the gaps its labels need. Nothing before it moves.
- With lines to nodes in different columns, it stands after the latest column that feeds it and before the earliest column it feeds. Within that span it takes the existing column nearest the middle of the positions its lines would give it. Fed from two columns, it stands in the column past the later one. Feeding two columns, it stands in the column before the earlier one.
- Joining a column whose gaps are too narrow for its labels on both sides, fed on one side and feeding on the other, it opens both gaps by moving what lies past each along the flow, never back. In a pool or lane it opens neither.
- It isn't placed on a straight line saved between two nodes level with each other across its column (the same row, or the same column when the flow runs top to bottom or bottom to top): it stands just off the line, so the line needs no detour around it. A line that already bends isn't counted.
- A node with one line stands in the column beside its neighbor. When its column has no free place near its neighbors, it takes the nearest free one, which can be past the nodes already there, so its lines can be longer than the gap between columns.
- An edit that adds no node, such as a recolor, moves no node for a column.

Sequence diagrams are the exception. The reference engine lays them out from their messages every time and writes no node's position back, so their nodes stay at `x` 0, `y` 0; the one thing it stores is the drawing's offset (6.4, 8).

A frame that holds nothing and has no `layout` has no members to say where it is, so the reference engine gives it a place and stores it, in every family but sequence. When it places nodes, it lays the frame out as if it held one small node: clear of the elements it doesn't hold, inside the frame that lists it unless that frame has its own `layout`, in its row or column in a stack of layers, and next to an element an edge joins it to. One that an edit adds goes beside the drawing where it would cover something, or where it would move something and no edge of the edit joins it: below it in `LR` and `RL`, right of it in `TB` and `BT`. It stores the box inside the frame, the one the frame is drawn around, in `extensions.emptyFrames` (8). A lane or a pool that the pool layout places from the rest of its pool, or from the pools before it, gets no entry.

From then on the frame keeps its place, and an edit moves it as it moves a placed node: when an operation moves it or a frame or group that holds it, when an element that grows needs the room, or when every node is laid out again. When an edit takes away a frame's last member, the frame stays where it was drawn, at the size it had, except that a lane or a pool shrinks to its least depth. When an edit adds the first node to such a frame, or another frame that holds nothing, the new element is placed where the frame stands. A frame that then holds only frames that hold nothing moves the least distance that takes it clear of what it doesn't hold. Outside pools, layers and cloud groups, where the frame already overlapped another frame and would grow over a node in that one, the new node is placed as any other new node is. In a lane or a pool, a node that an edge joins to a placed node goes along the flow from that node instead, inside the lane or pool; in an org chart, the frame moves instead where its growth would push a node off its level.

A document stored without an entry for such a frame is drawn without one, wherever the frame falls, until an edit changes the document. That edit gives the frame a place: the one it was drawn at when that is clear of the elements the frame doesn't hold. A restore doesn't.

### 6.5 Sizes

A placed node's `width` and `height` are a minimum, and `autoSize: "none"`, the default, doesn't make them exact. In the reference engine, a node whose label or icon needs more room is drawn larger: wider for a label set to `none`, and for one set to `auto` up to the width where it wraps, then taller. The drawn box is in `computed.layout` (section 13). A stored size smaller than the content needs is drawn at the size the content needs on every layout.

When a create or an edit makes a placed node more than 1 px larger than its stored size on either axis, the reference engine stores the size it draws, whether or not the growth pushed anything (below), except where this section says otherwise. `width` and `height` then say the size the node is drawn at. A read, a render, a check and `restoreRevision` store no size, and a stored version draws as before until an edit stores its sizes.

A node whose label wraps (`textStyle.wrap` is `word` or `character`) keeps its width instead, and its label wraps to fit. With `autoSize: "content"`, the reference engine also gives it the height its wrapped label and icon need, growing it down from its top edge, and the stored `height` stays the minimum. `content` changes nothing for a label set to `auto` or `none`, or for nodes that lay out their own text: org chart people and roles, UI flow screens and modals, ER tables with columns, sequence nodes, workflow events and gateways, and UI flow entry and exit points.

A workflow event or gateway, a UI flow entry or exit point and a node that draws its icon alone dock their edges on a box smaller than the one they draw: the shape or the icon, with the label's room around it. The same holds for a card a `gcp.zone` spans, which is drawn with a strip under it (5.5). For these the reference engine stores a drawn size only where it places or moves the node, an edit measures the node again, or the growth pushes a neighbor or a frame border, and an `offset` on their edge ends is a fraction of that smaller box. A Google Cloud card drawn as a stack (`style.multiple`) keeps its stored size, and the reference engine adds the copy's room on every layout. Sequence nodes and nodes that keep a relative `layout` store no drawn size. A node the reference engine makes a member instead (6.3) stores its box, as any node it places does.

In a Google Cloud diagram, the reference engine doesn't draw cards at one width again on an edit (5.5): a card the edit leaves alone keeps its width, and a card it adds outside a zone column takes the width its own label needs. A layout of every node, such as `autoLayout` without `elements`, draws the cards that stand together at one width again.

The size of an unplaced node is the reference engine's to choose. When it places one, it stores the size the node's content needs, whatever size the layout gave, so a label set to `word` or `character` is measured on one line. The exception is such a node whose layout has `autoSize: "content"`: it keeps its width, and its height stays the minimum. An org chart card is the exception: a `word` or `character` card at `x` 0, `y` 0 wraps in the `layout` width it states. `resizeElement` refuses an unplaced node (10.5).

When an edit changes what a placed node shows and doesn't set its `layout`, the reference engine measures the node again, on each axis where the stored size was what the old content needed, within 1 px. What it shows is its label, description, technology, shape, node type, icon, ER columns or text style, or the font size or weight its style gives it. It stores the size the new content needs there, which can be smaller than before, and keeps the node in its place in the layout.

A size bigger than the old content needed, as a hand-written `width` or `height` is, stays; a longer label still draws the node larger, and the larger size is stored (above). A workflow event or gateway and a UI flow entry or exit point are measured again on both axes. A node whose label is set to `word` or `character` isn't measured again. `autoLayout` with `elements` places a node again, and the reference engine then chooses its size.

When a placed node is drawn bigger than its stored box, whatever the reason (a new label, `autoSize: "content"`, a layout smaller than its content, or `resizeElement`), the reference engine makes room for it. The nodes in its way move just far enough to keep the gap they had, at most the spacing (`nodeSpacing` across the flow, `rankSpacing` along it), and keep their order; a frame in the way moves whole, with its members. Nodes push only what shares their frame, lane or the top level: a frame, a lane and a pool without lanes each make room inside themselves, and groups don't count. A frame without a `layout` grows with its members and pushes what is around it, and a frame with a `layout` grows where a member that grew or was pushed would cross its border (6.6). The engine stores each node it moved at its new position, and the grown node at the box it is drawn with, apart from an `autoSize: "content"` height, which stays the minimum. A node drawn bigger with nothing in its way pushes nothing, and its drawn size is still stored, except where this section says it isn't. A smaller node pulls nothing back. A node that grows can also take the room a label stood in on a line at it; 6.4 says when the nodes past that line move for it. Nodes that already overlap in the stored document stay where they are, and the overlap is a warning (`NODE_OVERLAP_DETECTED`). In an AWS or Google Cloud diagram's arrangement (5.5), a placed node that grows makes its row or column bigger instead, and what lies past it moves by the growth, once. In a stack of layers (5.5), a card that grows keeps the edge of its row nearest the start of the stack, and what lies after a taller card moves only as far as its growth reaches, so a gap can narrow. Sequence diagrams don't make room: they are laid out from their messages (6.4).

### 6.6 Frames and the canvas

A frame without a `layout` fits around its members every time the document is laid out, and the reference engine stores it without a `layout`. It doesn't move placed members to fit, with two exceptions. A frame can move aside with its members (6.4). And when an edit puts placed nodes in a frame or takes them out of one (`createFrame` around them, or deleting their frame), and keeping them where they are would make a frame without a `layout` overlap another frame or a node that isn't its member, or make one of them overlap a frame that doesn't hold it, the reference engine places those nodes again (6.4). A frame with a `layout` keeps that box, except that it grows where a member that grew or was pushed would cross its border (6.5); a pool's or lane's `layout` is a minimum, and they always grow to hold their members, apart from a text or an image whose relative `layout` puts it outside (6.3). When a pool grows, a node beside it in the same frame (or, as the pool, in none) keeps the gap it had, up to 40 px, and so does a frame without a `layout`. Along the flow it moves away from the pool; across the flow the later of the two moves on. A frame with a `layout` stays, and one that holds a pool moves only as that pool does. A pool an edit adds that would be drawn over a node or a frame beside it, with a `layout` or without, goes past it across the flow, unless the edit writes the `layout` of the pool or of a node in it. In a pool, a node an edit adds takes a free place in its column inside its lane; when there is none, the lane grows and what lies past it moves across the flow. A lane an edit adds goes after the pool's other lanes, and the pools after that pool move across the flow. A node an edit adds between two placed columns of a pool, fed by a node in one and feeding a node in the next, opens a column: that column and what lies past it move along the flow, in every lane. A placed node an edit moves into a lane is placed again there, in its column. `autoLayout` without `elements` drops the `layout` of most frames (10.6). A member outside a frame's box for any other reason gets a warning (`NODE_OUTSIDE_FRAME`), except in a pool or lane.

In the layered layout (3.4), outside AWS's and Google's arrangements and a stack of layers (5.5), a node an edit adds to a frame goes inside it. Each frame around it without a `layout` grows to hold it with its padding and title. Where no place keeps those frames clear of the frames and nodes beside them, the node goes past the frame's other members in its column. What lies past the frame's far border then moves across the flow by the growth.

The canvas size is a minimum (3.2).

## 7. Constraints

`constraints` is an array of constraint objects. Each has a `type` and can have an `id` and `metadata`. An `id` MUST be unique among the document's constraints; `removeConstraint` removes a constraint by it. The table says what each does with elements that have no relative layout; the paragraph on relative layouts below it says what changes for one that has.

| Type | Fields | Meaning in the reference engine |
|---|---|---|
| `align` | `axis`, `elements` | Lines the elements up by their centers on `axis` (`x` or `y`). Across the flow (`x` in LR and RL, `y` in TB and BT) of a layered layout, it also puts its nodes in one rank (below). |
| `distribute` | `axis`, `elements`, `gap` | Sorts the elements by position along `axis` and puts each `gap` pixels after the one before, starting from the first. |
| `stack` | `axis`, `elements`, `gap` | Puts the elements one after another along `axis`, in the order listed, `gap` pixels apart, starting from the first. |
| `grid` | `elements`, `columns`, `columnGap`, `rowGap` | Lays the elements out left to right and top to bottom, `columns` per row (2 when absent), from the first element's position. |
| `sameSize` | `elements`, `dimension` | Gives every element the first element's `width`, `height` or `both` (the default). |
| `contain` | `containerId`, `elements`, `padding` | Sets the container's box to the elements' bounding box plus `padding`. The reference engine fits a frame without its own `layout` around its children after constraints, so `contain` changes nothing on it, except on a pool, a lane or a sequence diagram's participant box. |
| `centerIn` | `containerId`, `elements` | Centers each element in the container, on both axes. |
| `minGap` | `axis`, `elements`, `gap` | Sorts the elements along `axis` and pushes each one at least `gap` pixels past the one before. |
| `noOverlap` | `elements` | Sorts the elements by `x` and pushes each one that overlaps the one before to the right. |
| `order` | `source`, `target`, `relation` | Places `source` relative to `target` when the engine places nodes (below). |

`elements` lists element IDs, at least one. `gap`, `padding`, `columnGap` and `rowGap` are pixels, 0 or more and 0 when absent; `minGap` requires its `gap`. Every type but `contain` and `centerIn` relates its elements to each other, so it needs two to mean anything; the reference engine warns about one with fewer (`CONSTRAINT_INSUFFICIENT_MEMBERS`). `contain` and `centerIn` relate their elements to the container, and need one.

Every element a constraint names, `containerId` included, MUST exist, and an `order` constraint's `source` and `target` MUST be different elements.

The reference engine applies every type but `order` to the drawing, in array order, after it places the nodes, each time it lays the document out. It stores each node it places, on a create, for an edit that adds the node or for `autoLayout`, where these constraints put it. Any other node keeps its stored position, and these constraints move it only in the drawing.

An `align` puts its elements at the average of their centers. When the engine places some of them and others already have a stored position, the ones it places go to the line of the others. In a layered layout without a stack of layers, an `align` across the flow also puts its nodes in one rank when the engine places them, and one that `addConstraint` adds to placed nodes in different ranks has the engine place again those out of line.

An element with a relative layout (6.3) keeps its side and gap where a constraint that names it leaves room for both. An `align` takes the other elements to its line. When the `align` also names the element that one is placed against, the placed element goes to that one's line. `distribute`, `stack`, `grid`, `minGap` and `noOverlap` keep the placed element where it is, or the member it is placed against, and set the others around it. Where both can't hold, the constraint wins and the engine warns with `RELATIVE_PLACE_CHANGED`. The exception is an `align` on the axis the element's side lies along (`x` for `rightOf` and `leftOf`, `y` for `below` and `above`), which leaves the placed element out and gets the warning `ORDER_CONSTRAINT_CONTRADICTION`. An element follows the one it is placed against when a constraint moves that one.

An `order` constraint's `relation` says where `source` goes relative to `target`: `leftOf`, `rightOf`, `above`, `below` or `sameRank` (the same layer of a layered layout). The reference engine applies it when it places nodes (6.4). Across the flow of a layered layout it orders two nodes in one rank. In a flowchart without a frame laid out with its members, it also orders the targets of a decision's `yes` and `no` exits in different ranks, except where several decisions' `yes` exits lead to one node. It doesn't move nodes that are already placed, except the two nodes of an `order` constraint that `addConstraint` adds (10.7). A `sameRank` can also move a frame aside (6.4). Order constraints that form a cycle, or that put two nodes both in the same rank and in a direction along the flow, are warnings, and the engine drops the ones it can't satisfy. So are an `align` and an `order` constraint that contradict each other on one axis.

`removeConstraint` removes a constraint by its `id`, so give an `id` to any constraint you may want to remove. Deleting an element removes or changes the constraints that name it (10.4).

## 8. Extensions and metadata

`extensions` holds data outside a document's or element's core fields. The schemas define the document keys this section lists and accept any other key. The document, each element and each operation can carry an `extensions` object, and the operations envelope has one too. The reference engine keeps every key of a document's and its elements' `extensions`, including keys it doesn't know. An operation's `extensions` become the element's on `createNode`, `createEdge`, `createFrame`, `createText`, `createImage`, `groupElements`, `updateNode` and `updateEdge` (10.3, 10.4), and are ignored on the others.

The reference engine reads these keys:

| Where | Key | Meaning |
|---|---|---|
| Document | `showLifelineFeet` | Sequence diagrams: `false` stops drawing a foot bar at the bottom of each lifeline. |
| Document | `autonumber` | Sequence diagrams: numbers every drawn message in row order (5.9), each time the document is drawn. `true` counts from 1 by 1; `{ "start", "increment" }` sets where the count starts and what it goes up by, each an integer from 1 and 1 when absent. A message's own `step` is drawn as given, and the count goes on from it. Notes, hidden messages and messages with a hidden end take no number, and the count skips them. In any other family the reference engine draws nothing for it and warns (`AUTONUMBER_NOT_DRAWN`). |
| Document | `sequenceOffset` | Sequence diagrams: `{ "x", "y" }`, two numbers from 0, the distance in px the reference engine moved the drawing right and down to clear a text or an image (6.4). The engine writes it, and a document that carries it is drawn with it as written. `updateScene` can't set it, and `autoLayout` without `elements`, or `updateScene` with a new `layoutStrategy`, `diagramFamily` or `extensions.layoutHints`, removes it so the next layout chooses it again. |
| Document | `layoutCanvas` | Every family but sequence: `{ "given": { "width", "height" }, "drawn": { "width", "height" } }`, numbers from 0: the canvas size the last layout of every node started from, and the size it wrote into `scene.canvas` (3.2). The engine writes it when the two differ, and removes it when they don't. `updateScene` can't set it: set `canvas`. A layout of every node of a document that carries it starts from `given` on each axis where `canvas` still equals `drawn` (3.2). |
| Document | `emptyFrames` | Every family but sequence: an object with an entry for each frame that holds nothing, by its ID: `{ "x", "y", "width", "height" }`, the box inside the frame that the reference engine draws the frame around (6.4). `width` and `height` are above 0. The engine writes it, except for a lane or a pool that the pool layout places, and removes an entry when its frame holds something, has a `layout` or is deleted. An entry for any other frame is ignored. `updateScene` can't set it: use `moveElement`. |
| Document | `autoGroup` | Architecture diagrams and diagrams without a family: `"byNodeType"` draws a band behind the nodes of each `nodeType` that has two or more nodes, and none when fewer than two types have that many. Nodes inside the document's own frames are left out of the bands, and the engine draws no band when AWS or Google Cloud groups arrange the diagram, when a type's nodes are scattered or a band would overlap a frame or another band. |
| `er.entity`, `er.weakEntity` | `columns` | The table's columns (5.2). |
| `sequence.note` | `anchor` | The participant ID the note sits over, or an array of two or more IDs it spans. Without one, the note is a remark on the message above it, and the reference engine draws it over that message's lifelines (the first message below it for a note above every message, every lifeline when there is no message) and warns (`FAMILY_SEQ_NOTE_INVALID_ANCHOR`). An anchor that names no participant that exists leaves the note undrawn. |
| `sequence.note` | `side` | `left` or `right`, with a string `anchor` or none: the note sits beside that lifeline instead of over it, its near edge 25 px from the lifeline in the reference engine. Without an `anchor` it sits beside the leftmost (`left`) or rightmost (`right`) lifeline of the message it would go over (see `anchor`), or of every lifeline when the diagram has no message. With an array `anchor` the note is drawn over the lifelines, and the reference engine warns (`FAMILY_SEQ_NOTE_SIDE_IGNORED`). |
| `fragment` frame | `operator` | The combined fragment's operator (5.5). |
| `fragment` frame | `operands` | The operands after the first: an array of `{ "startsAt", "guard" }`, where `startsAt` is the ID of the message or note the operand starts at and `guard` is optional. Each draws a dashed line across the fragment above that row, with `[guard]` under it. The frame's `title` is the first operand's guard. A title and a guard are drawn on one row, so write each on one line, and a `<br>` in one is drawn as typed. |
| `sequence.activation` | `startsAt`, `endsAt` | The IDs of the messages a bar runs between: it is drawn on the lifeline `startsAt` arrives at, from that message's arrow to `endsAt`'s, or one row tall without `endsAt`. |
| Document | `layoutHints.primaryDirection` | `TB`, `BT`, `LR` or `RL`: the direction of an org chart's tree (`TB` when absent), and of the layered layout, where it wins over `layoutStrategy.direction` (3.4). In the reference engine, a stack of layers takes its axis from `layoutStrategy.direction` (top to bottom when absent): a `primaryDirection` on that axis sets which way it runs, and one across it draws the layers over each other. In an AWS or Google Cloud arrangement it moves the parties outside the cloud, but never draws AWS's Availability Zones as rows; an explicit `layoutStrategy.direction` of `LR` does. `layoutHints` is an object with this one key, or `null` for none; the schema refuses any other key or value. |

`metadata` holds provenance and annotations: who made an element, from what. Implementations keep it and don't act on it.

The reference service keeps its owner's account ID in the document's top-level `extensions` as `ownerId`, and leaves it out of the copy anyone else can read.

## 9. Validation

### 9.1 Shape

A document MUST be valid against `scene.schema.json`, and an envelope against `ops.schema.json`. Schema validity covers each object's fields, types, enumerations, ranges and required properties.

### 9.2 Document rules

A valid document MUST also follow these rules, which a schema can't express. The reference engine rejects a document that breaks one, with the error code shown.

| Rule | Error code |
|---|---|
| Element IDs are unique (section 4). | `ELEMENT_ID_DUPLICATE` |
| A style name an element uses is in `styles`. | `STYLE_NOT_FOUND` |
| Each ID in a group's or frame's `children` names an element. | `CHILD_ELEMENT_NOT_FOUND` |
| Each ID in a spanning frame's `spans` names an element. | `SPAN_TARGET_NOT_FOUND` |
| A spanning frame has no member in `children`, spans only nodes and frames that aren't spanning frames, and is in no group's or frame's `children`. | `SPAN_INVALID` |
| An edge has both ends, and each end's `elementId` names an element. | `EDGE_ENDPOINT_MISSING`, `EDGE_ENDPOINT_ELEMENT_NOT_FOUND` |
| A container doesn't list itself in `children`. | `SELF_CONTAINMENT` |
| No container contains itself through other containers. | `CONTAINMENT_CYCLE` |
| A guide isn't in a group or frame. | `INVALID_CHILD_KIND_FOR_CONTAINER` |
| An element is in at most one group. | `MULTIPLE_GROUP_MEMBERSHIP` |
| An element is in at most one frame. | `MULTIPLE_FRAME_MEMBERSHIP` |
| A relative layout names an element other than itself. | `RELATIVE_TARGET_NOT_FOUND`, `RELATIVE_SELF_REFERENCE` |
| Relative layouts form no cycle. | `RELATIVE_LAYOUT_CYCLE` |
| `inside` names a group, a frame or a `container` node. | `INVALID_INSIDE_TARGET` |
| Constraint IDs are unique (section 7). | `CONSTRAINT_ID_DUPLICATE` |
| Every element a constraint names exists. | `CONSTRAINT_TARGET_NOT_FOUND` |
| An `order` constraint names two different elements. | `ORDER_CONSTRAINT_SELF_REFERENCE` |
| An image's `assetRef` is in `assets`. | `ASSET_NOT_FOUND` |
| `scene.lang` is a well-formed BCP 47 language tag. | `LANG_INVALID` |
| In a sequence diagram, a fragment operand's `startsAt` names a message or note in the fragment, after its first row. | `FAMILY_SEQ_OPERAND_NOT_FOUND` |
| In a sequence diagram, an activation's `startsAt` and `endsAt` name messages. | `FAMILY_SEQ_ACTIVATION_ANCHOR_NOT_FOUND` |

The reference engine also limits size, with the error `CONTENT_LIMIT_EXCEEDED`: 1,000 elements, edges included, containers nested 10 deep, 10,000 characters in one label, description, technology, `stepText` or text, and a canvas of 20,000 by 20,000 pixels. Another implementation can set other limits.

### 9.3 Diagnostics

A diagnostic reports one problem: an object with a `code`, a `message`, a `severity`, and an optional `path`, a JSON Pointer to the field concerned.

| Severity | Meaning |
|---|---|
| `fatal` | Processing stopped. The document or edit is rejected. |
| `error` | The document or edit is invalid and is rejected. |
| `warning` | The document is valid, and something in it is likely a mistake. |
| `info` | Something the reader may want to know. |

A document with an `error` or `fatal` diagnostic is invalid. An implementation MUST NOT store a document it is sent when checking it gives an `error` or `fatal` diagnostic, or apply an edit when checking the edit gives one or the edit's result has one its base didn't have (10.2). Warnings and info never block either.

Codes are strings in capitals with underscores. The error codes in 9.2 and 10.2 are the reference engine's, and other implementations can use them. The reference engine also returns warnings: rules for each diagram family (such as a workflow with no start node), and problems its layout and drawing notice (such as overlapping nodes, text that doesn't fit or characters drawn as boxes). Those warnings aren't part of this spec.

## 10. Operations

### 10.1 The envelope

An edit is an operation envelope:

| Field | Required | Meaning |
|---|---|---|
| `schemaVersion` | Yes | `"0.1"`. |
| `sceneId` | Yes | The diagram's `scene.id`. |
| `baseRevision` | Yes | The number of the version the edit was planned against (section 12). |
| `ops` | Yes | The operations, applied in order. |
| `message` | No | One line saying what the edit does, at most 500 characters, kept with the version it makes. |
| `requestId` | No | The client's ID for this edit, for safe retries: 1 to 255 printable ASCII characters, no spaces. |
| `extensions` | No | An open object. |

Each operation is an object with an `op` field naming it, plus the fields below. Every operation can also carry `metadata` and `extensions`.

A service can take `sceneId` from somewhere else, such as a URL path, and fill in `schemaVersion` and `sceneId` itself. The reference service does.

### 10.2 Applying an envelope

An implementation applies the operations in order, each to the document that the operations before it left, and the edit applies whole or not at all. It MUST check each operation against the document it runs on, and reject the whole edit if any check fails. The element an operation changes MUST exist when the operation runs. An element or style an operation only names (an edge's ends, `children`, `spans`, a style name, a relative layout's target, a constraint's elements) MUST exist when the operation runs or be created by a later operation of the same envelope, so the order of the operations doesn't matter for those. The element `after` or `before` names is an exception: where it is decides where the operation puts its own, so it MUST exist when the operation runs. So is the frame named by `frame` on `createNode`, `updateNode` and `createFrame`, whose `children` the operation changes.

| Rule | Error code |
|---|---|
| A create operation's `id` isn't in use, by an element or by an element created earlier in the envelope. | `OP_ID_ALREADY_EXISTS` |
| The element an update, delete, move, resize, style, text or ungroup operation names exists. So does each element `autoLayout` names, and, when the operation runs, the frame named by `frame` on `createNode`, `updateNode` and `createFrame`. | `OP_TARGET_NOT_FOUND` |
| `updateNode` names a node, `updateEdge` an edge, `updateFrame` a frame, `ungroupElements` a group, `autoLayout` only nodes and edges, and `frame` on `createNode`, `updateNode` and `createFrame` a frame. | `OP_TARGET_KIND_MISMATCH` |
| The ends of `createEdge` and `updateEdge` name elements that exist or that the envelope creates. | `EDGE_ENDPOINT_ELEMENT_NOT_FOUND` |
| The `children` of `groupElements` and `createFrame` name elements that exist or that the envelope creates. | `CHILD_ELEMENT_NOT_FOUND` |
| The `spans` of `createFrame` and `updateFrame` name elements that exist or that the envelope creates. | `OP_TARGET_NOT_FOUND` |
| `createFrame` with `spans` has no `children` and no `frame`, and `updateFrame` with `spans` names a spanning frame. | `SPAN_INVALID` |
| A style name an operation gives is in `styles`, or an `updateScene` of the envelope adds it. | `STYLE_NOT_FOUND` |
| A relative layout an operation gives names an element that exists or that the envelope creates. | `RELATIVE_TARGET_NOT_FOUND` |
| The element `after` or `before` names exists when the operation runs. | `ORDER_TARGET_NOT_FOUND` |
| `after` and `before` place a sequence participant, message or note next to another element than itself: a participant next to a participant, a message or note next to a message, a note, a `fragment` frame or a highlight band (5.5). (Giving both is a schema error.) | `ORDER_NOT_SUPPORTED` |
| The elements an `addConstraint` constraint names exist or the envelope creates them, and its `id` isn't in use. | `CONSTRAINT_TARGET_NOT_FOUND`, `CONSTRAINT_ID_DUPLICATE` |
| `setText` names a node, an edge or a text element. | `TEXT_OPERATION_KIND_INVALID` |
| `resizeElement` names a node, a frame, an image or a text element. | `RESIZE_NOT_SUPPORTED` |
| `moveElement` doesn't name an edge. | `MOVE_NOT_SUPPORTED` |
| `moveElement` doesn't name an element with a relative layout. | `MOVE_NOT_ALLOWED_FOR_RELATIVE_LAYOUT` |
| `restoreRevision` is the only operation in its envelope. | `RESTORE_NOT_ALONE` |
| `restoreRevision` names a revision number of 1 or more, and that version exists. | `RESTORE_REVISION_INVALID`, `REVISION_NOT_FOUND` |

The reference engine also refuses moves and resizes it would undo, with the codes in 10.5.

The document an edit produces is a document like any other, and the rules of section 9 apply to it. An implementation MUST NOT apply an edit whose result breaks a rule of 9.2 that the document it ran on didn't break, and rejects it with that rule's error code. An error the document already had doesn't block an edit that leaves it as it was. The reference engine checks the result as the operations left it, before it places nodes. A `restoreRevision` brings back an earlier version exactly, and its result isn't checked.

### 10.3 Creating elements

`createNode` adds a node. Required: `id` and `nodeType`. Optional: `name`, `zIndex`, `locked`, `visible`, `style`, `shape`, `label`, `description`, `technology`, `layout`, `icon`, `textStyle`, `emphasis`, the shorthand `x`, `y`, `width` and `height`, `after` or `before`, `frame`, and `metadata` and `extensions`, which become the node's. `frame`, the ID of a frame (any `containerType`), appends the node to that frame's `children`. A node created without a `layout` is unplaced, and the next layout places it (6.4).

`createEdge` adds an edge. Required: `id`, `from` and `to`. Optional: `name`, `zIndex`, `locked`, `visible`, `style`, `label`, `textStyle`, `edgeType`, `endpoints`, `router`, `waypoints`, `step`, `stepText`, `emphasis`, `after` or `before`, `metadata` and `extensions`. Missing arrowheads come from `edgeType`, as in a document (5.3).

`createFrame` adds a frame. Required: `id`, and `children`, which may be empty (6.4), or `spans` (at least one), which makes a spanning frame (5.5). A `createFrame` with `spans` MUST NOT have `children` or `frame`. Optional: `name`, `zIndex`, `locked`, `visible`, `style`, `title`, `icon`, `layout`, `containerType`, `laneDirection`, `frame`, `metadata` and `extensions`. Without a `layout`, the frame fits around its members (6.6). `frame`, the ID of a frame, appends the new frame to that frame's `children`, so a lane goes after a pool's other lanes, and removes from that frame's `children` each element the new frame lists in its own, so each stays in one frame. A nested `fragment` frame deleted and created again in one envelope, with `frame` naming the fragment that held it, therefore goes back around its rows.

`createText` adds a text element (5.6). Required: `id`, `text` and `layout`. Optional: `name`, `zIndex`, `locked`, `visible`, `style`, `textStyle`, and `metadata` and `extensions`, which become the element's.

`createImage` adds an image element (5.7). Required: `id`, `assetRef` and `layout`. Optional: `name`, `zIndex`, `locked`, `visible`, `style`, `fit`, and `metadata` and `extensions`, which become the element's. Its `assetRef` names an entry of `assets`, which `updateScene` adds (10.8); the document's rules apply after the edit, so an image whose asset is missing is refused.

`groupElements` adds a group. Required: `id` and `children` (at least one). Optional: `name`, `zIndex`, `locked`, `visible`, `style`, `title`, `layout` (`padding`, `titleBar`, `autoResize`), and `metadata` and `extensions`, which become the group's.

Each of these adds its element at the end of `elements`, unless `createNode` or `createEdge` gives `after` or `before`, an element ID: then it goes right after or right before that element, which puts it in its place in a sequence diagram's order (5.9).

- A participant (5.2) goes next to a participant.
- A message or note goes next to a message or note, and joins the `children` of the `fragment` frame or highlight band (5.5) that holds that one, leaving any other.
- A message or note given a `fragment` frame or a highlight band goes right after the last message or note it holds, at any depth, or right before the first, outside it and in the fragment or band that holds it, if any.
- A message or note joins the operand of the row it goes next to, so one placed right before an operand's first row becomes the row that operand starts at (`extensions.operands[].startsAt`, 8). An operand whose first row moves away starts at its next row, and one left with no rows is removed (`FRAGMENT_OPERAND_REMOVED`).

When `zIndex` is absent, the reference engine assigns the next value for the element's kind (5.1), wherever the element goes.

### 10.4 Changing elements

`updateNode` changes a node, and `updateEdge` an edge. Required: `id`, and at least one other field. They take the fields their create operation takes, except `id`, and `updateNode` doesn't take the shorthand. Each field given replaces the element's field whole: `layout`, `style`, `from`, `to`, `endpoints`, `metadata` and `extensions` aren't merged. To add an ER column, send the whole `extensions` object with the new `columns` array. On `updateNode`, `icon: null` removes the icon, `description: null` and `technology: null` remove those, and `textStyle` is merged into the node's field by field, as with `setText`. On `updateEdge`, `textStyle` is merged into the edge's field by field, `stepText: null` removes the step's text, and `step: null` removes the step and its text. On both, `emphasis: null` or `false` removes the mark. `after` or `before` moves the element as 10.3 places a new one; when the element already sits there, nothing changes, its fragment included. `frame` on `updateNode`, a frame's ID, makes the node a direct child of that frame and of nothing else: its ID leaves the `children` of every other frame and group, and is appended to that frame's `children` unless it is there already. `frame` is a string; there is no value that takes a node out of every frame.

`updateFrame` changes a frame. Required: `id`, which MUST name a frame, and at least one of `title`, `style`, `icon`, `containerType`, `laneDirection` and `spans`, which take the values `createFrame` takes. Each field given replaces the frame's; `null` removes the `style`, the `icon`, the `containerType` (the frame becomes `generic`) or the `laneDirection`. `spans` replaces a spanning frame's targets, and the frame `updateFrame` names with `spans` MUST be a spanning frame. It doesn't change the frame's `children`, `layout` or `extensions`, and the reference engine keeps the positions of its members, except where a longer title widens a Google Cloud group or makes a pool or lane deeper: what lies past the growth then moves.

`setText` sets the text of a node (its `label`), an edge (its `label`) or a text element (its `text`). Required: `id` and `text`. Its optional `textStyle` is merged into the element's, field by field; an edge takes only its `wrap`, and `align` and `verticalAlign` are ignored.

`setStyle` changes an element's style. Required: `id`, and exactly one of `style` and `styleOverride`. `style`, a style name or a style object, replaces the element's style. `styleOverride`, a style object, is merged into what the element looks like now: when the element uses a named style, that style's properties are copied in first, and the element ends up with an inline style. Setting the style name an element already has is a warning.

`deleteElement` removes an element. Required: `id`. It also removes every edge with an end at that element, and leaves nothing pointing at what it removed:

- the IDs leave every group's and frame's `children`, and every spanning frame's `spans`; a spanning frame left with no target is removed too, with its edges;
- a constraint that names a removed element as its `containerId`, `source` or `target` is removed, and so is one left with fewer elements than it needs (section 7); any other constraint loses the removed elements from its `elements`;
- an element whose relative layout names a removed element gets an absolute layout at the box it was last drawn with, so it stays where it is. In the reference engine, one not drawn yet gets an absolute layout at `x` 0, `y` 0, so the next layout places it.

The members of a deleted group or frame stay; the members of a deleted `fragment` frame or highlight band (5.5) stay in the fragment or band that holds it. In a sequence diagram, an operand that starts at a removed message or note starts at the next row of its operand, and an activation's `startsAt` or `endsAt` that names a removed message moves to the next message, up to its last, that arrives at its lifeline, or to the message before, to or from its lifeline. An operand left with no rows is removed; when it is the first, the next one's guard becomes the frame's `title`. An activation left with no message to start at is removed too. The reference engine reports each constraint it removes (`CONSTRAINT_REMOVED`), each layout it makes absolute (`RELATIVE_LAYOUT_FIXED`), each operand it removes (`FRAGMENT_OPERAND_REMOVED`), each activation it removes (`ACTIVATION_REMOVED`) and each spanning frame it removes (`SPAN_REMOVED`) as `info` diagnostics with the edit's result.

`ungroupElements` removes a group and keeps its members. Required: `id`, which MUST name a group.

### 10.5 Moving and resizing

`moveElement` moves an element by `delta` (`dx`, `dy`). Required: `id` and `delta`. It works on elements with an absolute layout, on frames and groups, and on guides, which move along the axis they mark. Moving a frame or a group moves its members by the same delta, and the members of frames and groups inside it. A member that is unplaced (6.4) stays unplaced, and a frame without a `layout` fits around its members where they are now. Moving a frame that holds nothing moves its stored place (6.4), and changes nothing for a lane or a pool that the pool layout places. Each node it moves is stored with `locked: true` (5.1), or `locked: false` where it lands at `x` 0, `y` 0. An edge MUST NOT be moved, nor an element with a relative layout. The reference engine also refuses a sequence diagram's nodes and frames, which it lays out from the messages (`MOVE_NOT_SUPPORTED`).

`resizeElement` gives a node, frame, image or text element a new `size` (`width`, `height`). Required: `id` and `size`. Optional: `anchor`, a side (`top`, `right`, `bottom` or `left`) that stays put: the element grows or shrinks away from that side and stays centered along it. Without `anchor`, the top-left corner stays put. The `size` is a minimum for a node, as in 6.5: one whose content needs more is drawn bigger, and the reference engine stores the size it draws, except for the nodes 6.5 lists. A placed node made bigger pushes the nodes in its way, keeping the gap they had, at most the node spacing (6.5); a smaller one pulls nothing back. Resizing a frame without a `layout` gives it one: the box it was last drawn with, at the new size. Resizing an element with a relative layout sets its `preferredSize` and keeps its placement, and takes no `anchor`.

The reference engine refuses a resize it would undo. An unplaced node (6.4) gets the size its content needs when it is placed, and a frame without a `layout` created in the same edit hasn't been drawn, so resize either in a later edit (`RESIZE_NOT_PLACED`). It sizes a sequence diagram's nodes and frames from the messages (`RESIZE_NOT_SUPPORTED`).

### 10.6 Layout

`autoLayout` has the implementation place nodes again, and stores where it puts them. Optional: `elements`, a list of node IDs and edge IDs.

- With `elements`, the reference engine unplaces the listed nodes, by setting their positions to `x` 0, `y` 0 and keeping their sizes. The next layout places them next to their neighbors, around the other nodes, which stay where they are. A card of a stack of layers (5.5) is placed in its layer's row, not next to its neighbors.
- A listed edge asks for room for its label, as 6.4 describes. A call can list several edges, and the same call again changes nothing. An ID that names a frame, a group, a text element, an image or a guide is an error.
- Without `elements`, in the diagrams it lays out with its layered layout (3.4), the reference engine first drops the `layout` of every frame except pools, lanes and fragments, so that each fits around its members and is laid out with them. Then it unplaces every node except the members of frames that still have their own `layout`, at any depth, which keep their positions: pools, lanes and fragments, and in org charts and network diagrams, whose layouts place nodes without regard to frames, every frame. When no node keeps a position, the result is a fresh layout, and the canvas size is set to fit. The same call again, with the same version of the engine, changes nothing (3.2).

`autoLayout` doesn't move nodes with a relative layout, except one placed `inside` a frame whose `layout` it drops: that node becomes a member of the frame (6.3) and is placed with the others. An element placed beside such a frame is no longer drawn, with the warning `RELATIVE_NOT_PLACED`. In a sequence diagram it places no node, and without `elements` it removes the stored `extensions.sequenceOffset`, as does `updateScene` with a new `layoutStrategy`, `diagramFamily` or `extensions.layoutHints`, so the next layout chooses it again (6.4). In every other family, both place the frames that hold nothing again too, and replace `extensions.emptyFrames`. Each node it places again is stored with `locked: false` (5.1). When every node, and every frame that holds nothing, lands where it already was, none that it places again has `locked: true`, and the canvas, its record and the offset come out the same, the edit changes nothing (12.4).

### 10.7 Constraints

`addConstraint` adds `constraint`, a constraint object (section 7), at the end of `constraints`. When it adds an `order` constraint whose two nodes are both placed and don't already stand in that relation, the reference engine unplaces both, and the next layout places them around the other nodes. Along the flow it places them in order. Across it, outside AWS and Google Cloud diagrams, they can keep their old order; an `autoLayout` without `elements` in the same envelope orders them, except in a diagram with no edges. Nodes already in order stay where they are. In a sequence diagram nothing moves, and in an org chart or network diagram, whose layouts ignore `order`, both are placed again but not in order.

When it adds an `align` across the flow of a layered layout and the constraint's placed nodes stand in different ranks, the reference engine places again the nodes out of line, in the rank most of them share, or all of them when no rank holds the most. An `align` that names a node whose position the same envelope writes places nothing again. Neither does one in a stack of layers or in an AWS, Google Cloud, network, org chart or sequence diagram.

`removeConstraint` removes the constraint whose `id` is the operation's `id`. Removing an ID no constraint has changes nothing.

### 10.8 The scene

`updateScene` changes the document's scene-level fields. Every field is optional, and an absent field is left as it is.

| Field | Effect |
|---|---|
| `title` | Replaces `scene.title`. |
| `brief` | Replaces `scene.brief` (up to 1,000 characters); `null` removes it. |
| `lang` | Replaces `scene.lang`; `null` removes it. |
| `theme` | Replaces `theme`: `clean`, `dark`, `blueprint` or `sketch`. `clean` removes it (3.5, 11); `null` is invalid. |
| `canvas` | Merged into `scene.canvas`: `width`, `height`, `background`, `grid` and `snap`; a `background` of `null` removes it. Another key is invalid. |
| `palette` | Merged into `palette`, color by color; `null` removes the palette. |
| `styles` | Merged into `styles`: each named style given replaces the one with that name. |
| `assets` | Merged into `assets`: each entry given replaces the one with that ID; `null` removes it. |
| `layoutStrategy` | Replaces `layoutStrategy`; `null` removes it. |
| `diagramFamily` | Replaces `diagramFamily`; `null` removes it. |
| `extensions` | Sets keys of the document's `extensions` (8), only `autonumber`, `showLifelineFeet`, `autoGroup` and `layoutHints`: each key given replaces its value whole, and `null` removes it. Every other key of the document's `extensions` stays as it is, and an envelope that names one is invalid. |

A `layoutStrategy`, `diagramFamily` or `extensions.layoutHints` that differs from the current one, including its removal, lays the document out again as `autoLayout` without `elements` does (10.6), in the family the document has after the edit. A new `theme` moves nothing. Sending the current value again changes nothing.

### 10.9 History

`restoreRevision` makes the next version's content equal to an earlier version's. It MUST be the only operation in its envelope. Give exactly one of:

- `revision`, a revision number, 1 or more;
- `asOf`, a date (`2026-06-30`, meaning the end of that day in UTC) or an ISO 8601 timestamp with an offset (`2026-06-30T14:00:00Z`), meaning the version that was current at that instant.

The restored content is the earlier version's exactly, node positions included. History isn't rewritten: the versions in between stay as they were (section 12).

## 11. The stored form

The reference engine stores documents with their defaults written in, and returns them that way. A document read back can differ from the one sent:

- `shape` is set on every node (5.2), `textStyle` on every node and text element (5.2, 5.6), and `zIndex` on every element (5.1). An edge has a `textStyle` only when its author set one (5.3).
- `locked` (false), `visible` (true), `metadata` (`{}`) and `extensions` (`{}`) are set on every element.
- Every node has an absolute or relative `layout`. A node sent without one has `{ "mode": "absolute", "x": 0, "y": 0, "width": 150, "height": 60 }` until it is placed, and then its box (6.4). The shorthand becomes a `layout`, absolute layouts get `rotation` (0) and `autoSize` (`none`), and relative layouts get `place.gap` (0).
- Edges get `edgeType` (`default`) and `waypoints` (`[]`). An arrowhead its `edgeType` (or the document's AWS or Google Cloud groups and icons) gives isn't stored, whether it was sent or not (5.3).
- Frames get `containerType` (`generic`), and groups get `layout` with `padding` (0), `titleBar` (0) and `autoResize` (false). A frame sent without a `layout` stays without one. A document that carries `autoSize: "children"` on a frame's absolute `layout`, a value the schema doesn't list, is read as if that frame had none.
- `scene` gets `units` (`px`), a `canvas` with `width`, `height`, `grid` (0) and `snap` (false), `viewport` (`originX` 0, `originY` 0, `zoom` 1), `defaults` and `metadata.tags`.
- The document gets `styles` (`{}`), `assets` (`{}`), `constraints` (`[]`) and `extensions` (`{}`). A `theme` of `clean`, the default, is dropped, and `layoutStrategy`, `diagramFamily`, `palette` and `theme` written inside `scene` are moved to the top level; one set in both places keeps the top level's value.
- ER columns written with `key` get `pk` or `fk` instead (5.2). In named styles, `color` becomes `textColor`.
- A `<br>`, `<br/>` or `<br />` (in any case, or `</br>`) in a node's or edge's `label`, a node's `description` and `technology`, an edge's `stepText`, a frame's or group's `title` or a text element's `text` is saved as `\n`, and the spaces and tabs beside it, and one newline right after it, are dropped. No other tag, entity or Markdown changes, and a backslash and an n written as two characters stays. A `fragment` frame's `title` and guards, ER column names and types, and `scene`'s `title`, `description` and `brief` are kept as written.
- A node's `description` or `technology` that is empty or only white space, once its `<br>` tags are newlines, is dropped.
- `scene.lang` is in its canonical form: `zh-hant` becomes `zh-Hant`, and `JA` becomes `ja`.
- `scene.extensions` and `computed` are dropped.

What the engine infers for ER edge ends (5.3) isn't stored.

## 12. Versions

### 12.1 Numbering

A stored diagram has a history of versions numbered from 1. Storing a new diagram makes version 1. Each edit that changes the diagram makes the next number. An edit never changes an existing version: going back to earlier content makes a new version (10.9).

### 12.2 The base version

`baseRevision` names the version the edit was planned against. An implementation MUST NOT apply an edit to any other version.

When `baseRevision` names the current version, the edit applies to it. When it isn't, the reference engine applies the edit to version `baseRevision` instead and compares the result with the current version:

- If the result is the current content, the edit is already there, most often because an earlier attempt of the same edit landed. The edit succeeds, makes no version, and returns the current version. Where the engine placed nodes is left out of this comparison, so a retry still matches when its nodes were placed differently.
- Otherwise the edit is rejected as a conflict, with the code `REVISION_CONFLICT`, and nothing changes. Read the current version, plan the edit again against it, and send it with the new `baseRevision`.

A `baseRevision` above the current version is always a conflict. Versions are numbered from 1, so `baseRevision` is at least 1.

### 12.3 Retries with `requestId`

A `requestId` names one edit, and MUST be unique within its diagram. The reference engine records it with the version its edit made, for the life of the diagram, and checks it before `baseRevision`:

- When an edit with the same `requestId` already made a version, and the two edits are the same (the same `baseRevision`, `ops` and `message`), the retry returns that version and makes no new one.
- When the edits differ, the retry MUST be rejected, with the code `REQUEST_ID_REUSED`.

An edit that made no version records nothing, so its `requestId` stays free.

### 12.4 Edits that change nothing

An edit whose result has the same content as its base version makes no version. It succeeds and returns the current version. In the reference engine this covers edits that set fields to the values they have, an `autoLayout` that places every node, and every frame that holds nothing, where it was and leaves the canvas as it was, and a restore of the current content. An edit that changes a node's `locked` makes a version even when nothing else changes (5.1, 10.6).

Two documents have the same content when their stored forms (section 11), without `computed`, have the same canonical JSON under [RFC 8785](https://www.rfc-editor.org/rfc/rfc8785). The reference engine compares the SHA-256 hashes of those canonical forms.

## 13. Computed output

`computed` holds what an implementation worked out when it laid the document out. It is output, not input: the schema marks it `readOnly` and accepts any value for it. The reference engine keeps these fields in it, among others:

| Field | Meaning |
|---|---|
| `layout` | Each drawn element's box, by element ID. |
| `canvas` | The canvas as a box: `x` and `y` are 0, or negative where a line or label reaches left of or above 0, and `width` and `height` run from there. |
| `edgePaths` | Each edge's path by ID: its `points` (at least two), and where its label goes (`labelPosition`, `labelWidth`, `labelHeight`). `router` is `polyline` or `curved`, and a curved path's `control` is its control point (`M points[0] Q control points[1]`); `cornerRadius` rounds the path's corners, and when edges join one trunk into a shared port, the edge whose last leg is the trunk carries `junctions`, every point where the joined lines branch, each drawn as a dot, and `isFanInFeeder` marks the others, which end on the trunk with no arrowhead. Where a plain decision's branches (any decision diamond but the `workflow.*` types) share a vertex, one of them carries each point where their shared line splits in `junctions` too, and in an architecture, entity-relationship or network diagram or one without a family, so does one of the edges drawn alike that leave one point (or end at one point) at each point where they fork: a crossing carries none. |
| `diagnostics` | The diagnostics of that layout (9.3). |

The boxes in `computed.layout` are where the elements were drawn. They can differ from the stored sizes (6.5) wherever no size is stored: a growth of 1 px or less, a node sized by `autoSize: "content"`, a node that docks on a smaller box than it draws, a Google Cloud card drawn as a stack (`style.multiple`), a sequence node, a node with a relative `layout`, and a node in a version stored before drawn sizes were stored. The reference engine adds no offset to a node's coordinates: an element is drawn where its coordinates put it, negative ones included. Where a line or label reaches left of or above 0, the canvas starts there (3.2).

The reference engine ignores a document's `computed` without checking it, and works it out again each time it lays the document out. It leaves `computed` out of content comparisons (12.4) and out of the documents it returns. A frame whose `layout` has `autoSize: "children"` (section 11) is read the same way: as if it had none.

## 14. The reference implementation

Zindex runs the reference implementation of DSP as a hosted service. Its engine validates documents, lays them out, draws them, applies edits and keeps every version. Its layout and drawing algorithms aren't part of this spec, and the engine and the service are closed source. The schemas it validates against are the files in this repository, served at their `$id` URLs.

The service's own documentation, which covers its API, limits and rendering, is at <https://zindex.ai/docs/>.
