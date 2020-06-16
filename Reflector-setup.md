# Systemd configuration file: cwc-reflector.service
```
[Unit]
Description=CWC Reflector Server
After=network.target

[Service]
WorkingDirectory=/home/cwc
ExecStart=/home/cwc/cwc-reflector  -address 0.0.0.0:7388
Type=simple
PIDFile=/var/run/cwc-reflector.pid
User=cwc
Group=cwc

[Install]
WantedBy=default.target

```