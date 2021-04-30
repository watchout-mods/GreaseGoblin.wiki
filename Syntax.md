For the perfectionists around here; the basic syntax is:

    '--' :space:* {key} space* ':' :space:* {value} :space:*

The first non-comment line stops markup parsing completely. This means that there should not be an empty line at the beginning of the file if you want some markup parsed. You can however invent your own fields, like `Author` or `Title` for example or any other line starting with `--`.

Any unrecognised keys are stored along with their value in the table `self.Metadata`.

Currently reserved keys are:

* `Name`: **(Reserved/NYI)**
* `OnEvent`: accepts any game event. You can have multiple `OnEvent` lines, each registering one single event
* `OnLoad`: possible values `(true)`. This script is run directly when loaded. The event passed is `LOAD`
* `Prototype`: possible values `(true)`. If true, this script is handled differently than a normal. On load-time it is run directly and its return value is saved as the main function.
* `Secure`: **(Reserved/NYI)** possible values `(true)`. If true, this script is run as secure code in WoW

NYI: Not-Yet-Implemented