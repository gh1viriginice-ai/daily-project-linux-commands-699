# Linux Commands Reference

## Files
```
ls -la / find /name -type f / grep -r "pattern"
cp -r / mv / rm -rf / mkdir -p
chmod 755 / chown user:group
```

## Process
```
ps aux / top / htop
kill -9 <pid> / pkill <name>
bg / fg / jobs / nohup
```

## Network
```
curl -v <url> / wget <url>
ss -tlnp / netstat -tlnp
ip addr / ping / traceroute
```

## System
```
df -h / du -sh *
free -m / uname -a
systemctl status/start/stop <svc>
journalctl -u <svc> -f
```
