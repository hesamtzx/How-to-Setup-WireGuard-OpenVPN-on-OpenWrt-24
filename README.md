# 🛡️ How to Setup WireGuard & OpenVPN on OpenWrt 24 — Exclusive Guide

> **Exclusive proven method — install and configure both protocols without errors on OpenWrt 24**  
> 📺 [Watch the full video tutorial on YouTube](https://www.youtube.com/watch?v=_whWHWOCdIU)

---

## ⚠️ Before You Start — Important Check

Make sure the official OpenWrt site loads on your internet connection:

🔗 [https://openwrt.org](https://openwrt.org)

> If this site is **blocked**, packages won't download and installation will fail.  
> You'll need an unrestricted internet connection behind your router before proceeding.

---

## 📋 Prerequisites

- Router running **OpenWrt 24.x.x**
- SSH access to your router
- A Windows computer on the same network
- A **WireGuard** config file (`.conf` format) or **OpenVPN** config file (`.ovpn` format)

---

## 🚀 Installation Steps

### Step 1 — Find Your Router IP

Search for `cmd` in Windows, open **Command Prompt as Administrator**, then run:

```bash
ipconfig
```

> Under **Ethernet adapter Ethernet**, look for **Default Gateway** — that's your router IP. Copy it and keep it handy.

---

### Step 2 — Connect via SSH

```bash
ssh root@192.168.x.x
```

> If this is your first time, type `yes` and press Enter.  
> No characters will appear when typing your password — this is normal.

---

### Step 3 — Enable Repositories & Update

Run these commands **in order**:

```bash
sed -i 's/# src/src/g' /etc/opkg/distfeeds.conf
```

```bash
opkg update
```

> ⏳ Wait for packages to finish updating.  
> If you get errors, the OpenWrt site is likely filtered on your connection.

---

### Step 4 — Install WireGuard

**First:** Install the system/backend files:

```bash
opkg install wireguard-tools kmod-wireguard
```

**Second:** Install the LuCI UI:

```bash
opkg install luci-proto-wireguard
```

---

### Step 5 — Install OpenVPN

**First:** Install the system/backend files:

```bash
opkg install openvpn-openssl
```

**Second:** Install the LuCI UI:

```bash
opkg install luci-app-openvpn
```

---

### Step 6 — Restart Services & Reboot

```bash
/etc/init.d/rpcd restart
/etc/init.d/rpcd restart
```

Then reboot the router:

```bash
reboot
```

> ⏳ Wait for the router to fully boot up.  
> After reboot, log into LuCI — a new **VPN** tab will appear.

---

## ⚙️ Configuring OpenVPN

After reboot, go to **VPN** → **OpenVPN** in LuCI.

### Upload a Config File

1. In the **Instance name** field, enter a name for your config (e.g. `france` or `italy`)
2. Click **Choose file** and select your `.ovpn` file
3. Click **Upload**
4. Click **Save & Apply**

> 💡 If you can't upload the file, open your `.ovpn` file with Notepad, copy all the content, and paste it in the **Edit** section instead.

### Managing Your Config

- **Start:** Begin the connection
- **Enable/Disable:** Toggle the config on or off
- **Delete:** Remove the config

---

## ⚙️ Configuring WireGuard

### Recommended Method — Copy & Paste from Notepad

In LuCI, go to **Network** → **Interfaces**:

1. Click **Add new interface**
2. Enter a **name** for the interface (e.g. `mywire`)
3. Under **Protocol**, select **WireGuard VPN**
4. Click **Create interface**

**3 ways to import your config:**

**Method 1 — Best method (Copy & Paste):**
- Open your `.conf` file with Notepad
- Copy all content
- Click **Load configuration** on the interface page
- Paste the content and click **Import settings**

**Method 2 — Drag & Drop:**
- Drag your `.conf` file directly onto the **Load configuration** area

**Method 3 — Manual entry:**
- Enter Private Key, Public Key, and other details manually field by field

---

## 🔧 Important WireGuard Settings

### IP Address

In the **General Settings** tab, check your IP address:

> If the address ends with `/32`, change it to **`/24`**.

### MTU (if the config doesn't connect)

In the **Advanced Settings** tab, try changing the MTU value:

| Value | Notes |
|-------|-------|
| `1420` | Default value |
| `1360` | Works for most ISPs |
| `1280` | Try this if others don't work |

> Test different values until your config connects successfully.

### Peers Tab — Critical Setting

In the **Peers** tab, click **Edit** and make sure **Route Allowed IPs** is **enabled**.

> ⚠️ If this is not enabled, your WireGuard config will not work.

### Add to Firewall — Essential Step

Without this step, WireGuard will not route traffic:

1. Go to **Network** → **Firewall**
2. Click **Edit** next to **WAN**
3. Under **Cover networks**, tick your WireGuard interface
4. Click **Save & Apply**

---

## 🔍 Checking Connection Status

To check if your WireGuard config is working:

**Network** → **Status** → **WireGuard**

> If **Data Received** shows zero, the config is not working. Try adjusting the MTU or reviewing your settings.

---

## 🧭 Quick Reference — Installation Commands

| # | Action | Command |
|---|--------|---------|
| 1 | Find router IP | `ipconfig` |
| 2 | Connect via SSH | `ssh root@192.168.x.x` |
| 3 | Enable repos | `sed -i 's/# src/src/g' /etc/opkg/distfeeds.conf` |
| 4 | Update packages | `opkg update` |
| 5 | Install WireGuard (backend) | `opkg install wireguard-tools kmod-wireguard` |
| 6 | Install WireGuard (UI) | `opkg install luci-proto-wireguard` |
| 7 | Install OpenVPN (backend) | `opkg install openvpn-openssl` |
| 8 | Install OpenVPN (UI) | `opkg install luci-app-openvpn` |
| 9 | Restart services | `/etc/init.d/rpcd restart` |
| 10 | Reboot | `reboot` |

---

## ⚠️ Troubleshooting

- **`opkg update` fails** — Check if `openwrt.org` opens in your browser. If not, your internet is filtered.
- **VPN tab missing from LuCI** — Re-run `rpcd restart` and hard-refresh your browser (Ctrl+Shift+R).
- **WireGuard won't connect** — Change MTU to `1360` or `1280`, and make sure **Route Allowed IPs** is enabled in Peers.
- **OpenVPN upload fails** — You must enter an **Instance name** before clicking Upload.
- **Duplicate peers in WireGuard** — After drag & drop, duplicate entries may appear; delete the extras and keep only the original.

---

## 🔗 Resources

- 📺 [Video Tutorial — WireGuard & OpenVPN on OpenWrt 24](https://www.youtube.com/watch?v=_whWHWOCdIU)
- 📺 [PassWall2 on OpenWrt 24](https://www.youtube.com/watch?v=KOcdWkXvJ4I)
- 📺 [PassWall2 on OpenWrt 25](https://www.youtube.com/watch?v=mtQ-Vtan1yk)
- 🌐 [OpenWrt Official Site](https://openwrt.org)

---

> 💡 *If this guide helped you, consider giving the repo a ⭐ and sharing the video!*
