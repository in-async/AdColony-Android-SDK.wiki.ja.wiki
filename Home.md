AdColony は、アプリケーション内のどこにでも表示可能な高精細の Instant-Play 動画広告を配信します。AdColony は V4VC（動画再生の完了時に、アプリのユーザに仮想通貨を与えるセキュアなシステム）も含みます。

===
###Notes###
* 現在の AdColony Android SDK のバージョンは 2.2.0。
* AdColony 広告の再生を保証する Android OS デバイスの最小バージョンは 2.3.3 (API 10)。
* AdColony 広告を再生するデバイスの最小メモリクラス（アプリケーション毎のメモリ制限）は、32MB。メモリが小さく古いデバイスは決して広告を再生しません。
* あなたのアプリケーションのターゲット API が 18 以上で、ProGuard を有効にするのなら、次の行を proguard-project.txt ファイルに追加しない限り署名された APK をエクスポートする事はできません: `-dontwarn android.webkit.**`
* Google Play Services 4.0+ をあなたのプロジェクトに追加している限り、Google Advertising ID が収集されます。Google Advertising ID は私たちの広告キャンペーンのほぼ全てにおいて必要とされるデバイス ID です。もし Google Advertising ID が有効でないと、フィルレートに影響が及ぶ可能性があります。
* 私たちのデータコレクションに関するページを参照して下さい。[here](http://support.adcolony.com/customer/portal/articles/1605954-data-and-clickstream-collection).

===
###Contents###
* [[Project Setup]]
* [[Showing Interstitial Videos]]
* [[Showing V4VC Videos]]
* [[Showing Instant-Feed™ Videos]]
* [[API Details]]
* [[Change Logs]]