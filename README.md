# Linux Handbooks

Three beginner-friendly, illustrated handbooks for Linux servers. Every command is explained in plain words first, then shown, then broken down word by word. Each step links to its source: the exact moment in a video where it's demonstrated, or the matching part of the article.

| Book | What it covers |
| --- | --- |
| [How a Linux server finds things and runs things](folders-and-services.html) | The folder map (FHS), "everything is a file", systemd, unit files, systemctl, journalctl and logs, and a troubleshooting walkthrough. Built from 3 videos. |
| [Locking down your Linux server](security.html) | Users and sudo, SSH keys, closing ports, firewalls (ufw, firewalld, iptables), fail2ban, updates, permissions and ACLs, SELinux, GPG encryption, malware scanning and monitoring. Built from 12 videos. |
| [Is this Linux server slow? The first 60 seconds](performance.html) | Ten standard commands (uptime, dmesg, vmstat, mpstat, pidstat, iostat, free, sar, top) for a first-minute performance check, with every output column explained. Built from the Netflix Tech Blog article *Linux Performance Analysis in 60,000 Milliseconds*. |

Open `index.html` for the landing page. The pages are plain HTML files with no build step.

## Sources

Videos by StackMonsters, CodeLucky, Tech With Diego, M Prashant and the Packt course *Mastering Linux Security and Hardening*. Each book's appendix lists every video with a full timestamped breakdown. The performance handbook is built from the Netflix Tech Blog article *Linux Performance Analysis in 60,000 Milliseconds* (Brendan Gregg and the Netflix Performance Engineering team).
