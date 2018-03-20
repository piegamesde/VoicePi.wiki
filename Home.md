Welcome to the VoicePi wiki!

*Under construction:* This whole wiki is far from being finished. While it's content should be up to date, there is still quite a lot missing (see all the TODOs), especially more examples and the developer documentation.

## Getting started

First of all, grab the [latest release](https://github.com/piegamesde/VoicePi/releases) link and extract it to the destination folder of your choice. You should have Java 8 or later installed too. Run the `voicepi-<X>.<Y>.<Z>.jar`. If you want some log output, it is recommended to run it from a shell.

On the default configuration, there are no activation commands. Just say "RASPBERRY" to activate it and wait for the response "Yes, sir". Then, say "TEST" and it will respond "Hello world!" If this happens, the system _actually_ runs out of the box. If not, look at the log to tell if something went wrong or have a look at troubleshooting below. Say "EXIT" to quit the application (Don't forget to activate it again with "RASPBERRY").

## Configuration

The full configuration documentation can be found [[here|Configuration]]

Now you are ready to configure your system. To get a head start, copy some of these pre-configured modules into the `config.json` file under `"modules"`. Add the name of that module to `"active-modules"` if you want to activate it (you probably want).

You can also just look around in the `config.json`, but it is recommended to at least be familiar with [[Actions|Actions]] link and how to configure them. The easiest way to add functionality is to have a look at [[preconfigured modules|Examples#preconfigured-modules]]. It is highly recommended to switch to the espeak TTS engine ([[preconfigured settings|Examples#espeak]]) since it has way better pronunciation and sound quality (It is not default since it is not written in Java and thus not guaranteed to run out of the box on all platforms which is a requirement. Installing it should be a no-brainer).

## An important note about commands and your configuration

While this application is -- in theory -- completely environment agnostic, your configuration probably isn't. This is because of commands, both the spoken commands as well as the executed commands.

Spoken commands a processed by an STT engine, which is responsible for interpreting them. It may be case sensitive or not and may have special ways to encode things. All examples and example configurations refer roughly to how Sphinx interprets commands which is (see the [ documentation](http://www.speech.cs.cmu.edu/tools/lmtool.html) for official information):

 - Case sensitive. That's why all commands are written in CAPS LOCK
 - No punctuation
 - Acronyms, abbreviations and spelled letters with an underscore: H_T_T_P
 - To reduce the size of the vocabulary and increase recognition rate, merge similar sounding words together: YOU, YOUR -> YOU

Other speech recognition engines might handle these things differently, so be aware of this when switching. For TTS engines the situation is similar, although the results will probably differ less. Differences might occur when interpreting punctuation signs and pause length between sentences etc.

Executed commands using the `run-command` action just take in some configuration and pass it on to `Runtime.exec(...)` which just calls to the operating system's shell. This means that they are deeply platform-specific. Since cross-platform usage is not expected, this will only be implemented on reasoned request.

## Troubleshooting

Run the application from the terminal and reproduce whatever went wrong. File us [an issue](https://github.com/piegamesde/VoicePi/issues) with the relevant part of the log and some additional information. But first, check common errors here:

### Low recognition rate

Let's face it: offline speech recognition is not the state of art today and you might be used to higher recognition rates from your phone. But with a little effort, you can still say every command on first or second try.

- Have a look at the advice above about how to write commands. Keep your vocabulary as small as possible.
- Keep your commands short. Sometimes phrases will work, sometimes short commands will do better.
- Some words are easier than others. Use synonyms to substitute problematic words.
- Have a look at how sphinx is expecting the words to be pronounced. For this, open the `cache.json` and look for the word in the `dic` tag. It will be followed by its pronunciation. For example `FAVOURITES` shall be pronounced `F AE V AH R AY T S` which might not be what you were saying at all. Saying it this way will greatly increase accuracy.
- You can even overwrite this configuration. This will only work until the list of commands changes though, so it might be a bit tedious. Custom pronunciation rules are supported by the Sphinx tool and are yet to be implemented in VoicePi.
- Generally speaking, just use it and play around with the configuration. Try out different things until you get the hang of it. It might be helpful to run the application in the terminal so you can have a look at the output for instant feedback.
- If it does not work at all, use Sphinx only for the activation and Google for the rest. This has to be implemented too.
