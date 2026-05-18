# Phase 6 – Diagnostics and Polish

## Goals

Complete the diagnostics system, refine the UI, and ensure the application is production-ready.

## Deliverables

### Diagnostic Export
- "Download Diagnostic Report" button always available during/after analysis
- Exports complete JSON as described in logging documentation

### Diagnostic Viewer (`#/diagnostics`)
- File drag-and-drop or picker
- Full analysis reproduced in read-only mode
- Structured log panel alongside
- Filter by criterion, level, text

### UI Polish
- Information (ℹ) buttons throughout with specification explanations
- Consistent error states and empty states
- Accessibility audit (keyboard navigation, screen reader labels)
- Loading skeletons

### i18n Completion
- All translation keys filled in for EN and ES
- PDF export verified in both languages

### Performance
- Lazy loading for large static JSON assets (Table 4, Table 9)
- Bundle size analysis and optimisation if needed

## Acceptance Criteria

- [ ] Diagnostic export downloads correctly
- [ ] Diagnostic viewer reproduces session accurately
- [ ] Log viewer filters work
- [ ] All i18n keys translated in EN and ES
- [ ] No console errors or warnings in production build
- [ ] Lighthouse score ≥ 80 (performance, accessibility)
- [ ] Build and deploy succeed