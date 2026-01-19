**Masterファイルを直接編集するため、実行前に必ずMasterファイルをバックアップしてください。**

## 本手順でできること
**CLIから以下のaddコマンドを実行できます**
- [add area_location](https://github.com/cisco-open/network-sketcher/wiki/8%E2%80%902-Add-Commands_jp#add-area_location)
- [add device](https://github.com/cisco-open/network-sketcher/wiki/8%E2%80%902-Add-Commands_jp#add-device)
- [add device_location](https://github.com/cisco-open/network-sketcher/wiki/8%E2%80%902-Add-Commands_jp#add-device_location)
- [add ip_address](https://github.com/cisco-open/network-sketcher/wiki/8%E2%80%902-Add-Commands_jp#add-ip_address)
- [add ip_address_bulk](https://github.com/cisco-open/network-sketcher/wiki/8%E2%80%902-Add-Commands_jp#add-ip_address_bulk) *Added in Ver 2.6.2
- [add l1_link](https://github.com/cisco-open/network-sketcher/wiki/8%E2%80%902-Add-Commands_jp#add-l1_link)
- [add l1_link_bulk](https://github.com/cisco-open/network-sketcher/wiki/8%E2%80%902-Add-Commands_jp#add-l1_link_bulk)
- [add l2_segment](https://github.com/cisco-open/network-sketcher/wiki/8%E2%80%902-Add-Commands_jp#add-l2_segment)
- [add l2_segment_bulk](https://github.com/cisco-open/network-sketcher/wiki/8%E2%80%902-Add-Commands_jp#add-l2_segment_bulk) *Added in Ver 2.6.2
- [add portchannel](https://github.com/cisco-open/network-sketcher/wiki/8%E2%80%902-Add-Commands_jp#add-portchannel)
- [add portchannel_bulk](https://github.com/cisco-open/network-sketcher/wiki/8%E2%80%902-Add-Commands_jp#add-portchannel_bulk) *Added in Ver 2.6.2
- [add virtual_port](https://github.com/cisco-open/network-sketcher/wiki/8%E2%80%902-Add-Commands_jp#add-virtual_port)
- [add virtual_port_bulk](https://github.com/cisco-open/network-sketcher/wiki/8%E2%80%902-Add-Commands_jp#add-virtual_port_bulk) *Added in Ver 2.6.2
- [add vport_l1if_direct_binding](https://github.com/cisco-open/network-sketcher/wiki/8%E2%80%902-Add-Commands_jp#add-vport_l1if_direct_binding)
- [add vport_l2_direct_binding](https://github.com/cisco-open/network-sketcher/wiki/8%E2%80%902-Add-Commands_jp#add-vport_l2_direct_binding)
- [add waypoint](https://github.com/cisco-open/network-sketcher/wiki/8%E2%80%902-Add-Commands_jp#add-waypoint)

## 基本構文
 ```bash
python [file path]/network_sketcher.py [command] --master [master file path]
 ```
* 以下のように[command] 、--master [master file path]　の場所は変更可能<br>
python [file path]/network_sketcher.py -master [master file path] [command]<br>

## add area_location

エリア全体のレイアウト(配置マップ)を更新します。2次元配列でエリアの配置を指定することで、エリアの位置関係を一括で変更できます。新しいエリアも同時に追加可能です。


 ```bash
python [file path]/network_sketcher.py add area_location "[['area_name1','area_name2'],['area_name3','area_name4']]" --master [master file path]
 ```
* ex.<br>

+BEFORE+ <br>
#python .\network_sketcher.py show area_location --master "C:\work\[MASTER]test.xlsx"<br>
<code>[['DC1', 'DC2']]</code><br>


+area_location updated+ <br>
<code>＃python .\network_sketcher.py add area_location　"[['DC1','DC2'],['DC3','DC4']]" --master "C:\work\[MASTER]test.xlsx"</code><br>
--- Area layout updated ---<br>
New areas added: ['DC3', 'DC4']<br>
  Device added for DC3: DC3_device_<br>
  Device added for DC4: DC4_device_<br>
New area layout:<br>
  ['DC1', 'DC2']<br>
  ['DC3', 'DC4']<br>


+AFTER+ <br>
#python .\network_sketcher.py show area_location --master "C:\work\[MASTER]test.xlsx"<br>
<code>[['DC1', 'DC2'], ['DC3', 'DC4']]</code><br>


[Tips]
* すべての既存エリアは新しいレイアウトに含める必要があります
* 新しいエリアには自動的にデフォルトデバイスが追加されます(通常エリア: [area_name]\_device\_、waypointエリア: [area_name]から_wp_を除いた名前)
* Waypoint専用エリア(_wp_で終わるエリア名)を横に連続して配置することはできません

## add device

既存のデバイスを基準として、新しいデバイスを指定した方向に追加します。デバイスは通常のエリア(非waypointエリア)に追加されます。


 ```bash
python [file path]/network_sketcher.py add device [new_device_name] [reference_device] [direction] --master [master file path]
 ```

[direction]の指定:


UP : 基準デバイスの上に追加<br>
DOWN : 基準デバイスの下に追加<br>
LEFT : 基準デバイスの左に追加<br>
RIGHT : 基準デバイスの右に追加<br>
UP_WITH_GRID : 基準デバイスの上に行を追加して配置<br>
DOWN_WITH_GRID : 基準デバイスの下に行を追加して配置<br>
LEFT_WITH_GRID : 基準デバイスの左に列を追加して配置<br>
RIGHT_WITH_GRID : 基準デバイスの右に列を追加して配置<br>

* ex.<br>

+BEFORE+ <br>
#python .\network_sketcher.py show device_locatoin --master "C:\work\[MASTER]test.xlsx"<br>
<code>['_tmp_', [['sw1', 'sw2']]]</code><br>


+device added+ <br>
＃python .\network_sketcher.py add device 'sw4' 'sw1' RIGHT --master "C:\work\[MASTER]test.xlsx"<br>
--- Device added --- sw4 relative to sw1 with direction RIGHT<br>


+AFTER+ <br>
#python .\network_sketcher.py show device --master "C:\work\[MASTER]test.xlsx"<br>
<code>['_tmp_', [['sw1', 'sw4', 'sw2']]]</code><br>


[Tips]

* 追加するデバイス名は既存のデバイス名と重複できません
* waypointエリアに配置されているデバイスを基準にすることはできません


## add device_location

特定のエリア内のデバイス配置を更新します。2次元配列でデバイスのグリッドレイアウトを指定することで、エリア内のデバイス位置を一括で変更できます。既存のデバイスはすべて置き換えられます。


 ```bash
python [file path]/network_sketcher.py add device_location "['area_name',[['device_name1','device2_name'],['device_name3','device_name4']]]" --master [master file path]
 ```

ex.<br>

+BEFORE+ <br>
#python .\network_sketcher.py show device_location --master "C:\work\[MASTER]test.xlsx"<br>
<code>['DC1', [['SW-1', 'SW-2']]]</code><br>


+device_location updated+ <br>
<code>＃python .\network_sketcher.py add device_location "['DC1',[['SW-1','SW-2'],['SW-3','AIR']]]" --master "C:\work\[MASTER]test.xlsx"</code><br>
--- Device location updated for area "DC1" ---<br>
Added devices: ['SW-3']<br>
New device layout (normalized):<br>
  ['SW-1', 'SW-2']<br>
  ['SW-3', 'AIR']<br>


+AFTER+ <br>
#python .\network_sketcher.py show device_location --master "C:\work\[MASTER]test.xlsx"<br>
<code>['DC1', [['SW-1', 'SW-2'], ['SW-3', 'AIR']]]</code><br>


[Tips]

* デバイスグリッドは自動的に中央揃え・正規化されます
* \_AIR\_を使用して空のセルを明示的に指定できます
* 新しいデバイスが他のエリアに既に存在する場合はエラーになります
* デバイス配置の変更のみ(追加・削除なし)も可能です


## add ip_address
レイヤ３インタフェースにIPアドレスを作成します。１回に１つのIPアドレスが作成できます。繰り返すことで複数のIPアドレスの追加が可能です。
 ```bash
python [file path]/network_sketcher.py add ip_address [device name] [layer3_portname] [ip_address/subnetmask] --master [master file path] 
 ```

* ex.<br>

**+BEFORE+ <br>**
#python .\network_sketcher.py show l3_interface --master "C:\work\\[MASTER]test.xlsx"<br>
['L3SW2', 'Vlan 100', '', '']<br>

**+IP Address added+ <br>**
＃python .\network_sketcher.py add ip_address 'L3SW2' 'Vlan 100' '192.168.100.100/24' --master "C:\work\\[MASTER]test.xlsx"<br>
--- IP Address added ---  L3SW2,Vlan 100,192.168.100.100/24<br>

**+AFTER+ <br>**
#python .\network_sketcher.py show l3_interface --master "C:\work\\[MASTER]test.xlsx"<br>
['L3SW2', 'Vlan 100', '', '192.168.100.100/24']<br>


## add ip_address_bulk
This process allows you to create IP addresses for multiple Layer 3 interfaces in bulk. You can add multiple IP addresses to multiple interfaces in a single operation, significantly improving performance compared to individual add ip_address commands. Existing IP addresses on interfaces are preserved, and new addresses are merged and sorted.

 ```bash
python [file path]/network_sketcher.py add ip_address_bulk "[['device_name1','port_name1',['ip1','ip2']],['device_name2','port_name2',['ip3']]]" --master [master file path]
 ```

* ex.<br>

+BEFORE+ <br>
#python .\network_sketcher.py show l3_interface --master "C:\work\[MASTER]test.xlsx"<br>
['L3SW1', 'Vlan 100', '', '']<br>
['L3SW1', 'Vlan 200', '', '']<br>
['L3SW2', 'Vlan 100', '', '']<br>


+ip_address_bulk added+ <br>
<code>#python .\network_sketcher.py add ip_address_bulk "[['L3SW1','Vlan 100',['192.168.100.1/24']],['L3SW1','Vlan 200',['192.168.200.1/24','192.168.200.2/24']],['L3SW2','Vlan 100',['192.168.100.2/24']]]" --master "C:\work\[MASTER]test.xlsx"</code><br>
--- Added IP address(es) in bulk ---<br>
L3SW1(Vlan 100) <- 192.168.100.1/24<br>
L3SW1(Vlan 200) <- 192.168.200.1/24, 192.168.200.2/24<br>
L3SW2(Vlan 100) <- 192.168.100.2/24<br>
<br>

+AFTER+ <br>
#python .\network_sketcher.py show l3_interface --master "C:\work\[MASTER]test.xlsx"<br>
['L3SW1', 'Vlan 100', '', '192.168.100.1/24']<br>
['L3SW1', 'Vlan 200', '', '192.168.200.1/24,192.168.200.2/24']<br>
['L3SW2', 'Vlan 100', '', '192.168.100.2/24']<br>


**[Tips]**<br>
- All elements (device names, port names, IP addresses) must be enclosed in single or double quotes
- IP addresses must include subnet mask in CIDR notation (e.g., /24)
- Spaces in IP addresses are automatically removed (e.g., ' 192.168.1.1 / 24 ' becomes '192.168.1.1/24')
- Duplicate IP addresses on the same interface are automatically skipped
- IP addresses are automatically sorted numerically on each interface
- Existing IP addresses are preserved and merged with new addresses
- Invalid IP address format will generate an error for that entry only









## add l1_link

デバイス間にレイヤ1物理接続を作成します。１回に１つの物理リンクが作成できます。繰り返すことで複数のリンクの追加が可能です。

 ```bash
python [file path]/network_sketcher.py add l1_link [from_device] [to_device] [from_portname] [to_portname] --master [master file path]
 ```

* ex.<br>

+BEFORE+ <br>
#python .\network_sketcher.py show l1_link --master "C:\work\[MASTER]test.xlsx"<br>
<code>[['SW-1', 'GigabitEthernet 0/0'], ['SW-3', 'GigabitEthernet 0/1']]</code><br>


+l1_link added+ <br>
＃python .\network_sketcher.py add l1_link 'SW-1' 'SW-2' 'GigabitEthernet 0/1' 'GigabitEthernet 0/0' --master "C:\work\[MASTER]test.xlsx"<br>
--- Added Layer 1 link --- SW-1 SW-2 GigabitEthernet 0/1 GigabitEthernet 0/0<br>


+AFTER+ <br>
#python .\network_sketcher.py show l1_link --master "C:\work\[MASTER]test.xlsx"<br>
<code>[['SW-1', 'GigabitEthernet 0/0'], ['SW-3', 'GigabitEthernet 0/1']]</code><br>
<code>[['SW-1', 'GigabitEthernet 0/1'], ['SW-2', 'GigabitEthernet 0/0']]</code><br>


[Tips]

* ポート名にスペースが含まれるため、シングルクォート('port 0')で囲む必要があります


## add l1_link_bulk

複数のレイヤ1物理接続を一括で作成します。配列形式で複数のリンク定義を指定することで、効率的に複数のリンクを追加できます。

 ```bash
python [file path]/network_sketcher.py add l1_link_bulk "[['from_device1','to_device1','from_port1','to_port1'],['from_device2','to_device2','from_port2','to_port2']]" --master [master file path]
 ```

* ex.<br>

+BEFORE+ <br>
#python .\network_sketcher.py show l1_link --master "C:\work\[MASTER]test.xlsx"<br>
<code>[['SW-1', 'GigabitEthernet 0/0'], ['SW-3', 'GigabitEthernet 0/1']]</code><br>


+l1_link_bulk added+ <br>
<code>＃python .\network_sketcher.py add l1_link_bulk "[['SW-1','SW-2','GigabitEthernet 0/1','GigabitEthernet 0/0'],['SW-2','SW-3','GigabitEthernet 0/1','GigabitEthernet 0/2']]" --master "C:\work\[MASTER]test.xlsx"</code><br>
--- Added 2 Layer 1 link(s) in bulk ---<br>
  SW-1(GigabitEthernet 0/1) ↔ SW-2(GigabitEthernet 0/0)<br>
  SW-2(GigabitEthernet 0/1) ↔ SW-3(GigabitEthernet 0/2)<br>
Affected devices: ['SW-1', 'SW-2', 'SW-3']<br>


+AFTER+ <br>
#python .\network_sketcher.py show l1_link --master "C:\work\[MASTER]test.xlsx"<br>
<code>[['SW-1', 'GigabitEthernet 0/0'], ['SW-3', 'GigabitEthernet 0/1']]</code><br>
<code>[['SW-1', 'GigabitEthernet 0/1'], ['SW-2', 'GigabitEthernet 0/0']]</code><br>
<code>[['SW-2', 'GigabitEthernet 0/1'], ['SW-3', 'GigabitEthernet 0/2']]</code><br>


[Tips]

* すべての要素(デバイス名、ポート名)はシングルクォートまたはダブルクォートで囲む必要があります
* バッチ内で同じポートを複数回使用するとエラーになります
* 既存のリンクで使用されているポートは使用できません


## add l2_segment
インタフェースにVLAN等のレイヤ２セグメントを作成します。１回に１つのレイヤ２セグメントが作成できます。複数のレイヤ２セグメントの作成が可能です。
 ```bash
python [file path]/network_sketcher.py add l2_segment [device name] [layer2_portname] [l2segment_name]　--master [master file path] 
 ```

* ex.<br>

**+BEFORE+ <br>**
#python .\network_sketcher.py show l3_interface --master "C:\work\\[MASTER]test.xlsx"<br>
['L3SW2', 'GigabitEthernet 0/0', '', 'Vlan100,Vlan200,Vlan300', '']<br>

**+l2_segment added+ <br>**
＃python .\network_sketcher.py add l2_segment 'L3SW2' 'GigabitEthernet 0/0' 'addvlan999' --master "C:\work\\[MASTER]test.xlsx"<br>
--- l2 Segment added ---  L3SW2,GigabitEthernet 0/0,addvlan999<br>

**+AFTER+ <br>**
#python .\network_sketcher.py show l3_interface --master "C:\work\\[MASTER]test.xlsx"<br>
['L3SW2', 'GigabitEthernet 0/0', '', 'Vlan100,Vlan200,Vlan300,addvlan999', '']<br>



## add l2_segment_bulk
This feature allows you to create Layer 2 segments (such as VLANs) on multiple interfaces in bulk. You can add multiple L2 segments to multiple interfaces in a single operation, significantly improving performance compared to individual add l2_segment commands. Existing L2 segments on interfaces are preserved, and new segments are merged and sorted.

 ```bash
python [file path]/network_sketcher.py add l2_segment_bulk "[['device_name1','port_name1',['vlan1','vlan2']],['device_name2','port_name2',['vlan3']]]" --master [master file path]
```

* ex.<br>

+BEFORE+ <br>
#python .\network_sketcher.py show l2_interface --master "C:\work\[MASTER]test.xlsx"<br>
['L3SW1', 'GigabitEthernet 0/0', '', 'Vlan100', '']<br>
['L3SW1', 'GigabitEthernet 0/1', '', '', '']<br>
['L3SW2', 'GigabitEthernet 0/0', '', '', '']<br>


+l2_segment_bulk added+ <br>
<code>#python .\network_sketcher.py add l2_segment_bulk "[['L3SW1','GigabitEthernet 0/0',['Vlan200','Vlan300']],['L3SW1','GigabitEthernet 0/1',['Vlan100','Vlan200']],['L3SW2','GigabitEthernet 0/0',['Vlan100','Vlan200','Vlan300']]]" --master "C:\work\[MASTER]test.xlsx"</code><br><br>
--- Added L2 segment(s) in bulk ---<br>
L3SW1(GigabitEthernet 0/0) <- Vlan200, Vlan300<br>
Final: Vlan100, Vlan200, Vlan300<br>
L3SW1(GigabitEthernet 0/1) <- Vlan100, Vlan200<br>
Final: Vlan100, Vlan200<br>
L3SW2(GigabitEthernet 0/0) <- Vlan100, Vlan200, Vlan300<br>
Final: Vlan100, Vlan200, Vlan300<br>
<br>


+AFTER+ <br>
#python .\network_sketcher.py show l2_interface --master "C:\work\[MASTER]test.xlsx"<br>
['L3SW1', 'GigabitEthernet 0/0', '', 'Vlan100,Vlan200,Vlan300', '']<br>
['L3SW1', 'GigabitEthernet 0/1', '', 'Vlan100,Vlan200', '']<br>
['L3SW2', 'GigabitEthernet 0/0', '', 'Vlan100,Vlan200,Vlan300', '']<br>


**[Tips]**
- All elements (device names, port names, segment names) must be enclosed in single or double quotes
- Spaces in segment names are automatically removed (e.g., ' Vlan 100 ' becomes 'Vlan100')
- Duplicate segments on the same interface are automatically skipped
- Segments are automatically sorted (VLAN numbers sorted numerically)
- Existing L2 segments are preserved and merged with new segments
- Cannot be used on interfaces with vport_l2_direct_binding configured
- Physical ports (GigabitEthernet, etc.) and virtual ports (Vlan, Port-channel, etc.) are both supported




## add portchannel
レイヤ1インタフェースにポートチャネル(LAG)を作成します。
 ```bash
python [file path]/network_sketcher.py add portchannel [device name] [layer1_portname] [portchannel_name]　--master [master file path] 
 ```

* ex.<br>

**+BEFORE+ <br>**
#python .\network_sketcher.py show l2_interface --master "C:\work\\[MASTER]test.xlsx"<br>
['L3SW1', 'GigabitEthernet 0/0', '', '', '']<br>
['L3SW1', 'GigabitEthernet 0/1', '', '', '']<br>

#python .\network_sketcher.py show l3_interface --master "C:\work\\[MASTER]test.xlsx"<br>
['L3SW1', 'GigabitEthernet 0/0', '', '']<br>
['L3SW1', 'GigabitEthernet 0/1', '', '']<br>

**+portchannel added+ <br>**
＃python .\network_sketcher.py add portchannel 'L3SW1' 'GigabitEthernet 0/0' 'PortChannel 1' --master "C:\work\\[MASTER]test.xlsx"<br>
--- portchannel added ---  L3SW1,GigabitEthernet 0/0,PortChannel 1<br>
＃python .\network_sketcher.py add portchannel 'L3SW1' 'GigabitEthernet 0/1' 'PortChannel 1' --master "C:\work\\[MASTER]test.xlsx"<br>
--- portchannel added ---  L3SW1,GigabitEthernet 0/1,PortChannel 1<br>

**+AFTER+ <br>**
#python .\network_sketcher.py show l2_interface --master "C:\work\\[MASTER]test.xlsx"<br>
['L3SW1', 'GigabitEthernet 0/0', 'PortChannel 1', '', '']<br>
['L3SW1', 'GigabitEthernet 0/1', 'PortChannel 1', '', '']<br>

#python .\network_sketcher.py show l3_interface --master "C:\work\\[MASTER]test.xlsx"<br>
['L3SW1', 'PortChannel 1', '', '']<br>



## add portchannel_bulk
This feature allows you to create port channels (LAGs) on multiple Layer 1 interfaces in bulk. You can assign multiple physical interfaces to port channels across multiple devices in a single operation, significantly improving performance compared to individual add portchannel commands.

 ```bash
python [file path]/network_sketcher.py add portchannel_bulk "[['device_name1',['port1','port2'],'portchannel_name1'],['device_name2',['port3','port4'],'portchannel_name2']]" --master [master file path]
 ```

* ex.<br>

+BEFORE+ <br>
#python .\network_sketcher.py show l2_interface --master "C:\work\[MASTER]test.xlsx"<br>
['L3SW1', 'GigabitEthernet 0/0', '', '', '']<br>
['L3SW1', 'GigabitEthernet 0/1', '', '', '']<br>
['L3SW2', 'GigabitEthernet 0/0', '', '', '']<br>
['L3SW2', 'GigabitEthernet 0/1', '', '', '']<br>


#python .\network_sketcher.py show l3_interface --master "C:\work\[MASTER]test.xlsx"<br>
['L3SW1', 'GigabitEthernet 0/0', '', '']<br>
['L3SW1', 'GigabitEthernet 0/1', '', '']<br>
['L3SW2', 'GigabitEthernet 0/0', '', '']<br>
['L3SW2', 'GigabitEthernet 0/1', '', '']<br>


+portchannel_bulk added+ <br>
<code>#python .\network_sketcher.py add portchannel_bulk "[['L3SW1',['GigabitEthernet 0/0','GigabitEthernet 0/1'],'Port-channel 1'],['L3SW2',['GigabitEthernet 0/0','GigabitEthernet 0/1'],'Port-channel 1']]" --master "C:\work\[MASTER]test.xlsx"</code><br>
--- Added port-channel(s) in bulk ---<br>
L3SW1: GigabitEthernet 0/0, GigabitEthernet 0/1 -> Port-channel 1<br>
L3SW2: GigabitEthernet 0/0, GigabitEthernet 0/1 -> Port-channel 1<br>
<br>


+AFTER+ <br>
#python .\network_sketcher.py show l2_interface --master "C:\work\[MASTER]test.xlsx"<br>
['L3SW1', 'GigabitEthernet 0/0', 'Port-channel 1', '', '']<br>
['L3SW1', 'GigabitEthernet 0/1', 'Port-channel 1', '', '']<br>
['L3SW2', 'GigabitEthernet 0/0', 'Port-channel 1', '', '']<br>
['L3SW2', 'GigabitEthernet 0/1', 'Port-channel 1', '', '']<br>


#python .\network_sketcher.py show l3_interface --master "C:\work\[MASTER]test.xlsx"<br>
['L3SW1', 'Port-channel 1', '', '']<br>
['L3SW2', 'Port-channel 1', '', '']<br>


**[Tips]**
- All elements (device names, port names, port-channel names) must be enclosed in single or double quotes
- Port-channel names must be valid interface names (e.g., 'Port-channel 1', 'PortChannel 1')
- Multiple physical interfaces can be assigned to the same port-channel in a single entry
- An error occurs if a physical interface is already assigned to a different port-channel
- The port-channel interface is automatically created in the L3 interface table
- Spaces in interface names are normalized (multiple spaces converted to single space)



## add virtual_port
VLAN インターフェイス (SVI) などのレイヤー 3 インターフェイスを作成します。virtual port作成後は、ループバックアドレスの状態となるため、VLANなどのレイヤ２セグメントと接続する場合は、追加でadd l2_segmentコマンドを実施し、作成したvirtual portとl2_segmentを接続してください。
 ```bash
python [file path]/network_sketcher.py add virtual_port [device name] [virtual_portname] --master [master file path] 
 ```

* ex.<br>

**+BEFORE+ <br>**
#python .\network_sketcher.py show l2_interface --master "C:\work\\[MASTER]test.xlsx"<br>
['L3SW2', '', 'Vlan 300', 'Vlan300', '']<br>

#python .\network_sketcher.py show l3_interface --master "C:\work\\[MASTER]test.xlsx"<br>
['L3SW2', 'Vlan 300', '', '']<br>

**+virtual_port added+ <br>**
＃python .\network_sketcher.py add virtual_port 'L3SW2' 'addvlan 999' --master "C:\work\\[MASTER]test.xlsx"<br>
--- Virtual Port  added ---  L3SW2,addvlan 999<br>

**+AFTER+ <br>**
#python .\network_sketcher.py show l2_interface --master "C:\work\\[MASTER]test.xlsx"<br>
['L3SW2', '', 'addvlan 999', '', '']<br>
['L3SW2', '', 'Vlan 100', 'Vlan100', '']<br>

#python .\network_sketcher.py show l3_interface --master "C:\work\\[MASTER]test.xlsx"<br>
['L3SW2', 'Vlan 300', '', '']<br>
['L3SW2', 'addvlan 999', '', '']<br>



## add virtual_port_bulk
This feature allows you to create Layer 3 virtual interfaces (such as VLAN interfaces/SVIs and Loopback interfaces) on multiple devices in bulk. You can add multiple virtual ports to multiple devices in a single operation, significantly improving performance compared to individual add virtual_port commands.

 ```bash
python [file path]/network_sketcher.py add virtual_port_bulk "[['device_name1',['vport1','vport2']],['device_name2',['vport3','vport4']]]" --master [master file path]
 ```

* ex.<br>

+BEFORE+ <br>
#python .\network_sketcher.py show l2_interface --master "C:\work\[MASTER]test.xlsx"<br>
['L3SW1', 'GigabitEthernet 0/0', '', '', '']<br>
['L3SW2', 'GigabitEthernet 0/0', '', '', '']<br>


#python .\network_sketcher.py show l3_interface --master "C:\work\[MASTER]test.xlsx"<br>
['L3SW1', 'GigabitEthernet 0/0', '', '']<br>
['L3SW2', 'GigabitEthernet 0/0', '', '']<br>


+virtual_port_bulk added+ <br>
<code>#python .\network_sketcher.py add virtual_port_bulk "[['L3SW1',['Vlan 100','Vlan 200','Loopback 0']],['L3SW2',['Vlan 100','Vlan 200']]]" --master "C:\work\[MASTER]test.xlsx"</code><br>
--- Added virtual port(s) in bulk ---<br>
L3SW1 <- Vlan 100, Vlan 200, Loopback 0<br>
L3SW2 <- Vlan 100, Vlan 200<br>
<br>



+AFTER+ <br>
#python .\network_sketcher.py show l2_interface --master "C:\work\[MASTER]test.xlsx"<br>
['L3SW1', 'GigabitEthernet 0/0', '', '', '']<br>
['L3SW1', '', 'Loopback 0', '', '']<br>
['L3SW1', '', 'Vlan 100', '', '']<br>
['L3SW1', '', 'Vlan 200', '', '']<br>
['L3SW2', 'GigabitEthernet 0/0', '', '', '']<br>
['L3SW2', '', 'Vlan 100', '', '']<br>
['L3SW2', '', 'Vlan 200', '', '']<br>


#python .\network_sketcher.py show l3_interface --master "C:\work\[MASTER]test.xlsx"<br>
['L3SW1', 'GigabitEthernet 0/0', '', '']<br>
['L3SW1', 'Loopback 0', '', '']<br>
['L3SW1', 'Vlan 100', '', '']<br>
['L3SW1', 'Vlan 200', '', '']<br>
['L3SW2', 'GigabitEthernet 0/0', '', '']<br>
['L3SW2', 'Vlan 100', '', '']<br>
['L3SW2', 'Vlan 200', '', '']<br>


**[Tips]**
- All elements (device names, virtual port names) must be enclosed in single or double quotes
- Virtual port names must be valid interface names (e.g., 'Vlan 100', 'Loopback 0', 'Tunnel 1')
- After creating virtual ports, they are in loopback state; use add l2_segment or add l2_segment_bulk to connect to L2 segments
- Duplicate virtual port names on the same device are automatically skipped with a warning
- An error occurs if the virtual port name conflicts with an existing L1 interface name
- Virtual ports are automatically sorted by interface value (e.g., Vlan 100 before Vlan 200)
- Spaces in interface names are normalized (multiple spaces converted to single space)







## add vport_l1if_direct_binding
レイヤ1インタフェースと直接接続するVirutal portを追加します。例えば、ルータでサブインタフェースを作成し、サブインタフェース毎にdot1qタギングを構成する場合に使用します。１つのレイヤ1インタフェースで複数のVirtual portを接続させる構成も可能です。この設定のみではサブインタフェースを作成した状態であるため、レイヤ２を送受信するには、この設定にadd vport_l2_direct_bindingを追加して作成したVirutal portにVLAN等のレイヤ２要素を追加する必要があります。
 ```bash
python [file path]/network_sketcher.py add vport_l1if_direct_binding [device name] [Layer1 port] [vport_name_direct_binding] --master [master file path] 
 ```
* ex.<br>

**+BEFORE+ <br>**
#python .\network_sketcher.py show l2_interface --master "C:\work\\[MASTER]test.xlsx"<br>
['Catalyst 3560', 'GigabitEthernet 0/0', '', '', '']<br>

**+vport_l1if_direct_binding added+ <br>**
＃python .\network_sketcher.py add vport_l1if_direct_binding "Catalyst 3560" "GigabitEthernet 0/0" "GigabitEthernet 0/0.100"  --master "C:\work\\[MASTER]test.xlsx"<br>
--- vport_l1if_direct_binding added ---  Catalyst 3560,GigabitEthernet 0/0,GigabitEthernet 0/0.100<br>

**+AFTER+ <br>**
#python .\network_sketcher.py show l2_interface --master "C:\work\\[MASTER]test.xlsx"<br>
['Catalyst 3560', 'GigabitEthernet 0/0', 'GigabitEthernet 0/0.100', '', '']<br>

## add vport_l2_direct_binding
Virtualポートで直接VLANのようなレイヤ２を送受信させます。通常は、Virtualポートはl2_segmentと接続して、そのl2_segmentとレイヤ１インタフェースと接続することで、レイヤ１インタフェースとVirtualポートを接続しますが、このコマンドは、直接Virtualポートとレイヤ１インタフェースとを接続し、VLAN(l2_segment)のようなレイヤ２の要素を送受信させます。例えば、ルータでサブインタフェースを作成し、サブインタフェース毎にdot1qタギングを構成する場合に使用します。１つのVirtualポートで複数のVLANのようなレイヤ２を送受信させる構成も可能です。なお、同じVirtual portでl2_segmentとvport_l2_direct_bindingを同時に登録することはできません。また、事前にVirutal portの設定が必要となりますが、add vport_l1if_direct_bindingコマンドで追加してください。add virtual_portコマンドで作成したVirtual portはadd vport_l2_direct_bindingコマンドで使用しません。
 ```bash
python [file path]/network_sketcher.py add vport_l2_direct_binding [device name] [virtual port] [l2_name_direct_binding] --master [master file path] 
 ```
* ex.<br>

**+BEFORE+ <br>**
#python .\network_sketcher.py show l2_interface --master "C:\work\\[MASTER]test.xlsx"<br>
['Catalyst 3560', 'GigabitEthernet 0/0', 'GigabitEthernet 0/0.100', '', '']<br>

**+vport_l2_direct_bindingadded+ <br>**
＃python .\network_sketcher.py add vport_l2_direct_binding "Catalyst 3560" "GigabitEthernet 0/0.100" vlan100 --master "C:\work\\[MASTER]test.xlsx"<br>
--- vport_l2_direct_binding added ---  Catalyst 3560,GigabitEthernet 0/0.100,vlan100<br>

**+AFTER+ <br>**
#python .\network_sketcher.py show l2_interface --master "C:\work\\[MASTER]test.xlsx"<br>
['Catalyst 3560', 'GigabitEthernet 0/0', 'GigabitEthernet 0/0.100', '', 'vlan100']<br>


## add waypoint

既存のwaypointを基準として、新しいwaypointを指定した方向に追加します。Waypointはwaypoint専用エリア(_wp_で終わるエリア名)に追加されます。

 ```bash
python [file path]/network_sketcher.py add waypoint [new_waypoint_name] [reference_waypoint] [direction] --master [master file path]
 ```

[direction]の指定:

UP : 基準waypointの上に追加<br>
DOWN : 基準waypointの下に追加<br>
LEFT : 基準waypointの左に追加<br>
RIGHT : 基準waypointの右に追加<br>

* ex.<br>

+BEFORE+ <br>
#python .\network_sketcher.py show waypoint_locatoin --master "C:\work\[MASTER]test.xlsx"<br>
<code>['WAN-1_wp_', [['WAN-1']]]</code><br>


+waypoint added+ <br>
＃python .\network_sketcher.py add waypoint 'WAN-2' 'WAN-1' 'RIGHT' --master "C:\work\[MASTER]test.xlsx"<br>
--- Waypoint added --- WAN-2 relative to WAN-1 with direction RIGHT<br>


+AFTER+ <br>
#python .\network_sketcher.py show waypoint_locatoin --master "C:\work\[MASTER]test.xlsx"<br>
<code>['WAN-1_wp_', [['WAN-1', 'WAN-2']]]</code><br>


[Tips]

* Waypointは必ずwaypoint専用エリア(_wp_で終わるエリア名)内に配置されます
* 基準デバイスがwaypoint専用エリアに存在しない場合はエラーになります
* X軸に隣接するエリアに通常エリアが存在する場合、UP/DOWNのみ使用可能です
* X軸に隣接するエリアがすべてwaypointエリアまたは空の場合、LEFT/RIGHTのみ使用可能です