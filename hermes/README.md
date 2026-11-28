# hermes

```sh
export ss=127.0.0.1:10801; export https_proxy=http://$ss http_proxy=http://$ss all_proxy=socks5://$ss
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash

# 安装成功
When you want more:
  hermes model            switch model or provider (your own key, a subscription, local models)
  hermes setup gateway    chat from Telegram, Discord, Slack, WhatsApp…
  hermes tools            turn tools on or off
  hermes desktop          open the desktop app
  hermes setup            the full wizard, any time

Start chatting:  hermes


hermes dashboard --host 0.0.0.0 --port 9119
```

