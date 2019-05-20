# Chrome Extensionに関する備忘録
# ショートカットの設定 (Chrome 35 以降) 動作確認済み
コマンドAPIを用いることで、特定のコマンドを定義してショートカットを作成することができる. 
ショートカットの設定に関する概要は以下の通り. 

- 設定可能なショートカットは4つまで
- ショートカットは必ず`manifest.json`で定義する
- `chrome://extensions/shortcuts`から手動で設定することが可能
- サポートされているキー : 下記を参照
- キーには`Ctrl`または`Alt(macではoption)`を含める必要があり、`shift`や`Command`と組み合わせることが可能
- `Ctrl`+`Alt`の組み合わせは競合発生の観点から禁止されている
- Macでは`Ctrl`は`Command`キーに変換される。`Ctrl`を使いたい場合は`MacCtrl`と指定する。
- Chrome側から提供されているデフォルトのショートカットキーは競合するため利用できない。

また、`manifest.json`内のショートカットキーの設定で`"global": true`と指定すると、ブラウザが非アクティブな状態でもショートカットキーを使える。
ここで`非アクティブ`とは他のアプリケーション利用している状態をさす。


## サポートされているキー
入力可能なキーは以下の組み合わせで作ることができる。

`A-Z`, `0-9`, `ピリオド`, `カンマ`, `Home`, `End`, `PageUp`, `PageDown`, `Space`, `Insert`, `Delete`, `矢印キー`
また、メディアキーを用いることも可能
`MediaNextTrack`, `MediaPlayPause`, `MediaPrevTrack`, `MediaStop`

## `manifest.json`の書き方
```json
{
  "name": "My extension", // 拡張機能名
    ...  // 中略
  "commands": {   // コマンドオプションを定義
    "toggle-feature-foo": {  // 定義するコマンド
      "suggested_key": {  // キーの設定
        "default": "Ctrl+Shift+Y",
        "mac": "Command+Shift+Y"
      },
      "description": "Toggle feature foo" // ショートカットの説明
    },
    "_execute_browser_action": {
      "suggested_key": {
        "windows": "Ctrl+Shift+Y",
        "global": true,  // 非アクティブでも使える
        "mac": "Command+Shift+Y",
        "chromeos": "Ctrl+Shift+U",
        "linux": "Ctrl+Shift+J"
      }
    }
  },
    ...
}
```

<!--### manifest.jsonで設定したキーが反映されない原因
manifest.jsonで`"global": true`としたが設定したキーがChromeに認識されないトラブルがあった。
試しに`"global": true,`を削除したところ認識されるようになった。
`manifest.json`で`global:true`とした状態で使えるようにする方法を模索する必要がある。
-->

## コマンドの入力をバインドする
実際にキー入力があった時の処理は`background page`に記述する。
`background page`とは`manifest.json`で指定したバックグラウンド用の`js`のことである。
イベントは以下のように書く
```javascript
chrome.commands.onCommand.addListener(function(command) {
        console.log('Command:', command);
});
```

## キーのスコープ(非アクティブでの利用)
設定されたキーバインドはデフォルトではchromeブラウザ上のみで動作する。
つまりブラウザを利用しているないときはショートカットを利用できない。
しかし、`manifest.json`や`chrome://extensions/shortcuts`において`global`設定することでブラウザを利用していない状態でもキーバインドを捕捉できる。

`manifest.json`での設定は上記の`maniefst.jsonの書き方`を参照すること。
ここで注意点が1つある
- デフォルトで設定可能なキーは`Ctrl+shift+[0~9]`のみ
これは他のアプリケーションとの競合を抑えるためである。
その他のキーを`グローバル`で利用したい場合は、`chrome://extensions/shortcuts`にアクセスし、ユーザー自身が変更する必要がある。
すなわち、実際の利用ではユーザーが後からキーを変更し易いように導く必要がある。

## 予約されたコマンド
コマンド名は自由に設定できるが、拡張機能にはそれぞれ予約されたコマンド名がある.
-  `_execute_browser_action`
-  `_execute_page_action`
これらは新たにコマンドとして定義することはできない。
ポップアップを開いたときにイベントを捕捉したい場合は、popupのjs内で`onDomReady`を用いるとよろし。

## 参考文献
- <a href="https://developer.chrome.com/apps/commands">chrome.commands | Google Chrome</a>