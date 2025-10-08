# Features
## Command handling
### User and connection related
- `PASS`
- `NICK`
- `USER`
### Channel and messages related
- `INVITE`
- `JOIN`
- `KICK`
- `TOPIC`
- `MODE` with options `k` (key), `i` (invite-only), `l` (user limit), `t` (reserved usage of TOPIC)
- `PRIVMSG` that can be used for posting to a channel or direct messaging
### Extra commands
We also implemented commands to fluidify connection using Hexchat, make testing easier and get a better experience
- `WHO` : sent by Hexchat when joining a channel
- `PING`
- `MOTD`
- `QUIT`
## Other features
- wildcards


# Out of scope
- Server to server communication