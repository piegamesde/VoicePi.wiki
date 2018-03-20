# Speech Recognition

A speech recognition system, also called _speech to text_ (STT), takes in spoken word in audio form and outputs what was said in text form. You can specify which STT engine to use through the `"stt"` option.

## Available recognizers
### Sphinx recognizer

	"stt": { "class-name": "de.piegames.voicepi.stt.SphinxRecognizer"}

This is the default option using the [CMU Sphinx](https://cmusphinx.github.io/) speech reconition engine for STT. It is configured and ready to use as-is.

Sphinx, or more precisely, [Sphinx4j](https://cmusphinx.github.io/wiki/tutorialsphinx4/) is written purely in Java (so no platform independence breaks) and works completely offline. It requires a language model and a dictionary based on the commands it should be able to recognize. These get generated automatically through the application by using an [online tool](http://www.speech.cs.cmu.edu/tools/lmtool-new.html). So don't put anything super secret into your commands! No worries if you are offline, the results are cached for future use.

You can generate the language data manually and put it into the cache or modify existing data in the cache if you need to.

### Read from the standard input stream

	"stt": {
		"class-name": "de.piegames.voicepi.stt.StdInRecognizer",
		"corpus-history-size": 10
	}

This (as all of the following) is not a real STT engine, but from the application's perspective there's no difference. The `StdInRecognizer` will read from the standard input stream and will "recognize" each line as a command and pass it on. This allows for piping an external STT engine (like Google) directly into the application if configured correctly.

`"corpus-history-size"` tells how many old corpus files will be cached. This will reduce the amount of times the application will need to compile and download the corpus from the web service.

### Read from queued commands

	"stt": { "class-name": "de.piegames.voicepi.stt.QueueRecognizer"}

This is meant to be used to tell the commands through code. While the primary intention is to facilitate testing, you can also use this if you are not using the application as stand-alone.

The class has a method `commandSpoken` which takes the spoken command as argument. It will add this command to the queue of "recognized" commands. When the application is listening, the recognizer will offer elements from that queue.

### Deaf recognizer

	"stt": { "class-name": "de.piegames.voicepi.stt.DeafRecognizer"}

This recognizer is deaf and can't hear anything. If loading the configured recognizer failed for some reason, this one will be used as fallback. This allows the application to run (more or less) successfully anyway.

## Developer documentation
TODO adding own STT
