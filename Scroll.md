# YA_SCROLL

通常は`YA_SCROLL:Actor()`だけで問題ありません。

ゲーム中にSelect + 左右でハイスピードの変更、Select + 上下でスクロール方向の変更が行えるようになります。

## YA_SCROLL:Actor(_bool_ p1, _bool_ p2, _table_ p3)
**p1(optional) : ハイスピード変更の利用可能フラグ（デフォルト : 有効）**

**p2(optional) : スクロール方向変更の利用可能フラグ（デフォルト : 有効）**

**p3(optional) : Code定義一覧（デフォルト : 後述）**

**return : _Actor_**

### p3デフォルト値
    {
        SpeedUp        = {'SpeedUp', 'SpeedUp2'},
        SpeedDown      = {'SpeedDown', 'SpeedDown2'},
        ScrollStandard = {'ScrollStandard', 'ScrollStandard2'},
        ScrollReverse  = {'ScrollReverse', 'ScrollReverse2'},
    }

ゲーム中のハイスピード・スクロール方向変更の処理を行うActorを返却します。

Metrics.iniで定義したコードをp3に指定してください。

### Metrics.ini
    CodeNames="SpeedUp,SpeedDown,ScrollStandard,ScrollReverse,SpeedUp2=SpeedUp,SpeedDown2=SpeedDown,ScrollStandard2=ScrollStandard,ScrollReverse2=ScrollReverse"
    CodeSpeedUp="@Select-Right"
    CodeSpeedUp2="@Select-MenuRight"
    CodeSpeedDown="@Select-Left"
    CodeSpeedDown2="@Select-MenuLeft"
    CodeScrollStandard="@Select-Up"
    CodeScrollStandard2="@Select-MenuUp"
    CodeScrollReverse="@Select-Down"
    CodeScrollReverse2="@Select-MenuDown"

### BGAnimations/ScreenGameplay ○○○
    return Def.ActorFrame{
        YA_SCROLL:Actor();
    }

***

## YA_SCROLL:Load()

対象のSpeedMods.txtを読み取り、ハイスピード一覧のテーブルを取得

後日追記予定

***

## YA_SCROLL:Next()

ハイスピードを1段階あげる

後日追記予定

***

## YA_SCROLL:Prev()

ハイスピードを1段階下げる

後日追記予定

***

## YA_SCROLL:Speed()

プレイヤーの現在のハイスピード設定を表示用の書式で返却

後日追記予定

***

## YA_SCROLL:Reverse()

プレイヤーの現在のスクロール方向を表示用の書式で返却

後日追記予定