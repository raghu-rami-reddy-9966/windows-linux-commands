# Windows and Linux Commands for IT Support

A beginner-friendly cheat sheet of useful commands I use while learning IT support.

## Command Table

| Task | Windows (CMD/PowerShell) | Linux |
| --- | --- | --- |
| Show IP address | `ipconfig` | `ip addr` |
| Test network connection | `ping 8.8.8.8` | `ping 8.8.8.8` |
| Show DNS details | `nslookup example.com` | `nslookup example.com` |
| List files | `dir` | `ls -la` |
| Change folder | `cd foldername` | `cd foldername` |
| Show current folder | `cd` | `pwd` |
| Copy a file | `copy file.txt backup.txt` | `cp file.txt backup.txt` |
| Move/rename a file | `move old.txt new.txt` | `mv old.txt new.txt` |
| Delete a file | `del file.txt` | `rm file.txt` |
| Show running processes | `tasklist` | `ps aux` |
| System information | `systeminfo` | `uname -a` |
| Disk space | `dir` / Disk Management | `df -h` |
| Clear screen | `cls` | `clear` |
| Get help | `command /?` | `man command` |

## IT Support Tips

- Check the IP address first when a user cannot access the network.
- Use `ping` to test connectivity step by step: gateway, DNS, then internet.
- Always confirm before deleting files or stopping processes.
- Document the commands used and the result in the support ticket.

## Goal

Practice these commands regularly to become confident in Windows and Linux support.
