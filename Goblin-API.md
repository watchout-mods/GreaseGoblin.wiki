Each script (*Goblin*) gets passed a `self` variable plus all arguments from the originating event (For the `[Execute]` button the first and only additional parameter after `self` is `"EXECUTE"` and `OnLoad` gets `"LOAD"`) in the special Ellipsis (`...`) parameter.

`self` is a table that stays defined and is not changed as long as the Game runs and the Code is not changed. This means you **can** store some data in there. You can not (yet) store it across sessions (there is no place reserved in a saved variable yet).

The `self` table contains a few default fields:

* **`Code`** - This is the source code of the script. Changing it does not reflect on the actual script, so consider it read-only (this may change in the future)
* **`Frame`** - This is the frame used for catching the events. Each *Goblin* gets its own frame, so you can mess it up however you like...
* **`Function`** - This is the actual function that is generated from the source code. You *can* replace this, if you have something special planned...
* **`Metadata`** - This is a table containing all unrecognised metadata from the initial comment lines