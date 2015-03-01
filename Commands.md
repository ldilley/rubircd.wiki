# Commands

'*' denotes that the command is not yet implemented.

### ADMIN [server]

* Displays administrative info about the given server or current server if no argument is provided.

### AWAY [away message]

* Sets the user away (AFK) if a message is provided. Otherwise, marks the user as available.

### CAP <subcommand> [:][space-separated capabilities]

* Lists server capabilities for client extensions such as NAMESX, TLS, and UHNAMES. If sending multiple capabilities, the list must be preceded by a ':' and all capabilities separated by a space.

|_. Subcommand |_.               Description                    |
|        END |                             Ends CAP negotiation |
|        CLEAR |                         Removes all capabilities for the current session |
|        LIST  |                            Lists capabilities in use by current session |
|        LS     |                            Lists capabilities supported by server |
|        REQ |                             Requests a capability or capabilities for the current session |

### *CAPAB

* Lists server capabilities during the handshake phase of server linking.

### DIE <password>

* Kills the server if the correct password is provided. This command can only be used by administrators.

### *GLINE <user@host> [duration in hours] [reason]

* Removes a global ban if only user@host is given and exists. Otherwise, three arguments are required to add a new global ban. If the duration is 0 (zero), then the ban never expires. Use is limited to administrators and IRC operators.

### INFO [server]

* Displays information about the server software for a given server or the current server if no argument is provided.

### INVITE <nick> <channel>

* Sends an invitation to the target nick for the specified channel and allows the nick to join the channel if it is set to invite only (+i).

### ISON <nick> [nick ...]

* Checks if a nick or list of space-separated nicks are on the network.

### JOIN <channel>[,channel,...] [key,key,...]

* Joins a channel or group of channels if a comma-separated list of channels is provided. An optional key or comma-separated keys can also be provided for keyed (+k) channels.

### KICK <channel> <nick>[,nick,...] [reason]

* Kicks a target nick or group of comma-separated nicks from the specified channel with optional reason.

### KILL <nick> [reason]

* Removes a user from the network with optional reason. Use is limited to administrators and IRC operators.

### KLINE <user@host> [duration in hours] [reason]

* Removes a local ban if only user@host is given and exists. Otherwise, three arguments are required to add a new local ban. If the duration is 0 (zero), then the ban never expires. Use is limited to administrators and IRC operators.

### LUSERS

* Displays local client, global client, opera, and server counts.

### MODE <channel/nick> [+/-modes] [ban mask/nick/limit/key]

* Displays the modes set on the specified channel, displays the umodes set on yourself, sets the modes for the channel, or sets the umodes for yourself.

### MOTD [server]

* Displays the message of the day for the given server or current server if no argument is provided.

### NAMES <channel>

* Shows a list of nicknames on the specified channel. If the channel is secret (+s), you must be an administrator or IRC operator or be in the channel to obtain the list.

### NICK <new nick>

* Changes your nick to the specified nick.

### NOTICE <channel/nick> <message>

* Sends a notice to the target channel or nick containing the specified message.

### OPER <nick> <password>

* Allows users to become IRC operators or administrators by specifying the appropriate nick and corresponding password.

### OPERWALL <message>

* Sends the specified message to all users who have umode +w set. Use is limited to administrators and IRC operators. This command is an alias for WALLOPS.

### PART <channel>

* Leaves the specified channel.

### PASS <password>

* Sets the connection password to use during registration if the server has one set. Has no effect if you are fully registered.

### PING <message>

* Sends a ping request to the server with the specified message. The server will respond with a pong containing the message.

### PONG <server>

* Used to respond to a ping request sent by the server. Your client should handle this automatically.

### PRIVMSG <channel/nick> <message>

* Sends the specified message to the target channel or nick.

### QLINE <nick> [duration in hours] [reason]

* Removes a local nick reservation (quarantine) if only nick is given and exists. Otherwise, three arguments are required to add a new local nick reservation. If the duration is 0 (zero), then the reservation never expires. Use is limited to administrators.

### QUIT [reason]

* Exits from the server with optional reason.

### RESTART <password>

* Restarts the server if the correct password is provided. This command can only be used by administrators.

### STATS <symbol> [server]

* Retrieves various statistics for the given server or current server if none is specified.

|_. Symbol |_. Purpose           |
| c             | Shows command counters (times issued and bytes received) |
| d             | Shows amount of data transferred (sent and received in KB) |
| g             | Shows g-lines |
| i              | Shows administrators and IRC operators along with their idle times |
| k             | Shows k-lines |
| l              | Shows current client links |
| m            | Shows memory usage for certain data structures |
| o             | Shows configured administrators and IRC operators |
| p             | Shows configured server ports |
| q             | Shows reserved (quarantined) nicks (q-lines) |
| s             | Shows configured server links |
| u             | Shows server uptime |
| z             | Shows z-lines |

### SUMMON [user]

* This command is part of the RFC, but will not be implemented since there is little practical use for it.

### TIME [server]

* Reports the current time on the given server or current server if no argument is provided.

### TOPIC <channel> [topic]

* Retrieves topic information for the target channel or sets the topic on the target channel to the one specified.

### USER <ident> <local host> <remote host> [:]<gecos>

* Used to register your session with the server. This takes place only once upon connecting.

### USERHOST <nick> [nick ...]

* Returns the hostname of the specified nick or hostnames for a group of space-separated nicks.

### USERS

* Shows local and global client counts.

### VERSION [server]

* Displays version information for the server software running on the given server or the current server if no argument is specified.

### WALLOPS <message>

* Sends the specified message to all users who have umode +w set. Use is limited to administrators and IRC operators.

### WHO <pattern> [o]

* Finds users on the network with the specified pattern. If 'o' is specified, only administrators and IRC operators are returned. Invisible users (umode +i) are not returned unless the issuer is an administrator or IRC operator.

### WHOIS <nick>

* Shows information about the specified nick. Private (+p) and secret (+s) channels are not returned unless the issuer is an administrator or IRC operator or is in the same channel as the target.

### ZLINE <IP address> [duration in hours] [reason]

* Removes a local IP ban if only the IP address is given and exists. Otherwise, three arguments are required to add a new local IP ban. If the duration is 0 (zero), then the ban never expires. Use is limited to administrators and IRC operators.