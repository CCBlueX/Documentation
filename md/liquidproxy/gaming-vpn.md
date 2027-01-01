## Gaming VPN

The Gaming VPN is a free extra in the [LiquidProxy App](/docs/liquidproxy/using-the-app). It gives the rest of your PC another IP too, for example your browser and Discord. Your games keep their own IP. In the App it is called **VPN**.

You don't need it to play. It is off until you turn it on, and it is not part of the subscription you pay for, so it can be limited or stopped.

### Turn it on

1. Open your [dashboard](https://liquidproxy.net/dashboard) and click **App** in the **Connect** card.
2. Find **Optional Gaming VPN** below the download. Read the four boxes and tick them if you agree. Use the VPN only where the law allows it.
3. Click **Enable Gaming VPN**.

   ![Optional Gaming VPN with its four boxes](/images/liquidproxy/enable-vpn.png)

4. Open the App. The **VPN** tab shows up after a few minutes.

If the page says "Gaming VPN is not available in your country", you can't turn it on. Your games work as normal.

### Connect

1. Turn off any other VPN.
2. Open the **VPN** tab and pick a **Network** and a **Location**. **Residential** needs Pro.
3. Click **Connect**.

![VPN tab before and after connecting](/images/liquidproxy/vpn.png)

**Disconnect** turns the VPN off. Everything outside your games uses your own IP again.

### Settings

You find these in **Settings** under **VPN**.

| Setting | At first | What it does |
|---|---|---|
| **Kill switch** | Off | Keeps your PC offline when the VPN is not connected. |
| **Connect on startup** | Off | Connects the VPN when your PC starts. |
| **Allow LAN access** | On | Lets you use printers and other devices at home while the VPN is on. |
| **DNS** | **Automatic** | Finds the address of a website. Leave it unless you have your own DNS server. |

For your own DNS server, click **DNS**, then **Custom**, and type its address, for example `1.1.1.1`. If the server is in your home, **Allow LAN access** has to stay on.

### Kill switch

With **Kill switch** on and the VPN off, only your games have internet. Your browser doesn't. Restarting the PC or closing the App doesn't change that.

To get back online:

1. Open the App.
2. Click **Connect** in the **VPN** tab, or turn off **Kill switch** in **Settings**.

Turn it off before you log out of the App. You need your browser to sign in again.

### Multihop

With Multihop, your traffic goes into LiquidProxy in one city and comes out in another. This makes your ping higher. You find it near the top of **Settings**.

| Choice | What it does |
|---|---|
| **When needed** | The normal choice. Leave it here. |
| **Always** | The VPN and every game get two cities, **Entry** and **Exit**. Servers see an IP from the **Exit** city. |
| **Never** | Only for people who know that they need it. The VPN may not connect. Games work as before. |

![Entry and Exit in the VPN tab and on a game](/images/liquidproxy/multihop.png)
