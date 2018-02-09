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
	}

Additional options are:

 - `"stdout-to-tts": "{true|false}"` - If set to true, the application will take the output of the command (also known as _standard out_) and read it out loud line by line. Default: false
 - `"say-before-executing": "<TEXT>"` - If set to true, the application will say `<TEXT>` through the TTS engine before running the command.

 TODO: await-termination, program args, varargs, run dir
