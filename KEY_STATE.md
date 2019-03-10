# enum KEY_STATE

v0.1~

## Description

キー状態列挙体

* KeyNone : キーが押されていない状態
* KeyPress : キーが押された瞬間(直前に[GetKey](https://github.com/stratosphere2018/congame.lib/wiki/GetKey)を呼び出してから新たに呼ばれるまでにキーが押された)
* KeyDown : キーが押され続けている状態
* KeyUp : キーが離された瞬間