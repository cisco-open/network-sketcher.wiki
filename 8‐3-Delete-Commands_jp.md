## 本手順でできること
**CLIから以下のdeleteコマンドを実行できます**
- [delete ip_address](https://github.com/cisco-open/network-sketcher/wiki/8%E2%80%902-Add-Commands_jp/_edit#delete-ip_address)
- [delete l2_segment](https://github.com/cisco-open/network-sketcher/wiki/8%E2%80%902-Add-Commands_jp/_edit#delete-l2_segment)
- [delete virtual_port](https://github.com/cisco-open/network-sketcher/wiki/8%E2%80%902-Add-Commands_jp/_edit#delete-virtual_port)



## 基本構文
 ```bash
python [file path]/network_sketcher.py [command] --master [master file path]
 ```
* 以下のように[command] 、--master [master file path]　の場所は変更可能<br>
python [file path]/network_sketcher.py -master [master file path] [command]<br>


## delete ip_address
レイヤ３インタフェースにIPアドレスを作成します。１回に１つのIPアドレスが作成できます。複数のIPアドレスの作成が可能です。
 ```bash
python [file path]/network_sketcher.py add ip_address [hostname] [layer3_portname] [ip_address/subnetmask]　--master [master file path] 
 ```

* ex.<br>
＃python .\network_sketcher.py add ip_address 'L3SW2' 'Vlan 100' '192.168.100.100/24'　--master "C:\work\\[MASTER]test.xlsx"<br>
--- Added IP Address Segment ---  L3SW2,Vlan 100,192.168.100.100/24<br>

## delete l2_segment
インタフェースにVLAN等のレイヤ２セグメントを作成します。１回に１つのレイヤ２セグメントが作成できます。複数のレイヤ２セグメントの作成が可能です。
 ```bash
python [file path]/network_sketcher.py add ip_address [hostname] [layer2_portname] [l2segment_name]　--master [master file path] 
 ```

* ex.<br>
＃python .\network_sketcher.py add l2_segment 'L3SW2' 'GigabitEthernet 0/0' 'addvlan999'　--master "C:\work\\[MASTER]test.xlsx"<br>
--- Added l2 Segment ---  L3SW2,GigabitEthernet 0/0,addvlan999<br>

## delete virtual_port
VLANインタフェース(SVI)等のレイヤ３インタフェースを作成します。
 ```bash
python [file path]/network_sketcher.py add virtual_port [hostname] [virtual_portname]　--master [master file path] 
 ```

* ex.<br>
＃python .\network_sketcher.py add l2_segment 'L3SW2' 'GigabitEthernet 0/0' 'addvlan999'　--master "C:\work\\[MASTER]test.xlsx"<br>
--- Added virtual Port ---  L3SW2,addvlan 999<br>