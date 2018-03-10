# Configuration

All the configuration of this application is stored in one single file, `config.json`. Here's how it looks:

	{
		"on-start": <ACTION>,
		"on-exit": <ACTION>,
		"on-activation": <ACTION>,
		"on-timeout": <ACTION>,
		"on-reload": <ACTION>,
		"on-wrong-command": <ACTION>,
		"activation-commands": [],
		"timeout": 30,
		"tts": {
			<SETTINGS>
		},
		"stt": {
			<SETTINGS>
		},
		"active-modules": [],
		"modules": {
			<SETTINGS>
		},
		"corpus-history-size": 10
	}

If you don't have this file or delete it, a version with all the defaults will be restored on next start.

## General settings

The `"on-XXX"` options are triggered if `XXX` happens and will then execute the action specified. `XXX` may be:

-"start": When starting the application
-"exit": When stopping the application
-"activation": When speaking the activation command
-"timeout": When speaking the activation command but no actual command for `"timeout"` seconds

`"corpus-history-size"` tells how many old corpus files will be cached. This will reduce the amount of times the application will need to compile and download the corpus from the web service. See Sphinx STT TODO link

## STT and TTS engine settings

`"activation-commands"` contains a list of all commands that will activate the application. Only after having spoken it, you will be able to tell commands. If you don't, it will deactivate again after `"timeout"` seconds. If you keep this list empty, the application will always be activated and execute spoken commands. The `"timeout"` setting will be ignored then.

`"tts"` and `stt` configure the STT or TTS engine to use. See TODO link for more information.

## Module settings

`modules` contains a map of all configured module instances and `active-modules` is a list of modules that will be used. See TODO link for more information.
