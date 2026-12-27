# Linux Network Services Lab: DNS, Email, HTTPS and Monitoring

A working client-server network I built with my team for the System and Network Administration (SNA) module at Asia Pacific University (APU): a **Rocky Linux** server and an **Ubuntu** client on a VirtualBox internal network, with core services set up, secured and tested from the client side.

## Network
| Machine | Role | FQDN | Address |
|---|---|---|---|
| Rocky Linux | Server | server.cyberteam.local | 192.168.100.2 |
| Ubuntu | Client | client.cyberteam.local | 192.168.100.3 |

## Services
- **DNS (BIND):** forward and reverse lookup zones for `cyberteam.local`, checked with `named-checkconf` and `named-checkzone`, and tested from the client
- **Email (Postfix and Dovecot):** local mail users, SSL/TLS for mail, and sending and receiving tested in Thunderbird on the client
- **Web server (Apache with HTTPS):** a virtual host for the team site, a TLS certificate and key, and tests with DNS lookup, `curl` and the browser
- **Monitoring (Prometheus and Grafana):** Node Exporter on both machines, Prometheus scraping the server and the client, and Grafana dashboards comparing them
- **Firewall:** firewall rules opened for each service so the client could reach it

## Troubleshooting
A big part of the project was fixing what broke, using service status, logs, firewall rules and connectivity checks:
- Errors in `named.conf` and a wrong reverse zone record
- Thunderbird "relay access denied" and auto-setup failures
- Apache config file naming, a wrong OpenSSL certificate path and the missing `mod_ssl` package
- Network connectivity between the two VMs
- A Prometheus config file permission problem and Node Exporter not reachable from the server

## What I took from it
Hands-on Linux server administration: installing and configuring services, securing them with TLS and firewall rules, and monitoring and troubleshooting a real network. It is the base for the security work I want to do.

## My part
I worked on every part of the project alongside my teammates: DNS, email, the monitoring service and troubleshooting.

## Team
Group project for the SNA module at APU, done with four teammates.

This repo is a summary in my own words. The full report is not published here because it contains my classmates' details.

Fady Mohamed, BSc Computer Science (Cyber Security), APU.
