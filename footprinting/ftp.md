# FTP Cheat Sheet

Command summary from my CPTS study (HTB Academy, *Footprinting* – FTP).
Placeholders: `<target>` = target IP, `<file>` = file name.

> Only test systems you are authorized to test.

## Quick facts

- TCP **21** = control channel (commands + status codes), TCP **20** = data channel.
- **Active** mode: server connects back to the client. **Passive** mode: client opens the data connection (works through client firewalls).
- FTP is **clear text**. Watch for **anonymous** login.
- **TFTP**: UDP, no authentication, no directory listing. Commands: `connect`, `get`, `put`, `status`, `verbose`, `quit`.

## Server config (vsFTPd)

```bash
sudo apt install vsftpd                 # install a lab server
cat /etc/vsftpd.conf | grep -v "#"      # show only active settings
cat /etc/ftpusers                       # users denied FTP login
```

### Risky settings to look for

| Setting | Why it matters |
|---|---|
| `anonymous_enable=YES` | Anyone can log in |
| `anon_upload_enable=YES` | Anonymous can upload |
| `anon_mkdir_write_enable=YES` | Anonymous can create folders |
| `no_anon_password=YES` | No password prompt for anonymous |
| `anon_root=<dir>` | Anonymous home directory |
| `write_enable=YES` | Allows STOR, DELE, RNFR, RNTO, MKD, RMD, APPE, SITE |
| `hide_ids=YES` | Shows owner as `ftp`, hides real UID/GID |
| `ls_recurse_enable=YES` | Allows `ls -R` (whole tree at once) |
| `chroot_local_user=YES` | Locks local users into their home dir |

## Connecting & using the client

```bash
ftp <target>            # log in as "anonymous" if allowed
```

| `ftp>` command | What it does |
|---|---|
| `ls` | List directory |
| `ls -R` | Recursive listing (if enabled) |
| `status` | Show client/connection settings |
| `debug` | Turn on debug output |
| `trace` | Show the raw FTP commands sent |
| `get <file>` | Download a file (escape spaces: `get Important\ Notes.txt`) |
| `put <file>` | Upload a file from the current local folder |
| `exit` | Close the session |

```bash
wget -m --no-passive ftp://anonymous:anonymous@<target>   # mirror everything (noisy!)
```

Upload test: `touch testupload.txt` then `put testupload.txt`. Write access on an FTP that feeds a web server can lead to a web shell / RCE.

## Footprinting with Nmap

```bash
sudo nmap --script-updatedb                               # update NSE script database
find / -type f -name ftp* 2>/dev/null | grep scripts      # list FTP NSE scripts
sudo nmap -sV -p21 -sC -A <target>                        # version + default scripts (ftp-anon, ftp-syst)
sudo nmap -sV -p21 -sC -A <target> --script-trace         # show what the scripts send/receive
```

Useful scripts: `ftp-anon`, `ftp-syst`, `ftp-bounce`, `ftp-brute`, `ftp-vsftpd-backdoor`, `ftp-proftpd-backdoor`.

## Manual interaction

```bash
nc -nv <target> 21                                  # grab the banner
telnet <target> 21                                  # same, via telnet
openssl s_client -connect <target>:21 -starttls ftp # FTP over TLS; also shows the certificate
```

The TLS certificate can leak hostnames, e-mail addresses and locations.
