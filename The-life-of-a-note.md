## Representation

A note, logically, is a structure having the following properties:

```javascript
{
  id: 1,
  title: "My note title",
  body: "My note body in Markdown.",
  dateCreated: 1488777998,
  dateDue: 1488777999,
  notDone: 1
}
```

The file `note.js` contains the code for the renderer process of a note. It has a global variable named `thisNote` which is the note that the renderer corresponds to (and is responsible for). 

## Maintenance 

When the app launches, the main process will create a new `BrowserWindow` which loads `note.html` for every undone note in the database. Then, the main process sends information about each note (such as the note object, and the positions, heights, and widths of the note window) to each note window by sending them a message via the window's `webContents`. 

The buttons on the top-right corner of any note window are responsible for managing notes.

- __Edit__ toggles between editing mode and preview mode. When the user switches from editing mode to preview mode, the note's renderer process (i.e., `note.js`) commits the edits by sending the `na:update(Note):Promise` message to the main process. 
- __Add__ creates a new note. This is done by `note.js` sending a message `na:create(): Unit` to the main process. The `note.js` of the caller note does not expect any feed back. Anything that belongs to the new note will be handled by the `note.js` of that new note. 
- __Delete__ deletes the note that the button belongs to. The `note.js` of the note sends a message `na:delete(id)` to the main process.

