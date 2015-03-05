AdColony インタースティシャル広告は、動画広告のすぐ後にエンドカードが続きます。
AdColony interstitial ads are a video ad immediately followed by an end-card.

###Instructions###
必要な [[Project Setup]] を一度実行してしまえば、3つの簡単なステップで AdColony インタースティシャル広告をアプリケーションに表示できます:
####Step 1: AdColony をコンフィグします####
まず初めに、AdColony ライブラリをインポートしている事を確認して下さい。
```java
import com.jirbo.adcolony.*;
```
次に、**main Activity** の onCreate メソッド内で、こんな風に configure を呼びます:
```java
AdColony.configure(this, client_options, app_id, zone_ids);
```
client_options をあなたの client options 文字列（e.g. "version:2.1,store:google" - より詳しい情報は [[API Details]] を参照）で、app_id/zone_ids を [コントロールパネル](http://clients.adcolony.com) から収集したあなたのアプリケーション ID 及びゾーン ID で置換します（"[Setting up Apps and Zones](http://support.adcolony.com/customer/portal/articles/761987-setting-up-apps-zones)" は助けとなるので参照して下さい）。<br><br>
**Note:** configure は**一度だけ**呼ぶべきです。**main Activity** の onCreate メソッド内で呼ばれている事を確認して下さい。

===
####Step 2: Pause と Resume####
次のようにアクティビティの onPuase() と onResume() メソッドをそれぞれオーバーライドして、対応する AdColony のメソッドを呼びます:
```java
public void onPause() 
{
  super.onPause();
  AdColony.pause(); 
}

public void onResume() 
{
  super.onResume();
  AdColony.resume( this ); 
}
```

===
####Step 3: AdColonyVideoAd オブジェクトを作成し、Show を呼びます####
AdColony インタースティシャル動画広告を表示する為、次のように AdColonyVideoAd オブジェクトを作成し show を呼びます:
```java
AdColonyVideoAd ad = new AdColonyVideoAd(zone_id);
ad.show();
```
Or:
```java
AdColonyVideoAd ad = new AdColonyVideoAd();
ad.show();
```

zone_id は 特定のゾーンに一致する文字列で、ダッシュボードから収集され、configure 呼び出しに含まれています。<br><br>
**Note:** これは最小限の例ですので、より高度な使い方の為に [[API Details]] ページを心に留めておいて下さい。