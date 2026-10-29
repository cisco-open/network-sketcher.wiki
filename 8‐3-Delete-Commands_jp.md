**Masterファイルを直接編集するため、実行前に必ずMasterファイルをバックアップしてください。**

## 本手順でできること
**CLIから以下のdeleteコマンドを実行できます**
- [delete area](https://github.com/cisco-open/network-sketcher/wiki/8%E2%80%903-Delete-Commands_jp#delete-area) *Added in Ver 2.6.1
- [delete ip_address](https://github.com/cisco-open/network-sketcher/wiki/8‐3-Delete-Commands_jp#delete-ip_address)
- [delete device](https://github.com/cisco-open/network-sketcher/wiki/8%E2%80%903-Delete-Commands_jp#delete-device) *Added in Ver 2.6.1
- [delete l1_link](https://github.com/cisco-open/network-sketcher/wiki/8%E2%80%903-Delete-Commands_jp#delete-l1_link) *Added in Ver 2.6.1
- [delete l2_segment](https://github.com/cisco-open/network-sketcher/wiki/8‐3-Delete-Commands_jp#delete-l2_segment)
- [delete portchannel](https://github.com/cisco-open/network-sketcher/wiki/8%E2%80%903-Delete-Commands_jp#delete-portchannel)
- [delete virtual_port](https://github.com/cisco-open/network-sketcher/wiki/8‐3-Delete-Commands_jp#delete-virtual_port)
- [delete vport_l1if_direct_binding](https://github.com/cisco-open/network-sketcher/wiki/8%E2%80%903-Delete-Commands_jp#delete-vport_l1if_direct_binding)
- [delete vport_l2_direct_binding](https://github.com/cisco-open/network-sketcher/wiki/8%E2%80%903-Delete-Commands_jp#delete-vport_l2_direct_binding)
- [delete waypoint](https://github.com/cisco-open/network-sketcher/wiki/8%E2%80%903-Delete-Commands_jp#delete-waypoint) *Added in Ver 2.6.1

## 基本構文
 ```bash
python [file path]/network_sketcher.py [command] --master [master file path]
 ```
* 以下のように[command] 、--master [master file path]　の場所は変更可能<br>
python [file path]/network_sketcher.py -master [master file path] [command]<br>

## delete area

エリア全体を削除します。エリア内のすべてのデバイスとそれらのインターフェース設定、接続も同時に削除されます。

 ```bash
python [file path]/network_sketcher.py delete area [area_name] --master [master file path]
 ```

* ex.<br>

+BEFORE+

#python .\network_sketcher.py show area_location --master "C:\work\[MASTER]test.xlsx"<br>
<code>[['DC1', 'DC2'], ['DC3', 'DC4']]</code>

+area deleted+

#python .\network_sketcher.py delete area 'DC3' --master "C:\work\[MASTER]test.xlsx"<br>
--- Area deleted --- DC3<br>
Devices removed: ['DC3_device_', 'SW-3']<br>
All associated links and configurations have been removed.

+AFTER+

#python .\network_sketcher.py show area_location --master "C:\work\[MASTER]test.xlsx"<br>
<code>[['DC1', 'DC2'], ['DC4']]</code>
<br><br>
[Tips]

* エリア内のすべてのデバイスが削除されます
* 削除されるデバイスに接続されているすべてのレイヤ1リンクも削除されます
* エリアレイアウトは自動的に更新されます
* Waypoint専用エリア(_wp_で終わるエリア名)も削除可能です


## delete ip_address
レイヤ３インタフェースのIPアドレスを削除します。１回に１つのIPアドレスが削除できます。
 ```bash
python [file path]/network_sketcher.py delete ip_address [device name] [layer3_portname] [ip_address/subnetmask] --master [master file path] 
 ```

* ex.<br>

**+BEFORE+ <br>**
#python .\network_sketcher.py show l3_interface --master "C:\work\\[MASTER]test.xlsx"<br>
['L3SW2', 'Vlan 100', '', '192.168.100.100/24']<br>

**+IP Address deleted+ <br>**
#python .\network_sketcher.py delete ip_address 'L3SW2' 'Vlan 100' '192.168.100.100/24' --master "C:\work\\[MASTER]test.xlsx"<br>
--- IP Address deleted ---  L3SW2,Vlan 100,192.168.100.100/24<br>

**+AFTER+ <br>**
#python .\network_sketcher.py show l3_interface --master "C:\work\\[MASTER]test.xlsx"<br>
['L3SW2', 'Vlan 100', '', '']<br>

* IPv6 も同じ方法で削除できます（例：'2001:db8:1:100::100/64'）。圧縮表記で照合するため、'2001:DB8:1:100:0::100/64' と書いても一致します。


## delete device

指定したデバイスを削除します。削除されるデバイスに接続されているすべてのレイヤ1リンクも同時に削除されます。

 ```bash
python [file path]/network_sketcher.py delete device [device_name] --master [master file path]
 ```

ex.<br>

+BEFORE+

#python .\network_sketcher.py show device --master "C:\work[MASTER]test.xlsx"<br>
<code>['DC1_device_', 'L3SW1', 'L3SW2', 'SW-1', 'SW-2', 'SW-3']</code>

#python .\network_sketcher.py show l1_link --master "C:\work[MASTER]test.xlsx"<br>
<code>[['SW-1', 'GigabitEthernet 0/0'], ['SW-3', 'GigabitEthernet 0/1']]</code>
<code>[['SW-1', 'GigabitEthernet 0/1'], ['SW-2', 'GigabitEthernet 0/0']]</code>
<code>[['SW-2', 'GigabitEthernet 0/1'], ['L3SW1', 'GigabitEthernet 0/0']]</code>

+device deleted+

#python .\network_sketcher.py delete device 'SW-2' --master "C:\work[MASTER]test.xlsx"<br>
--- Device deleted --- SW-2


+AFTER+

#python .\network_sketcher.py show device --master "C:\work[MASTER]test.xlsx"<br>
<code>['DC1_device_', 'L3SW1', 'L3SW2', 'SW-1', 'SW-3']</code>


#python .\network_sketcher.py show l1_link --master "C:\work[MASTER]test.xlsx"<br>
<code>[['SW-1', 'GigabitEthernet 0/0'], ['SW-3', 'GigabitEthernet 0/1']]</code>
<br><br>

[Tips]

* 削除されるデバイスに接続されているすべてのレイヤ1リンクも削除されます
* エリア内の最後のデバイスの場合は削除できません（delete areaコマンドを使用してください）
* ウェイポイント（_wp_で終わるエリアのデバイス）の場合は、delete waypointコマンドを使用してください

## delete l1_link

デバイス間のレイヤ1物理接続を削除します。１回に１つの物理リンクが削除できます。

 ```bash
python [file path]/network_sketcher.py delete l1_link [from_device] [from_portname] --master [master file path]
 ```

* ex.<br>

+BEFORE+


#python .\network_sketcher.py show l1_link --master "C:\work\[MASTER]test.xlsx"<br>
<code>[['SW-1', 'GigabitEthernet 0/0'], ['SW-3', 'GigabitEthernet 0/1']]</code>
<code>[['SW-1', 'GigabitEthernet 0/1'], ['SW-2', 'GigabitEthernet 0/0']]</code>

+l1_link deleted+

#python .\network_sketcher.py delete l1_link 'SW-1' 'GigabitEthernet 0/1' --master "C:\work\[MASTER]test.xlsx"<br>
--- Layer 1 link deleted --- SW-1 GigabitEthernet 0/1 <-> SW-2 GigabitEthernet 0/0

+AFTER+


#python .\network_sketcher.py show l1_link --master "C:\work\[MASTER]test.xlsx"<br>
<code>[['SW-1', 'GigabitEthernet 0/0'], ['SW-3', 'GigabitEthernet 0/1']]</code>
<br><br>
[Tips]

* fromデバイスとfromポート名のみを指定します(toデバイス/toポートは自動的に特定されます)
* ポート名にスペースが含まれるため、シングルクォート('port 0')で囲む必要があります


## delete l2_segment
インタフェースに設定されたVLAN等のレイヤ２セグメントを削除します。１回に１つのレイヤ２セグメントが削除できます。
 ```bash
python [file path]/network_sketcher.py delete ip_address [device name] [layer2_portname] [l2segment_name] --master [master file path] 
 ```

* ex.<br>

**+BEFORE+ <br>**
#python .\network_sketcher.py show l3_interface --master "C:\work\\[MASTER]test.xlsx"<br>
['L3SW2', 'GigabitEthernet 0/0', '', 'Vlan100,Vlan200,Vlan300,addvlan999', '']<br>

**+l2_segment deleted+ <br>**
＃python .\network_sketcher.py delete l2_segment 'L3SW2' 'GigabitEthernet 0/0' 'addvlan999' --master "C:\work\\[MASTER]test.xlsx"<br>
--- l2 Segment deleted ---  L3SW2,GigabitEthernet 0/0,addvlan999<br>

**+AFTER+ <br>**
#python .\network_sketcher.py show l3_interface --master "C:\work\\[MASTER]test.xlsx"<br>
['L3SW2', 'GigabitEthernet 0/0', '', 'Vlan100,Vlan200,Vlan300', '']<br>

**[Tips]**
- VLAN 単位で照合します。`Vlan1` を削除するとポートの `Vlan1_UNTAG_` も消え、`Vlan1_UNTAG_` を指定すると `Vlan1` が消えます

## delete portchannel
レイヤ１インタフェースに設定されたポートチャネル(LAG)を削除します。ポートチャネルに設定されているレイヤ２セグメントも一緒に削除されます。
 ```bash
python [file path]/network_sketcher.py delete portchannel [device name] [layer1_portname] --master [master file path] 
 ```

* ex.<br>

**+BEFORE+ <br>**
#python .\network_sketcher.py show l2_interface --master "C:\work\\[MASTER]test.xlsx"<br>
['L3SW1', 'GigabitEthernet 0/0', 'PortChannel 1', 'vlan1', '']<br>
['L3SW1', 'GigabitEthernet 0/1', 'PortChannel 1', 'vlan1', '']<br>

#python .\network_sketcher.py show l3_interface --master "C:\work\\[MASTER]test.xlsx"<br>
['L3SW1', 'PortChannel 1', '', '']<br>

**+portchannel deleted+ <br>**
＃python .\network_sketcher.py delete portchannel 'L3SW1' 'GigabitEthernet 0/0' --master "C:\work\\[MASTER]test.xlsx"<br>
--- portchannel deleted ---  L3SW1,GigabitEthernet 0/0,PortChannel 1<br>

＃python .\network_sketcher.py delete portchannel 'L3SW1' 'GigabitEthernet 0/1' --master "C:\work\\[MASTER]test.xlsx"<br>
--- portchannel deleted ---  L3SW1,GigabitEthernet 0/1,PortChannel 1<br>

**+AFTER+ <br>**
#python .\network_sketcher.py show l2_interface --master "C:\work\\[MASTER]test.xlsx"<br>
['L3SW1', 'GigabitEthernet 0/0', '', '', '']<br>
['L3SW1', 'GigabitEthernet 0/1', '', '', '']<br>

#python .\network_sketcher.py show l3_interface --master "C:\work\\[MASTER]test.xlsx"<br>
['L3SW1', 'GigabitEthernet 0/0', '', '']<br>
['L3SW1', 'GigabitEthernet 0/1', '', '']<br>

## delete virtual_port
VLANインタフェース(SVI)等のレイヤ３インタフェースを削除します。ポートチャネルの削除はできません。
 ```bash
python [file path]/network_sketcher.py delete virtual_port [device name] [virtual_portname] --master [master file path] 
 ```

* ex.<br>

**+BEFORE+ <br>**
#python .\network_sketcher.py show l2_interface --master "C:\work\\[MASTER]test.xlsx"<br>
['L3SW2', '', 'addvlan 999', '', '']<br>
['L3SW2', '', 'Vlan 300', 'Vlan300', '']<br>

#python .\network_sketcher.py show l3_interface --master "C:\work\\[MASTER]test.xlsx"<br>
['L3SW2', 'Vlan 300', '', '']<br>
['L3SW2', 'addvlan 999', '', '']<br>

**+virtual_port deleted+ <br>**
＃python .\network_sketcher.py delete virtual_port 'L3SW2' 'addvlan 999' --master "C:\work\\[MASTER]test.xlsx"<br>
--- Virtual Port deleted ---  L3SW2,addvlan 999<br>

**+AFTER+ <br>**
#python .\network_sketcher.py show l2_interface --master "C:\work\\[MASTER]test.xlsx"<br>
['L3SW2', '', 'Vlan 300', 'Vlan300', '']<br>

#python .\network_sketcher.py show l3_interface --master "C:\work\\[MASTER]test.xlsx"<br>
['L3SW2', 'Vlan 300', '', '']<br>

## delete vport_l1if_direct_binding
レイヤ１ポートと接続されたVirtual Portを削除します。このコマンドによりVirtual portに接続されたVLANなどのレイヤ２要素も削除されます。

 ```bash
python [file path]/network_sketcher.py delete vport_l1if_direct_binding [device name] [vport_name_direct_binding] --master [master file path] 
 ```
* ex.<br>

**+BEFORE+ <br>**
#python .\network_sketcher.py show l2_interface --master "C:\work\\[MASTER]test.xlsx"<br>
['Catalyst 3560', 'GigabitEthernet 0/0', 'GigabitEthernet 0/0.100', '', 'vlan100']<br>

**+vport_l1if_direct_binding deleted+ <br>**
＃python .\network_sketcher.py delete vport_l1if_direct_binding "Catalyst 3560" "GigabitEthernet 0/0.100" --master "C:\work\\[MASTER]test.xlsx"<br>
--- vport_l1if_direct_binding deleted ---  Catalyst 3560,GigabitEthernet 0/0.100,vlan100<br>

**+AFTER+ <br>**
#python .\network_sketcher.py show l2_interface --master "C:\work\\[MASTER]test.xlsx"<br>
['Catalyst 3560', 'GigabitEthernet 0/0', '', '', '']<br>

## delete vport_l2_direct_binding
Virtualポートで直接VLAN(l2_segment)のようなレイヤ２を送受信する要素を削除します。

 ```bash
python [file path]/network_sketcher.py delete vport_l2_direct_binding [device name] [virtual port] [l2_name_direct_binding] --master [master file path] 
 ```
* ex.<br>

**+BEFORE+ <br>**
#python .\network_sketcher.py show l2_interface --master "C:\work\\[MASTER]test.xlsx"<br>
['Catalyst 3560', 'GigabitEthernet 0/0', 'GigabitEthernet 0/0.100', '', 'vlan100']<br>

**+virtual_port deleted+ <br>**
＃python .\network_sketcher.py delete vport_l2_direct_binding "Catalyst 3560" "GigabitEthernet 0/0.100" vlan100 --master "C:\work\\[MASTER]test.xlsx"<br>
--- vport_l2_direct_binding deleted ---  Catalyst 3560,GigabitEthernet 0/0.100,vlan100<br>

**+AFTER+ <br>**
#python .\network_sketcher.py show l2_interface --master "C:\work\\[MASTER]test.xlsx"<br>
['Catalyst 3560', 'GigabitEthernet 0/0', 'GigabitEthernet 0/0.100', '', '']<br>


**[Tips]**
- delete l2_segment と同じく VLAN 単位で照合します（`vlan100` を指定すると `vlan100_UNTAG_` も消えます）

## delete waypoint

Waypoint専用エリアからwaypointを削除します。削除されるwaypointに接続されているすべてのレイヤ1リンクも同時に削除されます。

 ```bash
python [file path]/network_sketcher.py delete waypoint [waypoint_name] --master [master file path]
 ```

* ex.<br>

+BEFORE+

#python .\network_sketcher.py show waypoint_location --master "C:\work\[MASTER]test.xlsx"<br>
<code>['WAN-1_wp_', [['WAN-1', 'WAN-2', 'WAN-3']]]</code>

#python .\network_sketcher.py show l1_link --master "C:\work\[MASTER]test.xlsx"<br>
<code>[['SW-1', 'GigabitEthernet 0/0'], ['WAN-2', 'port 0']]</code>
<code>[['WAN-2', 'port 1'], ['SW-2', 'GigabitEthernet 0/0']]</code>

+waypoint deleted+

#python .\network_sketcher.py delete waypoint 'WAN-2' --master "C:\work\[MASTER]test.xlsx"<br>
--- Waypoint deleted --- WAN-2<br>
Associated links removed: 2<br>

+AFTER+

#python .\network_sketcher.py show waypoint_location --master "C:\work\[MASTER]test.xlsx"<br>
<code>['WAN-1_wp_', [['WAN-1', 'WAN-3']]]</code>

#python .\network_sketcher.py show l1_link --master "C:\work\[MASTER]test.xlsx"<br>
(WAN-2に接続されていたリンクは削除されています)

[Tips]

* Waypointはwaypoint専用エリア(_wp_で終わるエリア名)内に配置されている必要があります
* 削除されるwaypointに接続されているすべてのレイヤ1リンクも削除されます
* 通常のデバイス(非waypoint)は削除できません(代わりにデバイス削除コマンドを使用してください)
* Waypointエリア内のデバイス配置は自動的に更新されます