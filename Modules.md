# Modules

Modules are the heart of how this application works. They define the commands that are allowed and they define which action to take once the correct commands are spoken. They also take care of all of the context-based logic.

Modules are hard-coded in Java. You can still add your own, but in most of the cases the existing ones will be sufficient. Modules can be instanced multiple times. All instances are completely independent from each other, with each having a unique name and configuration.

## Existing modules and how to configure them

### ApplicationModule

This module provides the possibility to communicate with the application directly through commands.

### ActionModule

This module executes specific actions on spoken commands.

## How modules work

## How context sensitiveness works

## How commands work
