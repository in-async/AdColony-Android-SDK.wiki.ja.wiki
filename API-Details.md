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
The value returned by this method represents the remaining possible V4VC video views for a specific zone and does not necessarily mean that any ads are currently available.

---
####notifyIAPComplete( String product_id, String trans_id, String currency_code, double price )####
Use this method to notify AdColony of a successfully completed in app purchase event.

**Discussion**<br>
The currency code and price are optional - a second method exists with a signature including only the product id and transaction id.

###AdColonyVideoAd Class Reference###
**Note:**
This section (minus the constructors) applies to both AdColonyVideoAd and AdColonyV4VCAd objects. Click [here](API-Details#wiki-adcolonyv4vcad-class-reference) for information specific to AdColonyV4VCAd objects.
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
Creates a video ad that will play from the first available zone.
```java
public AdColonyVideoAd()
```
**Discussion**  
You should create new AdColonyVideoAd objects every time you wish to play a video to avoid using outdated data internally.

---
####AdColonyVideoAd( String zone_id )####
Creates a video ad that will play from specified zone.
```java
public AdColonyVideoAd( String zone_id )
```
**Parameters**   
* *zone_id*  
  * The zone you want the AdColonyVideoAd to play videos from.

**Discussion**  
You should create new AdColonyVideoAd objects every time you wish to play a video to avoid using outdated data internally.

---
####withListener( AdColonyAdListener listener )####
Registers a listener to be notified about when a video advertisement finishes. Returns the invoked AdColonyVideoAd object. 
```java
public AdColonyVideoAd withListener( AdColonyAdListener listener )
```
**Parameters**   
* *listener*  
  * The [AdColonyAdListener](API-Details#adcolonyadlistener-interface-reference) to use.

---
####isReady()####
Returns true if a video advertisement is ready to be played, or false otherwise.
```java
public boolean isReady()
```
**Discussion**  
If isReady returns false, more information about why is logged out.

---
####show()####
Shows a video advertisement if possible.
```java
public void show()
```
**Discussion**  
No ad will be shown if [isReady](API-Details#isready) returns false. You can chain together a call to show with the [withListener](API-Details#withlistener-adcolonyadlistener-listener-) method like so:<br>
```java
AdColonyVideoAd ad = new AdColonyVideoAd().withListener( listener ).show();
```

---
####getAvailableViews()####
Returns the remaining number of plays available today.
```java
public int getAvailableViews()
```



###AdColonyV4VCAd Class Reference###
**Note:**
AdColonyV4VCAd objects can be interacted with just as [AdColonyVideoAd objects](API-Details#wiki-interacting-with-an-adcolonyvideoad-object) can, with the following additions:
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
Creates a V4VC ad that will play from the first available zone.
```java
public AdColonyV4VCAd()
```
**Discussion**  
You should create new AdColonyV4VCAd objects every time you wish to play a video to avoid using outdated data internally.

---
####AdColonyV4VCAd( String zone_id )####
Creates a V4VC ad that will play from specified zone.
```java
public AdColonyV4VCAd( String zone_id )
```
**Parameters**   
* *zone_id*  
  * The zone you want the AdColonyV4VCAd to play videos from.

**Discussion**  
You should create new AdColonyV4VCAd objects every time you wish to play a video to avoid using outdated data internally.

---
####withConfirmationDialog()####
Enables a pre-­popup dialog to be shown prior to a V4VC video advertisement. Returns the invoked upon AdColonyV4VC object.
```java
public AdColonyV4VCAd withConfirmationDialog()
```
**Discussion**  
You can chain this method together with [show](API-Details#show) as follows:<br>
```java
AdColonyV4VCAd ad = new AdColonyV4VCAd().withConfirmationDialog().show();
```

---
####withResultsDialog()####
Enables a post-­popup dialog to be shown after a V4VC video advertisement.
```java
public AdColonyV4VCAd withResultsDialog()
```
**Discussion**  
You can chain this method together with [show](API-Details#show) as follows:<br>
```java
AdColonyV4VCAd ad = new AdColonyV4VCAd().withResultsDialog().show();
```

---
####getRewardName()####
Returns the name of your virtual currency as set on the dashboard.
```java
public String getRewardName()
```
**Discussion**  
The value that this method returns may not be valid if a successful ad config has not finished downloading (triggered by [configure](API-Details#configure-activity-activity-string-client_options-string-app_id-string-zone_ids-)).

---
####getRewardAmount()####
Returns the amount of virtual currency rewarded as set on the dashboard.
```java
public int getRewardAmount()
```
**Discussion**  
The value that this method returns may not be valid if a successful ad config has not finished downloading (triggered by [configure](API-Details#configure-activity-activity-string-client_options-string-app_id-string-zone_ids-)).

---
####getViewsPerReward()####
Returns the number of video views needed to receive a reward (1 by default).
```java
public int getViewsPerReward()
```
**Discussion**  
The value that this method returns may not be valid if a successful ad config has not finished downloading (triggered by [configure](API-Details#configure-activity-activity-string-client_options-string-app_id-string-zone_ids-)).

---
####getRemainingViewsUntilReward()####
Returns the number of video views needed until the next reward will be given (1 by default).
```java
public int getRemainingViewsUntilReward()
```
**Discussion**  
The value that this method returns may not be valid if a successful ad config has not finished downloading (triggered by [configure](API-Details#configure-activity-activity-string-client_options-string-app_id-string-zone_ids-)).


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
Returns true if the ad you've created is prepared for playback and metadata queries. If false, you should call [destroy()](API-Details#wiki-destroy) and abort the construction of your ad unit.
```java
public boolean isReady()
```

---
####prepareForListView()####
Call this method directly after creating your AdColonyNativeAdView object if you will be adding your ad placement into a ListView.
```java
public void prepareForListView()
```

---
####getNativeAdWidth()####
Returns the width of the ad unit.
```java
public int getNativeAdWidth()
```

---
####getNativeAdHeight()####
Returns the height of the ad unit.
```java
public int getNativeAdHeight()
```

---
####setOverlayButtonColor( int color )####
Sets the button color of the overlay button which is enabled on certain campaigns.
```java
public void setOverlayButtonColor( int color )
```
**Parameters**
* *color*
  * The color that you wish to set the button to.

**Discussion**<br>
The overlay button color is gray by default.

---
####setOverlayButtonTextColor( int color )####
Sets the button text color of the overlay button which is enabled on certain campaigns.
```java
public void setOverlayButtonTextColor( int color )
```

**Parameters**
* *color*
  * The color that you wish to set the button text to.

**Discussion**<br>
The overlay button text color is black by default.

---
####setOverlayButtonTypeface( Typeface tf, int style )####
Sets the Typeface for the overlay button which is enabled on certain campaigns.
```java
public void setOverlayButtonTypeface( Typeface tf, int style )
```

**Parameters**
* *tf*
  * The Typeface object that you wish to set for the overlay button.
* *style*
  * The style as indicated by the [textStyle attribute](http://developer.android.com/reference/android/widget/TextView.html#attr_android:textStyle)

---
####setMuted( boolean muted )####
Used to programmatically mute or un-mute the volume of the ad unit.
```java
public void setMuted( boolean muted )
```

**Parameters**
* *muted*
  * A boolean representing whether you wish to mute or un-mute the volume of the ad unit.

---
####setVolume( float volume )####
Used to programmatically set the volume of the ad unit.
```java
public void setVolume( float volume )
```

**Parameters**
* *volume*
  * A float between 0 (muted) and 1 (full volume) representing the desired volume of the ad unit.

---
####getAdvertiserImage()####
Returns an ImageView set by the advertiser to be optionally incorporated into your ad placement.
```java
public ImageView getAdvertiserImage()
```

---
####getAdvertiserName()####
Returns the name of the advertiser for required use within your ad placement.
```java
public String getAdvertiserName()
```

**Discussion**<br>
It is required to incorporate the name of the advertiser into your ad placement.

---
####getTitle()####
Returns the title of the advertisement for optional use within your ad placement.
```java
public String getTitle()
```

---
####getDescription()####
Returns the description of the advertisement for optional use within your ad placement.
```java
public String getDescription()
```

---
####pause()####
An optional method that will force the ad unit to pause.
```java
public void pause()
```

**Discussion**<br>
It is not suggested to use this method unless absolutely necessary. Ads will automatically pause and resume without the use of these methods. Ads paused in this manner will not auto-resume and must be resumed via [resume()](API-Details#wiki-resume).

---
####resume()####
An optional method that will under appropriate circumstances force the ad unit to resume.
```java
public void resume()
```

**Discussion**<br>
It is not suggested to use this method unless absolutely necessary. Ads will automatically pause and resume without the use of these methods. This method will only resume an ad that has been previously [paused](API-Details#wiki-pause) and is currently visible within your layout.

---
####destroy()####
This method should be called when permanently removing the ad unit from your layout.
```java
public void destroy()
```

**Discussion**<br>
It is necessary to call this method as it alerts us to internally remove all references to this object. Without proper use the memory used by the ad unit will never be completely freed.

---
####withListener( AdColonyNativeAdListener listener )####
Registers an [AdColonyNativeAdListener](API-Details#adcolonynativeadlistener-interface-reference) to alert you with start/finish callbacks.
```java
public void withListener( AdColonyNativeAdListener listener )
```

**Parameters**
* *listener*
  * The AdColonyNativeAdListener object that you wish to register.

---
####withMutedListener( AdColonyNativeAdMutedListener listener )####
Registers an [AdColonyNativeAdMutedListener](API-Details#adcolonynativeadmutedlistener-interface-reference) to alert you with mute/un-mute callbacks.
```java
public void withMutedListener( AdColonyNativeAdMutedListener listener )
```

**Parameters**
* *listener*
  * The AdColonyNativeAdMutedListener object that you wish to register.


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
This method, when implemented in your listener, is called when an ad starts playing.
```java
public void onAdColonyAdStarted( AdColonyAd ad )
```
**Parameters**   
* *ad*  
  * The ad that started playing.

**Discussion**  
This method is not called if the video ad fails to play.

---
####onAdColonyAdAttemptFinished( AdColonyAd ad )####
This method, when implemented in your listener, is called when an ad attempt finishes.
```java
public void onAdColonyAdAttemptFinished( AdColonyAd ad )
```
**Parameters**   
* *ad*  
  * The ad that has finished playing (or finished attempting to play).

**Discussion**  
This method **is** called if the video ad fails to play.

---
####shown()####
When invoked on the AdColonyAd object returned from [onAdColonyAdAttemptFinished](API-Details#onadcolonyadattemptfinished-adcolonyad-ad-), this method will return true if the ad was successfully shown.
```java
public boolean shown()
```

---
####notShown()####
When invoked on the AdColonyAd object returned from [onAdColonyAdAttemptFinished](API-Details#onadcolonyadattemptfinished-adcolonyad-ad-), this method will return true if the ad was **not** successfully shown.
```java
public boolean notShown()
```

---
####canceled()####
When invoked on the AdColonyAd object returned from [onAdColonyAdAttemptFinished](API-Details#onadcolonyadattemptfinished-adcolonyad-ad-), this method will return true if the ad was canceled.
```java
public boolean canceled()
```
**Discussion**  
An example of when this method would return true would be if a user skips an ad (skippable ads must be enabled for this to occur).

---
####noFill()####
When invoked on the AdColonyAd object returned from [onAdColonyAdAttemptFinished](API-Details#onadcolonyattemptfinished-adcolonyad-ad-), this method will return true if there was no no ad played due to no ad fill.
```java
public boolean noFill()
```

---
####skipped()####
When invoked on the AdColonyAd object returned from [onAdColonyAdAttemptFinished](API-Details#onadcolonyattemptfinished-adcolonyad-ad-), this method will return true if the ad was skipped due to an interval play setting (set on the dashboard).
```java
public boolean skipped()
```

---
####iapEnabled()####
Will return true if the ad attempted was an In-App Purchase Promo ad.
```java
public boolean iapEnabled()
```

---
####iapEngagementType()####
Returns the type of engagement that occurred during an In-App Purchase Promo ad.
```java
public AdColonyIAPEngagement iapEngagementType()
```
**Possible return values**   
* *AdColonyIAPEngagement.NONE*  
  * Not an IAP ad, or the ad has not been shown yet.
* *AdColonyIAPEngagement.OVERLAY*
  * The In-Video Engagement Overlay was triggered.
* *AdColonyIAPEngagement.END_CARD*
  * An IAP request occurred on the end card.
* *AdColonyIAPEngagement.AUTOMATIC*
  * An IAP ad has played, but there was no user interaction.

---
####iapProductID()####
Returns the product id associated with the In-App Purchase Promo ad that was shown.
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
  * The AdColonyV4VCReward object that contains information about the completed V4VC reward event.

**Discussion**<br>
In the event of a various network problems while using a server-side V4VC reward solution, a currency transaction will not be instantaneous which can result in this callback being executed by AdColony at any point during your application.

---
####success()####
When invoked on the returned [AdColonyV4VCReward](API-Details#wiki-onadcolonyv4vcreward-adcolonyv4vcreward-reward-) object, this method will return true if the V4VC reward event has occurred successfully. 
```java
public boolean success()
```

---
####name()####
When invoked on the returned [AdColonyV4VCReward](API-Details#wiki-onadcolonyv4vcreward-adcolonyv4vcreward-reward-) object, this method will return the name of the reward as set in the dashboard. 
```java
public String name()
```

---
####amount()####
When invoked on the returned [AdColonyV4VCReward](API-Details#wiki-onadcolonyv4vcreward-adcolonyv4vcreward-reward-) object, this method will return the amount of the reward awarded as set in the dashboard. 
```java
public int amount()
```



###AdColonyAdAvailabilityListener Interface Reference###
####Implement the Following####
[`onAdColonyAdAvailabilityChange( available:boolean, zone_id:String )`](API-Details#wiki-onadcolonyadavailabilitychange-boolean-available-string-zone_id-)<br>
###Methods###
####onAdColonyAdAvailabilityChange( boolean available, String zone_id )####
This method will be called when the ad availability of a zone changes (either from available to unavailable or from unavailable to available).
```java
public void onAdColonyAdAvailabilityChange(boolean available, String zone_id)
```
**Parameters**   
* *available*  
  * A boolean representing whether or not ads are now available (true) or ads are now not available (false).
* *zone_id*
  * The zone id in which ads are now available/unavailable.<br>

**Discussion**<br>
You can see an example of this listener in use in our Demo applications included in the SDK build distribution.


###AdColonyNativeAdListener Interface Reference###
####Implement the Following####
[`onAdColonyNativeAdStarted( expanded:boolean, ad:AdColonyNativeAdView )`](API-Details#wiki-onadcolonynativeadstarted-boolean-expanded-adcolonynativeadview-ad-)<br>
[`onAdColonyNativeAdFinished( expanded:boolean, ad:AdColonyNativeAdView )`](API-Details#wiki-onadcolonynativeadfinished-boolean-expanded-adcolonynativeadview-ad-)<br>
###Methods###
####onAdColonyNativeAdStarted( boolean expanded, AdColonyNativeAdView ad )####
This method will be called when a native ad experience begins.
```java
public void onAdColonyNativeAdStarted( boolean expanded, AdColonyNativeAdView ad )
```
**Parameters**
* *expanded*
  * A boolean representing whether or not the native ad in question has been expanded (in fullscreen mode).
* *ad*
  * The AdColonyNativeAdView object that has started playing.

**Discussion**<br>
You can see an example of this listener in use in the AdColonyInstantFeedAdsDemo project included in the distribution.

---
####onAdColonyNativeAdFinished( boolean expanded, AdColonyNativeAdView ad )####
This method will be called when a native ad video completes playback.
```java
public void onAdColonyNativeAdFinished( boolean expanded, AdColonyNativeAdView ad )
```
**Parameters**
* *expanded*
  * A boolean representing whether or not the native ad in question has been expanded (in fullscreen mode).
* *ad*
  * The AdColonyNativeAdView object that has started playing.

**Discussion**<br>
You can see an example of this listener in use in the AdColonyInstantFeedAdsDemo project included in the distribution.


###AdColonyNativeAdMutedListener Interface Reference###
####Implement the Following####
[`onAdColonyNativeAdMuted( ad:AdColonyNativeAdView, muted:boolean )`](API-Details#onadcolonynativeadmuted-adcolonynativeadview-ad-boolean-muted-)<br>
###Methods###
####onAdColonyNativeAdMuted( AdColonyNativeAdView ad, boolean muted )####
This method will be called when a user of your app mutes or un-mutes the native ad with the volume button located on the top right of the unit.
```java
public void onAdColonyNativeAdMuted( AdColonyNativeAdView ad, boolean muted )
```
**Parameters**
* *ad*
  * The AdColonyNativeAdView object that has been muted or un-muted.
* *muted*
  * A boolean representing whether the native ad in question has been muted or un-muted.

**Discussion**<br>
You can see an example of this listener in use in the AdColonyInstantFeedAdsDemo project included in the distribution.