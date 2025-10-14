## Configuration

- Install Ollama https://ollama.com/download
- Install model (currently project works on Gemma 3 1B) `ollama run :ollama run gemma3:1b`

### Configure Ollama service on a VM

If Ollama is on VM
- do port mapping host 11434 to VM 11434
- configure service `nano /etc/systemd/system/ollama.service.d/override.conf`

```conf
[Service]
Environment=OLLAMA_HOST=0.0.0.0
Environment=OLLAMA_PORT=11434
```
`sudo systemctl daemon-reload`
`sudo systemctl restart ollama`

Check that Ollama server is listening from all hosts
`sudo netstat -ltnp | grep 11434` should display `0.0.0.0:11434` or `*:11434`

Possibly install ufw and allow 11434

### Command

BOT <persona> #chan <prompt>

### Test the API

https://docs.ollama.com/api

### Extra features

Web search
https://docs.ollama.com/web-search