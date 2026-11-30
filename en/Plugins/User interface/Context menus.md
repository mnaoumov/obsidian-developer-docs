If you want to open up a context menu, use [[Menu|Menu]]:

The following example opens a menu of the five most recently modified notes:

```ts
import { Keymap, Menu, Plugin } from 'obsidian';

export default class ExamplePlugin extends Plugin {
  async onload() {
    this.addRibbonIcon('dice', 'Open menu', (event) => {
      const recentNotes = this.app.vault.getMarkdownFiles()
        .sort((a, b) => b.stat.mtime - a.stat.mtime)
        .slice(0, 5);

      const menu = new Menu();

      for (const note of recentNotes) {
        menu.addItem((item) =>
          item
            .setTitle(note.basename)
            .setIcon('document')
            .onClick((evt) => {
              // Ctrl-click (Cmd-click on macOS) opens the note in a new tab.
              void this.app.workspace.getLeaf(Keymap.isModEvent(evt)).openFile(note);
            })
        );
      }

      menu.showAtMouseEvent(event);
    });
  }
}
```

[[showAtMouseEvent|showAtMouseEvent()]] opens the menu where you clicked with the mouse. The `onClick()` callback receives the mouse or keyboard event that chose the item, so it can react to the modifier keys the user held.

> [!tip]
> If you need more control of where the menu appears, you can use `menu.showAtPosition({ x: 20, y: 20 })` to open the menu at a position relative to the top-left corner of the Obsidian window.

For more information on what icons you can use, refer to [[Plugins/User interface/Icons|Icons]].

You can also add an item to the file menu, or the editor menu, by subscribing to the `file-menu` and `editor-menu` workspace events:

![[context-menu-positions.png]]

```ts
import { Plugin, TFile } from 'obsidian';

export default class ExamplePlugin extends Plugin {
  async onload() {
    this.registerEvent(
      this.app.workspace.on('file-menu', (menu, file, source, leaf) => {
        // `leaf` is the view the menu was opened from, and it's missing when the
        // menu doesn't belong to a view. `source` names the menu; a link's menu
        // already offers "Open to the right".
        if (!leaf || source === 'link-context-menu' || !(file instanceof TFile)) {
          return;
        }

        menu.addItem((item) => {
          item
            .setTitle('Open in a split 👈')
            .setIcon('document')
            .onClick(async (evt) => {
              // Shift splits below instead of to the right.
              const direction = evt.shiftKey ? 'horizontal' : 'vertical';
              await this.app.workspace.createLeafBySplit(leaf, direction).openFile(file);
            });
        });
      })
    );

    this.registerEvent(
      this.app.workspace.on("editor-menu", (menu, editor, view) => {
        const file = view.file;
        if (!file) {
          return;
        }

        menu.addItem((item) => {
          item
            .setTitle('Insert file name 👈')
            .setIcon('document')
            .onClick((evt) => {
              // Shift inserts the full path instead of the name.
              editor.replaceSelection(evt.shiftKey ? file.path : file.name);
            });
        });
      })
    );
  }
}
```

For more information on handling events, refer to [[Events]].
