# Speech Synthesis

A speech synthesis system, also called _text to speech_ (TTS), takes in some text and reads it out loud.You can specify which STT engine to use through the `"stt": { "class-name": "<FULL CLASSNAME>"}` option. Currently available values:

TODO Use proper names and put the class name in the example config. Add real example config.

TODO (below)
## `de.piegames.picontrol.tts.FreeSpeechEngine`

This setting will use the Free TTS engine (TODO link). It is already configured with a dictionary and voice data so it works out of the box. It is written completely in Java.

## `de.piegames.picontrol.tts.StdOutEngine`

This engine will just dump anything said to the standard output stream, giving the possibility to pipe the application into an external TTS engine. To do so successfully, you need to disable all logs to stdout unless you want to hear them too. This can be done using the Apache Commons Logging, Log4J and Log4J2 config files.

## `de.piegames.picontrol.tts.CommandSpeechEngine`

This engine will run a specific command for every sentence to say and pass the text through stdin of that command. This allows to use external TTS engines easily, without the pain of disabling all logging. If your custom TTS doesn't supprt piping, create a shell script that takes in the piped text and passes it as a parameter in the form your application likes it. Options:

	"command": <COMMAND>,
	"no-audio": "{true|false}"

The command to run is specified as in Actions#Command-parameter TODO link. The `"no-audio"`-flag has to be set if the specified command does not output the audio with the standard out. Normally, the launched command is expected to output the raw sound data to stdout which will be piped into the speech engine. If the command does not output anything or even outputs text, this will result in undefined behaviour. If you set this flag, the `CommandSpeechEngine` will assume that the executed command does not generate any audio or manages the output of that audio itself and thus ignore any output.

TODO add espeak configuration example.

## `de.piegames.picontrol.tts.QueueSpeechEngine`

This engine will store all said commands in a queue so they can be queried from code afterwards. This was created to facilitate the writing of tests but might find its use somewhere else too.

## `de.piegames.picontrol.tts.MutedSpeechEngine`

This tts engine will output nothing except for the usual debugging message in the log. If anything fails while loading the tts engine from the configuration, this one will be used as fallback. This allows the application to continue working without crashing.
