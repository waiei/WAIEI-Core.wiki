# YA_SHARE

**！この機能は今後改修される可能性が非常に高いです**

通常は`YA_SHARE:Actor()`だけで問題ありません。

## YA_SHARE:Actor(_bool_ p1, _table_ p2)
**p1(optional) : 利用可能フラグ（デフォルト : 有効）**

**p2(optional) : Code定義一覧（デフォルト : {'Share', 'Share2'}）**

**return : _Actor_**

スコア共有のための連携処理を行うActorを返却します。

Metrics.iniで定義したコードをp2に指定してください。

### Metrics.ini
    [ScreenEvaluation]
    CodeNames="Share,Share2=Share"
    CodeShare="Up"
    CodeShare2="MenuUp"

### BGAnimations/ScreenEvaluation ○○○
    return Def.ActorFrame{
        YA_SHARE:Actor(true, {'Share', 'Share2'});    // 引数なしでもOK
    }

***

## YA_SHARE:Send(_string_ p1)
**p1 : アドレス**

指定したアドレスをブラウザで開きます。

***

## YA_SHARE:Url(_PlayerNumber_ p1, _table_ p2)
**p1 : プレイヤー定数**

**p2(optional) : 日時が格納されたテーブル**

リザルト共有連携システムへのURLを生成します。

p2にはリザルト画面へ遷移した時刻をテーブルにして渡してください。
テーブル内容は以下の通りです。

    {
        year   = Year(),
        month  = (MonthOfYear()+1),
        day    = DayOfMonth(),
        hour   = Hour(),
        minute = Minute(),
    }

指定しなくても問題ないですが、関数呼び出し時の時刻となるため正確性に欠けます。