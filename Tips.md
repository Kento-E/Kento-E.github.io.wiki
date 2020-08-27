# 正規表現 Regular Expression
|title|expression|
|---|-----|
|URL|https?://[\w/:%#\$&\?\(\)~\.=\+\-]+|
|Blank Return|^[\r\n]+|
|Only tab rows|^[\t]+[\n]|

# Cmd
|function|cmd|
|-|-|
|ディレクトリのパーミッションをすべて775へ|`sudo find ./ -type d -exec chmod 775 {} +`|
|ファイルのパーミッションをすべて664へ|`sudo find ./ -type f -exec chmod 664 {} +`|
|Thumbs.dbを一括削除|`find ./ -name Thumbs.db -exec rm {} \;`|
|サーバのcrontabを閲覧|`sudo crontab -u nginx -l`|
|特定のURLをChromeシークレットモードで開く|`"C:\Program Files (x86)\Google\Chrome\Application\chrome.exe" -incognifo http://192.168.11.11/`|
|毎平日17:30にshファイルを実行|`schtasks /create /tn "MyTask" /tr c:\Users\USER_NAME\daily.sh /sc weekly /d mon,tue,wed,thu,fri /st 17:30`|

# ssh鍵

## Windows

### ssh鍵の生成方法

TeraTermの[設定]>[ssh鍵生成]>[鍵の種類]はRSA>[生成]>[公開鍵の保存]&[秘密鍵の保存]

## Mac

### 秘密鍵をキーチェーンに登録

```
ssh-add -K ~/.ssh/id_rsa
```

#### 参考記事

- [Mac版のSourceTreeでプル/プッシュするときに「Permission denied」と言われる場合の対処方法](https://www.icoro.com/2019060710275)
- [macOS Sierra にしたら SSH の度にパスフレーズを求められる問題の解決方法](https://www.d-wood.com/blog/2016/12/21_8704.html)

# ソートのやり方
- 範囲を選択して「データ＞範囲を並び替え」
- 「+並べ替えの基準となる別の列を追加」をクリックして「次の条件」を追加

# bx-sliderが一部縦に並んでしまう
.jsのslideMarginやcssで、liへのmargin(margin-right)を変更する。

# Rename Code
- ren *.PNG *.png
- ren *.JPG *.jpg

# Git
## [Git Commit Message Rules](https://qiita.com/itosho/items/9565c6ad2ffc24c09364)
|メッセージ|意味|イメージ|
|-|-|-|
|fix|バグ修正|×→○|
|add|新規（ファイル）機能追加|0→1|
|update|機能修正（バグではない）|A→B|
|remove|削除（ファイル）|1→0|

## Git Error

### [fatal: refusing to merge unrelated histories](https://nakka-k.hatenablog.com/entry/2019/08/16/112120)

下記を実行する。
```
git merge --allow-unrelated-histories origin/master
```

# Google Spreadsheet

## 別セルの日時を参照
"C4"セルに作業日の日付が入っているとすると、下記の関数を入れたセルには「20190524_backup」のように表示される。
```
=YEAR(C4) & TEXT(MONTH(C4),"00") & TEXT(DAY(C4),"00") & "_backup"
```

## 特定の列に入力があれば、その行に色を塗るカスタム数式

```
=$c8<>""
```