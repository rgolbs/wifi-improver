# Fix Playbook (Vendor-Agnostic)

Apply changes from highest to lowest impact, then re-run `.\scripts\benchmark.ps1` (or `node scripts/netbench.mjs`) to verify.

---

## 1. Router Wireless Settings (Highest Wi-Fi Impact)

Log into your router's admin page (usually `http://192.168.1.1`, `http://192.168.0.1`, or your default gateway from `ipconfig`) with the admin credentials on the router label.

> **Using an AI agent?** If your model refuses to access local router IPs, open the admin page yourself and paste Wireless Settings screenshots - or use an open-source/local model.

1. **Disable Band Steering / Smart Connect (Split SSIDs)**
   - Give 5 GHz its own name (e.g., `<YourWiFi>-5G`) and keep 2.4 GHz on `<YourWiFi>` so IoT devices stay connected.
   - If your router has a **Band Steering / Smart Connect / Smart Handover** toggle, turn it **Off**.
2. **Lock 5 GHz to a Clean Non-DFS Channel at 80 MHz**
   - Set **Channel Width** to **`80 MHz`** (use `160 MHz` only with Wi-Fi 6/6E hardware on a clean DFS band).
   - Change **Channel** from `Auto` to the cleanest non-DFS channel from your RF scan - usually **`36`** (block `36-48`) or **`149`** (block `149-161`, where permitted).
3. **Lock 2.4 GHz to the Cleanest Non-Overlapping Channel at 20 MHz**
   - Set **Channel Width** to **`20 MHz`** (avoid `40 MHz` on 2.4 GHz).
   - Change **Channel** from `Auto` to **`1`**, **`6`**, or **`11`** - pick the one with the lowest combined neighbor signal strength and fewest overlapping channels (`2-5`, `7-10`).
4. **Verify Hygiene Settings**
   - Keep **WMM (Wi-Fi Multimedia)** **Enabled** (required for 802.11n/ac/ax speeds).
   - On Wi-Fi 6 routers, keep **802.11ax / OFDMA** enabled.
   - Disable unused **Guest SSIDs** to cut beacon overhead.

---

## 2. Client Device Quick Wins (Windows / macOS / Mobile)

### A. Connect Dual-Band Devices to the 5 GHz SSID
- On laptops and phones, connect to `<YourWiFi>-5G` and enable **Connect automatically**.
- Uncheck **Connect automatically** on the 2.4 GHz SSID for devices within 5 GHz range (stronger than `-75 dBm`).
- Verify on Windows:
  ```powershell
  netsh wlan show interfaces
  ```

### B. Switch to Reliable DNS with Failover (+ DoH)

Set custom DHCP DNS on your router once for the whole network. If your ISP router locks DNS, set it per device:

**Windows 11 GUI:**
- **Settings → Network & internet → Ethernet (or Wi-Fi) → DNS server assignment → Edit → Manual → IPv4 ON**
  - Preferred DNS: `1.1.1.1` → DNS over HTTPS: `On (automatic template)`
  - Alternate DNS: `8.8.8.8` *(or `1.0.0.1`)* → DNS over HTTPS: `On (automatic template)`

**Windows PowerShell (Run as Administrator):**
```powershell
# Replace "Ethernet" with "Wi-Fi" on a laptop
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses ("1.1.1.1","8.8.8.8")
Clear-DnsClientCache
```

---

## 3. Upload Bufferbloat Mitigation (Optional)

If your benchmark shows high added latency under full upload (`+50 ms` or worse, Grade C-F):

- **Free software fix**: Cap upload speed to **~80-85%** of your plan's upload tier in heavy upload apps (cloud backup, Steam, OneDrive, Google Drive, torrents).
- **Hardware fix**: Put your ISP modem/ONT in **Bridge Mode** behind an SQM-capable router (OpenWrt, UniFi, ASUS Merlin, MikroTik) running **CAKE** or **fq_codel** shaped to ~90-95% of measured speed.

---

## 4. Physical Placement Check (When 5 GHz Signal Is Weak)

If a device sees `< 35%` signal (`worse than -75 dBm`) on 5 GHz:

- Move the router out of cabinets/corners and away from concrete walls, mirrors, TVs, and metal desks.
- For multi-room or thick-wall homes, run Ethernet to a wired Access Point (AP) near the dead zone.

---

## Undo / Rollback

Reset local Windows DNS to automatic DHCP:

```powershell
# Run as Administrator
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ResetServerAddresses
Set-DnsClientServerAddress -InterfaceAlias "Wi-Fi" -ResetServerAddresses
Clear-DnsClientCache
```

On your router, rename the 5 GHz SSID back to the 2.4 GHz name and set Channels to `Auto` to restore defaults.
