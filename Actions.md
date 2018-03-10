# Actions

Actions are a way to define how the system reacts to certain situations in the configuration file. Actions follow the form:

	{
		"action": "<TYPE>",
		<SETTINGS>
	}

Where `<TYPE>` must be one of `none`, `play-sound`, `say-text` or `run-command` and `SETTINGS` vary depending on the type.

## Type: none

There's not that much to say here:

	{
		"action": "none"
	}

This will do nothing when triggered. Using this is completely optional. You might as well just remove the according setting and it would behave the same.

## Type: play-sound

This will play a sound file from a given `<PATH>`. All encodings supported by Java should work fine.

	{
		"action": "play-sound",
		"soundfile": "sounds/error.wav"
	}

Relative and absolute paths should work as by convention in the current operating system.

## Type: say-text

This will say a given phrase through the currently configured TTS engine:

	{
		"action": "say-text",
		"text": "Starting PiControl"
	}

## Type: run-command

This is by far the most powerful action and will run a given command. On Linux, this will be the same as typing that command into a shell, on Windows, it will be the same as typing the command into the CMD command line. The minimum action looks like this:

	{
		"action": "run-command",
		"command": "echo Hello world"
		"command": ["echo", "Hello world"]
		"command": {
			"run": "echo Hello world"
			"run": ["echo", "Hello world"]
			"env": ["name=value;name2=value2"]
			"dir": "."
		}
	}

#### The `"command"` parameter

This obligatory value specifies which command to be run from the console and how. It can be as simple as:

    "command": "cmd arg1 arg2 arg3 ..."

like you would type into a terminal. You can also use:

	"command": ["cmd", "arg1", "arg2", "arg3", ...]

This is especially useful for piping commands:

	"command": ["/bin/bash", "-c", "ls /etc | grep conf"]

If you want even more control, `"command"` needs to be a json object. Put what you want to execute into the `"run"` attribute then:

	"command": {
		"run": "cmd args"
		"run": ["cmd", "args"]
		<OTHER OPTIONS>
	}

One of the `<OTHER OPTIONS>` is the `"environment"` parameter. It can be expressed as one of the following:

	"command": {
		"run": ...,
		"environment": "name=value;name=value;...",
		"environment": ["name=value", "name=value", ...],
		"environment": {
			"name": "value",
			"name": "value",
			...
		}
	}

The environment specifies additional properties. This is equivalent to running `env name=value cmd args` in your Linux-terminal. Windows knows them too, but you'd type them differently into your terminal.

The last option you can use is the `"launch-dir"`. It will take a directory path that will be used for relative paths in the launched command.

	"launch-dir": "/path/to/launch"

If the application has a relative path `"./relative"`, it will be used as `"/path/to/launch/relative"`. But you can specify relative paths too:

	"launch-dir": "./scripts"

The command will be launched in the `scripts` folder relative to the location where PiControl was launched (usually the folder it is located in).

If you want more detailed information about these options, see the javadoc TODO link about executing commands for how these options work.

#### Additional options

 - `"stdout-to-tts": "{true|false}"` - If set to true, the application will take the output of the command (also known as _standard out_) and read it out loud line by line. Default: false
 - `"say-before-executing": "<TEXT>"` - If set to true, the application will say `<TEXT>` through the TTS engine before running the command.
 - `await-termination: "{true|false}"` - If set to true, the application will wait until the command has finished executing. Otherwise, the command will continue running in background once started. Not that if `"say-before-executing"` is set the application will wait till the end of the execution anyway.

## Examples

See Examples#Example actions TODO

## Developer documentation

TODO verify
All actions are located in the package `de.piegames.picontrol.action` and derive the base class `Action` in that package. To add a new action type:

 - Create that new class in this packages and implement the abstract method `execute()` from `Action`
 - Add your type as constant in the enum `Action.ActionType`
 - Go to `PiControl.GSON` and add your class in the `TypeAdapter` for `Action`s
 - Once the feature is merged, don't forget to document you action in the wiki and add a few examples of common use cases

 If you want to add features to a new action:

 - Implement the features
 - Parse the configuration values needed for those features in the constructor
 - Adjust the default configuration files to reflect the changes
 - Add your features in the appropriate section on this page
