# Nmap Cheat Sheet

Command summary from my CPTS study (HTB Academy, *Network Enumeration with Nmap*).
Placeholders: `<target>` = single host, `<range>` = network (e.g. `10.0.0.0/24`), `<port>` = port number.

> Only scan systems you are authorized to test.

## Basic syntax

```bash
nmap <scan types> <options> <target>
nmap --help                     # list every scan technique and option
```

## Host discovery

| Command | What it does |
|---|---|
| `sudo nmap <range> -sn -oA tnet \| grep for \| cut -d" " -f5` | Ping sweep a subnet, print only the live IPs |
| `sudo nmap -sn -oA tnet -iL hosts.lst` | Ping sweep hosts read from a file |
| `sudo nmap -sn <ip1> <ip2> <ip3>` | Ping sweep several specific IPs |
| `sudo nmap -sn 10.0.0.18-20` | Ping sweep a range inside one octet |
| `sudo nmap <target> -sn -PE --packet-trace` | Force ICMP echo ping and show every packet |
| `sudo nmap <target> -sn -PE --reason` | Show *why* Nmap thinks the host is up |
| `sudo nmap <target> -sn -PE --disable-arp-ping` | Skip ARP so the ICMP echo is really sent |

## Choosing ports

| Option | What it does |
|---|---|
| `-p 22,80,445` | Specific ports |
| `-p 22-445` | Port range |
| `-p-` | All 65535 ports |
| `--top-ports=10` | N most common ports |
| `-F` | Top 100 ports (fast) |

Default: top 1000 TCP ports, SYN scan as root, Connect scan otherwise.

## Scan techniques

| Option | What it does |
|---|---|
| `-sS` | TCP SYN (half-open) scan, default as root, quieter |
| `-sT` | Full TCP connect scan, accurate but noisy (logged) |
| `-sU` | UDP scan (slow, many `open\|filtered` results) |
| `-sA` | TCP ACK scan, maps firewall rules (`filtered` vs `unfiltered`) |
| `-sN` / `-sF` / `-sX` | Null / FIN / Xmas scans |
| `-sW` / `-sM` | Window / Maimon scans |
| `--scanflags <flags>` | Custom TCP flags |
| `-sI <zombie>` | Idle (zombie) scan |
| `-sY` / `-sZ` | SCTP INIT / COOKIE-ECHO scans |
| `-sO` | IP protocol scan |
| `-b <ftp relay>` | FTP bounce scan |

### Port states

| State | Meaning |
|---|---|
| `open` | Connection/answer received |
| `closed` | RST received (host is alive) |
| `filtered` | No reply or ICMP error, likely a firewall |
| `unfiltered` | Reachable but open/closed unknown (ACK scan only) |
| `open\|filtered` | No reply (common in UDP) |
| `closed\|filtered` | Can't tell (idle scan only) |

## Debugging a single port

```bash
# Watch the raw packets for one port, with no ping, no DNS, no ARP noise
sudo nmap <target> -p <port> --packet-trace -Pn -n --disable-arp-ping --reason
```

| Option | What it does |
|---|---|
| `-Pn` | Skip host discovery (treat host as up) |
| `-n` | No DNS resolution |
| `--disable-arp-ping` | No ARP ping |
| `--packet-trace` | Print every sent/received packet |
| `--reason` | Show why a port got its state |

Reading the trace: `S` = SYN, `SA` = SYN-ACK (open), `RA`/`R` = RST (closed), nothing = dropped (filtered), ICMP type 3 code 3 = rejected / UDP closed.

## Service & version detection

| Command | What it does |
|---|---|
| `sudo nmap <target> -p- -sV` | All ports + service versions |
| `sudo nmap <target> -p- -sV --stats-every=5s` | Print progress every 5 s (or press **Space** during a scan) |
| `sudo nmap <target> -p- -sV -v` / `-vv` | Verbose: show open ports as they're found |
| `sudo nmap <target> -p 80 -A` | Aggressive: `-sV` + `-O` + `--traceroute` + `-sC` |
| `sudo nmap <target> -O` | OS detection |

### Manual banner grabbing

```bash
sudo tcpdump -i eth0 host <my-ip> and <target>   # capture the traffic
nc -nv <target> <port>                            # grab the banner yourself
```

Nmap can miss details that a raw banner shows (e.g. the distro name), so check manually.

## Nmap Scripting Engine (NSE)

| Command | What it does |
|---|---|
| `sudo nmap <target> -sC` | Default scripts |
| `sudo nmap <target> --script <category>` | All scripts in a category |
| `sudo nmap <target> --script <name>,<name>` | Specific scripts |
| `sudo nmap <target> -p 25 --script banner,smtp-commands` | Example: SMTP banner + supported commands |
| `sudo nmap <target> -p 80 -sV --script vuln` | Check a service for known vulns/CVEs |

Categories: `auth`, `broadcast`, `brute`, `default`, `discovery`, `dos`, `exploit`, `external`, `fuzzer`, `intrusive`, `malware`, `safe`, `version`, `vuln`.
Docs: https://nmap.org/nsedoc/

## Saving output

| Option | What it does |
|---|---|
| `-oN <file>` | Normal output (`.nmap`) |
| `-oG <file>` | Grepable output (`.gnmap`) |
| `-oX <file>` | XML output (`.xml`) |
| `-oA <name>` | All three formats at once |

```bash
sudo nmap <target> -p- -oA target
xsltproc target.xml -o target.html            # XML -> readable HTML report
cat target.nmap | grep "/tcp" | wc -l          # count port lines in a result
```

Always save scans: useful for comparing tools and for the report.

## Performance

| Option | What it does |
|---|---|
| `-T 0..5` | Timing template: paranoid, sneaky, polite, normal (default 3), aggressive, insane |
| `--initial-rtt-timeout 50ms` | Starting RTT timeout |
| `--max-rtt-timeout 100ms` | Max RTT timeout |
| `--max-retries 0` | Retries per port (default 10) |
| `--min-rate 300` | Send at least N packets/second |
| `--min-parallelism <n>` | Minimum probes in parallel |

```bash
sudo nmap <range> -F --initial-rtt-timeout 50ms --max-rtt-timeout 100ms
sudo nmap <range> -F --max-retries 0
sudo nmap <range> -F -oN tnet.minrate300 --min-rate 300
sudo nmap <range> -F -oN tnet.T5 -T 5
```

Faster is not free: too-short timeouts or 0 retries can miss hosts and ports.

## Firewall & IDS/IPS evasion

| Command | What it does |
|---|---|
| `sudo nmap <target> -p 21,22,25 -sA -Pn -n --disable-arp-ping --packet-trace` | ACK scan to see which ports the firewall lets through |
| `sudo nmap <target> -p 80 -sS -Pn -n -D RND:5` | Hide among 5 random decoy source IPs (decoys should be alive) |
| `sudo nmap <target> -n -Pn -p 445 -O -S <spoofed-ip> -e tun0` | Use a different source IP on a given interface |
| `sudo nmap <target> -p <port> -sS -Pn -n --source-port 53` | Send from source port 53 (DNS), often trusted by firewalls |
| `--dns-server <ns>,<ns>` | Use specific DNS servers (e.g. internal ones from a DMZ) |
| `ncat -nv --source-port 53 <target> <port>` | Connect to a filtered port from source port 53 |

Notes:
- Dropped packets → no reply (`filtered`); rejected → RST or ICMP error.
- To detect an IPS, scan from a VPS; if it gets blocked, switch VPS and go quieter.

## Useful links

- Host discovery: https://nmap.org/book/host-discovery-strategies.html
- Port scanning techniques: https://nmap.org/book/man-port-scanning-techniques.html
- Timing templates: https://nmap.org/book/performance-timing-templates.html
