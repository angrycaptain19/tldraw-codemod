# tldraw Version Changelog Summary (v4.0 → v4.5)

## v4.0.0 — Breaking Changes
- CSS variables require `--tl-` prefix
- `Geometry2D.isLabel` → `excludeFromShapeBounds`
- `open-url` event: `.url` → `.destinationUrl`
- Arrow shapes: `.props.text` → `.props.richText`
- `@tldraw/ai` module removed
- Style panel redesign, toolbar CSS class changes
- Custom event handlers require `editor.markEventAsHandled()`
- License key required for production deployments

## v4.1.0 — No Breaking Changes
- Deprecated: `TLHandle.canSnap` → `snapType: 'point' | 'align'`
- New: `embedOnPaste`, `hideInMinimap`, `localStorageAtom`

## v4.2.0 — TipTap Upgrade
- Breaking: TipTap v2 → v3 (affects custom rich text extensions)
- Removed: Excalidraw embed definition
- New: `Editor.setTool()`, `Editor.removeTool()`, `createBookmarkFromUrl()`
- Fix: v4.2.1 restored CJS builds

## v4.3.0 — Type System Overhaul
- Breaking: Custom shape types must use `TLGlobalShapePropsMap` module augmentation
- Breaking: Draw shape `.points` → `.path` (base64-encoded)
- Removed: `DefaultTopPanel`, `TextDirection` exports
- Deprecated: `TLSocketRoom.initialSnapshot/onDataChange/updateStore` → `storage` param
- Deprecated: `editor.inputs` direct property access → getter methods
- New: `InputsManager`, freehand stroke exports, `SQLiteSyncStorage`

## v4.4.0 — API Cleanup
- Breaking: `editor.spatialIndex` removed from public API
- Deprecated: `cameraOptions`/`textOptions`/`deepLinks` props → `options` object
- Deprecated: `fromShapeType`/`toShapeType` → `fromShape`/`toShape` in `canBind`
- New: `TldrawUiSelect` components, `ShapeUtil.getIndicatorPath()`, scribble sessions

## v4.5.0 — Configuration Pattern
- Deprecated: `EmbedShapeUtil.setEmbedDefinitions()` → `.configure()`
- Deprecated: `<Tldraw embeds={...} />` → `EmbedShapeUtil.configure()`
- Changed: TS enums → const objects (`MigrationFailureReason`, `PORTRAIT_BREAKPOINT`)
- New: `Geometry2d.ignoreHit()`, `sanitizeSvg()`, `Editor.resizeToBounds()`
