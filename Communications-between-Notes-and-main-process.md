This page summarizes the IPC between the main process and the note renderer processes.

To simply notation, we use `msg-name(input): output` to refer to a message than can be sent as follows

```javascript
ipcSender.send('msg-name', input)
```

and received as follows

```javascript
ipcReceiver.on('msg-name', output)
```

## Note Actions

All messages belonging to this category will bear the prefix `na:`, meaning **n**ote **a**ctions. 

### CRUD
The note renderer process can create, read, update, and delete notes as follows:

- `na:create(): Unit` asks the main process to create a new Note window. The new note will have the following properties:

  ```javascript
  {
    id: 123,                // determined by the database
    title: "",
    body: "",
    dateCreated: 12635467,  // current time
    dateDue: null,          // reminder feature is not implemented yet
    notDone: 1              // a new note is "not done" by definition
  }
  ```

- `na:update(Note): Promise` asks the main process to update an existing note. The caller should use `.then()` to handle successful or failed updates. 

- `na:delete(id): Promise` asks the main process to delete a note. The caller should use `.then()` to handle a successful or failed deletion. 


## Application State Maintenance

Messages prefixed by `ui:` are for managing user interface states. 

### Note GUI Properties

- `ui:update-note-layout(noteId, {x, y, width, height}): Unit`: asks the main process to update the information about a note window that represents the note with `noteId`. This is needed for the app to remember where the user has put the note on screen and the width and height of the note window.

