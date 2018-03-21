# Examples

## Preconfigured Modules
Here is a list of pre-configured modules that you can just copy and paste into your configuration file that will do specific tasks. Don't forget to activate them by adding their name to the `active-modules` list. If you configured your own module, feel free to share it here.

### VoicePi

Control your Raspberry Pi with the following commands

	"pi-control": {
		"class-name": "de.piegames.voicepi.module.ActionModule",
		"commands": {
			"CHECK INTERNET": {
				"action": "run-command",
				"command": "bash scripts/check_internet.sh",
				"stdout-to-tts": "true"
			},
			"WHERE ARE YOU": {
				"action": "run-command",
				"say-before-executing": "You are at",
				"command": "bash scripts/tell_ip.sh",
				"stdout-to-tts": "true"
			},
			"YOU IP": {
				"action": "run-command",
				"say-before-executing": "Your I_P's are:",
				"command": "bash scripts/tell_ip.sh",
				"stdout-to-tts": "true"
			},
			"SHUT DOWN": {
				"action": "run-command",
				"say-before-executing": "Goodbye",
				"command": "shutdown now",
				"await-termination": "true"
			},
			"RESTART": {
				"action": "run-command",
				"say-before-executing": "See you later",
				"command": "reboot",
				"await-termination": "true"
			}
		}
	}

### MOC

Music on Console ([MOC](http://moc.daper.net/)) is a little audio player with command line and text user interface. With this module, you can control it through VoicePi.

	"mocp": {
		"class-name": "de.piegames.voicepi.module.ActionModule",
		"commands": {
			"PLAY MUSIC": {
				"action": "run-command",
				"command": [
					"/bin/bash",
					"-c",
					"mocp -S;mocp -p"
				]
			},
			"STOP MUSIC": {
				"action": "run-command",
				"command": "mocp -x",
				"stdout-to-tts": "true"
			},
			"PAUSE MUSIC": {
				"action": "run-command",
				"command": "mocp -P",
				"stdout-to-tts": "true"
			},
			"SONG INFO": {
				"action": "run-command",
				"command": "mocp -Q \"%title from %album by %artist\"",
				"stdout-to-tts": "true"
			},
			"PLAYLIST": {
				"action": "say-text",
				"text": "Select playlist",
				"next-state": "playlist"
			}
		},
		"commands-playlist": {
			"FAVOURITES": {
				"action": "run-command",
				"say-before-executing": "Adding to favourite",
				"command": [
					"/bin/bash",
					"-c",
					"mocp -Q %title >> favourites.txt"
				]
			},
			"DELETE": {
				"action": "run-command",
				"say-before-executing": "Delete this song",
				"command": [
					"/bin/bash",
					"-c",
					"mocp -Q %title >> delete.txt"
				]
			}
		}
	}

## Other TTS engines

### Espeak
Install the [espeak engine](http://espeak.sourceforge.net/). On Linux, there should be an `espeak` package in your favourite package manager. On Windows, get the binary at sourceforge and add it to your path.

	"tts": {
		"class-name": "de.piegames.voicepi.tts.CommandSpeechEngine",
		"command": "espeak --stdin --stdout"
	}

## Example actions

TODO
