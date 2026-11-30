The [[Reference/TypeScript API/Editor|Editor]] class exposes operations for reading and manipulating an active Markdown document in edit mode.

If you want to access the editor in a command, use the [[Commands#Editor commands|editorCallback]].

If you want to use the editor elsewhere, you can access it from the active view:

```ts
const view = this.app.workspace.getActiveViewOfType(MarkdownView);

// Make sure the user is editing a Markdown file.
if (view) {
	const cursor = view.editor.getCursor();

	// ...
}
```

> [!note]
> Obsidian uses [CodeMirror](https://codemirror.net/) (CM) as the underlying text editor, and exposes the CodeMirror editor as part of the API. `Editor` serves as an abstraction to bridge features between CM6 and CM5 (legacy editor, only available on desktop). By using `Editor` instead of directly accessing the CodeMirror instance, you ensure that your plugin works on both platforms.

## Insert text at cursor position

The [[replaceRange|replaceRange()]] method replaces the text between two cursor positions. If you only give it one position, it inserts the new text between that position and the next.

The following command inserts the note's date at the cursor position. In a daily note named after its date, that's the date in the name. In any other note, it's today's date. The second argument, `ctx`, is the view or embed the editor belongs to, which tells you the note:

```ts
import { Editor, MarkdownFileInfo, MarkdownView, moment, Plugin } from 'obsidian';

export default class ExamplePlugin extends Plugin {
  async onload() {
    this.addCommand({
      id: 'insert-note-date',
      name: 'Insert the note\'s date',
      editorCallback: (editor: Editor, ctx: MarkdownView | MarkdownFileInfo) => {
        const noteDate = moment(ctx.file?.basename, 'YYYY-MM-DD', true);
        const date = noteDate.isValid() ? noteDate : moment();

        editor.replaceRange(
          date.format('YYYY-MM-DD'),
          editor.getCursor()
        );
      },
    });
  }
}
```

![[editor-todays-date.gif]]

## Replace current selection

If you want to modify the selected text, use [[replaceSelection|replaceSelection()]] to replace the current selection with a new text.

The following command reads the current selection and converts it to uppercase. With nothing selected, it tells the user which note it looked in:

```ts
import { Editor, MarkdownFileInfo, MarkdownView, Notice, Plugin } from 'obsidian';

export default class ExamplePlugin extends Plugin {
  async onload() {
    this.addCommand({
      id: 'convert-to-uppercase',
      name: 'Convert to uppercase',
      editorCallback: (editor: Editor, ctx: MarkdownView | MarkdownFileInfo) => {
        const selection = editor.getSelection();

        if (!selection) {
          new Notice(`Nothing is selected in ${ctx.file?.name ?? 'this editor'}.`);
          return;
        }

        editor.replaceSelection(selection.toUpperCase());
      },
    });
  }
}
```

![[editor-uppercase.gif]]
