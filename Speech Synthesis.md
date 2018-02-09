# Speech Synthesis

A speech synthesis system, also called _text to speech_ (TTS), takes in some text and reads it out loud.You can specify which STT engine to use through the `"stt": "<FULL CLASSNAME>"` option. Currently available values:

TODO (below)
## `de.piegames.picontrol.tts.FreeSpeechEngine`

This setting will use the Free TTS engine (TODO link). It is already configured with a dictionary and voice data so it works out of the box. It is written completely in Java.

## `de.piegames.picontrol.tts.StdOutEngine`

This engine will just dump anything said to the standard output stream, giving the possibility to pipe the application into an external TTS engine. To do so successfully, you need to disable all logs to stdout unless you want to hear them too. This can be done using the Apache Commons Logging, Log4J and Log4J2 config files.

## `de.piegames.picontrol.tts.CommandSpeechEngine`

This engine will run a specific command for every sentence to say and pass the text either as parameter or through stdin of that command. This allows to use external TTS engines easily, without the pain of disabling all logging. *NOTE:* configuration has not been set up yet. Using it will default to using espeak (TODO link) as only external engine. You need to have the command "espeak" on your path, otherwise it will result in undefined behaviour. TODO change this

TODO add espeak configuration example.

## `de.piegames.picontrol.tts.QueueSpeechEngine`

This engine will store all said commands in a queue so they can be queried from code afterwards. This was created to facilitate the writing of tests but might find its use somewhere else too.

## 'de.piegames.picontrol.tts.MutedSpeechEngine'

This tts engine will output nothing except for the usual debugging message in the log. If anything fails while loading the tts engine from the configuration, this one will be used as fallback. This allows the application to continue working without crashing.
