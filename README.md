# redundant-pihole

`redundant-pihole.sh` builds a redundant pair of Pi-hole v6 servers, each with its own Unbound
recursive resolver, on a bare Debian 12/13, Ubuntu 22.04+, or Raspberry Pi OS install. The
script works the same on a Raspberry Pi, a virtual machine, or a mini PC. It can also build a
single standalone Pi-hole.

Each box gets:

- Unbound on `127.0.0.1#5335`, resolving from the root servers with DNSSEC validation.
- Pi-hole v6 using only Unbound upstream, listening on all interfaces (so every VLAN can use it),
  with Pi-hole's own DNSSEC turned off (Unbound already validates).
- The shared admin password, which the script confirms by logging in to the Pi-hole API.
- A login message that shows the box's role (primary, secondary or standalone), whether its
  services are running, and, on the secondary, a reminder not to make changes there.

The primary also gets [nebula-sync](https://github.com/lovelaze/nebula-sync), which copies the
primary's configuration to the secondary every night (see [What syncs](#what-syncs)), and extra
blocklists from [firebog.net](https://firebog.net) (see [Blocklists](#blocklists)). With `--vip`,
both boxes also get keepalived, so clients only need one DNS address that moves to whichever box
is healthy.

New to this? [AI-PROMPT.md](AI-PROMPT.md) is a prompt you can paste into ChatGPT, Claude or
another AI assistant, so it can walk you through the whole setup step by step.

## Compatible operating systems

Start from a fresh install with no desktop, SSH access, and a user that can run `sudo`.

| OS | Versions | Tested |
|---|---|---|
| Raspberry Pi OS Lite | Bookworm (Debian 12 based), Trixie (Debian 13 based) | Trixie 64-bit on a pair of Raspberry Pi 4s |
| Debian | 12 (Bookworm), 13 (Trixie) | Debian 13 virtual machine and container |
| Ubuntu Server | 22.04, 24.04 and later | Ubuntu 24.04 container |

CPU architectures: `amd64` (most PCs and VMs), `arm64` (64-bit Raspberry Pi OS), `armhf` and
`i386`. On a Raspberry Pi, the 64-bit image is recommended (Pi 3, 4, 5 and Zero 2 W).

The script stops on any OS that isn't Debian-based (Fedora, Rocky, Arch, Alpine and so on).
`--static` also needs NetworkManager, which Raspberry Pi OS uses by default. Debian and Ubuntu
Server usually don't, so on those use a DHCP reservation on your router.

If you install Debian and set a root password in the installer, Debian leaves out `sudo`. Log in,
run `su -`, then `apt install -y sudo curl` and `usermod -aG sudo YOUR-USER`, and log in again.

## Hardware

Pi-hole and Unbound are light. A Raspberry Pi with 1 GB of memory is plenty, and so is a VM with
1 CPU, 1 GB of memory and an 8 GB disk. Use a wired connection rather than Wi-Fi.

The pair only protects you if the two boxes fail separately. Two VMs on the same server go down
together, so put the two Pi-holes on different hardware: two Raspberry Pis, or one Pi and one VM
on a Proxmox host or NAS, or an old PC or thin client.

## Usage

Give each box its final IP address and reboot it before running the script. A DHCP reservation on
your router is easiest: in UniFi, open the client's settings and use "Fixed IP Address". The
primary writes its own address into the sync config, and `--vip` writes it into keepalived.

Build the secondary first, so the primary's first sync has somewhere to go.

```
# on the secondary
curl -fsSLO https://raw.githubusercontent.com/Crosstalk-Solutions/redundant-pihole/main/redundant-pihole.sh
sudo bash redundant-pihole.sh --role secondary --peer 192.168.1.2

# on the primary
curl -fsSLO https://raw.githubusercontent.com/Crosstalk-Solutions/redundant-pihole/main/redundant-pihole.sh
sudo bash redundant-pihole.sh --role primary --peer 192.168.1.3
```

The script asks for the admin password. Both boxes must use the same one: at least 8 characters,
with no spaces and none of `| , " ' \ $` or a backtick. If you leave out `--role` or `--peer`,
the script asks for those too. To run without prompts, set `PIHOLE_PASSWORD` in the environment
and add `-y`.

### What happens when you run it

- The script updates the operating system first, every time it runs (`apt-get upgrade`, keeping
  your existing config files). On a fresh install this can take several minutes, longer on a
  Raspberry Pi, and nothing prints while it runs. It doesn't reboot: if a kernel update came in,
  reboot after the script finishes.
- It checks that the box can reach the internet's root DNS servers before configuring Unbound
  (see [If your network blocks outbound DNS](#if-your-network-blocks-outbound-dns)), and tests
  that DNSSEC validation works.
- At the end it prints a summary: the admin page address, what to set on your router, and any
  warnings. If your router hands out a local domain, the summary shows the exact flags to add for
  [local device names](#local-device-names). If the box got its address from DHCP, it reminds
  you to reserve it.
- Everything is logged to `/var/log/redundant-pihole.log`.

### Only one box?

`--role standalone` builds a single Pi-hole with Unbound and the firebog.net blocklists, and no
sync:

```
sudo bash redundant-pihole.sh --role standalone
```

With one Pi-hole, DNS stops whenever that box is down. To add a second box later, build the new
box first with `--role secondary --peer FIRST_IP`, then run the script again on the first one with
`--role primary --peer NEW_IP`. The primary's first sync then runs right away.

### Options

| Option | What it does |
|---|---|
| `--vip 192.168.1.4` | Floats a virtual IP between the pair with keepalived. Use the same value on both boxes. |
| `--local-domain localdomain --router 192.168.1.1` | Sends lookups for local hostnames to your router, so device names resolve and show up in Pi-hole's dashboard. See [Local device names](#local-device-names). |
| `--static 192.168.1.2/24 --gateway 192.168.1.1` | Sets a static IP with NetworkManager. A DHCP reservation on your router is simpler. |
| `--sync-schedule "30 3 * * *"` | Sets when the primary pushes to the secondary. The default is nightly at 3:30 AM. |
| `--firebog 2`, `--firebog allgreen`, `--no-firebog` | Changes how many firebog.net blocklists the primary adds. See [Blocklists](#blocklists). |

Run `bash redundant-pihole.sh --help` for the full list. The script is safe to run again: on a box
that already has Pi-hole, it skips the Pi-hole install and re-applies everything else, so you can
add options later. Run it again on both boxes with the new options. If you change a box's role
(for example, a former primary becomes standalone), the re-run stops the services the old role
used.

If you reuse a Pi-hole that was already a sync target for another primary, turn off that sync on
the old primary first. Otherwise it keeps overwriting the secondary. Sync tools often log in with
an app password, which survives the script's password change, so on a secondary the script warns
if an app password is set.

### Point your network at the Pi-holes

After both boxes are built, set your router's DHCP to hand out both Pi-hole IPs as DNS servers,
or only the virtual IP if you used `--vip`. Devices pick up the change when they renew their
lease (reconnect them, or wait).

Don't add a public DNS server such as 8.8.8.8 as a third "backup". Devices use whichever server
answers, so some lookups skip Pi-hole and ads get through.

Some routers supplied by internet providers don't let you change the DNS servers they hand out.
If yours doesn't, set the DNS servers by hand on the devices that matter most, or put your own
router behind the provider's.

## Check that it's working

- Log in over SSH: the login message shows the box's role and whether Pi-hole, Unbound and (on
  the primary) nebula-sync are running.
- Open `http://PRIMARY_IP/admin` and check that queries from your devices show up.
- Run an ad-block test such as [adblock.turtlecute.org](https://adblock.turtlecute.org/) in a
  browser with no ad-blocking extension, so you're measuring Pi-hole and not the browser. With
  the default blocklists, a test in December 2026 showed 99 of its 126 ad and tracker domains
  blocked, compared with none through a public DNS server. Most of the rest were error-reporting
  and session-recording services, which the green lists leave alone because blocking them can
  break sites.
- On the primary, `journalctl -u nebula-sync -f` shows each sync. To sync right away instead of
  waiting for the schedule, run `sudo systemctl restart nebula-sync`.

## Local device names

Unbound resolves names from the internet, so on its own it can't resolve names on your LAN such as
`nas.localdomain`, and Pi-hole's dashboard shows clients as IP addresses. `--local-domain` and
`--router` fix that by sending lookups for your local domain, and reverse lookups for your
subnet, to your router. The script checks that your router answers DNS.

At the end of each run, the script shows the local domain your router hands out over DHCP and the
exact flags to add. To check it yourself on a Windows PC, run `ipconfig /all` and look for
**Connection-specific DNS Suffix**. On macOS or Linux, look at the `search` line in
`/etc/resolv.conf`. Common defaults are `localdomain` (UniFi, OPNsense), `lan` (OpenWrt) and
`home.arpa` (pfSense).

Don't use `local`. Names ending in `.local` (for example `printer.local`) come from mDNS
(Bonjour), which devices answer themselves on the local network, not from DNS. That's why
`ping laptop.local` can work while `laptop.localdomain` doesn't until you add these flags.

You can add these flags later. Run the script again on both boxes with them.

## Blocklists

Pi-hole starts with one blocklist. [firebog.net](https://firebog.net) keeps a curated collection
in five categories (Suspicious, Advertising, Tracking & Telemetry, Malicious, Other) and marks the
lists least likely to block sites you actually use in green. On the primary (or a standalone box),
the script adds the top 3 green lists from each category, then updates gravity. nebula-sync copies
them to the secondary.

| Option | Lists added (as of November 2026) |
|---|---|
| `--firebog 3` (default) | 12: the top 3 green lists in each category. Other has no green lists. |
| `--firebog 2` | 8: the top 2 green lists in each category. |
| `--firebog allgreen` | All 25 green lists. |
| `--no-firebog` | None. Pi-hole's default list only. |

The script reads firebog.net's current list at install time, so it picks up changes to the
collection. If firebog.net can't be reached, it uses a copy built into the script and warns you.

Running the script again never adds a list twice. It also never removes lists, so to go from
`allgreen` down to `3`, delete the extra lists under **Lists** in the primary's admin page.

## What syncs

Make all changes on the primary. The secondary is overwritten on every sync.

nebula-sync runs a full sync: blocklists, allow and deny lists, groups, clients, local DNS
records, DHCP leases, and the DNS, DHCP, NTP and resolver settings (including `--local-domain`
forwarding) all go from the primary to the secondary.

It never copies the web interface settings: the theme (including the LCARS theme), the admin
password, the web ports and the API settings. Set those on each box. The script already sets the
same password on both.

Pi-hole's DHCP server settings sync too. If you turn on Pi-hole's DHCP server on the primary, the
secondary turns its DHCP server on as well, and two DHCP servers on one network hand out
conflicting leases. Leave DHCP to your router.

## Updating

Updates don't sync, so update each box yourself, about once a month. Do one box at a time,
secondary first, and check it's answering before you move on, so your network always has a
working Pi-hole.

- Pi-hole: `sudo pihole -up`. The admin page shows when an update is available.
- The OS and Unbound: `sudo apt update && sudo apt full-upgrade -y`, then `sudo reboot` if a
  kernel update came in.
- Or run the script again with the same options. It updates the OS and re-applies the settings.

Blocklists update on their own on Pi-hole's weekly schedule, and the nightly sync copies the
primary's lists to the secondary.

## If your network blocks outbound DNS

Unbound asks the internet's root DNS servers directly, so each Pi-hole needs to reach any address
on port 53. If a firewall rule, DNS lockdown or content filter forces all DNS through your router,
the script stops before configuring Unbound and tells you to exempt the box. Exempt both Pi-hole IPs
(TCP and UDP port 53), then run the script again. If something answers in place of the root servers
(UniFi Content Filtering does this), the script warns instead.

If you use a DNS lockdown rule to force every device on your network to use the Pi-holes, keep the
Pi-holes themselves exempt from it.

## Testing

`test/Dockerfile` (Debian 13) and `test/Dockerfile.ubuntu` (Ubuntu 24.04) build images with
systemd, which behave like a fresh VM for testing. Run two containers on a shared Docker network
with `--privileged --cgroupns=host -v /sys/fs/cgroup:/sys/fs/cgroup:rw` and run the script in each.

## License

MIT. See `LICENSE`.
