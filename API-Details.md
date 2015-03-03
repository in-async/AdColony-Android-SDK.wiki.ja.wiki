[AdColony Class Reference](API-Details#wiki-adcolony-class-reference)<br>
[AdColonyVideoAd Class Reference](API-Details#wiki-adcolonyvideoad-class-reference)<br> 
[AdColonyV4VCAd Class Reference](API-Details#wiki-adcolonyv4vcad-class-reference)<br>
[AdColonyNativeAdView Class Reference](API-Details#adcolonynativeadview-class-reference)<br>
[AdColonyAdListener Interface Reference](API-Details#wiki-adcolonyadlistener-interface-reference)<br>
[AdColonyV4VCListener Interface Reference](API-Details#wiki-adcolonyv4vclistener-interface-reference)<br>
[AdColonyAdAvailabilityListener Interface Reference](API-Details#wiki-adcolonyadavailabilitylistener-interface-reference)<br>
[AdColonyNativeAdListener Interface Reference](API-Details#adcolonynativeadlistener-interface-reference)<br>
[AdColonyNativeAdMutedListener Interface Reference](API-Details#adcolonynativeadmutedlistener-interface-reference)

==     
###AdColony クラス リファレンス###
####AdColony の設定####
[`configure( activity:Activity, client_options:String, app_id:String, zone_ids:String...)`](API-Details#wiki-configure-activity-activity-string-client_options-string-app_id-string-zone_ids-)
####そのほかの AdColony ユーティリティ####
[`setDeviceID( id:String )`](API-Details#wiki-setdeviceid-string-id-)<br>
[`setCustomID( id:String )`](API-Details#wiki-setcustomid-string-id-)<br>
[`getDeviceID() : String`](API-Details#wiki-getdeviceid)<br>
[`getCustomID() : String`](API-Details#wiki-getcustomid)<br>
[`addV4VCListener( listener:AdColonyV4VCListener )`](API-Details#wiki-addv4vclistener-adcolonyv4vclistener-listener-)<br>
[`removeV4VCListener( listener:AdColonyV4VCListener )`](API-Details#wiki-removev4vclistener-adcolonyv4vclistener-listener-)<br>
[`addAdAvailabilityListener( listener:AdColonyAdAvailabilityListener )`](API-Details#wiki-addadavailabilitylistener-adcolonyadavailabilitylistener-listener-)<br>
[`removeAdAvailabilityListener( listener:AdColonyAdAvailabilityListener )`](API-Details#wiki-removeadavailabilitylistener-adcolonyadavailabilitylistener-listener-)<br>
[`isTablet() : boolean`](API-Details#wiki-istablet)<br>
[`pause()`](API-Details#wiki-pause)<br>
[`resume( activity:Activity )`](API-Details#wiki-resume-activity-activity-)<br>
[`statusForZone( zone_id:String ) : String`](API-Details#wiki-statusforzone-string-zone_id-)<br>
[`cancelVideo()`](API-Details#wiki-cancelvideo)<br>
[`getRemainingV4VCForZone( zone_id:String ) : int`](API-Details#getremainingv4vcforzone-string-zone_id-)<br>
[`notifyIAPComplete( product_id:String, trans_id:String, currency_code:String, price:double )`](API-Details#wiki-notifyiapcomplete-string-product_id-string-trans_id-string-currency_code-double-price-)<br>

###クラス メソッド###

####configure( Activity activity, String client_options, String app_id, String... zone_ids )####
あなたのアプリケーションに明に AdColony を設定します; 残りの API を使用する為に必要です。このメソッドは一度だけ呼び出される事を保証して下さい。
```java
static public void configure( Activity activity,String client_options, String app_id, String... zone_ids )
```
**Parameters**
* *activity*
  * Activity コンテキスト (i.e. 'this').
* *client_options*
  * アプリケーションのバージョンと、オリジンストアを含む文字列 (example: “version:1.1,store:google”)。もし Amazon アプリケーションに統合するのなら、client_options 文字列中の 'google' を 'amazon' に置換する必要があるでしょう。
* *app_id*  
  * AdColony アプリケーション ID。[コントロールパネル](http://clients.adcolony.com) で生成、取得できます。
* *zone_ids*  
  * AdColony ゾーン ID 文字列で、1 以上の任意の番号（文字列の配列も許容）。AdColony ゾーン ID は [コントロールパネル](http://clients.adcolony.com) で生成、取得できます。null または不正確の場合、アプリケーションは広告を再生する事ができず、AdColony は限られたレポートの提供とトラッキング機能をインストールするのみです。<br>
  * **NOTE: これはゾーンの特定のキーであり、アプリケーションの V4VC Secret Key とは異なります。V4VC Secret Key は configure 呼び出しに含まれるべきではありません。**  

**Discussion**  
このメソッドは、[setDeviceID](API-Details#setdeviceid-string-id-) と [setCustomID](API-Details#setcustomid-string-id-) を除いて、コード中で最初の AdColony 関連呼び出しである必要があります。このメソッドは直ちに返ります; ネットワーク接続のような長時間実行される作業はバックグラウンドで実行されます。AdColony はアプリケーションで構成されるまでは、広告表示の準備やレポートの実行を始めません。

---
####setDeviceID( String id )####
自動的に生成された ID の代わりにアプリケーション全体で使用する文字列の識別子を指定します。
```java
static public void setDeviceID( String id )
```
**Parameters**   
* *id*  
  * 使用する文字列の識別子。

**Discussion**  
[getDeviceID](API-Details#getdeviceid) の呼び出しも新しい ID を返します。AdColony.configure() の前に呼ぶ必要があります。**Note: あなた自身のデバイス ID を設定する事は、完全にオプションです。**
Calls to [getDeviceID](API-Details#getdeviceid) will return this new ID as well. Must be called before AdColony.configure(). **Note: setting your own device ID is completely optional.**

---
####setCustomID( String id )####
サーバ側 V4VC コールバックに渡される、カスタム ID 文字列を設定します。
```java
static public void setCustomID( String id )
```
**Parameters**   
* *id*  
  * 使用する文字列の識別子。

**Discussion**  
カスタム ID 文字列は“&custom_id=...”として渡され、あなたの裁量で使用できます。AdColony.configure() の前に呼ぶ必要があります。

---
####getDeviceID()####
アプリケーションの現在のインストールに関連付けられているグローバルに一意な識別子を返します。
```java
static public String getDeviceID()
```
**Discussion**  
アプリケーションがインストールされている場合、適切な ID が自動的に生成されます。また選択した ID を設定する為に [setDeviceID](API-Details#setdeviceid-string-id-) を使用する事もできます。

---
####getCustomID()####
以前に [setCustomID](API-Details#setcustomid-string-id-) に渡された文字列を返します。
```java
static public String getCustomID()
```
**Discussion**  
カスタム ID が設定されていなければ、空の文字列を返します。

---
####addV4VCListener( AdColonyV4VCListener listener )####
V4VC の結果に関する通知を受けるリスナーを登録します。
```java
static public void addV4VCListener( AdColonyV4VCListener listener )
```
**Parameters**   
* *listener*  
  * 追加される AdColonyV4VCListener

**Discussion**  
V4VCListener を実装する方法についての更なる議論が [ここ](API-Details#adcolonyv4vclistener-interface-reference) にあります。

---
####removeV4VCListener( AdColonyV4VCListener listener )####
AdColony は、V4VC の結果を指定したリスナーへ送出する事を停止します。
```java
static public void removeV4VCListener( AdColonyV4VCListener listener )
```
**Parameters**   
* *listener*  
  * 削除する AdColonyV4VCListener。

**Discussion**  
V4VCListener を実装する方法についての更なる議論が [ここ](API-Details#adcolonyv4vclistener-interface-reference) にあります。

---
####addAdAvailabilityListener( AdColonyAdAvailabilityListener listener )####
ゾーンの広告の可用性に関する変更が通知されるリスナーを登録します。
Registers a listener to be notified changes in a zone's ad availability.
```java
static public void addAdAvailabilityListener( AdColonyAdAvailabilityListener listener )
```
**Parameters**   
* *listener*  
  * 追加された AdColonyAdAvailabilityListener。

**Discussion**  
AdAvailabilityListener を実装する方法についての更なる議論が [ここ](API-Details#adcolonyadavailabilitylistener-interface-reference) にあります。

---
####removeAdAvailabilityListener( AdColonyAdAvailabilityListener listener )####
AdColony は、特定のゾーンにおいて有効または無効になった際の、このリスナーへの警告を停止します。
```java
static public void removeAdAvailabilityListener( AdColonyAdAvailabilityListener listener )
```
**Parameters**   
* *listener*  
  * 削除する AdColonyAdAvailabilityListener

**Discussion**  
AdAvailabilityListener を実装する方法についての更なる議論が [ここ](API-Details#adcolonyadavailabilitylistener-interface-reference) にあります。

---
####isTablet()####
Android タブレット上で実行されている場合に "true" を返します。
```java
static public boolean isTablet()
```

---
####pause()####
Activity の onPause() メソッドからこのメソッドを呼びます。
```java
static public void pause()
```

---
####resume( Activity activity )####
Activity の onResume() メソッドからこのメソッドを呼びます。
```java
static public void resume(Activity activity)
```
**Parameters**   
* *activity*  
  * Activity の参照。

---
####statusForZone( String zone_id )####
渡されたゾーン ID の状態を表す文字列を返します。
```java
static public String statusForZone(String zone_id)
```
**Parameters**
* *zone_id*
  * 状態を受け取りたいゾーン ID。

**Returns**
* "invalid" - 不適切なゾーン ID を入力したか、このゾーン ID が configure 呼び出しに含まれていません。
* "unknown" - AdColony を構成していません。
* "off"     - ゾーンは無効です。
* "loading" - ゾーンは有効ですが、この時点で再生可能な任意の広告がありません。
* "active"  - ゾーンは有効で、広告を再生する準備ができています。

---
####cancelVideo()####
動画広告をキャンセルし、アプリケーションに制御を戻します。
```java
static public void cancelVideo()
```
**Discussion**<br>
このメソッドを使用してキャンセルされた動画は、動画再生が完了していないとしてカウントされません。

---
####getRemainingV4VCForZone( String zone_id )####
指定されたゾーンにおける、日別の V4VC 動画再生可能な残り回数を返します。
``` java
static public int getRemainingV4VCForZone( String zone_id )
```
**Discussion**<br>
このメソッドで返される値は、指定ゾーンにおける V4VC 動画の残再生数で、必ずしもすべての広告が現在利用可能という意味ではない。

---
####notifyIAPComplete( String product_id, String trans_id, String currency_code, double price )####
AdColony に通知する為にこのメソッドを使用します。このメソッドを使用して、アプリケーションでの購入イベントが正常に完了した事を AdColony に通知します。

**Discussion**<br>
currency_code と price は任意です - product_id と transaction_id のみを含むシグネチャを持つ２番目のメソッドがあります。

###AdColonyVideoAd Class Reference###
**Note:**
このセクション(minus the constructors)は AdColonyVideoAd と AdColonyV4VCAd の両オブジェクトに適用されます。AdColonyV4VCAd オブジェクトに固有の情報は、[こちら](API-Details#wiki-adcolonyv4vcad-class-reference)をご覧下さい。
####Creating an AdColonyVideoAd Object####
[`AdColonyVideoAd()`](API-Details#wiki-adcolonyvideoad)<br>
[`AdColonyVideoAd( zone_id:String )`](API-Details#wiki-adcolonyvideoad-string-zone_id-)<br>
####Interacting With an AdColonyVideoAd Object####
[`withListener( listener:AdColonyAdListener ) : AdColonyVideoAd`](API-Details#wiki-withlistener-adcolonyadlistener-listener-)<br>
[`isReady() : boolean`](API-Details#wiki-isready)<br>
[`show()`](API-Details#wiki-show)<br>
[`getAvailableViews() : int`](API-Details#wiki-getavailableviews)

###Instance Methods###

####AdColonyVideoAd()####
最初の利用可能なゾーンから再生される動画広告を作成します。
```java
public AdColonyVideoAd()
```
**Discussion**  
内部的に古いデータの使用を避けて動画を再生したいなら、毎回新しい AdColonyVideoAd オブジェクトを作成すべきです。

---
####AdColonyVideoAd( String zone_id )####
指定されたゾーンから再生される動画広告を作成します。
```java
public AdColonyVideoAd( String zone_id )
```
**Parameters**   
* *zone_id*  
  * AdColonyVideoAd が動画を再生する際に希望するゾーン。

**Discussion**  
内部的に古いデータを避け動画を再生したいなら、毎回新しい AdColonyVideoAd オブジェクトを作成すべきです。

---
####withListener( AdColonyAdListener listener )####
動画広告が完了した際に通知されるリスナーを登録します。
```java
public AdColonyVideoAd withListener( AdColonyAdListener listener )
```
**Parameters**   
* *listener*  
  * [AdColonyAdListener](API-Details#adcolonyadlistener-interface-reference) が使用されます。

---
####isReady()####
動画広告の再生準備が整っていれば true、それ以外は false を返します。
```java
public boolean isReady()
```
**Discussion**  
isReady が false を返す場合、その理由についての詳細が記録されます。

---
####show()####
可能なら動画広告を表示します。
```java
public void show()
```
**Discussion**  
[isReady](API-Details#isready) が false を返す場合には、広告が表示されません。広告を表示する為に、次のように [withListener](API-Details#withlistener-adcolonyadlistener-listener-) メソッドの呼び出しをチェーンする事ができます:<br>
```java
AdColonyVideoAd ad = new AdColonyVideoAd().withListener( listener ).show();
```

---
####getAvailableViews()####
本日再生可能な残りの数を返します。
```java
public int getAvailableViews()
```



###AdColonyV4VCAd Class Reference###
**Note:**
AdColonyV4VCAd オブジェクトは、以下を追加した [AdColonyVideoAd objects](API-Details#wiki-interacting-with-an-adcolonyvideoad-object) と同様に対話可能です:
####Creating an AdColonyV4VCAd Object####
[`AdColonyV4VCAd()`](API-Details#wiki-adcolonyv4vcad)<br>
[`AdColonyV4VCAd( zone_id:String )`](API-Details#wiki-adcolonyv4vcad-string-zone_id-)<br>
####Interacting With an AdColonyV4VCAd Object####
[`withConfirmationDialog() : AdColonyV4VCAd`](API-Details#wiki-withconfirmationdialog)<br>
[`withResultsDialog() : AdColonyV4VCAd`](API-Details#wiki-withresultsdialog)<br>
[`getRewardName() : String`](API-Details#wiki-getrewardname)<br>
[`getRewardAmount() : int`](API-Details#wiki-getrewardamount)<br>
[`getViewsPerReward() : int`](API-Details#wiki-getviewsperreward)<br>
[`getRemainingViewsUntilReward() : int`](API-Details#wiki-getremainingviewsuntilreward)

###Instance Methods###

####AdColonyV4VCAd()####
最初の利用可能なゾーンから再生する V4VC 広告を作成します。
```java
public AdColonyV4VCAd()
```
**Discussion**  
内部的に古いデータを避けて広告を再生したいなら、毎回新しい AdColonyV4VCAd オブジェクトを作成すべきです。

---
####AdColonyV4VCAd( String zone_id )####
指定したゾーンから再生する V4VC 広告を作成します。
```java
public AdColonyV4VCAd( String zone_id )
```
**Parameters**   
* *zone_id*  
  * AdColonyV4VCAd が動画を再生する際に希望するゾーン。

**Discussion**  
内部的に古いデータを避けて広告を再生したいなら、毎回新しい AdColonyV4VCAd オブジェクトを作成すべきです。

---
####withConfirmationDialog()####
V4VC 動画広告に先立って表示される、事前ポップアップダイアログを有効にします。
```java
public AdColonyV4VCAd withConfirmationDialog()
```
**Discussion**  
このメソッドは、次のように [show](API-Details#show) とチェーンできます:<br>
```java
AdColonyV4VCAd ad = new AdColonyV4VCAd().withConfirmationDialog().show();
```

---
####withResultsDialog()####
V4VC 動画広告の後に表示される、事後ポップアップを有効にします。
```java
public AdColonyV4VCAd withResultsDialog()
```
**Discussion**  
このメソッドは、次のように [show](API-Details#show) とチェーンできます:<br>
```java
AdColonyV4VCAd ad = new AdColonyV4VCAd().withResultsDialog().show();
```

---
####getRewardName()####
ダッシュボードで設定された仮想通貨の名称を返します。
```java
public String getRewardName()
```
**Discussion**  
正常な広告設定のダウンロードが完了していない場合、このメソッドが返す値は無効でしょう ([configure](API-Details#configure-activity-activity-string-client_options-string-app_id-string-zone_ids-)がトリガー)。

---
####getRewardAmount()####
ダッシュボードに設定した、仮想通貨の報酬額を返します。
```java
public int getRewardAmount()
```
**Discussion**  
正常な広告設定のダウンロードが完了していない場合、このメソッドが返す値は無効でしょう ([configure](API-Details#configure-activity-activity-string-client_options-string-app_id-string-zone_ids-)がトリガー)。

---
####getViewsPerReward()####
報酬の受け取りに必要となる動画再生数を返します（デフォルトで 1）。
```java
public int getViewsPerReward()
```
**Discussion**  
正常な広告設定のダウンロードが完了していない場合、このメソッドが返す値は無効でしょう ([configure](API-Details#configure-activity-activity-string-client_options-string-app_id-string-zone_ids-)がトリガー)。

---
####getRemainingViewsUntilReward()####
次の報酬を受け取るまでに必要な動画再生数を返します（デフォルトで 1）。
```java
public int getRemainingViewsUntilReward()
```
**Discussion**  
正常な広告設定のダウンロードが完了していない場合、このメソッドが返す値は無効でしょう ([configure](API-Details#configure-activity-activity-string-client_options-string-app_id-string-zone_ids-)がトリガー)。


###AdColonyNativeAdView Class Reference###
####Creating an AdColonyNativeAdView Object####
[`AdColonyNativeAdView( activity:Activity, zone_id:String, width:int )`](API-Details#wiki-adcolonynativeadview-activity-activity-string-zone_id-int-width-)<br>
####Interacting With an AdColonyNativeAdView Object####
[`isReady() : boolean`](API-Details#isready-1)<br>
[`prepareForListView()`](API-Details#prepareforlistview)<br>
[`getNativeAdWidth() : int`](API-Details#wiki-getnativeadwidth)<br>
[`getNativeAdHeight() : int`](API-Details#wiki-getnativeadheight)<br>
[`setOverlayButtonColor( color:int )`](API-Details#wiki-setoverlaybuttoncolor-int-color-)<br>
[`setOverlayButtonTextColor( color:int )`](API-Details#wiki-setoverlaybuttontextcolor-int-color-)<br>
[`setOverlayButtonTypeface( tf:Typeface, style:int )`](API-Details#wiki-setoverlaybuttontypeface-typeface-tf-int-style-)<br>
[`setMuted( muted:boolean )`](API-Details#wiki-setmuted-boolean-muted-)<br>
[`setVolume( volume:float )`](API-Details#wiki-setvolume-float-volume-)<br>
[`getAdvertiserImage() : ImageView`](API-Details#wiki-getadvertiserimage)<br>
[`getAdvertiserName() : String`](API-Details#wiki-getadvertisername)<br>
[`getTitle() : String`](API-Details#wiki-gettitle)<br>
[`getDescription() : String`](API-Details#wiki-getdescription)<br>
[`pause()`](API-Details#wiki-pause-1)<br>
[`resume()`](API-Details#wiki-resume)<br>
[`destroy()`](API-Details#wiki-destroy)<br>
[`withListener( listener:AdColonyNativeAdListener ) : AdColonyNativeAdView`](API-Details#wiki-withlistener-adcolonynativeadlistener-listener-)<br>
[`withMutedListener( listener:AdColonyNativeAdMutedListener ) : AdColonyNativeAdView`](API-Details#wiki-withmutedlistener-adcolonynativeadmutedlistener-listener-)

###Methods###
####isReady()####
作成した広告が再生とメタデータのクエリを準備していたら true を返します。false の場合、[destroy()](API-Details#wiki-destroy)を呼んで、広告ユニットの構築を中止すべきです。
```java
public boolean isReady()
```

---
####prepareForListView()####
ListView に広告プレースメントを追加する場合、AdColonyNativeAdView オブジェクトを作成した後に直接このメソッドを呼びます。
```java
public void prepareForListView()
```

---
####getNativeAdWidth()####
広告ユニットの幅を返します。
```java
public int getNativeAdWidth()
```

---
####getNativeAdHeight()####
広告ユニットの高さを返します。
```java
public int getNativeAdHeight()
```

---
####setOverlayButtonColor( int color )####
特定のキャンペーンで有効になっているオーバーレイボタンの、ボタン色を設定します。
```java
public void setOverlayButtonColor( int color )
```
**Parameters**
* *color*
  * ボタンに設定したい色。

**Discussion**<br>
オーバレイボタンの色は、デフォルトでグレーです。

---
####setOverlayButtonTextColor( int color )####
特定のキャンペーンで有効になっているオーバーレイボタンの、ボタンテキスト色を設定します。
```java
public void setOverlayButtonTextColor( int color )
```

**Parameters**
* *color*
  * ボタンテキストに設定したい色。

**Discussion**<br>
オーバーレイボタンのテキスト色は、デフォルトで黒です。

---
####setOverlayButtonTypeface( Typeface tf, int style )####
特定のキャンペーンで有効になっているオーバーレイボタンの、書体を設定します。
```java
public void setOverlayButtonTypeface( Typeface tf, int style )
```

**Parameters**
* *tf*
  * オーバーレイボタンに設定したい書体オブジェクト。
* *style*
  * [textStyle 属性](http://developer.android.com/reference/android/widget/TextView.html#attr_android:textStyle)で示されるスタイル。

---
####setMuted( boolean muted )####
広告ユニットのボリュームをプログラムでミュートまたはミュート解除する為に使用されます。
```java
public void setMuted( boolean muted )
```

**Parameters**
* *muted*
  * 広告ユニットのボリュームをミュートまたはミュート解除したいという事を表す boolean。

---
####setVolume( float volume )####
広告ユニットのボリュームをプログラムで設定する為に使用されます。
```java
public void setVolume( float volume )
```

**Parameters**
* *volume*
  * 広告ユニットに望まれるボリュームを表す、0（ミュート）から 1（フルボリューム）の float。

---
####getAdvertiserImage()####
必要に応じて広告掲載位置に組み込まれる為に、広告主が設定する ImageView を返します。
```java
public ImageView getAdvertiserImage()
```

---
####getAdvertiserName()####
広告掲載位置内での使用に必須の広告主名を返します。
```java
public String getAdvertiserName()
```

**Discussion**<br>
広告掲載位置に広告主の名前を組み込む必要があります。

---
####getTitle()####
広告掲載位置内で任意に使用する為の広告タイトルを返します。
```java
public String getTitle()
```

---
####getDescription()####
広告掲載位置内で任意に使用する為の広告説明を返します。
```java
public String getDescription()
```

---
####pause()####
広告ユニットにポーズを強制するオプションメソッドです。
```java
public void pause()
```

**Discussion**<br>
絶対必要でない限り、このメソッドの使用はお勧めしません。広告はこれらのメソッドを使用せずとも自動的にポーズとレジュームを行います。こういう風にポーズした広告は自動的にレジュームしないので、[resume()](API-Details#wiki-resume)でレジュームする必要があります。

---
####resume()####
適切な状況下で広告にレジュームを強制する、オプションメソッドです。
```java
public void resume()
```

**Discussion**<br>
絶対必要でない限り、このメソッドの使用はお勧めしません。広告はこれらのメソッドを使用せずとも自動的にポーズとレジュームを行います。このメソッドは既に [paused](API-Details#wiki-pause) されていて、かつ現在レイアウト上に表示されている広告のみレジュームします。

---
####destroy()####
このメソッドは、広告ユニットをレイアウトから永久に削除する場合に呼ぶ必要があります。
```java
public void destroy()
```

**Discussion**<br>
このオブジェクトへの全ての参照を内部で削除する事を私たちにアラートするものとして、このメソッドの呼び出しが必要です。適切な使用しなければ、広告ユニットが使用するメモリが完全に解放される事は決してありません。

---
####withListener( AdColonyNativeAdListener listener )####
開始/終了をコールバックでアラートする [AdColonyNativeAdListener](API-Details#adcolonynativeadlistener-interface-reference) を登録します。
```java
public void withListener( AdColonyNativeAdListener listener )
```

**Parameters**
* *listener*
  * 登録したい AdColonyNativeAdListener オブジェクト。

---
####withMutedListener( AdColonyNativeAdMutedListener listener )####
ミュート/ミュート解除をコールバックでアラートする [AdColonyNativeAdMutedListener](API-Details#adcolonynativeadmutedlistener-interface-reference) を登録します。
```java
public void withMutedListener( AdColonyNativeAdMutedListener listener )
```

**Parameters**
* *listener*
  * 登録したい AdColonyNativeAdMutedListener オブジェクト。


###AdColonyAdListener Interface Reference###
####Implement the Following####
[`onAdColonyAdStarted( ad:AdColonyAd )`](API-Details#wiki-onadcolonyadstarted-adcolonyad-ad-)<br>
[`onAdColonyAdAttemptFinished( ad:AdColonyAd )`](API-Details#wiki-onadcolonyadattemptfinished-adcolonyad-ad-)<br>
####Invoke on Returned AdColonyAd Object####
[`shown() : boolean`](API-Details#wiki-shown)<br>
[`notShown() : boolean`](API-Details#wiki-notshown)<br>
[`canceled() : boolean`](API-Details#wiki-canceled)<br>
[`noFill() : boolean`](API-Details#wiki-nofill)<br>
[`skipped() : boolean`](API-Details#wiki-skipped)<br>
[`iapEnabled() : boolean`](API-Details#wiki-iapenabled)<br>
[`iapEngagementType() : AdColonyIAPEngagement`](API-Details#wiki-iapengagementtype)<br>
[`iapProductID() : String`](API-Details#wiki-iapproductid)

###Methods###
####onAdColonyAdStarted( AdColonyAd ad )####
リスナーに実装されたこのメソッドは、広告の再生開始時に呼ばれます。
```java
public void onAdColonyAdStarted( AdColonyAd ad )
```
**Parameters**   
* *ad*  
  * 再生開始した広告。

**Discussion**  
動画広告が再生に失敗したら、このメソッドは呼ばれません。

---
####onAdColonyAdAttemptFinished( AdColonyAd ad )####
リスナーに実装されたこのメソッドは、広告の試みが終了した時に呼ばれます。
```java
public void onAdColonyAdAttemptFinished( AdColonyAd ad )
```
**Parameters**   
* *ad*  
  * 再生が完了した（または再生の試みが終了した）広告。

**Discussion**  
このメソッド**は**、動画広告の再生に失敗した時に呼ばれます。

---
####shown()####
[onAdColonyAdAttemptFinished](API-Details#onadcolonyadattemptfinished-adcolonyad-ad-) から返された AdColonyAd オブジェクトで呼び出された時、このメソッドは広告が正常に表示されていれば true を返します。
```java
public boolean shown()
```

---
####notShown()####
[onAdColonyAdAttemptFinished](API-Details#onadcolonyadattemptfinished-adcolonyad-ad-) から返された AdColonyAd オブジェクトで呼び出された時、このメソッドは広告が正常に表示されて**いなければ** true を返します。
```java
public boolean notShown()
```

---
####canceled()####
[onAdColonyAdAttemptFinished](API-Details#onadcolonyadattemptfinished-adcolonyad-ad-) から返された AdColonyAd オブジェクトで呼び出された時、このメソッドは広告がキャンセルされていれば true を返します。
```java
public boolean canceled()
```
**Discussion**  
このメソッドが true を返す例として、ユーザーが広告をスキップする場合が挙げられます（これを行うにはスキップ広告を有効にする必要があります）。

---
####noFill()####
[onAdColonyAdAttemptFinished](API-Details#onadcolonyadattemptfinished-adcolonyad-ad-) から返された AdColonyAd オブジェクトで呼び出された時、このメソッドは広告がフィルされていない事により広告が再生されていなければ true を返します。
```java
public boolean noFill()
```

---
####skipped()####
[onAdColonyAdAttemptFinished](API-Details#onadcolonyadattemptfinished-adcolonyad-ad-) から返された AdColonyAd オブジェクトで呼び出された時、このメソッドは再生間隔の設定（ダッシュボードで設定）により広告がスキップされたら true を返します。
```java
public boolean skipped()
```

---
####iapEnabled()####
広告がアプリ内購入プロモーションアドを試みていれば true を返します。
```java
public boolean iapEnabled()
```

---
####iapEngagementType()####
アプリ内広告プロモーションアド中に生じたエンゲージメントの種別を返します。
```java
public AdColonyIAPEngagement iapEngagementType()
```
**Possible return values**   
* *AdColonyIAPEngagement.NONE*  
  * IAP 広告ではない、または広告がまだ表示されていません。
* *AdColonyIAPEngagement.OVERLAY*
  * 動画内エンゲージメントオーバーレイがトリガーされました。
* *AdColonyIAPEngagement.END_CARD*
  * IAP リクエストがエンドカードで発生しました。
* *AdColonyIAPEngagement.AUTOMATIC*
  * IAP 広告が再生されましたが、ユーザーインタラクションはありませんでした。

---
####iapProductID()####
表示されたアプリ内購入プロモーションアドに関連するプロダクトIDを返します。
```java
public String iapProductID()
```


###AdColonyV4VCListener Interface Reference###
####Implement the Following####
[`onAdColonyV4VCReward( reward:AdColonyV4VCReward )`](API-Details#wiki-onadcolonyv4vcreward-adcolonyv4vcreward-reward-)<br>
####Invoke on Returned AdColonyV4VCReward Object####
[`success() : boolean`](API-Details#wiki-success)<br>
[`name() : String`](API-Details#wiki-name)<br>
[`amount() : int`](API-Details#wiki-amount)<br>
###Methods###
####onAdColonyV4VCReward( AdColonyV4VCReward reward )####
This method, when implemented, is called when a V4VC reward is attempted given you have added it to the list of AdColonyV4VCListeners ([see here](API-Details#wiki-addv4vclistener-adcolonyv4vclistener-listener-)).
```java
public void onAdColonyV4VCReward( AdColonyV4VCReward reward)
```
**Parameters**   
* *reward*  
  * 完了した V4VC リワードイベントの詳細を含む、AdColonyV4VCReward オブジェクト。

**Discussion**<br>
サーバ側 V4VC 報酬ソリューションを使用中に様々なネットワークの問題が発生した場合、通貨取引は瞬時には行われず、結果としてアプリケーションの任意の時点で AdColony によってこのコールバックが実行されている可能性があります。

---
####success()####
返された [AdColonyV4VCReward](API-Details#wiki-onadcolonyv4vcreward-adcolonyv4vcreward-reward-) オブジェクトで呼び出されると、このメソッドは V4VC リワードイベントが正常に発生した場合に true を返します。
```java
public boolean success()
```

---
####name()####
返された [AdColonyV4VCReward](API-Details#wiki-onadcolonyv4vcreward-adcolonyv4vcreward-reward-) オブジェクトで呼び出されると、このメソッドはダッシュボードで設定されたリワード名を返します。
```java
public String name()
```

---
####amount()####
返された [AdColonyV4VCReward](API-Details#wiki-onadcolonyv4vcreward-adcolonyv4vcreward-reward-) オブジェクトで呼び出されると、このメソッドはダッシュボードで設定された授与報酬額を返します。
```java
public int amount()
```



###AdColonyAdAvailabilityListener Interface Reference###
####Implement the Following####
[`onAdColonyAdAvailabilityChange( available:boolean, zone_id:String )`](API-Details#wiki-onadcolonyadavailabilitychange-boolean-available-string-zone_id-)<br>
###Methods###
####onAdColonyAdAvailabilityChange( boolean available, String zone_id )####
このメソッドは、広告のゾーンに関する可用性が変化した際に呼ばれます（有効から無効、または無効から有効のどちらかで）。
```java
public void onAdColonyAdAvailabilityChange(boolean available, String zone_id)
```
**Parameters**   
* *available*  
  * 広告が現在有効（true）か、または無効（false）かを表す boolean。
* *zone_id*
  * 現在有効/無効な広告のゾーンID。<br>

**Discussion**<br>
このリスナーの使用例を SDK ビルドディストリビューションに含まれるデモアプリで参照できます。


###AdColonyNativeAdListener Interface Reference###
####Implement the Following####
[`onAdColonyNativeAdStarted( expanded:boolean, ad:AdColonyNativeAdView )`](API-Details#wiki-onadcolonynativeadstarted-boolean-expanded-adcolonynativeadview-ad-)<br>
[`onAdColonyNativeAdFinished( expanded:boolean, ad:AdColonyNativeAdView )`](API-Details#wiki-onadcolonynativeadfinished-boolean-expanded-adcolonynativeadview-ad-)<br>
###Methods###
####onAdColonyNativeAdStarted( boolean expanded, AdColonyNativeAdView ad )####
このメソッドは、ネイティブ広告体験が始まった時に呼ばれます。
```java
public void onAdColonyNativeAdStarted( boolean expanded, AdColonyNativeAdView ad )
```
**Parameters**
* *expanded*
  * 件のネイティブ広告が（フルスクリーンモードで）展開されているかどうかを表す boolean。
* *ad*
  * 再生されている AdColonyNativeAdView オブジェクト。

**Discussion**<br>
このリスナーの使用例を、ディストリビューションに含まれる AdColonyInstantFeedAdsDemo プロジェクトで参照できます。

---
####onAdColonyNativeAdFinished( boolean expanded, AdColonyNativeAdView ad )####
このメソッドは、ネイティブ広告動画が再生を完了した際に呼ばれます。
```java
public void onAdColonyNativeAdFinished( boolean expanded, AdColonyNativeAdView ad )
```
**Parameters**
* *expanded*
  * 件のネイティブ広告が（フルスクリーンモードで）展開されているかどうかを表す boolean。
* *ad*
  * 再生されている AdColonyNativeAdView オブジェクト。

**Discussion**<br>
このリスナーの使用例を、ディストリビューションに含まれる AdColonyInstantFeedAdsDemo プロジェクトで参照できます。


###AdColonyNativeAdMutedListener Interface Reference###
####Implement the Following####
[`onAdColonyNativeAdMuted( ad:AdColonyNativeAdView, muted:boolean )`](API-Details#onadcolonynativeadmuted-adcolonynativeadview-ad-boolean-muted-)<br>
###Methods###
####onAdColonyNativeAdMuted( AdColonyNativeAdView ad, boolean muted )####
このメソッドは、アプリケーションユーザがネイティブ広告ユニットの右上のボリュームボタンでミュートまたはミュート解除した際に呼ばれます。
```java
public void onAdColonyNativeAdMuted( AdColonyNativeAdView ad, boolean muted )
```
**Parameters**
* *ad*
  * ミュートまたはミュート解除されている AdColonyNativeAdView オブジェクト。
* *muted*
  * 件のネイティブ広告がミュートまたはミュート解除されているかどうかを表す boolean。

**Discussion**<br>
このリスナーの使用例を、ディストリビューションに含まれる AdColonyInstantFeedAdsDemo プロジェクトで参照できます。