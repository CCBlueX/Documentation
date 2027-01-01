## Using the Proxy Manager

The Proxy Manager lets you join servers through a proxy, so the server sees a different IP address. This helps when a server has banned your IP or blocks VPNs with an AntiVPN plugin.

### Opening the Proxy Manager

1. On the title screen, click **LiquidBounce** on the left.
2. Pick **Proxy Manager**.

![Proxy Manager with two proxies](/images/get-started/proxy-manager/proxy-manager-1.png)

### Adding a Proxy

If you copied the address of a proxy, click **Add Clipboard**. It adds the proxy in one step.

To type it in yourself:

1. Click **Add**.
2. Type the address and port into **Host:Port**, for example `proxy.example.com:1080`.
3. Pick the **Proxy Type**: **SOCKS5** or **HTTP**.
4. If your proxy needs a login, turn on **Requires Authentication** and fill in **Username** and **Password**.
5. Click **Add Proxy**.

![Adding a Proxy](/images/get-started/proxy-manager/proxy-manager-2.png)

You can leave the other switches off:

- **Forward Microsoft Authentication** logs your Minecraft account in through the proxy too.
- **Proxy Resource Packs** downloads the resource packs of servers through the proxy.
- **Proxy DNS** lets the proxy look up server addresses for you.

### Using a Proxy

Click the play button of a proxy, or double click it. Every server you join from then on goes through it.

Servers on your own computer or home network (like a LAN world) do not use the proxy, so you can leave it selected.

To stop using the proxy, click **Disconnect** at the bottom of the Proxy Manager.

### Using LiquidProxy

[LiquidProxy](https://liquidproxy.net) is our proxy service made for Minecraft. Copy the **URL** from your [dashboard](https://liquidproxy.net/dashboard), then click **Add Clipboard** here. [Proxy Manager and Routes](/docs/liquidproxy/proxy-manager-and-routes) shows each step.

With the [LiquidProxy App](/docs/liquidproxy/using-the-app) you don't need the Proxy Manager. Click **Disconnect** here before you use the App.
