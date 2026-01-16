# prd: Markdown Editing Support for TextArea Tag

## Problem
Annotators working on LLM training data curation cannot edit Markdown content directly in Label Studio. They must copy content to external editors, make changes, and paste back—breaking the workflow and risking errors. This significantly impacts productivity for content refinement tasks.

## Proof of Concept (PoC)
Working implementation: https://github.com/Zenobia2222/PR-LS/tree/feat/textarea-with-markdown

### Demo
<!-- Demo GIF will be added here after recording -->
![Markdown Editor Demo](PLACEHOLDER_DEMO_URL)

*Watch the demo above to see: syntax highlighting, Edit/Split toggle, real-time stats, and seamless submission. ☝️*

### Quick Start
Simply add `markdown="true"` to your TextArea tag:

![Configuration Example](PLACEHOLDER_CONFIG_SCREENSHOT)

```xml
<View>
  <Text name="doc" value="$text"/>
  <TextArea 
    name="content"
    markdown="true"    ← Add this line
    editable="true"
  />
</View>
```

## User Stories

**As an annotator**, I want to edit Markdown text directly with syntax highlighting, so I can refine content without switching to external tools.

**As an annotator**, I want to toggle between Edit and Split (preview) modes, so I can verify the rendered output before submitting.

## Acceptance Criteria

- [x] CodeMirror editor with Markdown syntax highlighting
- [x] Edit/Split view mode toggle preserves content
- [x] Real-time character and word count display
- [x] `Shift+Enter` submits (consistent with existing TextArea)
- [x] Works with existing TextArea attributes (`editable`, `perRegion`, `rows`, etc.)
- [x] Backward compatible (defaults to `false`)
- [x] Unit tests + E2E tests (192 lines, ≥80% coverage)
- [x] Documentation updated

## Technical Details

**Implementation**: Reuses existing Label Studio components (CodeMirror via `react-codemirror2`, existing Markdown renderer, MobX state management). No backend changes needed.

**Dependencies**: Using existing `codemirror` (v5.x) and `react-codemirror2` (v7.x).

**Performance**: Only loads when `markdown="true"`. Tested with 10,000+ character documents without issues.