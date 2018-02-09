Welcome to the PiControl wiki!

Test test test

## Getting started

First of all, grab the latest release TODO link and extract it to the destination folder of your choice. Run the `picontrol-<X>.<Y>.<Z>.jar`. If you want some log output, it is recommended to run it from a shell.

On the default configuration, there are no activation commands. Just say "TEST" and wait for the response "Hello world". If this happens, the system _actually_ runs out of the box. If not, look at the log to tell if something went wrong. TODO add troubleshooting here. Say "EXIT" to quit the application.

Now you are ready to configure your system. To get a head start, copy some of these pre-configured modules into the `config.json` file under `"modules"`. Add the name of that module to `"active-modules"` if you want to activate it (you probably want).

You can also just look around in the `config.json`, but it is recommended to at least be familiar with Actions TODO link and how to configure them

## Preconfigured Modules

### PiControl

Control your Raspberry Pi with the following commands

### MOC

Control the Music on console player TODO link
