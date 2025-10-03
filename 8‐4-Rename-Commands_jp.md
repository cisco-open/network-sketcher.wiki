**Masterファイルを直接編集するため、実行前に必ずMasterファイルをバックアップしてください。**

## 本手順でできること
**CLIから以下のdeleteコマンドを実行できます**
- [rename device_name](https://github.com/cisco-open/network-sketcher/wiki/8%E2%80%904-Rename-Commands_jp/_edit#rename-device_name)
- [rename port_name](https://github.com/cisco-open/network-sketcher/wiki/8%E2%80%904-Rename-Commands_jp/_edit#rename-port_name)

## 基本構文
 ```bash
python [file path]/network_sketcher.py [command] --master [master file path]
 ```
* 以下のように[command] 、--master [master file path]　の場所は変更可能<br>
python [file path]/network_sketcher.py -master [master file path] [command]<br>


## rename device_name
デバイス名を変更します。
 ```bash
python [file path]/network_sketcher.py rename device_name [Original device name] [Updated device name] --master [master file path] 
 ```

* ex.<br>

**+BEFORE+ <br>**
#python .\network_sketcher.py show l3_interface --master "C:\work\\[MASTER]test.xlsx"<br>
['L3SW2', 'Vlan 100', '', '192.168.100.100/24']<br>

**+IP Address deleted+ <br>**
＃python .\network_sketcher.py delete ip_address 'L3SW2' 'Vlan 100' '192.168.100.100/24' --master "C:\work\\[MASTER]test.xlsx"<br>
--- IP Address deleted ---  L3SW2,Vlan 100,192.168.100.100/24<br>

**+AFTER+ <br>**
#python .\network_sketcher.py show l3_interface --master "C:\work\\[MASTER]test.xlsx"<br>
['L3SW2', 'Vlan 100', '', '']<br>

## rename port_name
ポート名及びポート番号を変更します。
 ```bash
python [file path]/network_sketcher.py rename port_name [device name] [Original port name] [Updated port name] --master [master file path] 
 ```

* ex.<br>

**+BEFORE+ <br>**
#python .\network_sketcher.py show l3_interface --master "C:\work\\[MASTER]test.xlsx"<br>
['L3SW2', 'GigabitEthernet 0/0', '', 'Vlan100,Vlan200,Vlan300,addvlan999', '']<br>

**+l2_segment deleteed+ <br>**
＃python .\network_sketcher.py delete l2_segment 'L3SW2' 'GigabitEthernet 0/0' 'addvlan999' --master "C:\work\\[MASTER]test.xlsx"<br>
--- l2 Segment deleted ---  L3SW2,GigabitEthernet 0/0,addvlan999<br>

**+AFTER+ <br>**
#python .\network_sketcher.py show l3_interface --master "C:\work\\[MASTER]test.xlsx"<br>
['L3SW2', 'GigabitEthernet 0/0', '', 'Vlan100,Vlan200,Vlan300', '']<br>

