AdColony V4VC (Videos-for-Virtual-Currency) は [[interstitial ads|Showing Interstitial Videos]] の上に構築された、広告完了時に仮想通貨をアプリケーションユーザに与える事を可能にするシステムです。
AdColony V4VC はユーザーの通貨残高を保持しません。あなたに通知を提供するのは、ユーザーが報酬で高い評価を得る必要がある時です。<br><br>
[Basics](Showing-V4VC-Videos#wiki-basics)<br>
[Advanced Usage](Showing-V4VC-Videos#wiki-advanced-usage)
###Basics###
####Step 1: AdColony のコンフィグ####
まず初めに、AdColony ライブラリがインポートされている事を確認します:
```java
import com.jirbo.adcolony.*;
```
次に、**main Activity** の onCreate メソッドで、こんな風に configure を呼びます:
```java
AdColony.configure(this, client_options, app_id, zone_ids);
```
client_options をあなたの client options 文字列（e.g. "version:2.1,store:google" - より詳しい情報は [[API Details]] を参照）で、app_id/zone_ids を [コントロールパネル](http://clients.adcolony.com) から収集したあなたのアプリケーション ID 及びゾーン ID で置換します（"[Setting up Apps and Zones](http://support.adcolony.com/customer/portal/articles/761987-setting-up-apps-zones)" は助けとなるので参照して下さい）。AdColonyV4VCAd オブジェクトを作成する為に使用するゾーンにおいて V4VC が有効になっている事を確認して下さい。<br><br>
**Note:** configure は**一度だけ**呼ぶべきです。**main Activity** の onCreate メソッド内で呼ばれている事を確認して下さい。configure の第一パラメータで参照されるアクティビティは、アプリケーションのライフサイクルにおいて破棄されない、という事が重要です。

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
####Step 3: AdColonyV4VCAd オブジェクトを作成し、Show を呼びます####
AdColony V4VC 動画広告を表示する為、次のように AdColonyV4VCAd オブジェクトを作成し show を呼びます:
```java
AdColonyV4VCAd ad = new AdColonyV4VCAd(v4vc_zone_id);
ad.show();
```
Or
```java
AdColonyV4VCAd ad = new AdColonyV4VCAd();
ad.show();
```

v4vc_zone_id は V4VC が有効なゾーンに一致する文字列で、ダッシュボードから収集され、configure 呼び出しに含まれています。<br><br>
**Note:** これは最小限の例ですので、以下を参照し、より高度な使い方の為に [[API Details]] ページや以下を心に留めておいて下さい。

===
###Advanced Usage###
[AdColonyV4VCListener](Showing-V4VC-Videos#wiki-adcolonyv4vclistener)<br>
[Pre and Post-Popups](Showing-V4VC-Videos#wiki-pre-and-post-popups)<br>
[Server-Side Rewards](Showing-V4VC-Videos#wiki-server-side-rewards)
####AdColonyV4VCListener####
V4VC 動画を再生した後、AdColony はアプリケーションにその結果を通知します。単一の AdColonyV4VCListener が、アプリケーションのライフサイクルを通して一度だけ追加されるべきだという事に注意して下さい。AdColonyV4VCListener インターフェースを実装したクラスやオブジェクトを作成し、configure の呼び出し後すぐに AdColony にそのリスナーを追加して下さい:
```java
AdColonyV4VCListener listener = new AdColonyV4VCListener()
{
  public void onAdColonyV4VCReward(AdColonyV4VCReward reward)
  {
    //Just an example, see API Details page for more information.
    if(reward.success())
    {
      //Reward user
    }
  }
};

AdColony.addV4VCListener(listener);
```
===
####Pre and Post-Popups####
AdColony は Pre-Popup と Post-Popup のダイアログを、アプリケーションユーザーに適切な確認及び/または結果メッセージを使用して警告する為に、提供します。<br><br>
Pre-Popup のみ使用するには、show メソッドの呼び出しは次のようにして下さい:
```java
AdColonyV4VCAd ad = new AdColonyV4VCAd(v4vc_zone_id).withConfirmationDialog();
ad.show();
```
Post-Popup のみ使用するには、show メソッドの呼び出しは次のようにして下さい:
```java
AdColonyV4VCAd ad = new AdColonyV4VCAd(v4vc_zone_id).withResultsDialog();
ad.show();
```
そして次のような show メソッドの呼び出しにすれば、どちらのダイアログも使用できます:
```java
AdColonyV4VCAd ad = new AdColonyV4VCAd(v4vc_zone_id).withConfirmationDialog().withResultsDialog();
ad.show();
```

===
####Server-Side Rewards####
仮想通貨経済にセキュリティを提供する為に、AdColony は、メッセージハッシュ化をセキュリティの為に使用するコールバックを、直接仮想通貨を処理するサーバーに出します。AdColony によって仮想通貨が与えられたユーザーに報酬を与える為に、ゲームサーバーシステム上にコールバック URL を作成すべきです。AdColony は URL パラメータをあなたのゲームサーバーに、この URL を経て渡します。これはその際に、システム中のユーザーの仮想通貨残高を更新する為に使用されます。<br><br>
AdColony には、仮想通貨のクライアント側処理を有効にするオプションがあります。次の事に注意して下さい。このオプションの使用はお勧めしません。セキュアなクライアント側仮想通貨システムを構築する方法がない為です。私たちがクライアント側システムを不鮮明にするようベストを尽くすとしても、セキュリティを確保する事は不可能です。もし仮想通貨システムを管理する為にサーバーを使用できない場合、使用方法のガイドラインについて、support@adcolony.com に問い合わせて下さい。
####Step 1####
サーバー上に AdColony コールバックを受け取る為の URL を作成しなければなりません。このコールバック URL はサーバーに到達する為のどのような認証も要求してはいけません。この URL を選択したら、それを[コントロールパネル](http://clients.adcolony.com) の動画ゾーン設定ページに入力する必要があります。

===
####Step 2####
URL が AdColony コールバックに適切に応答するようにしなければいけません。AdColony が呼び出す URL の形式は次の通りです。角かっこは、アプリケーションとトランザクションの詳細に基づく可変の文字列である事を示します:<br><br>

[http://www .yourserver.com/anypath/callback_url.php]?id=[ID]&uid=[USER_ID]&zone=[ZONE_ID]&amount=[CURRENCY_AMOUNT]&currency=[CURRENCY_TYPE]&verifier=[HASH]&open_udid=[OPEN_UDID]&udid=[UDID]&odin1=[ODIN1]&mac_sha1=[MAC_SHA1]<br><br>

open_udid、udid、odin1 そして mac_sha1 は Android では常に空になる事に注意して下さい。もしアプリケーションがカスタム ID を AdColony に提供するのなら、“&custom_id=[CUSTOM_ID]”をゾーンのコールバック URL の末尾に追加する必要があるか、またはサーバーに提供させません。またカスタム ID をテスト文字列の末尾に追加する必要もあるでしょう。ハッシュ化とベリファイアのチェックの前にです。<br><br>

あなたのコールバック URL の為に PHP を使う必要ありません。どのようなサーバサイド言語でも、サーバーへの URL リクエストに応答する為に MD5 ハッシュチェックをサポートしていれば使用できます。<br><br>

あなたの利便性の為、次の MySQL を使った PHP のサンプルコードを例に、URL パラメータへのアクセス、MD5 ハッシュチェックの実行、重複トランザクションのチェック、そして URL からの適切な応答の方法を説明します:
```php
<?php

    $MY_SECRET_KEY="Thiscomesfromadcolony.com";

    $trans_id=mysql_real_escape_string($_GET['id']); 
    $dev_id=mysql_real_escape_string($_GET['uid']); 
    $amt=mysql_real_escape_string($_GET['amount']); 
    $currency=mysql_real_escape_string($_GET['currency']); 
    $verifier=mysql_real_escape_string($_GET['verifier']);

    //verify hash 
    $test_string="".$trans_id.$dev_id.$amt.$currency.$MY_SECRET_KEY; 
    $test_result=md5($test_string);
    if($test_result!=$verifier)
    {
      echo"vc_decline";
      die; 
    }

    //check for a valid user 
    $user_id=//get your internal user id from the device id here 
    if(!$user_id)
    {
      echo"vc_decline";
      die; 
    }

    //insert the new transaction 
    $query="INSERT INTO AdColony_Transactions(id,amount,name,user_id,time)".
      "VALUES($trans_id,$amt,'$currency',$user_id,UTC_TIMESTAMP())"; 
    $result=mysql_query($query);
    if(!$result)
    {
      //check for duplicate on insertion 
      if(mysql_errno()==1062)
      {
        echo"vc_success";
        die; 
      }
      //otherwise insert failed and AdColony should retry later 
      else
      {
        echo"mysql error number".mysql_errno();
        die; 
      }
    }
    //award the user the appropriate amount and type of currency here 
    echo"vc_success";

?>
```
上記の PHP サンプルによって参照される MySQL データベーステーブルは、次のコードを使用して作成できます:
```mysql
CREATE TABLE `AdColony_Transactions` (
`id` bigint(20) NOT NULL default '0',
`amount` int(11) default NULL,
`name` enum('Currency Name 1') default NULL, `user_id` int(11) default NULL,
`time` timestamp NULL default NULL,
PRIMARY KEY (`id`)
) ENGINE=MyISAM DEFAULT CHARSET=latin1;
```
トランザクションの重複を防止する為には、受信するトランザクション毎の ID の記録を作成し、パラメータの検証の後に入ってくるトランザクション ID 毎に記録と照らし合わせなければなりません。もしトランザクションが重複したら、そのユーザーには報酬が必要がないので、成功状態を返す必要があります。<br><br>
重複トランザクションをチェックした後は、ユーザーに指定された通貨型の指定された額を報酬として与える必要があります。

===
####Step 3####
サーバーの応答が、トランザクションの結果に基づいて適切である事を保証する必要があります:<br>
* "vc_success"
  * トランザクションは完了しました。コールバックが受信され、ユーザーがクレジットされてた場合にこれを返します。
  * Transaction finished. Return this when the callback is received and user credited.
* "vc_decline" or "vc_noreward"
  * トランザクションは完了しました。uid が無効、またはセキュリティチェックをパスしなかった場合にこれを返します。
* それ以外
  * AdColony はこのトランザクションでサーバーに問い合わせる為に、定期的にリトライします。これはいくつかのエラーケースでのみ使用すべきです。

**Note:** トランザクションをリワードしない唯一の許容可能な理由は、uid が無効のためセキュリティチェックをパスしなかった場合や、トランザクションが既に報酬を与えていて重複した場合です。