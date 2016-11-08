SaltBot has a large range of configurations. These configs are configurable by command, and aim to allow for the provision of full customisation and uniqueness, to each and every user. 

> * Every guild and their users receive a config. 
> * Users _also_ have global configs. 

## Contents
* [Types of configuration files](#types-of-configuration-files-top)
* [Global and local configs](#global-and-local-configs-top)
* [Config dominance hierarchy](#config-dominance-hierarchy-top)
* [Default configuration values](#default-configuration-values-top)

### Types of configuration files ([top](#))
Config type|Controlling entity
:---:|:---:
System|SaltBot
Guild|Guild
Local|User
Global|User

### Global and local configs ([top](#))
A global config functions separately to a local config. Only users are capable of having global **and** local configs. A local config defines how the bot should function, in accordance to the guild the user uses the bot in, whilst a global config will effect the bot cross-guild. 

Some properties in a global config are different to those in a local config. These settings will not interact with each-other. Equally, some properties are the same (Such as, the preferential command prefix, or username). A local config will **override** a global config. 

To avoid this, the overridden properties can be left as either blank, or as a `null` value. 

### Config dominance hierarchy ([top](#))
As was previously discussed in [Global and local configs](#global-and-local-configs-top), different types of configs have various control over each-other. 

This may seem like an irritating feature, but it can serve many purposes, such as, a guild wanting to ensure all users follow a specific command prefix. This can avoid confusion amongst new users, who may be confused as to why their commands aren't performing, when another user can run the same command and gain an outcome. 

The order of config hierarchy follows as;
* System
* Guild
* User-Local
* User-Global

Of course, the example provided is not an enforced order of hierarchy. Guild config files can be marked as submissive to user configs (both Local and Global). User configs can also be marked as submissive to their counter-part, allowing a user to decide if they'd rather use their local config or global config across a guild. System configurations **cannot** be submissive, and **always** maintain the highest place in the configuration hierarchy. 

### Default configuration values ([top](#))