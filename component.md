<a name="api_list"></a>
#Jump to API
<!-- MarkdownTOC autolink="true" autoanchor="true" bracket="round" depth="6"-->

- [class Compoent](#class-compoent)
	- [methods of Compoent](#methods-of-compoent)
		- [show_info\( \)](#showinfo-)
		- [add_input\( \)](#addinput-)
		- [add_output\( \)](#addoutput-)
		- [add_inout\( \)](#addinout-)
		- [add_reg\( \)](#addreg-)
		- [add_wire\( \)](#addwire-)
		- [add_ul\( \)](#addul-)
		- [add_com\( \)](#addcom-)
		- [ros_packaging\( \)](#rospackaging-)
		- [componentize\( \)](#componentize-)
		- [generate_hardware\( \)](#generatehardware-)
		- [generate_software\( \)](#generatesoftware-)

<!-- /MarkdownTOC -->

<a name="class-compoent"></a>
## class Compoent
コンポーネントに関する設定内容はこのクラスに格納されます．

```python
cp = Compoent("component_name")
```

| attribute |      name      |  type  |          mean          |
|-----------|----------------|--------|------------------------|
| @param    | component_name | string | Name of your component |

[Back to API list](#api_list)

<a name="methods-of-compoent"></a>
###methods of Compoent

<a name="showinfo-"></a>
####show_info( )
このメソッドを呼び出すとコンポーネントに関する設定内容をコンソールに出力できます．

```python
cp.show_info()
```

| attribute | name | type | mean |
|-----------|------|------|------|
| None      | -    | -    | -    |

[Back to API list](#api_list)

<a name="addinput-"></a>
####add_input( )
inputの信号を追加します．

```python
cp.add_input(name, bit)
```

| attribute | name |    type   |         mean        |
|-----------|------|-----------|---------------------|
| @param    | name | string    | name of signal      |
| @param    | bit  | Int value | bit width of signal |

[Back to API list](#api_list)

<a name="addoutput-"></a>
####add_output( )
outputの信号を追加します．

```python
cp.add_output(name, bit)
```

| attribute | name |    type   |         mean        |
|-----------|------|-----------|---------------------|
| @param    | name | string    | name of signal      |
| @param    | bit  | Int value | bit width of signal |

[Back to API list](#api_list)

<a name="addinout-"></a>
####add_inout( )
inoutの信号を追加します．

```python
cp.add_inout(name, bit)
```

| attribute | name |    type   |         mean        |
|-----------|------|-----------|---------------------|
| @param    | name | string    | name of signal      |
| @param    | bit  | Int value | bit width of signal |

[Back to API list](#api_list)

<a name="addreg-"></a>
####add_reg( )
register信号を追加します．

```python
cp.add_reg(name, bit)
```

| attribute | name |    type   |         mean        |
|-----------|------|-----------|---------------------|
| @param    | name | string    | name of signal      |
| @param    | bit  | Int value | bit width of signal |

[Back to API list](#api_list)

<a name="addwire-"></a>
####add_wire( )
wire信号を追加します．

```python
cp.add_wire(name, bit)
```

| attribute | name |    type   |         mean        |
|-----------|------|-----------|---------------------|
| @param    | name | string    | name of signal      |
| @param    | bit  | Int value | bit width of signal |

[Back to API list](#api_list)

<a name="addul-"></a>
####add_ul( )
コンポーネントに[userlogic](userlogic.md) クラスのオブジェクトを追加します．

```python
cp.add_ul(ul)
```

| attribute | name |    type   |         mean        |
|-----------|------|-----------|---------------------|
| @param    | ul | Userlogic object    | information of user logic |

[Back to API list](#api_list)

<a name="addcom-"></a>
####add_com( )
コンポーネントに [communication](communication.md)クラスのオブジェクトを追加します．

```python
cp.add_com(com)
```

| attribute | name |        type        |               mean              |
|-----------|------|--------------------|---------------------------------|
| @param    | com  | class object | information of commucation rule |

[Back to API list](#api_list)


<a name="rospackaging-"></a>
####ros_packaging( )
If the methods is called, cReComp generated package for ROS.
このメソッドを呼ぶとROSパッケージも同時に生成します．

```python
cp.ros_packaging()
```

| attribute | name | type | mean |
|-----------|------|------|------|
| None      | -    | -    | -    |

[Back to API list](#api_list)

<a name="componentize-"></a>
####componentize( )
このメソッドを呼ぶとコンポーネント化を実行します．

```python
cp.componentize()
```

| attribute | name | type | mean |
|-----------|------|------|------|
| None      | -    | -    | -    |

[Back to API list](#api_list)

<a name="generatehardware-"></a>
####generate_hardware( )
このメソッドはコンポーネントのハードウェア部のみを生成します．

```python
cp.generate_hardware()
```

| attribute | name | type | mean |
|-----------|------|------|------|
| None      | -    | -    | -    |

[Back to API list](#api_list)

<a name="generatesoftware-"></a>
####generate_software( )
このメソッドはコンポーネントのソフトウェア部のみを生成します．

```python
cp.generate_software()
```

| attribute | name | type | mean |
|-----------|------|------|------|
| None      | -    | -    | -    |

[Back to API list](#api_list)


