
## MultiBot Configuration File Documentation

Below is sectioned into the names of config areas within the config file. 

### bot_setup
| Name        | Description           | Default Value  |
| ------------- |:-------------:| -----:|
| prefix | The bots command prefix | `.` |
| token | The developer (bot) token to place the bot online | `"Add_Token_Here"` |
| copyright | This is placed at the footer of some embed outputs. You should have your server name or something like that here | `"© 2019 Your Discord Name"` |
| bot_status | Sets the bots status. Options include; `"online"`, `"idle"`, `"dnd"`, `"invisible"` | `"online"` |
| bot_game_type | Sets whether your bot is stated as playing or watching. Options: `"PLAYING"`, `"WATCHING"` | `"PLAYING"` |
| bot_game | Set the game you want the bot to be playing | `"Some_Game_Presence"` |
| main_embed_color | This is the side colour that will be shown on embeds. I suggest making it the theme colour of the Discord server. |  `"#ff0000"` |
| debug_mode | Only toggle this to `true` if instructed! | `false` |


### module_toggles
| Name        | Description           | Default Value  |
| ------------- |:-------------:| -----:|
| welcome_leave_channel | This module enabled welcome and leave messages in the set channel (welcome_channel) | `false` |
| join_role | Module sets a join role the bot gives new users (role) | `false` |
| logs | Enables logs for actions like; message edits/deletes, nickname changes, role adds/removals | `false` |
| moderation_commands | Enables moderation commands | `false` |
| mod_logs | Enables moderation logs for kicks, bans, mutes, warns | `false` |
| fun_commands | This module enables the fun/game commands like 8ball & slots | `false` |
| utility_commands | Enables commands like ping, uptime. This is recommended to be enabled | `false` |
| ticket_system | Enables the ticket system | `false` |
| filter_lang_links | Module enables link and language filters to keep restricted links and words away, these getting automatically deleted. | `false` |


### channel_setup
| Name        | Description           | Default Value  |
| ------------- |:-------------:| -----:|
| welcome_channel | The channel for the 'welcome_leave_channel' module. | `"Channel_ID"` |
| general_logs_channel | Place where logs from multiple things, including the 'logs' module are sent | `"Channel_ID"` |
| kick_logs_channel | Where kicks are logged | `"Channel_ID"` |
| ban_logs_channel | Where bans are logged | `"Channel_ID"` |
| warning_logs_channel | Where warnings are logged | `"Channel_ID"` |
| mute_logs_channel | Where mutes are logged | `"Channel_ID"` |
| command_logs_channel | This channel is where commands that are used are logged. Any command used will be placed in here | `"Channel_ID"` |
| ticket_category | The category ID of where the tickets will be placed in | `"Category_ID"` |


### join_roles
| Name        | Description           | Default Value  |
| ------------- |:-------------:| -----:|
| role | The role that's given to new users that join. *Make sure this is a role ID. Not name!* | `"ROLE_ID",` |



### ticket_system
| Name        | Description           | Default Value  |
| ------------- |:-------------:| -----:|
| support_role | The role used for people to have access to tickets. *Again, this must be a role ID* | `"ROLE_ID"` |
| auto_reply | This will send a message defined to the ticket channel when a users posts for the first time in the ticket channel | `true` |
| auto_reply_message | The reply message sent for the above config item. | `STRING` |



### moderation_module
| Name        | Description           | Default Value  |
| ------------- |:-------------:| -----:|
| mute_role | The **role name** to give when a user is muted. Please note that this role needs to have channel permissions set up | `"ROLE_NAME"` |
| DM_kicked_user | Send a DM to users that are kicked informing them | `false` |
| DM_banned_user | Send a DM to users that are banned informing them | `false` |
| DM_muted_user | Send a DM to users that are muted informing them | `false` |
| DM_warned_user | Send a DM to users that are warned informing them | `false` |



### filter_module
| Name        | Description           | Default Value  |
| ------------- |:-------------:| -----:|
| language_bypass_role | The **role name** a user must have to bypass the language filter | `"ROLE_NAME"` |
| link_bypass_role | The **role name** needed to bypass the link filter | `"ROLE_NAME"` |
| filter_links | An array of links that are restricted | `["bing.com", "example.com"]` |
| filter_words | An array of words that are restricted | `["fuck", "words", "go", "here", "see docs for easy example!"]` |