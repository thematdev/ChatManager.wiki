This is a wiki of ChatManager plugin by thematdev.

Now it is **ALPHA** 5.0.1 version of a plugin, but it already have many functions and it may be very useful.

# What this plugin can do?
All types of notifications for users with next features:
1. Sending messages to users, which have permission node(for all permission systems(pex, vault, etc))
2. Customizing delay of notification
3. You may have many notifications with different types, delays, permission access, messages at the same time.
# What can do notifications?
## Chat notifications
1. Sending text colored different looping messages with prefix and all features above.
## Advancement notifications
1. Customizing icons: diamond, iron, and another items(may be from mods)
2. Pushing messages with header and footer to player's advancement bar.
# How to use config file
All plugins, which have config.yml file saving it in it's folder (yourserver/plugins/pluginname/config.yml) and your plugin is not exception.
All notifications setting is in config.yml file.
Config file has the following structure:


`auto:`

    `notifications:`

        `chat:`

            `#...`

        `advancement:`

            `#...`
Chat notification is list of map which are like following:
