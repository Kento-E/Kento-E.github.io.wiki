# Microsoft IME

[Windowsの変換・無変換キーでIMEの有効無効をMac風に操作する](https://www.karakaram.com/mac-ime/)

|キー|入力/変換済み文字なし|
|-|-|
|<kbd>無変換</kbd>|IMEオフ|
|<kbd>Ctrl</kbd> + <kbd>無変換</kbd>|IMEオフ|
|<kbd>変換</kbd>|IMEオン|
|<kbd>Ctrl</kbd> + <kbd>変換</kbd>|IMEオン|
|<kbd>Shift</kbd> + <kbd>変換</kbd>|再変換|

![ms_ime_edit](https://github.com/Kento-E/Kento-E.github.io/assets/13118530/a11b1370-ba64-46ba-a4ec-c3a584f0bbd9)

# レジストリエディタ

## 設定値

|From|To|
|-|-|
|<kbd>CapsLock</kbd>|<kbd>RCtrl</kbd>|
|<kbd>カナかな</kbd>|<kbd>Ralt</kbd>|

### 値の名前

```
Scancode Map
```

### 値のデータ

```
00 00 00 00 00 00 00 00
03 00 00 00 1D E0 3A 00
38 E0 70 00 00 00 00 00
```

## 参考リンク

- [「CapsLock」キーを「Ctrl」キーへ変更（レジストリ）](https://developlife.jp/capsctrl/)
- [レジストリを修正してCAPSLOCKの割り当て変更](https://yanor.net/wiki/?Windows/TIPS/%E3%83%AC%E3%82%B8%E3%82%B9%E3%83%88%E3%83%AA%E3%82%92%E4%BF%AE%E6%AD%A3%E3%81%97%E3%81%A6CAPSLOCK%E3%81%AE%E5%89%B2%E3%82%8A%E5%BD%93%E3%81%A6%E5%A4%89%E6%9B%B4)

# [AutoHotkey](https://gist.github.com/Kento-E/94153fe90cac54fe780c0d461a9634f3)
