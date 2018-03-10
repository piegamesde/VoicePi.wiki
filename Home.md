Welcome to the PiControl wiki!

*Under construction:* This whole wiki is far from being finished. While it's content should be fairly up to date, there is still quite a lot missing (see all the TODOs), especially links.

## Getting started

First of all, grab the latest release TODO link and extract it to the destination folder of your choice. You should have Java 8 or later installed too. Run the `picontrol-<X>.<Y>.<Z>.jar`. If you want some log output, it is recommended to run it from a shell.

On the default configuration, there are no activation commands. Just say "TEST" and wait for the response "Hello world". If this happens, the system _actually_ runs out of the box. If not, look at the log to tell if something went wrong. TODO add troubleshooting here. Say "EXIT" to quit the application.

## Configuration

The full configuration documentation can be found here TODO link

Now you are ready to configure your system. To get a head start, copy some of these pre-configured modules into the `config.json` file under `"modules"`. Add the name of that module to `"active-modules"` if you want to activate it (you probably want).

You can also just look around in the `config.json`, but it is recommended to at least be familiar with Actions TODO link and how to configure them. The easiest way to add functionality is to have a look at preconfigured modules TODO link.

## Troubleshooting

Run the application from the terminal and reproduce whatever went wrong. File us an issue TODO link with the relevant part of the log and some additional information. But first, check common errors here:

_There aren't any yet_

## An important note about commands and your configuration

While this application is -- in theory -- completely environment agnostic, your configuration probably isn't. This is because of commands, both the spoken commands as well as the executed commands.

Spoken commands a processed by an STT engine, which is responsible for interpreting them. It may be case sensitive or not and may have special ways to encode things. All examples and example configurations refer roughly to how Sphinx interprets commands which is (TODO link to the doc):

 - Case sensitive. That's why all commands are written in CAPS LOCK
 - No punctuation
 - Acronyms, abbreviations and spelled letters with an underscore: H_T_T_P
 - To reduce the size of the vocabulary and increase recognition rate, merge similar sounding words together: YOU, YOUR -> YOU

Other speech recognition engines might handle these things differently, so be aware of this when switching. For TTS engines the situation is similar, although the results will probably differ less. Differences might occur when interpreting punctuation signs and pause length between sentences etc.

Executed commands using the `run-command` action just take in some configuration and pass it on to `Runtime.exec(...)` which just calls to the operating system's shell. This means that they are deeply platform-specific. Since cross-platform usage is not expected, this will only be implemented on reasoned request.
