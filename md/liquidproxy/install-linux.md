## Install the LiquidProxy App on Linux

You need a 64-bit PC (x86_64) and a LiquidProxy subscription that [can use the App](/docs/liquidproxy/overview#ways-to-use-it).

### Which file do I need?

| Your system | File | How to install it |
|---|---|---|
| Ubuntu | **.deb** | [Ubuntu](#ubuntu) |
| Debian, Linux Mint, Pop!_OS, Zorin OS and others based on Ubuntu or Debian | **.deb** | [Debian, Linux Mint and similar](#debian-linux-mint-and-similar) |
| Fedora | **.rpm** | [Fedora](#fedora) |
| Arch, CachyOS and all others | **AppImage** | [Arch, CachyOS and others](#arch-cachyos-and-others) |

The **.deb** file needs Ubuntu 22.04 or newer, or Debian 12 or newer.

Some steps on this page use a terminal. Search for **Terminal** in your apps to open it. To paste a line there, press Ctrl+Shift+V, or right click and choose **Paste**.

Not sure which system you have? Paste this line into a terminal and press Enter:

```bash
grep PRETTY_NAME /etc/os-release
```

### Download the App

1. Open your [dashboard](https://liquidproxy.net/dashboard). In the **Connect** card, click **App**.
2. Read the first box, tick it if you agree and click **Enable LiquidProxy App**. You can leave the other boxes empty. They are for the [Gaming VPN](/docs/liquidproxy/gaming-vpn), and you can turn it on later.

   ![App tab with the first box ticked](/images/liquidproxy/enable-app.png)

3. Click **Download** and choose your file. If the button shows the Windows logo, click the logo and pick **Linux** first.

   ![Download button with a penguin, then the three files](/images/liquidproxy/download-linux.png)

The steps below expect the file in your `Downloads` folder. If that folder has another name on your PC, change it in the commands.

### Ubuntu

1. Open **Files**, go to **Downloads** and double click the LiquidProxy file. **App Center** opens. If it doesn't, use the [command for Debian](#debian-linux-mint-and-similar).
2. Click **Install**. Ubuntu shows this warning for every app that is not from its own store.

   ![App Center with the Install button](/images/liquidproxy/ubuntu-app-center.png)

3. Click **Install** again.

   ![App Center asking if you are sure](/images/liquidproxy/ubuntu-confirm.png)

4. Type the password of your PC and click **Authenticate**.

   ![Ubuntu asking for your password](/images/liquidproxy/ubuntu-password.png)

5. Wait until the button says **Installed**. Then press the Windows key, type **liquid** and click **LiquidProxy**.

   ![LiquidProxy in the apps of Ubuntu](/images/liquidproxy/ubuntu-apps.png)

Go on with [Sign in](#sign-in).

### Debian, Linux Mint and similar

1. Open a terminal, paste this line and press Enter:

   ```bash
   sudo apt install ~/Downloads/LiquidProxy_*_amd64.deb
   ```

2. Type the password of your PC and press Enter. You don't see anything while you type. If it asks whether to continue, type **y** and press Enter.
3. Open **LiquidProxy** from your apps.

The last line can say "Permission denied". The App is installed anyway.

If Debian says that `sudo` is not found or that you are not in the sudoers file, use this line instead. It asks for the root password you chose when you installed Debian.

```bash
su - -c "apt install /home/*/Downloads/LiquidProxy_*_amd64.deb"
```

Go on with [Sign in](#sign-in).

### Fedora

1. Open a terminal, paste this line and press Enter:

   ```bash
   sudo dnf install ~/Downloads/LiquidProxy-*.x86_64.rpm
   ```

2. Type the password of your PC and press Enter. You don't see anything while you type. When it asks whether to continue, type **y** and press Enter.
3. Open **LiquidProxy** from your apps.

A warning about skipped OpenPGP checks is normal for a downloaded file.

Go on with [Sign in](#sign-in).

### Arch, CachyOS and others

1. Open a terminal and install what the App needs. On Arch and CachyOS:

   ```bash
   sudo pacman -S --needed nftables fuse2
   ```

   On other systems, install `nftables` and `fuse3` the way you install other packages. Your system also has to use systemd, which most do.

2. Put the App in a folder where it can stay, and allow it to start:

   ```bash
   mkdir -p ~/Applications
   cd ~/Applications
   mv ~/Downloads/LiquidProxy_*.AppImage LiquidProxy.AppImage
   chmod +x LiquidProxy.AppImage
   ```

3. Open the `Applications` folder in your file manager and double click **LiquidProxy.AppImage**.
4. Click **Install service** and type the password of your PC. The password window shows a long name that ends in `liquidproxy-service install-service`. That is the part of the App that works in the background.

   ![Install service in the App and the password window](/images/liquidproxy/appimage-service.png)

### Sign in

1. Click **Log in** in the App.
2. Your browser opens. If it asks you to, log in with your LiquidBounce account.

   ![Login page in the browser and the App waiting for it](/images/liquidproxy/sign-in.png)

3. When the page says **Signed in**, close it. The App opens again by itself.

Now start Minecraft. [Using the App](/docs/liquidproxy/using-the-app) shows what comes next.

### Open the App again

The App closes when you click somewhere else, and it keeps working. Open **LiquidProxy** from your apps to see it again. With the AppImage, double click the file again.

Most desktops also show a blue LiquidProxy icon next to the clock. Click it to open the App. On Ubuntu it is at the top right, and you have to double click it.

![Blue LiquidProxy icon in the top bar of Ubuntu](/images/liquidproxy/ubuntu-tray.png)

Debian and Fedora with the GNOME desktop don't show such icons. Open the App from your apps instead.

After a restart your games still go through LiquidProxy, but the icon is gone until you open the App. To always have the icon, turn on **Launch at startup** in the App's **Settings**.

### Remove the App

1. Open **Settings** in the App. Turn off **Launch at startup** and **Kill switch** if they are on, then click **Log out**.
2. Right click the blue icon and click **Quit**. If you have no icon, or no menu opens, skip this step.
3. Use the command for your system in a terminal.
4. If you skipped step 2, restart your PC. Until then the App stays open and shows **Install service**. Don't click it.

Ubuntu, Debian, Linux Mint and similar:

```bash
sudo apt purge liquid-proxy
```

Debian without `sudo`:

```bash
su - -c "apt purge liquid-proxy"
```

Fedora:

```bash
sudo dnf remove liquid-proxy
sudo rm -r /var/lib/liquidproxy
```

AppImage:

```bash
liquidproxy service uninstall
sudo rm -r /var/lib/liquidproxy
rm ~/Applications/LiquidProxy.AppImage
```

Removing the App does not cancel your subscription.
