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

**+IPv6 added (デュアルスタック)+ <br>**
＃python .\network_sketcher.py add ip_address 'L3SW2' 'Vlan 100' '2001:db8:1:100::100/64' --master "C:\work\\[MASTER]test.xlsx"<br>
--- IP Address added ---  L3SW2,Vlan 100,2001:db8:1:100::100/64<br>
#python .\network_sketcher.py show l3_interface --master "C:\work\\[MASTER]test.xlsx"<br>
['L3SW2', 'Vlan 100', '', '192.168.100.100/24,2001:db8:1:100::100/64']<br>

* IPv6 も設定できます。ルールは add ip_address_bulk の Tips と同じです。


## add ip_address_bulk
このプロセスにより、複数のレイヤー3インターフェースのIPアドレスを一括で作成できます。複数のインターフェースに複数のIPアドレスを1回の操作で追加できるため、個別にadd ip_addressコマンドを実行する場合と比較してパフォーマンスが大幅に向上します。インターフェース上の既存のIPアドレスは保持され、新しいアドレスはマージおよびソートされます。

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
- すべての要素（デバイス名、ポート名、IPアドレス）は、一重引用符または二重引用符で囲む必要があります。
- IPアドレスには、CIDR表記のサブネットマスクを含める必要があります（例：IPv4 は /24、IPv6 は /64）。
- IPアドレス内のスペースは自動的に削除されます（例：'192.168.1.1 / 24' は '192.168.1.1/24' になります）。
- 同じインターフェース上の重複したIPアドレスは自動的にスキップされます。
- IPアドレスはインターフェースごとに自動的に数値順にソートされます（IPv4 が先、IPv6 が後）。
- 既存のIPアドレスは保持され、新しいアドレスとマージされます。
- 無効なIPアドレス形式は、そのエントリに対してのみエラーを生成します。
- IPv4 と IPv6 は同じインターフェースに併記できます（デュアルスタック）。例："[['L3SW1','Vlan 100',['192.168.100.1/24','2001:db8:1:100::1/64']]]"
- IPv6 にはプレフィックス長（例：/64）が必要です。小文字の圧縮表記で保存されます（'2001:DB8:0::1/64' は '2001:db8::1/64' になります）。
- 次の IPv6 は受け付けません（そのエントリはエラー）：リンクローカル fe80::/10、マルチキャスト ff00::/8、ループバック ::1/128、未指定 ::/128、IPv4 射影 ::ffff:0:0/96、サイトローカル fec0::/10、ゾーンID付きの表記（例：'fe80::1%eth0'）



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



**[タグなし（ネイティブ）VLAN: `_UNTAG_`]**
- L2 セグメント名の末尾に `_UNTAG_`（大文字）を付けると、そのポートのタグなし（ネイティブ）VLAN を表します。例: `Vlan1_UNTAG_`。小文字の `_untag_` は普通の名前として扱います
- 同じポートでは、`Vlan1` と `Vlan1_UNTAG_` は同じ VLAN で、`_UNTAG_` の表記を優先します。`Vlan1_UNTAG_` を追加すると `Vlan1` が置き換わり、`Vlan1_UNTAG_` があるポートに `Vlan1` を追加しても変わりません
- 1つのポートに設定できる `_UNTAG_` は1つだけです。2つ目（例: `Vlan2_UNTAG_`）を追加するとエラーになります。`_UNTAG_` だけの名前もエラーになります
- 同じ装置では、あるポートの `Vlan1_UNTAG_` と別のポートの `Vlan1` は同じ VLAN です。L2 図では `Vlan1_UNTAG_` という1つの箱になります
- L1 リンクの両端では、`_UNTAG_` 同士は名前が違ってもつながり、タグありは同じ名前同士だけがつながります。`_UNTAG_` とタグありはつながりません。リンクの両端に `_UNTAG_` を付けてください
- 対向が L3 の物理ポート、または L2 の設定がない L3 仮想ポートのときは、`_UNTAG_` のセグメントだけがつながります
- 名前は設定したとおりに表示されます

## add l2_segment_bulk
この機能を使用すると、複数のインターフェースにレイヤ2セグメント（VLANなど）を一括で作成できます。複数のL2セグメントを1回の操作で複数のインターフェースに追加できるため、add l2_segmentコマンドを個別に実行する場合と比較してパフォーマンスが大幅に向上します。インターフェース上の既存のL2セグメントは保持され、新しいセグメントはマージおよびソートされます。

 ```bash
python [file path]/network_sketcher.py add l2_segment_bulk "[['device_name1','port_name1',['vlan1','vlan2']],['device_name2','port_name2',['vlan3']]]" --master [master file path]
```

**複数デバイス指定 (Option A):** 先頭要素にデバイス名のリストを指定すると、複数デバイスに同じセグメントを一括適用できます。<br>
```bash
[["device_name1","device_name2"],"port_name",["vlan1","vlan2"]]
```
**ポート名リスト指定 (Option B):** 第2要素にポート名のリストを指定すると、複数のポートに同じセグメントを一括適用できます。<br>
```bash
[["device_name",["port1","port2"],["vlan1","vlan2"]]]
```
**組み合わせ (Option A + B):** 両方を組み合わせることができます。<br>
```bash
[[["device_name1","device_name2"],["port1","port2"],["vlan1","vlan2"]]]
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


**追加例 (Ver 3.0.1)**<br>

例 A: 複数デバイス指定 (Option A) - 複数デバイスに同じVLANを適用<br>
<code>#python .\\network_sketcher.py add l2_segment_bulk "[[['Access-Stack1','Access-Stack2','Access-Stack3'],'Port-channel 1',['Vlan10','Vlan20','Vlan100','Vlan200']]]" --master "C:\\work\\[MASTER]test.xlsx"</code><br><br>

例 B: ポート名リスト (Option B) - 複数ポートに同じVLANを適用<br>
<code>#python .\\network_sketcher.py add l2_segment_bulk "[['Access-Stack1',['GigabitEthernet 1/0/47','GigabitEthernet 2/0/47'],['Vlan10','Vlan20']]]" --master "C:\\work\\[MASTER]test.xlsx"</code><br><br>

例 C: 組み合わせ (Option A + B)<br>
<code>#python .\\network_sketcher.py add l2_segment_bulk "[[['Access-Stack1','Access-Stack2'],['GigabitEthernet 1/0/47','GigabitEthernet 2/0/47'],['Vlan10','Vlan20']]]" --master "C:\\work\\[MASTER]test.xlsx"</code><br><br>

**[Tips]**
- すべての要素（デバイス名、ポート名、セグメント名）は、一重引用符または二重引用符で囲む必要があります。
- セグメント名に含まれるスペースは自動的に削除されます（例：'Vlan 100' は 'Vlan100' になります）。
- 同じインターフェース上の重複セグメントは自動的にスキップされます。
- セグメントは自動的にソートされます（VLAN 番号は数値順にソートされます）。
- 既存の L2 セグメントは保持され、新しいセグメントとマージされます。
- vport_l2_direct_binding が設定されているインターフェースでは使用できません。
- 物理ポート（GigabitEthernet など）と仮想ポート（Vlan、Port-channel など）の両方がサポートされています。
- 先頭要素にデバイス名のリスト(例: ["device1","device2"]) を指定すると (Option A) 複数デバイスに同じセグメントを一括適用できます
- 第2要素にポート名のリスト(例: ["port1","port2"]) を指定すると (Option B) 複数ポートに同じセグメントを一括適用できます
- **[重要]** デバイスリストとポートリストを組み合わせる (Option A + B) 場合、すべてのデバイスに指定したポートがすべて存在する必要があります
- `_UNTAG_`（タグなし / ネイティブ VLAN）は add l2_segment と同じ規則で扱います。ポートに2つ目の `_UNTAG_` を追加するエントリはエラーになり、ほかのエントリは反映されます。出力の最後に `Warnings: N entry(ies) with errors` が表示されます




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
この機能を使用すると、複数のレイヤ1インターフェース上にポートチャネル（LAG）を一括で作成できます。複数の物理インターフェースを複数のデバイスにまたがるポートチャネルに1回の操作で割り当てることができるため、個別のadd portchannelコマンドを実行する場合と比較してパフォーマンスが大幅に向上します。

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
- すべての要素（デバイス名、ポート名、ポートチャネル名）は、一重引用符または二重引用符で囲む必要があります。
- ポートチャネル名は有効なインターフェース名である必要があります（例：'Port-channel 1'、'PortChannel 1'）。
- 1つのエントリで、複数の物理インターフェースを同じポートチャネルに割り当てることができます。
- 物理インターフェースがすでに別のポートチャネルに割り当てられている場合は、エラーが発生します。
- ポートチャネルインターフェースは、L3インターフェーステーブルに自動的に作成されます。
- インターフェース名に含まれるスペースは正規化されます（複数のスペースは単一のスペースに変換されます）。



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
この機能を使用すると、複数のデバイスにレイヤー3仮想インターフェース（VLANインターフェース/SVI、ループバックインターフェースなど）を一括で作成できます。複数のデバイスに複数の仮想ポートを1回の操作で追加できるため、個別にadd virtual_portコマンドを実行する場合と比較してパフォーマンスが大幅に向上します。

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
- すべての要素（デバイス名、仮想ポート名）は、一重引用符または二重引用符で囲む必要があります。
- 仮想ポート名は有効なインターフェース名である必要があります（例：'Vlan 100'、'Loopback 0'、'Tunnel 1'）。
- 仮想ポートの作成後、仮想ポートはループバック状態になります。L2セグメントに接続するには、add l2_segment または add l2_segment_bulk を使用します。
- 同一デバイス上の重複する仮想ポート名は、警告とともに自動的にスキップされます。
- 仮想ポート名が既存のL1インターフェース名と競合する場合は、エラーが発生します。
- 仮想ポートはインターフェース値によって自動的にソートされます（例：Vlan 100 は Vlan 200 より前）。
- インターフェース名内のスペースは正規化されます（複数のスペースは単一のスペースに変換されます）。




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


**[Tips]**
- タグなし（ネイティブ）で VLAN を受けるサブインターフェースには `_UNTAG_` を使えます。例: `vlan1_UNTAG_`。同じポートの規則は add l2_segment と同じです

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