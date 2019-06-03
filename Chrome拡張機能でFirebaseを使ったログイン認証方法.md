ここでは`Twitter`を例にChrome拡張機能上でfirebaseログインを行う方法を説明する。  
`Twitter`でログイン認証を行うためには`Twitter Devloperアカウント`と`Twitter App`を作成して、`Twitter`からトークンを発行してもらう必要がある。   
この辺の話は本題から逸れるため、端的に説明する。  
> ### Firebase側での操作
> 
> 1. プロジェクトを作成する
> 2. `Project Overview` > `⚙` > `全般` > `マイアプリを追加`
> 3. `Firebase SDK snippet`のCDNを選択、控えておく。(options.jsで使う)
> 
> ## Twitter Dev 側での操作
> 
> TwitterのDeveloperアカウントを作成してAPIキーの利用申請を行う。
> 英文で申請する必要があるほか、まあまあちゃんとチェックされるのでちゃんとすること。
> 
> 1. 認証が完了するとメールが届くのでAppsを立ち上げる
> 2. Appを作成すると`APIキー`と`APIシークレット`をコピーしてFirebaseの`Authentication > ログイン方法 > Twitter`を有効にしたのちに入力する。
> 3. また、その入力欄の下に`コールバックURL`が表示されるので、コピーしておく。
> 4. TwitterのAppの設定欄に戻り、`Callback URLs`にコピーしたURLを貼り付ける。
> 



# popupを使ったやり方

popupを用いたログイン方法の実装は以下の公式記事【[Google Developers Japan: Chrome 拡張機能で Firebase を使う方法](https://developers-jp.googleblog.com/2016/09/how-to-use-firebase-in-chrome-extension.html)】で解説されている。  
実際に検証をしていないが、`github`に公開されているソースをダウンロードして[Using Firebase in your own extension](https://github.com/firebase/quickstart-js/tree/master/auth/chromextension#using-firebase-in-your-own-extension)の通りに`config`を設定すれば普通に使えると思う。  


# optionsページを使ったやり方

これはどこのサイトにも乗っていなかった方法

## 概要

1. manifest.jsonで`"options_page": "options.html",`を追加、オプションページを使えるようにする
2. firebaseでchrome拡張機能からのログインを承認する
3. chrome拡張ではリダイレクト禁止なのでポップアップログインで実装する
4. manifest.jsonで`content_security_policy`の設定を行う
5. options.htmlやoptions.jsを作成する。


## Firebase側の操作
chrome拡張機能のIDをFirebaseのホワイトリストに登録する必要がある。  

`Authentication > ログイン方法`にアクセスして、  
承認済みドメインに`chrome-extension://EXTENSION_ID`を追加する  

Chrome拡張機能では、HTTPリダイレクトを使用できないため、ログイン認証では`signInWithPopup` or `linkWithPopup`のみが利用可能。  


## manifest.jsonの操作

- Google APIの利用を許可する必要があるため、以下を挿入。  
 
```javascript
{
...., 
  "content_security_policy": "script-src 'self' https://apis.google.com; object-src 'self'"
....
}
```
 
- optionsページを利用可能にする  


```javascript
{
...., 
  "options_page": "options.html",
....
}
```

- firebaseのjsを使えるようにする  

適用に`static`フォルダでも作成して、その中でログイン認証に必要なjsファイルをダウンロードして置いておく。

自分は以下のファイルが必要だったので全部ダウンロードして置いた。

```html
<link type="text/css" rel="stylesheet" href="https://cdn.firebase.com/libs/firebaseui/3.5.2/firebaseui.css" />
<script src="https://www.gstatic.com/firebasejs/5.9.1/firebase-app.js"></script>
<script src="https://www.gstatic.com/firebasejs/5.9.1/firebase-auth.js"></script>f
<script src="https://www.gstatic.com/firebasejs/ui/3.5.2/firebase-ui-auth__ja.js"></script>
```


```javascript
{
...., 
   "web_accessible_resources": [
        "static/*.*"
    ],
....
}
```


## options.htmlを作成

chrome拡張機能ではインラインスクリプトは基本的に禁止されているが、`options.html`ではCDNとかでなければ利用できるっぽい。

```html
<!DOCTYPE html>
<html>

<head>
    <meta charset="utf-8">
    <title>Twitter Log in</title>
    <style>
        h1 {
            text-align: center;
        }
    </style>
    <!-- manifest.jsonで利用可能にしたcss --->
    <link type="text/css" rel="stylesheet" href="static/firebase/firebaseui.css" />
</head>

<body>
    <h1>Firebase Auth for Twitter</h1>
    <div id="firebaseui-auth-container"></div>
    <div id="loader">Loading...</div>

    <div id="info"></div>

    <!-- manifest.jsonで利用可能にしたスクリプトたち --->
    <script src="static/firebase/firebase-app.js"></script>
    <script src="static/firebase/firebase-auth.js"></script>
    <script src="static/firebase/firebase-ui-auth__ja.js"></script>
    
    <!-- options.jsはデフォルトで利用可能 --->
    <script src="options.js"></script>
</body>

</html>
```

## options.jsを作成

ここは、単純にログインの処理を思いのままに書けばいいと思います。

ただし、`signInFlow`はデフォルトで`redirect`となっているので`popup`に変更すること

```javascript
window.onload = () => {
    // ここは自分のFirebaseプロジェクトからコピーする
    var firebaseConfig = {
        apiKey: YOUR_API_KEY,
        authDomain: YOUR_AUTH_DOMAIN,
        databaseURL: YOUR_DATABASE_URL,
        projectId: YOUR_PROJECT_ID,
        storageBucket: YOUR_STORAGE_BACKET,
        messagingSenderId: YOUR_MESSAGING_SENDER_ID,
        appId: APP_ID
    };
    
    firebase.initializeApp(firebaseConfig);


    var uiConfig = {
        callbacks: {
            signInSuccessWithAuthResult: function(authResult, redirectUrl) {
                // User successfully signed in.
                // Return type determines whether we continue the redirect automatically
                // or whether we leave that to developer to handle.
                return true;
            },
            uiShown: function() {
                // The widget is rendered.
                // Hide the loader.
                document.getElementById('loader').style.display = 'none';
            }
        },
        // Will use popup for IDP Providers sign-in flow instead of the default, redirect.
        signInFlow: 'popup',
        signInSuccessUrl: 'options.html',
        signInOptions: [
            // Leave the lines as is for the providers you want to offer your users.
            firebase.auth.TwitterAuthProvider.PROVIDER_ID,
        ],
        // Terms of service url.
        // tosUrl: '<your-tos-url>',
        // Privacy policy url.
        // privacyPolicyUrl: '<your-privacy-policy-url>'
    };
    var ui = new firebaseui.auth.AuthUI(firebase.auth());
    ui.start('#firebaseui-auth-container', uiConfig);


    firebase.auth().onAuthStateChanged((user) => {
        let h1 = document.querySelector('h1');
        let info = document.querySelector('#info');

        if (user) {
            h1.innerText = 'Login Complete!';
            info.innerHTML = `${user.displayName}さんがログインしました<br>` +
                `(${user.uid})`;
            console.log(user);
            firebase.auth().currentUser.getIdToken( /* forceRefresh */ true).then(function(idToken) {
                console.log('idToken', idToken);
                // Send token to your backend via HTTPS
                // ...
            }).catch(function(error) {
                // Handle error
            });

            admin.auth().verifyIdToken(_idToken)
                .then(function(decodedToken) {
                    var uid = decodedToken.uid;
                    console.log(uid);
                    // ...
                }).catch(function(error) {
                    // Handle error
                });
        } else {
            h1.innerText = 'Not Login';
        }
    });

}
```
