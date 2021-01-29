## Test Plan Commands:

| Test #1 | Description/Objective | Command/s Run  |
| ------------- | ------------- | ------------- |
| 1  | If we curl the WAN interface (eth0) on vyos01 from WAN it should return web01  | curl http://10.0.17.17 |
| 2  | Curl the WAN interface (eth0) on vyos2 from WAN it will return web01  | curl http://10.0.17.57 |
| 3  | Curl the WAN interface on the VRRP ip we configured at the start  | curl http://10.0.17.77  |
| 4  | We can verify the funct. of our vrrp ip address from xubuntu-wan by using ARP  | arp -a |
| 5  | Also from our xubuntu-wan box, we can verify that SSH works with MFA to web01  | ssh cfloquet@10.0.17. |
| 6  | Now from xubuntu-lan (after testing dns & internet) use ARP to show VRRP  | arp -a  |
| 7  | Gateway disconnection check (uncheck interface on vyos01)  | Disconnect interface, rerun 1-4     |
| 8  | Use tracepath to show each step along route to champlain.edu  | tracepath -m 3 champlain.edu     |

## Video Demo of Test Commands:

[Link to Panopto Video Demo](https://pro.panopto.com/Panopto/Pages/Viewer.aspx?tid=fe7ffbe8-8105-4135-988c-acbf01661af2)