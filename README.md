# Mạng 2 chi nhánh, 2 ISP (lab EVE-NG / PNETLab, Cisco IOL)

![Topology](topology.png)

Công nghệ: VLAN, LACP, Rapid-PVST+, HSRP, OSPF area 0, eBGP, PAT, GRE over IPsec.

```
configs/branch-a, branch-b   Access, Core, Router biên
configs/isp                  Viettel, FPT
configs/vpcs                 IP cho VPC
```

## 1. Địa chỉ

| VLAN | Subnet | HSRP Active / STP root | Switch, VPC |
|---|---|---|---|
| 10 | 192.168.10.0/24 | SWcore-1A | SW-1A, VPC16 |
| 20 | 192.168.20.0/24 | SWcore-2A | SW-2A, VPC17 |
| 30 | 192.168.30.0/24 | SWcore-1A | SW-3A, VPC18 |
| 40 | 192.168.40.0/24 | SWcore-1B | SW-1B, VPC19 |
| 50 | 192.168.50.0/24 | SWcore-2B | SW-2B, VPC20 |
| 60 | 192.168.60.0/24 | SWcore-1B | SW-3B, VPC21 |

Gateway ảo là `.1`, Core-1 là `.2`, Core-2 là `.3`, VPC là `.10`. VLAN 99 nối OSPF giữa 2 Core (A: 192.168.99.0/30, B: 192.168.98.0/30).

| Link (/30) | Đầu .1 | Đầu .2 |
|---|---|---|
| 192.168.11.0 | Router-1A e0/1 | Router-2A e0/1 |
| 192.168.12.0 | Core-1A e0/0 | Router-1A e0/2 |
| 192.168.13.0 | Core-1A e0/1 | Router-2A e0/2 |
| 192.168.23.0 | Core-2A e0/0 | Router-1A e0/3 |
| 192.168.22.0 | Core-2A e0/1 | Router-2A e0/3 |
| 192.168.33.0 | Router-1B e0/1 | Router-2B e0/1 |
| 192.168.34.0 | Core-1B e0/0 | Router-1B e0/2 |
| 192.168.35.0 | Core-1B e0/1 | Router-2B e0/2 |
| 192.168.45.0 | Core-2B e0/0 | Router-1B e0/3 |
| 192.168.44.0 | Core-2B e0/1 | Router-2B e0/3 |
| 113.0.11.0 | Viettel e0/0 | Router-1A e0/0 |
| 113.0.13.0 | Viettel e0/1 | Router-1B e0/0 |
| 113.0.12.0 | FPT e0/0 | Router-2A e0/0 |
| 113.0.14.0 | FPT e0/1 | Router-2B e0/0 |
| 112.0.12.0 | Viettel e0/3 | FPT e0/3 |

Mạng Internet: 112.0.13.0/24 (Viettel e0/2), 112.0.11.0/24 (FPT e0/2).

Access nối Core: `e0/0` lên Core-1, `e0/1` lên Core-2. Trên cả 2 Core, SW-1 vào `e1/0`, SW-2 vào `e1/1`, SW-3 vào `e1/2`. LACP dùng `e0/2-3`.

| Tunnel | Subnet | Đầu .1 - .2 | OSPF cost |
|---|---|---|---|
| Tunnel1 | 10.0.1.0/30 | 1A - 1B | 10 (chính) |
| Tunnel2 | 10.0.2.0/30 | 2A - 1B | 50 (dự phòng) |
| Tunnel3 | 10.0.3.0/30 | 1A - 2B | 50 (dự phòng) |
| Tunnel4 | 10.0.4.0/30 | 2A - 2B | 10 (chính) |

## 2. Thiết kế

- STP root trùng HSRP Active để traffic không đi vòng, đồng thời chia tải giữa 2 Core.
- Mỗi router biên chạy eBGP với 1 ISP và chỉ nhận route. Router không quảng bá gì nên công ty không thể thành transit.
- ISP gửi default route. Router biên đẩy default vào OSPF: Viettel metric 1, FPT metric 100.
- Mất một đường ISP, traffic vẫn ra qua router còn lại. Bảng route có thể trỏ về default của router Viettel chi nhánh kia, nhưng gói đi ngang router FPT cùng chi nhánh sẽ ra Internet tại đó.
- NAT loại trừ traffic 192.168.x.x đến 192.168.x.x.
- GRE để chạy được OSPF, IPsec để mã hóa. Route /32 tới IP WAN của peer giúp tránh recursive routing.
- Cả 2 chi nhánh dùng AS 123 và nối với nhau qua tunnel.

## 3. Triển khai

Cấu hình theo thứ tự: ISP, Router biên, Core, Access, VPC. Nên bắt đầu từ thiết bị chưa có cấu hình (wipe) để không sót lệnh cũ.
Vào `configure terminal`, dán cả file, sau đó `write memory`. Với VPC, dán file `.vpc`.

Nếu image không hỗ trợ `sha256` hoặc `group 14`, đổi thành `sha` và `group 5` ở cả 4 router.

## 4. Kiểm tra

| Lệnh | Mong đợi |
|---|---|
| `show etherchannel summary` | Po1(SU), 2 cổng (P) |
| `show standby brief` | Active đúng bảng VLAN |
| `show ip ospf neighbor` | Core: 3 neighbor, router biên: 5 |
| `show ip bgp summary` | Router biên: 1 neighbor đã lên |
| `show crypto isakmp sa` | QM_IDLE |
| `show ip nat translations` | Có entry khi ping Internet |

Từ VPC16: ping `192.168.10.1`, `192.168.40.10` và `112.0.13.10`.

Test failover:

| Hành động | Kết quả |
|---|---|
| Shutdown 1 link LACP | Port-channel vẫn up |
| Tắt hẳn SWcore-1A | SWcore-2A thành Active VLAN 10, 30 |
| Shutdown e0/0 trên Router-Bien-1A | Vẫn ping được 112.0.13.10 |
| Shutdown Tunnel1 trên Router-Bien-1A | A-B vẫn thông qua tunnel khác |

Sự cố thường gặp: Port-channel không lên thì kiểm tra cấu hình trunk hai đầu. Tunnel không lên thì ping IP WAN của peer trước.

## 5. Giới hạn của bản tối giản

Bản này không có xác thực OSPF/HSRP/BGP, root guard, BPDU guard, giới hạn VLAN trên trunk, HSRP track và iBGP. Khi một Core mất cả 2 uplink, nó vẫn giữ Active và chuyển traffic qua VLAN 99.
PSK dùng chung `0.0.0.0` chỉ phù hợp cho lab. Không dùng cấu hình này cho mạng thật.
