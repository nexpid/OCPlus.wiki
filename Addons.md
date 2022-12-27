> This page is incomplete

<h1 align="center">Addons</h1>
<p align="center">OC+ provides an API for users to create custom addons. This page documents how to use such API and example usecases.</p>

# Usecases
[example.lua](https://github.com/Gabe616/OCPlus/blob/main/addons/example.lua)

## Addon Documentation
### `Addon :: object`
The Addon object
### `Addon.title :: string`
The Addon's visible title
### `Addon.description :: string`
The Addon's description
### `Addon.version :: float`
The Addon's version
### `Addon.author :: int`
The Addon's author user ID
### `Addon.settings :: Setting[]`
Array of Setting objects  
​  
### `Setting :: object`
The Setting object
### `Setting.name :: string`
Visual name of the setting
### `Setting.id :: string`
Hidden ID of the setting
### `Setting.type :: string`
The type of the setting
### `Setting.description :: string`
The description of the setting
### `Setting.choose? :: string?`
Available options for the setting.  
(Only used for the setting type `choose`)  
​  
### `Addon.data :: object`
An object of the Addon's save data (must be JSON friendly!)
### `Addon.run :: Runner`
Dictionary containing the Addon's runner functions  
​  
### `Runner :: object`
The Runner object. All runner functions are surrounded by `pcall()` and errors logged with `Util.error`.
### `Runner.start :: function`
The function that gets ran when the addon is enabled. This function is not required, but will throw a warning if not provided.  
Passed arguments:
- **[Util](#util--object)** — The Addon's Util object
### `Runner.update? :: function`
(optional) The function that gets ran when a setting is changed.  
Passed arguments:
- **[Util](#util--object)** — The Addon's Util object
- **key** — The Setting's ID that was changed.
### `Runner.input? :: function`
(optional) The function that gets ran when a key is pressed.  
Passed arguments:
- **[Util](#util--object)** — The Addon's Util object
- **input** — The InputObject
### `Runner.stop :: function`
The function that gets ran when the addon is disabled or the script is reloaded. This function is not required, but will throw a warning if not provided.  
Passed arguments:
- **[Util](#util--object)** — The Addon's Util object  
​  
### `Util :: object`
The Util object
### `Util.data :: object`
The [Addon.data](#addondata--object) object
### `Util.run :: Runner`
The [Addon.run](#addonrun--runner) object
### `Util.log :: function(message :: any)`
Logs a message to the console with the addon's name prepended.
### `Util.warn :: function(message :: any)`
Warns a message to the console with the addon's name prepended.
### `Util.error :: function(message :: any)`
Errors a message to the console with the addon's name prepended.
### `Util.addEvent :: function(id :: string, event :: RBXScriptConnection) => nil`
Used for safely registering addon-only events
### `Util.removeEvent :: function(id :: string) => RBXScriptConnection|nil`
Removes an addon-only event and returns it
### `Util.removeAllEvents :: function() => nil`
Removes all of the addon-only events. Automatically runs with [Runner.stop](#runnerstop--function).

## Help Out
Do you feel like something is missing, or just want to help out? Create an issue/pull request!