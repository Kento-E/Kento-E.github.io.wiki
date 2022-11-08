# Windows
- [【Windows】マウスを振ると他のウィンドウが消える機能をオフにする](https://www.teradas.net/archives/20665/)

## Control Panel
- `コントロール パネル\デスクトップのカスタマイズ\個人設定\ウィンドウの色とデザイン`で「透明感を有効にする」をオフに。
- `コントロール パネル\すべてのコントロール パネル項目\コンピューターの簡単操作センター\コンピューターを見やすくします`で「必要のないアニメーションは無効にします」と「背景のイメージを削除します」をオンに。
- [視覚効果の変更](https://blog.mikisoft.jp/slow-windowspc-speedup/)

## Microsoft IME

[Windowsの変換・無変換キーでIMEの有効無効をMac風に操作する](https://www.karakaram.com/mac-ime/)
1. 無変換：IMEオフ
1. 変換：IMEオン
1. Shift + 変換：再変換

[「CapsLock」キーを「Ctrl」キーへ変更（レジストリ）](https://developlife.jp/capsctrl/)

## Microsoft Remote Desktop

### JISキーボードがUSキーボードとして認識されたら

1. Win + R で `regedit`を起動する。
1. `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Keyboard Layouts\00000411` を `KBDJPN.DLL` から `kbd106.dll` に書き換えて、Windowsを再起動する。

# Installed Softs
- [AutoHotkey](https://autohotkey.com/)
- [Clink](https://mridgers.github.io/clink/)
- ~[Dual Monitor Taskbar](https://sourceforge.net/projects/dualmonitortb/)~
- [DvolakJ](https://www.vector.co.jp/soft/winnt/util/se513020.html)
- [Lhaplus](https://forest.watch.impress.co.jp/library/software/lhaplus/)
  - .tgzを解凍関連ファイルに登録。
- ~[ChgKey](https://freelifetech.com/improve-key-control/)~
  - ~Caps Lock→Ctrl左~
- [Google日本語入力](https://www.google.co.jp/ime/)
  - [Google日本語入力で英数字記号をデフォルトで半角化](https://anote.work/2966)
- [Chocolatey](https://chocolatey.org/)
- ~[W10Wheel](https://freesoft-100.com/review/w10wheel.html)~

# Google Chrome

## Chrome Extensions
- [Bookolio](https://chrome.google.com/webstore/detail/bookolio/lbgmbgopjppdjfopndcniomnhpodajba?utm_source=chrome-ntp-icon)
- [Checker Plus for Gmail](https://chrome.google.com/webstore/detail/checker-plus-for-gmail/oeopbcgkkoapgobdbedcemjljbihmemj?utm_source=chrome-ntp-icon)
- [ColorZilla](https://chrome.google.com/webstore/detail/colorzilla/bhlhnicpbhignbdhedgjhgdocnmhomnp)
  - Alt + Shift + I
- [Google検索キーボードショートカット](https://chrome.google.com/webstore/detail/google-search-results-sho/dchaandmcifgjemlhiekookpgjmkcelg?utm_source=chrome-app-launcher-info-dialog)
- [Right inbox for Gmail](https://chrome.google.com/webstore/detail/right-inbox-for-gmail/mflnemhkomgploogccdmcloekbloobgb?utm_source=chrome-ntp-icon)
- [Safety for Gmail](https://chrome.google.com/webstore/detail/safety-for-gmail/pjbnfpohnepfohjeklbpeekacpellded?utm_source=chrome-ntp-icon)
- [Search and Replace](https://chrome.google.com/webstore/detail/colorzilla/bhlhnicpbhignbdhedgjhgdocnmhomnp)
  - Ctrl + Shift + H
- [Select box filiter](https://chrome.google.com/webstore/detail/select-box-filter/ohgdgoglcbcfofphmmnkkdbpffklhjgh?utm_source=chrome-ntp-icon)
- [Tampermonkey](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo?utm_source=chrome-ntp-icon)
- [The QR Code Extension](https://chrome.google.com/webstore/detail/the-qr-code-extension/oijdcdmnjjgnnhgljmhkjlablaejfeeb?utm_source=chrome-ntp-icon)
  - Ctrl + Shift + Q
- [User-Agent Switcher for Chrome](https://chrome.google.com/webstore/detail/user-agent-switcher-for-c/djflhoibgkdhkhhcedjiklpkjnoahfmg?utm_source=chrome-ntp-icon)
- [Stylish](https://coliss.com/articles/build-websites/operation/work/github-dark.html)
- [JSONView](https://chrome.google.com/webstore/detail/jsonview/chklaanhfefbnpoihckbnefhakgolnmc/)
- [Super Highlight Search](https://chrome.google.com/webstore/detail/super-highlight-search/mnnlboenenpikhopbchpjikllhibfocl?hl=ja)
  - Ctrl + Shift + F
- [Tab Number](https://chrome.google.com/webstore/detail/tab-number/fijaenjgknobfdombbdchngpamggajpm)
- [Validity](https://chrome.google.com/webstore/detail/validity/bbicmjjbohdfglopkidebfccilipgeif)
  - Alt + V
- [VisBug](https://chrome.google.com/webstore/detail/visbug/cdockenadnadldjbbgcallicgledbeoc)
- [Wiki Search for GitHub](https://chrome.google.com/webstore/detail/wiki-search-for-github/gdifdhnjmjaidbajhapmbcbnoocoeooc)
- [テキストエンコーディング](https://chrome.google.com/webstore/detail/set-character-encoding/bpojelgakakmcfmjfilgdlmhefphglae)

## Chrome Developer Tool

### Preferences

#### Appearance

#### Sources

* Show third party URL badges
* ~~Show What's New after each update~~
* Show whitespace characters: ~~None~~ All
* Default indentation: ~~4 spaces~~ 2 spaces

#### Elements

* Show rulers
* Disable chache (while DevTools is open)
* Color-code resource types

# Google Spreadsheet Add-On
- [Geocode Cells](https://chrome.google.com/webstore/detail/geocode-cells/pkocmaboheckpkcbnnlghnfccjjikmfc?utm_source=permalink)
- [Remove Blank Rows (and more!)](https://chrome.google.com/webstore/detail/remove-blank-rows-and-mor/gmidogdphchbiehdmbigdbcopkpjpnio?utm_source=permalink)
- [文字変換くん](https://chrome.google.com/webstore/detail/%E6%96%87%E5%AD%97%E5%A4%89%E6%8F%9B%E3%81%8F%E3%82%93/khkpgeedaohaganafecgklkkagofecoh?utm_source=permalink)

# Installed Fonts
- font awsome
- A-OTF UD新丸ゴ Pr6N(Adobe CCから)
- [noto hinted](https://www.google.com/get/noto/)
- [うつくし明朝体](https://www.flopdesign.com/freefont/utsukushi-mincho-font.html)
- [こども丸ゴシック](https://typingart.net/?p=40)
- [さわらびゴシック](https://sawarabi-fonts.osdn.jp/)
- [Rounded M+](http://jikasei.me/font/rounded-mplus/about.html#zip__13)
- [Amatic SC Bold](https://ja.fonts2u.com/amatic-sc-bold.%E3%83%95%E3%82%A9%E3%83%B3%E3%83%88)
- [Caveat Regular](https://jp.ffonts.net/Caveat.font)
- [ロゴたいぷゴシック](http://www.fontna.com/blog/1345/)
- [スマートフォントUI](https://www.flopdesign.com/freefont/smartfont.html)
- [やさしさゴシック](http://www.fontna.com/blog/379/)
- [KFひま字](http://www.kfstudio.net/himaji/)
- [かんじゅくゴシック](https://www.flopdesign.com/freefont/kanjyukugothic-freefont.html)
- [ファミコン風フォント](http://itouhiro.hatenablog.com/entry/20130602/font)
- [よもぎフォント](http://www.asterism-m.com/font/yomogifont/)

# Start Ups (Shortcuts)
- AutoHotkey.ahk
- chrome.exe
- ~Clibor~
- clover.exe
- Code.exe
- DvorakJ.exe
- ~W10Wheel~