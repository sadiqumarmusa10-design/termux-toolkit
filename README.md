# My Termux Commands

## Setup
pkg update && pkg upgrade
pkg install python git nmap

## Debian (proot)
proot-distro install debian
proot-distro login debian

## Nmap
nmap -sV 192.168.1.1
nmap -p 1-1000 192.168.1.1
hydra-notes.mdsetup.shnmap-cheatsheet.md
  hydra-notes.md.                          # 🔐 Hydra Notes

## Basic Syntax
hydra -l username -p password TARGET SERVICE

## Common Examples

### SSH
hydra -l root -P wordlist.txt ssh://192.168.1.1

### FTP
hydra -l admin -P passwords.txt ftp://192.168.1.1

### HTTP Login
hydra -l admin -P list.txt TARGET http-post-form "/login:user=^USER^&pass=^PASS^:F=incorrect"

## Wordlists Location
/usr/share/wordlists/rockyou.txt

## Tips
- Always get permission before testing
- Use on your own devices only
- For ethical hacking practice only
