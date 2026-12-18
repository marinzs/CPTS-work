# SMB Cheat Sheet

Command summary from my CPTS study (HTB Academy, *Footprinting* – SMB).
Placeholders: `<target>` = target IP, `<share>` = share name, `<RID>` = user/group RID (hex).

> Only test systems you are authorized to test.

## Quick facts

- Ports: **139** (SMB over NetBIOS), **445** (direct SMB/CIFS); NetBIOS also uses 137/138.
- **Samba** = SMB for Linux/Unix (`smbd` for shares, `nmbd` for NetBIOS).
- SMB1/CIFS is old; SMB 2/3 are current (SMB 3.1.1 adds integrity checks + AES-128).

## Server config (Samba)

```bash
cat /etc/samba/smb.conf | grep -v "#\|\;"   # show only active settings
sudo systemctl restart smbd                 # apply config changes
smbstatus                                   # (on server) who is connected to which share
```

### Risky share settings

| Setting | Why it matters |
|---|---|
| `browseable = yes` | Share shows up in listings |
| `read only = no` / `writable = yes` | Users can create/modify files |
| `guest ok = yes` | No password needed |
| `enable privileges = yes` | Honors SID-based privileges |
| `create mask = 0777` / `directory mask = 0777` | New files/dirs are world-writable |
| `logon script = <script>` | Runs at user login |
| `magic script = <script>` / `magic output = <file>` | Runs a script when it's closed / stores its output |
| `map to guest = bad user` | Invalid users fall back to guest |

## smbclient

```bash
smbclient -N -L //<target>          # list shares with a null session
smbclient //<target>/<share>        # connect to a share
```

| `smb: \>` command | What it does |
|---|---|
| `help` | List all commands |
| `ls` | List files |
| `get <file>` | Download a file |
| `!<cmd>` | Run a local command without leaving (e.g. `!ls`, `!cat <file>`) |

## Nmap

```bash
sudo nmap <target> -sV -sC -p139,445
```

Gives versions, NetBIOS name and signing mode, but little else: enumerate manually too.

## rpcclient

```bash
rpcclient -U "" <target>            # null session
```

| Query | What it does |
|---|---|
| `srvinfo` | Server info |
| `enumdomains` | List domains |
| `querydominfo` | Domain, server and user counts |
| `netshareenumall` | List all shares |
| `netsharegetinfo <share>` | Details + ACL of one share |
| `enumdomusers` | List users with RIDs |
| `queryuser <RID>` | Details of one user |
| `querygroup <RID>` | Details of one group |

### Brute-force RIDs

```bash
for i in $(seq 500 1100); do
  rpcclient -N -U "" <target> -c "queryuser 0x$(printf '%x\n' $i)" \
    | grep "User Name\|user_rid\|group_rid" && echo ""
done
```

## Other tools

```bash
samrdump.py <target>                                   # Impacket: dump users via SAMR
smbmap -H <target>                                     # shares + permissions
crackmapexec smb <target> --shares -u '' -p ''         # shares + permissions (NetExec: netexec / nxc)

git clone https://github.com/cddmp/enum4linux-ng.git
cd enum4linux-ng && pip3 install -r requirements.txt
./enum4linux-ng.py <target> -A                         # automated full enumeration
```

Tools disagree sometimes: compare results and verify by hand.
