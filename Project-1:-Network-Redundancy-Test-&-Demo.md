## Test Plan Commands:

| Test #1 | Description/Objective | Command/s Run  |
| ------------- | ------------- | ------------- |
| 1  | If we curl the WAN interface (eth0) on vyos01 from WAN it should return web01  | curl http://10.0.17.17 |
| 2  | Curl the WAN interface (eth0) on vyos2 from WAN it will return web01  | curl http://10.0.17.57 |
| 3  | Curl the WAN interface on the VRRP ip we configured at the start  | curl http://10.0.17.77  |
| 4  | We can verify the funct. of our vrrp ip address from xubuntu-wan by using ARP  | arp -a |
| 5  | Also from our xubuntu-wan box, we can verify that SSH works with MFA to web01  | ssh cfloquet@10.0.17. |
| 6  | Content Cell  | Content       |
| 7  | Content Cell  | Content       |
| 8  | Content Cell  | Content       |
| 9  | Content Cell  | Content       |