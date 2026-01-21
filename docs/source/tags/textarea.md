---
title: TextArea
type: tags
order: 427
meta_title: Textarea Tag for Text areas
meta_description: Customize Label Studio with the TextArea tag to support audio transcription, image captioning, and OCR tasks for machine learning and data science projects.
---

The `TextArea` tag is used to display a text area for user input. Use for transcription, paraphrasing, or captioning tasks.

Use with the following data types: audio, image, HTML, paragraphs, text, time series, video.

{% insertmd includes/tags/textarea.md %}

### Example

Basic labeling configuration to display only a text area

```html
<View>
  <TextArea name="ta"></TextArea>
</View>
```
### Example

You can combine the `TextArea` tag with other tags for OCR or other transcription tasks

```html
<View>
  <Image name="image" value="$ocr"/>
  <Labels name="label" toName="image">
    <Label value="Product" background="#166a45"/>
    <Label value="Price" background="#2a1fc7"/>
  </Labels>
  <Rectangle name="bbox" toName="image" strokeWidth="3"/>
  <TextArea name="transcription" toName="image" editable="true" perRegion="true" required="true" maxSubmissions="1" rows="5" placeholder="Recognized Text" displayMode="region-list"/>
</View>
```
### Example

You can keep submissions unique.

```html
<View>
  <Audio name="audio" value="$audio"/>
  <TextArea name="genre" toName="audio" skipDuplicates="true" />
</View>
```

### Markdown Editor

You can enable a markdown editor for rich text formatting with syntax highlighting and live preview. When `markdown="true"`, the editor uses CodeMirror with Markdown syntax highlighting and includes a split-view mode for real-time preview.

```html
<View>
  <Text name="text" value="$text"/>
  <TextArea
    name="edited_content"
    toName="text"
    markdown="true"
    editable="true"
    placeholder="Edit markdown content..."
  />
</View>
```

#### Markdown Editor Features

- **Syntax Highlighting**: Markdown syntax is highlighted in the editor
- **Live Preview**: Toggle between "Edit" and "Split" modes for side-by-side preview
- **Keyboard Shortcuts**:
  - `Shift+Enter`: Submit current content
  - `Ctrl/Cmd+B`: Bold - Wrap selection with `**text**`
  - `Ctrl/Cmd+I`: Italic - Wrap selection with `*text*`
  - `Ctrl/Cmd+K`: Link - Insert `[text](url)` format
  - `Ctrl/Cmd+\``: Inline code - Wrap selection with `` `code` ``
  - `Ctrl/Cmd+Z`: Undo
  - `Ctrl/Cmd+Shift+Z`: Redo
  - `Ctrl/Cmd+F`: Find
  - `Ctrl/Cmd+/`: Toggle comment
- **Stats Display**: Character and word counts update in real-time

#### Parameters

The `TextArea` tag accepts the following parameters related to markdown editing:

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `markdown` | `boolean` | `false` | Enable markdown editor mode with syntax highlighting and preview |
| `rows` | `number` | `10` | Number of rows for the editor (minimum 3) |
| `placeholder` | `string` | `"Enter markdown text..."` | Placeholder text shown when editor is empty |

#### Related

- [Markdown View tag](../tags/markdown): For displaying rendered markdown content
- [Text tag](../tags/text): For displaying text data
