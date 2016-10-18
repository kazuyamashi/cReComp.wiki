<a name="api_list"></a>
#Jump to API
<!-- MarkdownTOC autolink="true" autoanchor="true" bracket="round" depth="6"-->

- [class Xillybus_fifo](#class-xillybusfifo)
	- [methods of Xillybus_fifo](#methods-of-xillybusfifo)
		- [set_rcv_cycle\( \)](#setrcvcycle-)
		- [set_snd_cycle\( \)](#setsndcycle-)
		- [set_condition\( \)](#setcondition-)
		- [set_fifo_width\(\)](#setfifowidth)
		- [assgin\(\)](#assgin)

<!-- /MarkdownTOC -->

<a name="class-xillybusfifo"></a>
## class Xillybus_fifo
ソフトウェアとハードウェアの通信路としてXillybusを扱う場合にこのクラスを使用します．設定に必要なパラメータはクラスオブジェクト宣言時の引数，もしくは設定用のメソッドを呼び出すことで可能です．

```python
# object definition
com = Xillybus_fifo(rcv_cycle, snd_cycle, "rs_cond", fifo_width)
```

| attribute |    name    |   type  |                      mean                     |
|-----------|------------|---------|-----------------------------------------------|
| @param    | rcv_cycle  | integer | Number of data reciving from SW to user logic |
| @param    | snd_cycle  | integer | Number of data sending from user logic to SW  |
| @param    | rs_cond    | string  | Confition to switch mode reciving <=> sending |
| @param    | fifo_width | integer | Width of communication bus (32 or 8 bits)     |

[Back to API list](#api_list)

<a name="methods-of-xillybusfifo"></a>
###methods of Xillybus_fifo

<a name="setrcvcycle-"></a>
####set_rcv_cycle( )
このメソッドはソフトウェアからデータを受け取る回数を設定します．

```python
com.set_rcv_cycle(cycle)
```

| attribute |  name |   type  |                      mean                     |
|-----------|-------|---------|-----------------------------------------------|
| @param    | cycle | integer | Number of data reciving from SW to user logic |

[Back to API list](#api_list)

<a name="setsndcycle-"></a>
####set_snd_cycle( )
このメソッドはソフトウェアへデータを送る回数を設定します．

```python
com.set_snd_cycle(cycle)
```

| attribute |  name |   type  |                     mean                     |
|-----------|-------|---------|----------------------------------------------|
| @param    | cycle | integer | Number of data sending from user logic to SW |

[Back to API list](#api_list)

<a name="setcondition-"></a>
####set_condition( )
このメソッドはデータ受信と送信の切り替え条件を設定します．

```python
com.set_condition("rs_cond")
```

| attribute |   name  |  type  |                      mean                     |
|-----------|---------|--------|-----------------------------------------------|
| @param    | rs_cond | string | Confition to switch mode reciving <=> sending |

[Back to API list](#api_list)

<a name="setfifowidth"></a>
####set_fifo_width()
このメソッドはデータバス幅を設定します．

```python
com.set_fifo_width(width)
```

| attribute |  name |   type  |                   mean                   |
|-----------|-------|---------|------------------------------------------|
| @param    | width | integer | idth of communication bus (32 or 8 bits) |

[Back to API list](#api_list)

<a name="assgin"></a>
####assgin()
このメソッドを呼ぶとコンポーネント内に宣言してある信号と入出力FIFOとを接続することができます．

```python
com.assgin(action, sig, reset, depth)

# for connecting input FIFO
com.assgin("rcv", "your_signal")

# for connecting output FIFO
com.assgin("snd", "your_signal")
```

| attribute |  name |   type  |                   mean                   |
|-----------|-------|---------|------------------------------------------|
| @param    | width | integer | idth of communication bus (32 or 8 bits) |

[Back to API list](#api_list)