## Using the App

Install the App first: [Windows](/docs/liquidproxy/install-on-windows) or [Linux](/docs/liquidproxy/install-on-linux).

### Play

1. Turn off the proxy in your [Proxy Manager](/docs/usage/proxy-manager) if you used one before.
2. Start Minecraft from any launcher. It shows up under **Game Proxy** with its switch on.
3. Join a server with its normal address. If you were already on a server, join again.

![Minecraft in the Game Proxy tab of the App](/images/liquidproxy/game-proxy.png)

Only the game goes through LiquidProxy. Your browser, Discord and everything else keep your normal connection.

| On the card | What it does |
|---|---|
| Switch | Turns LiquidProxy off or on for this game. When it is off, servers see your own IP. The App remembers your choice. |
| **Network** | **Smart** picks the network that works on each server. You can also pick **Dedicated** or **Residential**. See [Plans](/docs/liquidproxy/overview#plans). |
| **Location** | The city your IP comes from. **Auto** picks a good one near you. |
| **Traffic** | **TCP only** means that joining and playing go through LiquidProxy. **UDP goes direct** means that a voice chat mod uses your normal connection, so it can show your own IP. |
| **Program** | The program of the game. |

If LiquidProxy can't be reached, the game has no connection until it works again. It uses your own IP only when you turn the switch off, log out, or your plan has ended.

### Change the network or location

1. Click **Network** or **Location** on the card and pick one.
2. Leave the server and join again.

![Network list and location list of a game](/images/liquidproxy/network-location.png)

A city close to the game server works best. The number is your ping to that city. Lower is better. **Residential** is in the list only with Pro.

### Get a new IP

1. Click **Change IP** on the card while the game is running.
2. Leave the server and join again.

Do this only when you need it. Changing your IP over and over is against our [terms](https://ccbluex.net/tos).

### Play with two accounts

Start Minecraft a second time. It gets its own card with its own network, location and **Change IP**. Two accounts have two different IPs.

![Two Minecraft cards, one through Frankfurt and one through London](/images/liquidproxy/two-games.png)

### Open a website with the IP of your game

Some servers ask you to open a website to check your IP.

1. Keep the game open and click the small browser button next to **Change IP**.
2. A browser opens that uses the IP of your game. Paste the link from the server there and finish the check.
3. Join the server again.

You need Chrome, Edge, Brave or Chromium for this. Your logins and bookmarks are not in this browser.

### Connections

**Connections** shows what goes through LiquidProxy right now and what did before. **This PC** is the [VPN](/docs/liquidproxy/gaming-vpn).

![Connections tab with active and recent connections](/images/liquidproxy/connections-app.png)

To end a connection, use the power button on your [dashboard](https://liquidproxy.net/dashboard).

### Settings

![Settings of the App](/images/liquidproxy/settings.png)

| Setting | At first | What it does |
|---|---|---|
| **Multihop** | **When needed** | See [Multihop](/docs/liquidproxy/gaming-vpn#multihop). |
| **Proxy new games automatically** | On | Turns LiquidProxy on for a game the first time it starts. |
| **Launch at startup** | Off | Opens the App with your PC, so you always have its icon. Your games go through LiquidProxy without it too. |
| **Notifications** | On | Tells you when something stops a game or the VPN. |
| **Language** | **System default** | English or German. |
| **Advanced**, **Transport** | **Automatic** | How the App reaches LiquidProxy. Try **TCP** if it does not connect at school or in a hotel. |

The settings under **VPN** are on the [Gaming VPN](/docs/liquidproxy/gaming-vpn) page. You see them only when it is turned on.

**Log out** signs this PC out. Your games use your own IP after that.

### Several PCs

Sign in on each PC, but play on one PC at a time. Your [account page](https://liquidproxy.net/account#devices) lists them under **Devices**. If you sell or lose a PC, click **Remove** there.

### Updates

The App looks for updates when it starts and installs them. If one comes out while it is open, you see **Update** and **Later**. Linux can ask for your password.

### Terminal

The `liquidproxy` command does the same as the App. `liquidproxy help` shows what you can type.
