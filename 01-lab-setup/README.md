# 01. Setup và sơ đồ mạng

## Mạng

Lab có ba mạng. OPNsense có ba card mạng:

- **WAN:**  bridge
- **LAN:** `192.168.10.0/24`.
- **DMZ:** `192.168.20.0/24`.

![Sơ đồ mạng lab](images/network-topology.png)

## Máy ảo

### Parrot

- **Địa chỉ:** `192.168.1.13\24`
- **Vai trò:** là máy tấn công

### OPNsense

- **Địc chỉ:** `192.168.1.22\24`
- **Vai trò:** là tưởng lửa phân vùng wan, lan, dmz
![Cấu hình](images/firewall.png)
![Rule Wan](images/rule-wan.png)
![Rule OPT1](images/rule-opt.png)
### Ubuntu Server

- **Địa chỉ:** `192.168.20.100\24`
- **Vai trò:** chạy Docker và máy chủ web trong DMZ.

### Window Server (DC)

- **Địa chỉ:** `192.168.10.10\24`
- **Vai trò:** bộ điều khiển miền.

### Window Server (File server)

- **Địa chỉ:** `192.168.10.20\24`
- **Vai trò:** máy chủ tệp Windows.

### Window Client (PC1)

- **Địa chỉ:** `192.168.10.100\24`
- **Vai trò:** máy trạm của nhân viên 1.

### Window Client (PC2)

- **Địa chỉ:** `192.168.10.110\24`
- **Vai trò:** máy trạm của IT 1.

### Window Client (PC3)

- **Địa chỉ:** `192.168.10.120\24`
- **Vai trò:** máy trạm của quản lý.




