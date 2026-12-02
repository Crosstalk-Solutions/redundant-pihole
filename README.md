# redundant-pihole

`redundant-pihole.sh` builds a redundant pair of Pi-hole v6 servers, each with its own Unbound
recursive resolver, on a bare Debian 12/13, Ubuntu 22.04+, or Raspberry Pi OS install. The
script works the same on a Raspberry Pi, a virtual machine, or a mini PC.

Each box gets:

- Unbound on `127.0.0.1#5335`, resolving from the root servers with DNSSEC validation.
- Pi-hole v6 using only Unbound upstream, listening on all interfaces, with Pi-hole's own DNSSEC
  turned off (Unbound already validates).
- The shared admin password, which the script confirms by logging in to the Pi-hole API.
- A login message that shows whether the box is the primary or the secondary, whether its
  services are running, and, on the secondary, a reminder not to make changes there.

The primary also gets [nebula-sync](https://github.com/lovelaze/nebula-sync), which copies the
primary's configuration to the secondary every night (see [What syncs](#what-syncs)), and extra
blocklists from
[firebog.net](https://firebog.net) (see [Blocklists](#blocklists)). With `--vip`, both boxes also get
keepalived, so clients only need one DNS address that moves to whichever box is healthy.

New to this? [AI-PROMPT.md](AI-PROMPT.md) is a prompt you can paste into ChatGPT, Claude or
another AI assistant, so it can walk you through the whole setup step by step.

## Compatible operating systems

Start from a fresh install with no desktop, SSH access, and a user that can run `sudo`.

| OS | Versions | Tested |
|---|---|---|
| Raspberry Pi OS Lite | Bookworm (Debian 12 based), Trixie (Debian 13 based) | Trixie 64-bit on a Raspberry Pi 4 |
| Debian | 12 (Bookworm), 13 (Trixie) | Debian 13 virtual machine and container |
| Ubuntu Server | 22.04, 24.04 and later | Ubuntu 24.04 container |

CPU architectures: `amd64` (most PCs and VMs), `arm64` (64-bit Raspberry Pi OS), `armhf` and
`i386`. On a Raspberry Pi, the 64-bit image is recommended (Pi 3, 4, 5 and Zero 2 W).

The script stops on any OS that isn't Debian-based (Fedora, Rocky, Arch, Alpine and so on).
`--static` also needs NetworkManager, which Raspberry Pi OS uses by default. Debian and Ubuntu
Server usually don't, so on those use a DHCP reservation on your router.

If you install Debian and set a root password in the installer, Debian leaves out `sudo`. Log in,
run `su -`, then `apt install -y sudo curl` and `usermod -aG sudo YOUR-USER`, and log in again.

## Usage

Give each box its final IP address (a DHCP reservation on your router is easiest) and reboot it
before running the script. The primary writes its own address into the sync config, and `--vip`
writes it into keepalived.

Build the secondary first, so the primary's first sync has somewhere to go.

```
# on the secondary
curl -fsSLO https://raw.githubusercontent.com/Crosstalk-Solutions/redundant-pihole/main/redundant-pihole.sh
sudo bash redundant-pihole.sh --role secondary --peer 192.168.1.2

# on the primary
curl -fsSLO https://raw.githubusercontent.com/Crosstalk-Solutions/redundant-pihole/main/redundant-pihole.sh
sudo bash redundant-pihole.sh --role primary --peer 192.168.1.3
```

The script asks for the admin password. Both boxes must use the same one. To run without prompts,
set `PIHOLE_PASSWORD` in the environment and add `-y`. If you leave out `--role` or `--peer`, the
script asks for those too.

### Only one box?

`--role standalone` builds a single Pi-hole with Unbound and the firebog.net blocklists, and no
sync:

```
sudo bash redundant-pihole.sh --role standalone
```

With one Pi-hole, DNS stops whenever that box is down. To add a second box later, run the script
again on the first one with `--role primary --peer NEW_IP`, then build the new box with
`--role secondary`.

Common options:

| Option | What it does |
|---|---|
| `--vip 192.168.1.4` | Floats a virtual IP between the pair with keepalived. Use the same value on both boxes. |
| `--local-domain localdomain --router 192.168.1.1` | Sends lookups for local hostnames to your router, so device names resolve and show up in Pi-hole's dashboard. See [Local device names](#local-device-names). |
| `--static 192.168.1.2/24 --gateway 192.168.1.1` | Sets a static IP with NetworkManager. A DHCP reservation on your router is simpler. |
| `--sync-schedule "30 3 * * *"` | Sets when the primary pushes to the secondary. |
| `--firebog 2`, `--firebog allgreen`, `--no-firebog` | Changes how many firebog.net blocklists the primary adds. See below. |

Run `bash redundant-pihole.sh --help` for the full list. The script is safe to run again: on a box
that already has Pi-hole, it skips the Pi-hole install and re-applies everything else.

If you reuse a Pi-hole that was already a sync target for another primary, turn off that sync on
the old primary first. Otherwise it keeps overwriting the secondary. Sync tools often log in with
an app password, which survives the script's password change, so on a secondary the script warns
if an app password is set.

After both boxes are built, set your router's DHCP to hand out both Pi-hole IPs as DNS servers,
or only the virtual IP if you used `--vip`.

## Local device names

Unbound resolves names from the internet, so on its own it can't resolve names on your LAN such as
`nas.localdomain`, and Pi-hole's dashboard shows clients as IP addresses. `--local-domain` and
`--router` fix that by sending lookups for your local domain, and reverse lookups for your
subnet, to your router.

At the end of each run, the script shows the local domain your router hands out over DHCP and the
exact flags to add. To check it yourself on a Windows PC, run `ipconfig /all` and look for
**Connection-specific DNS Suffix**. On macOS or Linux, look at the `search` line in
`/etc/resolv.conf`. Common defaults are `localdomain` (UniFi, OPNsense), `lan` (OpenWrt) and
`home.arpa` (pfSense). Don't use `local`, which is reserved for mDNS.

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

Make all changes on the primary. The secondary is overwritten on every sync. Updates do not sync,
so run `sudo pihole -up` on each box, one at a time.

## What syncs

nebula-sync runs a full sync: blocklists, allow and deny lists, groups, clients, local DNS
records, DHCP leases, and the DNS, DHCP, NTP and resolver settings (including `--local-domain`
forwarding) all go from the primary to the secondary.

It never copies the web interface settings: the theme, the admin password, the web ports and the
API settings. Set those on each box. (The script already sets the same password on both.)

Pi-hole's DHCP server settings sync too. If you turn on Pi-hole's DHCP server on the primary, the
secondary turns its DHCP server on as well, and two DHCP servers on one network hand out
conflicting leases. Leave DHCP to your router.

## If your network blocks outbound DNS

Unbound asks the internet's root DNS servers directly, so each Pi-hole needs to reach any address
on port 53. If a firewall rule, DNS lockdown or content filter forces all DNS through your router,
the script stops before configuring Unbound and tells you to exempt the box. Exempt both Pi-hole IPs
(TCP and UDP port 53), then run the script again. If something answers in place of the root servers
(UniFi Content Filtering does this), the script warns instead.

## Testing

`test/Dockerfile` builds a Debian 13 image with systemd, which behaves like a fresh VM for testing.
Swap the `FROM` line for `ubuntu:24.04` to test Ubuntu. Run two containers on a shared Docker network
with `--privileged --cgroupns=host -v /sys/fs/cgroup:/sys/fs/cgroup:rw` and run the script in each.

## License

MIT. See `LICENSE`.
