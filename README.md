# Cybersecurity Lab

Практический стенд и портфолио лабораторных работ по сетям, администрированию Linux, анализу трафика и основам Offensive Security.

## Среда
- **Host:** Windows 11, AMD Ryzen 7 8845HS, 32 GB RAM, VirtualBox 7.2.24
- **Target / Lab OS:** Ubuntu 26.04 (`enp0s3` в NAT, `10.0.2.15/24`)
- **Attacker OS:** Kali Linux (в планах — интеграция во внутреннюю сеть стенда)
- **Инструменты:** VirtualBox, Cisco Packet Tracer, Wireshark, `ip`, `ss`, `ping`

## Разделы
- `01-networking/` — базовая сетевая диагностика, маршрутизация, DNS, порты
- `02-linux-admin-logs/` — пользователи, права, службы, системные журналы
- `03-traffic-analysis/` — захват и разбор пакетов в Wireshark / `tcpdump`
- `04-offensive-security/` — разведка, сканирование, анализ поверхности атаки (только в изолированной лабе)
