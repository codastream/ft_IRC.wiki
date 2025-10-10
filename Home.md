Welcome to the ft_IRC wiki!
# Project overview
## [[Requisites]]
## [[Architecture]]
## Features
### Bonus
#### File transfer
- not through server but DCC (direct client-to-client)
Steps
- sending a DCC request `DCC SEND <file> <IP> <?> <filesize>  <port>
ex from Hexchat `DCC SEND ray.png 199 0 888645 63`
  - IP in a 32 bits integer
  - reserved
  - filesize in bytes
  - port that sender is listening on
#### Bot
- generate varous kind of replies through Ollama server
[[Ollama bot]]
# Project management
## [[Workflow]]
# Quality
## [[Logging]]
## [[Norm]]
## [[Static Analysis]]
## [[Documentation]]
## [[Testing]]