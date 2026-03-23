# tldraw 4.x Migration Patterns

Complete catalog of code transformations required for migrating from tldraw v4.0 to v4.5.

---

## A-001: CSS Variable Prefix

**Versions affected:** v4.0+
**Category:** A (Auto-fix)

All tldraw CSS custom properties now use the `--tl-` prefix.

**Before:**
```css
.my-canvas {
  background: var(--color-background);
  padding: var(--space-4);
  font-family: var(--font-body);
  color: var(--color-text);
  border: 1px solid var(--color-muted-1);
}
```

**After:**
```css
.my-canvas {
  background: var(--tl-color-background);
  padding: var(--tl-space-4);
  font-family: var(--tl-font-body);
  color: var(--tl-color-text);
  border: 1px solid var(--tl-color-muted-1);
}
```

**Detection pattern:** `var(--color-`, `var(--space-`, `var(--font-`, `var(--radius-`, `var(--layer-`
**Replacement:** Add `tl-` after `--`

---

## A-002: Arrow Text → RichText

**Versions affected:** v4.0+
**Category:** A (Auto-fix)

Arrow shapes now use `richText` instead of `text` for their label content.

**Before:**
```tsx
const label = arrow.props.text
editor.updateShape({ id: arrow.id, type: 'arrow', props: { text: 'Hello' } })
```

**After:**
```tsx
const label = arrow.props.richText
editor.updateShape({ id: arrow.id, type: 'arrow', props: { richText: 'Hello' } })
```

**Detection pattern:** `\.props\.text` on arrow shape references, `props: { text:` in arrow `updateShape`/`createShape` calls
**Note:** Must be careful to only transform arrow shapes, not other shapes that legitimately use `.props.text`.

---

## A-003: Open-URL Event Property

**Versions affected:** v4.0+
**Category:** A (Auto-fix)

**Before:**
```tsx
editor.on('open-url', (event) => {
  window.open(event.url, '_blank')
})
```

**After:**
```tsx
editor.on('open-url', (event) => {
  window.open(event.destinationUrl, '_blank')
})
```

**Detection pattern:** `open-url` event handler accessing `.url`
**Replacement:** `.url` → `.destinationUrl` within open-url handlers

---

## A-004: TLHandle canSnap → snapType

**Versions affected:** v4.1+
**Category:** A (Auto-fix)

**Before:**
```tsx
const handle: TLHandle = {
  id: 'my-handle',
  type: 'vertex',
  canSnap: true,
  x: 0,
  y: 0,
}
```

**After:**
```tsx
const handle: TLHandle = {
  id: 'my-handle',
  type: 'vertex',
  snapType: 'point',
  x: 0,
  y: 0,
}
```

**Detection pattern:** `canSnap:\s*(true|false)`
**Replacement:** `canSnap: true` → `snapType: 'point'`, `canSnap: false` → remove property

---

## A-005: Editor Inputs Getter Migration

**Versions affected:** v4.3+
**Category:** A (Auto-fix)

Direct property access on `editor.inputs` is deprecated in favor of getter methods.

**Before:**
```tsx
const point = editor.inputs.currentPagePoint
const shift = editor.inputs.shiftKey
const alt = editor.inputs.altKey
const ctrl = editor.inputs.ctrlKey
const velocity = editor.inputs.pointerVelocity
```

**After:**
```tsx
const point = editor.inputs.getCurrentPagePoint()
const shift = editor.inputs.getShiftKey()
const alt = editor.inputs.getAltKey()
const ctrl = editor.inputs.getCtrlKey()
const velocity = editor.inputs.getPointerVelocity()
```

**Detection pattern:** `editor.inputs.currentPagePoint`, `editor.inputs.shiftKey`, etc.
**Replacement:** Add `get` prefix and `()` suffix, capitalize first letter of property name

---

## A-006: Spatial Index Removal

**Versions affected:** v4.4+
**Category:** A (Auto-fix)

**Before:**
```tsx
const shapes = editor.spatialIndex.getShapesAtPoint(point)
const shape = editor.spatialIndex.getShapeAtPoint(point)
```

**After:**
```tsx
const shapes = editor.getShapesAtPoint(point)
const shape = editor.getShapeAtPoint(point)
```

**Detection pattern:** `editor.spatialIndex.`
**Replacement:** Remove `.spatialIndex` — methods are now directly on `editor`

---

## A-007 / A-008 / A-009: Component Props → Options Object

**Versions affected:** v4.4+
**Category:** A (Auto-fix)

**Before:**
```tsx
<Tldraw
  cameraOptions={{ isLocked: true }}
  textOptions={{ measureFn: customMeasure }}
  deepLinks={true}
/>
```

**After:**
```tsx
<Tldraw
  options={{
    camera: { isLocked: true },
    text: { measureFn: customMeasure },
    deepLinks: true,
  }}
/>
```

**Detection pattern:** `cameraOptions={`, `textOptions={`, `deepLinks={` as JSX props on `<Tldraw` or `<TldrawEditor`
**Note:** If `options` prop already exists, merge into it rather than creating a duplicate.

---

## A-010: Binding Type Check Params

**Versions affected:** v4.4+
**Category:** A (Auto-fix)

**Before:**
```tsx
canBind(opts: { fromShapeType: string; toShapeType: string }) {
  return opts.fromShapeType === 'arrow'
}
```

**After:**
```tsx
canBind(opts: { fromShape: TLShape | { type: string }; toShape: TLShape | { type: string } }) {
  return opts.fromShape.type === 'arrow'
}
```

**Detection pattern:** `fromShapeType` or `toShapeType` in `canBind` method signatures
**Replacement:** Rename params and update access patterns

---

## A-011: Embed Definitions API

**Versions affected:** v4.5+
**Category:** A (Auto-fix)

**Before:**
```tsx
EmbedShapeUtil.setEmbedDefinitions(myDefinitions)
```

**After:**
```tsx
EmbedShapeUtil.configure({ embedDefinitions: myDefinitions })
```

---

## A-012: Tldraw Embeds Prop

**Versions affected:** v4.5+
**Category:** A (Auto-fix)

**Before:**
```tsx
<Tldraw embeds={myEmbedDefinitions} />
```

**After:**
```tsx
// Before the component renders:
EmbedShapeUtil.configure({ embedDefinitions: myEmbedDefinitions })

// In render:
<Tldraw />
```

---

## B-001: Geometry2D isLabel → excludeFromShapeBounds

**Versions affected:** v4.0+
**Category:** B (Guided)

**Before:**
```tsx
class MyGeometry extends Geometry2D {
  isLabel = true
}
```

**After:**
```tsx
class MyGeometry extends Geometry2D {
  excludeFromShapeBounds = true
}
```

---

## B-002: Event Propagation

**Versions affected:** v4.0+
**Category:** B (Guided)

Custom event handlers must now explicitly mark events as handled to prevent propagation.

**Before:**
```tsx
editor.on('pointer-down', (event) => {
  // handle the event
  doSomething(event)
})
```

**After:**
```tsx
editor.on('pointer-down', (event) => {
  doSomething(event)
  editor.markEventAsHandled()
})
```

---

## B-003: TipTap v2 → v3

**Versions affected:** v4.2+
**Category:** B (Guided)

If the project uses custom TipTap extensions or configurations, these must be updated following the TipTap v3 migration guide. Common changes:

- Extension API changes
- Plugin registration changes
- Node/mark spec changes

**Detection pattern:** imports from `@tiptap/core`, `@tiptap/extension-*`, `@tiptap/starter-kit`

---

## B-004: Custom Shape Type Declarations

**Versions affected:** v4.3+
**Category:** B (Guided)

**Before:**
```tsx
import { TLBaseShape } from 'tldraw'

type CardShape = TLBaseShape<'card', {
  w: number
  h: number
  title: string
}>

class CardShapeUtil extends ShapeUtil<CardShape> {
  static type = 'card' as const
  // ...
}
```

**After:**
```tsx
import { T, TLShape } from 'tldraw'

const CARD_SHAPE_TYPE = 'card' as const

const cardShapeProps = {
  w: T.number,
  h: T.number,
  title: T.string,
}

declare module 'tldraw' {
  interface TLGlobalShapePropsMap {
    [CARD_SHAPE_TYPE]: typeof cardShapeProps
  }
}

type CardShape = TLShape<typeof CARD_SHAPE_TYPE>

class CardShapeUtil extends ShapeUtil<CardShape> {
  static type = CARD_SHAPE_TYPE
  static props = cardShapeProps
  // ...
}
```

---

## B-005: Draw Shape Points → Path

**Versions affected:** v4.3+
**Category:** B (Guided)

**Before:**
```tsx
const points = segment.points // VecModel[]
```

**After:**
```tsx
import { getPointsFromDrawSegment } from 'tldraw'
const points = getPointsFromDrawSegment(segment)
```

**Detection pattern:** `.points` access on draw shape segments, `TLDrawShapeSegment`
**Note:** The `.path` property is now a base64-encoded string. Use the helper function for access.

---

## C-001: @tldraw/ai Removal

**Versions affected:** v4.0+
**Category:** C (User decision)

The `@tldraw/ai` package has been completely removed. Users must migrate to the tldraw agent starter kit.

**Detection pattern:** `from '@tldraw/ai'`, `require('@tldraw/ai')`, `"@tldraw/ai"` in package.json

---

## C-004: DefaultTopPanel Removal

**Versions affected:** v4.3+
**Category:** C (User decision)

**Detection pattern:** `import { DefaultTopPanel` or `import { ... DefaultTopPanel` from tldraw
**Action:** The component was moved internal. User must decide on replacement UI.

---

## C-006: TLSocketRoom Storage Migration

**Versions affected:** v4.3+
**Category:** C (User decision)

**Before:**
```tsx
const room = new TLSocketRoom({
  initialSnapshot: mySnapshot,
  onDataChange: (data) => saveToDb(data),
})
room.updateStore((store) => { /* ... */ })
```

**After:**
```tsx
import { SQLiteSyncStorage } from '@tldraw/sync'

const storage = new SQLiteSyncStorage(db)
const room = new TLSocketRoom({ storage })
// Use storage.transaction() instead of updateStore
```
