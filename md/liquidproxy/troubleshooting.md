## Troubleshooting

Find what you see on the left. If nothing helps, [make a debug report](#debug-report) and [contact support](#contact-support).

### Installing and signing in

| What you see | What to do |
|---|---|
| **Closed beta** on the dashboard | Your account can't use the App yet. See [who can use it](/docs/liquidproxy/overview#ways-to-use-it). Use the [Proxy Manager or a route](/docs/liquidproxy/proxy-manager-and-routes) until then. |
| "This account does not have access to the LiquidProxy App yet" | Open the **App** tab on your [dashboard](https://liquidproxy.net/dashboard), tick the first box and click **Enable LiquidProxy App**. Then log in again. |
| "This account has no LiquidProxy plan yet" | Check that this is the account you bought LiquidProxy with, and that your payment went through. |
| "That sign-in ran out of time" | Click **Log in** again. If no browser opens, click **Copy sign-in link** and paste it into your browser. |
| "Turn off the kill switch to sign in through your browser" | Click **Turn off the kill switch**, then **Log in**. |
| "The background service is not installed", "is not running" or "is out of date" | Click **Install service** and allow it. |
| "nftables is needed by the LiquidProxy service" (Linux) | Install the package `nftables`, then click **Install service** again. |
| "This system cannot ask for administrator rights here" (Linux) | Copy the command the App shows into a terminal. |
| "The background service does not answer" | Click **Retry**. If that doesn't help, restart your PC. |
| "The update could not be installed" | Click **Retry**, or **Continue without updating**. |
| Windows or your antivirus removes the installer | Leave your antivirus on and [contact support](#contact-support). |
| Nothing happens when you double click the AppImage (Linux) | Do steps 1 and 2 of [Arch, CachyOS and others](/docs/liquidproxy/install-on-linux#arch-cachyos-and-others) again. |
| The App is gone | It hides when you click somewhere else. Open it [on Windows](/docs/liquidproxy/install-on-windows#open-the-app-again) or [on Linux](/docs/liquidproxy/install-on-linux#open-the-app-again). |

### Playing with the App

| What you see | What to do |
|---|---|
| Minecraft doesn't show up in the App | Check that you are signed in, then restart Minecraft. |
| **Not supported yet** | The App doesn't work with this game. The game runs without LiquidProxy. |
| **Not routed** or **Through the VPN** | LiquidProxy is off for this game. Turn on its switch and join again. |
| "Waiting for a gateway" | Check your internet, wait a moment, or pick another **Location**. |
| "Its connections get no answer" | Join again, click **Change IP**, or pick another **Location**. |
| "No free IP at this location right now" or "Location is unavailable" | Pick another **Location** or **Network**. |
| "Network is not included in your plan" | Pick **Smart** or **Dedicated**, or upgrade to Pro. |
| "This server can't be joined through LiquidProxy" | We don't allow this server. Ask support if you think this is a mistake. |
| "Your plan has ended" | Renew it on your [dashboard](https://liquidproxy.net/dashboard). Until then your games use your own IP. |
| "Too many connections on this account" | Leave a server or close a game, then wait a few minutes. |
| "Too many devices on this account" | Close your games and the VPN on your other PCs. Remove old PCs under [Devices](https://liquidproxy.net/account#devices). |
| "Paused because of unusual usage" | Wait and try again later. Contact support if it comes back. |
| "Subscription unavailable, contact support" | [Contact support](#contact-support). |
| "Chrome, Edge or Chromium is needed to open a browser on this session" | Install one of them. Brave works too. |

### VPN

| What you see | What to do |
|---|---|
| No internet outside your games | The [kill switch](/docs/liquidproxy/gaming-vpn#kill-switch) is on. Click **Connect**, or turn off **Kill switch** in **Settings**. |
| There is no **VPN** tab | [Turn on the Gaming VPN](/docs/liquidproxy/gaming-vpn#turn-it-on) and wait a few minutes. |
| **Another VPN is on** | Turn off the other VPN. |
| "No direct connection right now, trying again" | Set **Multihop** in **Settings** to **When needed**. |
| "The VPN could not connect" | Click **Reconnect** or pick another **Location**. If that doesn't help, open **Settings**, then **Advanced**, and set **Transport** to **TCP**. |
| The VPN doesn't connect after a system update (Arch, CachyOS) | Restart your PC. |

### In Minecraft

| What you see | What to do |
|---|---|
| "You are already connected to LiquidProxy through the LiquidProxy App" | Turn off the proxy in your [Proxy Manager](/docs/usage/proxy-manager). |
| "You do not have to use a route address when you are already connected!" | Join with the normal address of the server. |
| "You have reached the maximum number of simultaneous connections." | Disconnect another account on your [dashboard](https://liquidproxy.net/dashboard), or wait a few minutes. |
| "You are joining servers too quickly." | Wait a moment, then join again. |
| "requires a network that is not included in your plan" | This server needs Residential, which comes with Pro. |
| "cannot be joined through a route" | Use the App or the Proxy Manager. |
| The server still says you use a VPN | Pick **Residential**, a location in the server's country, or a new IP. Try another account if this one got restricted. |
| You get disconnected a lot | Try another location or network. |
| "Network Protocol Error" | This doesn't come from LiquidProxy. Use the right protocol version, and turn off **Auto Config** if it changes it. |
| "Security blocked" on Hypixel | This comes from the alt account, not from LiquidProxy. |

### Debug report

A debug report shows support what goes wrong on your PC.

1. Open **Settings** in the App and click **Debug report**. It starts right away.
2. Wait until it is done, then click **Copy link**.

![Debug report while it runs, and the link when it is done](/images/liquidproxy/debug-report.png)

Passwords are not in the report. Anyone with the link can read it, so send it only to support.

If the App doesn't open, type this in a terminal:

```bash
liquidproxy report --upload
```

### Contact support

Write to us on [ccbluex.net/contact](https://ccbluex.net/contact) and tell us:

- your **User ID** from your [account page](https://liquidproxy.net/account)
- the server, the location and the network you used
- what you see
- the link to your debug report
