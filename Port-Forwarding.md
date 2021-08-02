# Port Forwarding (locally)

NOTE: This guide focuses on Port Forwarding locally! It is **NOT RECOMMENDED** to open ports for the world with FitbitHRtoWS without a *Secure WebSocket* and a Server Password!

## Windows

1) Find and open `Windows Defender Firewall with Advanced Security`

(it should look like this)

![i1](https://i.imgur.com/msa2FMH.png)

2) Select `Inbound Rules` and on the right-hand side, click `New Rule...`
3) Create a `Port` rule
4) Apply to `TCP` and Select `Specific local ports`. In the textbox, enter your WebSocket and WebServer port. Example: `8080, 8000`
5) Select `Allow the connection`
6) Don't touch Profile
7) Set the Name to something obvious, so if you need to go back and edit the rule, you can. Example: `FitbitHRtoWS`
8) Hit finish, and restart FitbitHRtoWS if you had it open while doing this.

## Linux (via ufw)

1) Open terminal
2) Run the following command

```shell
sudo ufw allow 8080/tcp \
sudo ufw allow 8000/tcp
```

3) Restart FitbitHRtoWS if you had it open while doing this.