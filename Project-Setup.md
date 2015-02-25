次の 3つのクイックステップは、AdColony の動画広告をソースコードに埋め込む前すべき事です:
####Step 1: ライブラリを挿入します####
* adcolony.jar をプロジェクトの "libs" フォルダに配置。
* armeabi フォルダをプロジェクトの "libs" フォルダに配置。
  * adcolony.jar ライブラリと armeabi フォルダの両方が、ディストリビューションの "Library" フォルダにあります。

===   
####Step 2: マニフェストを編集します####
次の 3つのパーミッションがプロジェクトの "AndroidManifest.xml" に設定される事を確認する:<br><br>
1. INTERNET<br>
2. WRITE_EXTERNAL_STORAGE<br>
3. ACCESS_NETWORK_STATE<br>
4. VIBRATE<br>

\<application...> タグの前に次の数行を貼り付ける事によって、これを行う事ができます:
```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" /> 
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" /> 
<uses-permission android:name="android.permission.VIBRATE" />
```
動的なエンドカードを至適に実行する為に、次の行をマニフェストの application タグに追加してハードウェアアクセラレーションを有効にして下さい:<br>
```xml
android:hardwareAccelerated="true"
```
次に、次の 3つのアクティビティ定義を \</application> タグの直前にコピペして下さい。
```xml
<activity android:name="com.jirbo.adcolony.AdColonyOverlay"
android:configChanges="keyboardHidden|orientation|screenSize"
android:theme="@android:style/Theme.Translucent.NoTitleBar.Fullscreen" />

<activity android:name="com.jirbo.adcolony.AdColonyFullscreen"
android:configChanges="keyboardHidden|orientation|screenSize"
android:theme="@android:style/Theme.Black.NoTitleBar.Fullscreen" />

<activity android:name="com.jirbo.adcolony.AdColonyBrowser"
android:configChanges="keyboardHidden|orientation|screenSize"
android:theme="@android:style/Theme.Black.NoTitleBar.Fullscreen" />
```
**Note:** アプリケーションが API 13 より低いものをターゲットとする場合、上記の activity タグの configChanges プロパティ から screenSize を除去する必要があります。

===
####Step 3: AdColony アカウントから情報を収集します####
AdColony [コントロールパネル](http://clients.adcolony.com) にログインし、記載されている指示に従ってウェブサイト上でアプリケーションと必要なゾーンを作成します（"[Setting up Apps and Zones](http://support.adcolony.com/customer/portal/articles/761987-setting-up-apps-zones)"は助けとなるので参照して下さい）。
そうして、統合の為にアプリケーション ID と対応するゾーン ID を取得します（[[Showing Interstitial Videos]] 及び [[Showing V4VC Videos]] を参照）。
