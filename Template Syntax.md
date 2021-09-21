# Template Syntax Manual

## General

### Text

Default: `{{Text.Full}}`

- `{{Text.Process}}`: Process text to fix some common OCR flaws, [will be exposed](https://github.com/aidenlx/marginnote-companion/issues/2)
- `{{Text.Full}}`：Convert RTF(Bold/Itailic...) to Markdown (only work on [comment](#comments))
- `{{Text.Plain}}`：Convert RTF(Bold/Itailic...) to plain text (only work on [comment](#comments))

Options can be chained: `{{Text.Full.Process}}`

### Link

- `{{Link.Url}}`：`marginnote3app://note...`
- `{{Link.Bare}}`：`<marginnote3app://note...>`
- `{{Link.Inline}}`: `[](marginnote3app://note...)`
- `{{Link.Ref}}`: `[][label]`
  - insert `[label]: marginnote3app://note...` at the end of note

### Excerpt

Default: based on note setting in MarginNote

- `{{Excerpt.Process}}`: Process text to fix some common OCR flaws, [will be exposed](https://github.com/aidenlx/marginnote-companion/issues/2)
- `{{Excerpt.TextFirst}}`: Force text excerpt first, ignore note setting
- `{{Excerpt.PicFirst}}`: Force picture excerpt first, ignore note setting

Options can be chained: `{{Excerpt.TextFirst.Process}}`

## Selection

| Placeholder     |                                                                   |
| --------------- | ----------------------------------------------------------------- |
| `{{Selection}}` | Selected text ([options](#text))                                  |
| `{{FilePath}}`  | Document path in MarginNote (including folder name and extension) |
| `{{DocTitle}}`  | Document name in MarginNote (extension not included)              |

## Note

Note are rendered with three templates based on MarginNote data structure: [Note Body](#note-body), [Merged Notes](#merged-notes) and [Comments](#comments).

![template - marginnote map](assets/note-template.png)

- Blue ones are rendered with [Merged Notes](#merged-notes)
- Green ones are rendered with [Comments](#comments)

### Note Body

| Placeholder                                      |                                                                                                                       |
| ------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------- |
| `{{RawTitle}}`<br/>`{{Title}}`<br/>`{{Aliases}}` | [check here for details](#title)                                                                                      |
| `{{Excerpt}}`                                    | Excerpt text and/or picture from document ([options](#excerpt))                                                       |
| `{{> Comments}}`                                 | Note content other than title and excerpt, including [merged note](#merged-notes) and [text/paint comment](#comments) |
| `{{Link}}`                                       | Backlink to the original note in MarginNote ([options](#link))                                                        |
| `{{Created}}`                                    | Create Time                                                                                                           |
| `{{Modified}}`                                   | Last Modified Time                                                                                                    |
| `{{FilePath}}`                                   | Document path in MarginNote (including folder name and extension)                                                     |
| `{{DocTitle}}`                                   | Document name in MarginNote (extension not included)                                                                  |

Utils:

- `{{> CmtBreak}}`: Line break when `{{> Comments}}` is not empty

#### Title

Source title: `title0;title1；title2`

- `{{RawTitle}}`: Produce `title0;title1；title2`
- `{{Title}}`: Produce `title0`
- `{{Aliases}}`: Produce `[title1,title2]` (empty if no alias exists)

### Merged Notes

| Placeholder   |                                                                 |
| ------------- | --------------------------------------------------------------- |
| `{{Excerpt}}` | Excerpt text and/or picture from document ([options](#excerpt)) |
| `{{Link}}`    | Backlink to the original note in MarginNote ([options](#link))  |

### Comments

This section is used to specify how comments are rendered (including both the comments of the selected note and those from merged notes)

Generally, a comment entry can be a link (manual link to other MarginNote notes), text comment, or picture/paint comment.

- due to MarginNote 3 API restriction, handwrittings can not be exported, only picture inserted to note can be exported

| Placeholder   |                                                                               |
| ------------- | ----------------------------------------------------------------------------- |
| `{{.}}`       | Default, use default output based on comment type (link/text/paint)           |
| `{{Link}}`    | Link to other MarginNote notes ([options](#link))                             |
| `{{Text}}`    | Content of text comment, can be rich formatted ([options](#text))             |
| `{{Process}}` | Produce processed text when being one, use default output otherwise           |
| `{{Media}}`   | Content of picture comment                                                    |
| `{{SrcLink}}` | Link to Merged Note/ Manual link to other MarginNote notes ([options](#link)) |

## TOC

| Placeholder    |                                                                                                                                     |
| -------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `{{Summary}}`  | Text content for each note ([options](#summary))                                                                                    |
| `{{Query}}`    | Util to encode data to [query string](https://en.wikipedia.org/wiki/Query_string), page info is include in here ([options](#query)) |
| `{{Link}}`     | Backlink to the original note in MarginNote ([options](#link))                                                                      |
| `{{FilePath}}` | Document path in MarginNote (including folder name and extension)                                                                   |
| `{{DocTitle}}` | Document name in MarginNote (extension not included)                                                                                |
| `{{DocMd5}}`   | Document's unique id ([what is md5](https://en.wikipedia.org/wiki/MD5))                                                             |

### Query

| Options    |                                                                                                                                                  |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `Encode`   | Enable [URL Encode](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/encodeURIComponent))                           |
| `Page`     | Page info, compatible with [Obsidian's PDF page embed](https://help.obsidian.md/How+to/Embed+files#Embed+attachments) (`![[some.pdf#page=1,2]]`) |
| `FilePath` | -> `file-path=...`, Document path in MarginNote (including folder name and extension)                                                            |
| `DocTitle` | -> `doc-title=...`, Document name in MarginNote (extension not included)                                                                         |
| `DocMd5`   | -> `doc-md5=...`, Document's unique id ([what is md5](https://en.wikipedia.org/wiki/MD5))                                                        |

Options can be chained: `{{Query.Page.DocTitle}}` -> `page=1,2&doc-title=...`

### Summary

Default Priority: Title > Excerpt > AllText (title + excerpt + comments)

- `{{Summary.Title}}`, `{{Summary.Excerpt}}`, `{{Summary.AllText}}`: produce only selected content, empty if not available
