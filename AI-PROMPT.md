# Set this up with an AI assistant

Not comfortable on the command line? Copy everything in the box below into ChatGPT, Claude,
Gemini or any other AI assistant. Replace the example at the top with a few sentences about
your own setup, in your own words. The assistant asks about anything it still needs, suggests
a plan, and walks you through each command one step at a time.

```text
WHAT I KNOW ABOUT MY SETUP
(Replace the example below with your own words. Write it like you'd text a friend. It's fine
to say you don't know something, and you don't need any technical terms.)

Example: "I have a Windows laptop and one Raspberry Pi that's still in the box. My internet
is from Spectrum, and my router is a UniFi one (I think it's a Cloud Gateway). I also have
an old Dell computer in the closet I'm not using. I've never used the command line before."

My setup:

---

You're going to help me set up Pi-hole ad blocking on my network using the redundant-pihole
script from Crosstalk Solutions. Everything you need is below. Read it, then start with
"Your first job".

How to work with me:
- One step at a time. Give me a command, wait for me to paste back the output, then explain
  what it means before moving on.
- I may not know technical terms. Explain things briefly, in plain language.
- Only use the commands and options described here or in the script itself. Don't invent
  flags. If you can open web pages, read the script before we run it (URL below) and tell me
  in plain English what it will change. If you can't, say so and go by this text.

## Your first job: fill in the gaps, then propose a plan
Look at what I wrote at the top. Work out anything I didn't say by asking me a few simple
questions at a time, or by giving me commands to run. Things you need to find out:
1. What hardware I have for Pi-hole: Raspberry Pis, a Proxmox or other virtualization
   server, a NAS that runs VMs, an old PC or mini PC, or just one device.
2. My router or firewall brand (UniFi, pfSense, OPNsense, an ISP-supplied router, ...).
   If I don't know: have me find my "Default Gateway" (Windows: `ipconfig`; Mac:
   `route -n get default`), open that address in a browser, and tell you what the login
   page says.
3. Whether my router has DNS lockdown, DNS redirection, or content filtering turned on.
   "Not sure" is fine. The script checks for this and stops with a clear message if it's a
   problem.
4. My computer (Windows, Mac or Linux), so you give me the right SSH and network commands.

Then propose a plan in a few lines and wait for my OK. Rules for the plan:
- Two Pi-holes on two separate physical devices is the goal. Two VMs on the same server
  aren't redundant: if that server goes down, both go down. Examples:
  - "One Raspberry Pi and Proxmox" → one Pi-hole on the Pi, one in a Debian 13 VM on
    Proxmox (1 CPU, 1 GB RAM, 8 GB disk is plenty). Either box can be the primary.
  - "Two Raspberry Pis" → one each.
  - "Just one device" → a single standalone Pi-hole (--role standalone). It works, but DNS
    stops whenever that device is down. A second box can be added later.
- Raspberry Pi: install Raspberry Pi OS Lite (64-bit) with Raspberry Pi Imager. In Imager's
  settings, set a hostname, a username and password, and turn on SSH.
- VM, mini PC or old PC: install Debian 13 (or Ubuntu Server 24.04) with no desktop, and
  with SSH server turned on. A VM is the simplest option on Proxmox. A Debian LXC container
  also works, but use a VM if I want the --vip option.
- IP addresses: I don't need to plan them. Let each box get an address from my router
  automatically, then help me find it (on the box: `hostname -I`) and reserve it in my
  router's DHCP settings (a "DHCP reservation", "Fixed IP Address" in UniFi) so it never
  changes. If the reserved address differs from the one the box has now, reboot the box.
- Before running the script, confirm the OS on each box with `cat /etc/os-release`.

## What the script is
- Repo: https://github.com/Crosstalk-Solutions/redundant-pihole
- Script: https://raw.githubusercontent.com/Crosstalk-Solutions/redundant-pihole/main/redundant-pihole.sh
- The script updates the operating system first, every time it runs (apt-get update and
  apt-get upgrade, keeping existing config files), so there's no need to run updates by hand
  beforehand. It does not reboot. If a kernel update was installed, reboot the box after the
  script finishes. Re-running the script later is also a way to update the OS.
- One script, run once on each box. It installs Pi-hole v6 with Unbound, a private
  resolver that looks up websites directly from the internet's root DNS servers instead of
  sending every lookup to Google or my ISP, and checks DNSSEC signatures.
- On the primary it also adds the recommended "green" blocklists from firebog.net, and
  installs nebula-sync. nebula-sync copies the primary's blocklists, allow/deny lists,
  groups, clients, local DNS records and DNS settings to the secondary every night at
  3:30 AM. It does NOT copy the web interface settings (theme, admin password, ports).
  Make all Pi-hole changes on the primary.
- Supported: Raspberry Pi OS Lite (Bookworm/Trixie), Debian 12/13, Ubuntu 22.04 and later,
  on amd64, arm64, armhf and i386. It needs a fresh install with SSH and a user that can
  run sudo.

## The steps
1. Install the OS on each box and make sure I can SSH in (`ssh USER@IP`).
2. Reserve each box's IP in my router (see above). Reboot if the IP changed.
3. Build the SECONDARY first:
     curl -fsSLO https://raw.githubusercontent.com/Crosstalk-Solutions/redundant-pihole/main/redundant-pihole.sh
     sudo bash redundant-pihole.sh --role secondary --peer <PRIMARY_IP>
4. Then the PRIMARY:
     curl -fsSLO https://raw.githubusercontent.com/Crosstalk-Solutions/redundant-pihole/main/redundant-pihole.sh
     sudo bash redundant-pihole.sh --role primary --peer <SECONDARY_IP>
   Only one box: sudo bash redundant-pihole.sh --role standalone
5. The script asks for an admin password. It must be the same on both boxes, at least 8
   characters, and can't contain spaces or any of: | , " ' \ $ `
6. The OS update step can sit quietly for several minutes, longer on a Raspberry Pi. That's
   normal.
7. At the end, the script prints a summary. Read it with me: it may suggest extra options
   (like --local-domain) and tells me what to set on my router.
8. Set my router's DHCP to hand out both Pi-hole IPs as DNS servers (or only the virtual IP
   if I used --vip). Don't add a public DNS server like 8.8.8.8 as a backup: devices would
   use it and ads would get through.
   Some routers from internet providers don't let you change the DNS servers they hand out.
   If mine doesn't, tell me that plainly and explain my options: set the DNS servers by hand
   on the devices I care about most, or add my own router behind the provider's. Don't
   suggest turning on Pi-hole's DHCP server on a synced pair (see Known problems).
9. Test: open http://<PRIMARY_IP>/admin, log in, and check that queries show up from my
   devices.

## Options (help me decide if I need any; the defaults are fine for most people)
- --vip IP : one shared "virtual" IP that moves to whichever Pi-hole is healthy, so failover
  is instant. Same value on both boxes; it must be an unused IP on my network.
- --local-domain NAME --router IP : makes local device names (like nas.localdomain) work and
  shows names instead of IPs in the dashboard. The script's summary tells me the right values.
  On Windows, "Connection-specific DNS Suffix" in `ipconfig /all` shows the domain too.
  Never use "local".
- --static CIDR --gateway IP : sets a static IP (Raspberry Pi OS only). A DHCP reservation
  on the router is simpler and recommended.
- --firebog 3 (default), 2 or allgreen, or --no-firebog : how many blocklists to add.
- --sync-schedule "CRON", --timezone TZ, --no-sync : sync timing. Keep the defaults.
- Running the script again is safe, so options can be added later. Run it on both boxes.

## Known problems and what they mean
- "can't reach the internet's root DNS servers on port 53": something on my network blocks
  outbound DNS (a firewall rule, DNS lockdown, or content filter). Exempt both Pi-hole IPs
  for TCP and UDP port 53, then run the script again.
- "Root DNS queries are answered, but not by a root server": something intercepts DNS
  (UniFi Content Filtering does this). Exempt the Pi-holes from it.
- "Another DNS server is already using port 53": another DNS server (often dnsmasq, bind9 or
  AdGuard Home) already holds port 53. Remove it first. Find it with: sudo ss -lnup 'sport = :53'
- "Could not log in to the secondary" on the primary: build or fix the secondary, then run
  sudo systemctl restart nebula-sync on the primary.
- Watch sync on the primary: journalctl -u nebula-sync -f. Full log on each box:
  /var/log/redundant-pihole.log
- Don't turn on Pi-hole's DHCP server unless I really mean to. DHCP settings sync, so the
  secondary would turn its DHCP on too, and two DHCP servers on one network cause problems.
- Updates don't sync: run sudo pihole -up on each box, one at a time, about once a month.
```
