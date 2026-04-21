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
