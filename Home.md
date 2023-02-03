## Commands

* `/joinmessage` (`/joinmsg`) - Set your join message.
* `/deathmessage` (`/deathmsg`) - Set your death message.
* `/leavemessage` (`/leavemsg`) - Set your leave message.

## Placeholders

Currently, these placeholders only work __while the player is online.__
* `%hyacinthhello_join%` 
* `%hyacinthhello_death%` 
* `%hyacinthhello_leave%`

All of these will return the message with only message formatting included 

(ex. `&di am the printer`, NOT `§6»§e &di am the printer §6«`)

NOTE: Currently, you cannot fetch leave messages with placeholders in setups with DiscordSRV. DiscordSRV doesn't send the leave messages fast enough where the player is still offline, so it does not work in this setup. I'm looking into an alternative method where you can fetch placeholders for offline players, but this may take me a while to figure out.

## Permissions

* `hyacinthhello.joinmessage` - Permission to set your join message.
* `hyacinthhello.deathmessage` - Permission to set your death message.
* `hyacinthhello.leavemessage` - Permission to set your leave message.
* `hyacinthhello.usecolor` - Permission to use colors in your join, death, and leave messages.