<a name="api_list"></a>
#Jump to API
<!-- MarkdownTOC autolink="true" autoanchor="true" bracket="round" depth="6"-->

- [class Util \(User logic class\)](#class-util-user-logic-class)
	- [methods of Util](#methods-of-util)
		- [get_portnames\( \)](#getportnames-)
		- [assign\( \)](#assign-)

<!-- /MarkdownTOC -->

<a name="class-util-user-logic-class"></a>
## class Util (User logic class)
テンプレート作成時，テンプレートファイル内に自動で記述されるユーザロジックのクラスは全てこのクラスを継承します．以下のコードはユーザロジッククラスの例です．

```python
class Sonic_sensor(ul.Util):
# Such class is generated automatically by cReComp.
	def __init__(self,uut):
		self.name = "sonic_sensor"
		self.filepath = "sonic_sensor.v"
		self.uut = uut
		self.ports =[
		vl.Input("clk", 1),
		vl.Input("rst", 1),
		vl.Input("req", 1),
		vl.Output("busy", 1),
		vl.Inout("sig", 1),
		vl.Output("finish", 1),
		vl.Output("out_data", 32)
		]
		self.assign_list = []

#object definition
ul = Sonic_sensor("uut_name")

```

| attribute |      name      |  type  |          mean          |
|-----------|----------------|--------|------------------------|
| @param    | uut_name | string | Name of user logic instance |

[Back to API list](#api_list)

<a name="methods-of-util"></a>
###methods of Util

<a name="getportnames-"></a>
####get_portnames( )
このメソッドはユーザロジックが持つ入出力ポートのすべての名前をリストで返します．

```python
ul.get_portnames()
```

| attribute | name | type |                mean               |
|-----------|------|------|-----------------------------------|
| @return   | -    | list | name list of signal of user logic |

[Back to API list](#api_list)

<a name="assign-"></a>
####assign( )
このメソッドを呼ぶとコンポーネント内に宣言してある信号とユーザロジックの信号とを接続できます．

```python
ul.assign(signame_u, signame_c)
```

| attribute |    name   |  type  |            mean           |
|-----------|-----------|--------|---------------------------|
| @param    | signame_u | string | signal name of user logic |
| @param    | signame_c | string | user defined signal name  |

[Back to API list](#api_list)

