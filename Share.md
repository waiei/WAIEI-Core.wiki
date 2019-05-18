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
```ini
[ScreenEvaluation]
CodeNames="Share,Share2=Share"
CodeShare="Up"
CodeShare2="MenuUp"
```

### BGAnimations/ScreenEvaluation ○○○
```Lua
return Def.ActorFrame{
    YA_SHARE:Actor()
}
```

***

## YA_SHARE:Send(_string_ p1)　＜！＞
**p1 : アドレス**

指定したアドレスをブラウザで開きます。

**！この関数は次期バージョンで挙動が変更されます。(YA_VER:Core() >= 18)**
### YA_SHARE:Send(_string_ p1)
**p1 : クエリ**

リザルト共有の連携システムのアドレスに指定したクエリを追加してブラウザで開きます。

***

## YA_SHARE:Url(_PlayerNumber_ p1, _table_ p2)　＜！＞
**p1 : プレイヤー定数**

**p2(optional) : 日時が格納されたテーブル**

**return : _string_**

リザルト共有連携システムへのURLを生成します。

p2にはリザルト画面へ遷移した時刻をテーブルにして渡してください。
テーブル内容は以下の通りです。

```Lua
{
    year   = Year(),
    month  = (MonthOfYear()+1),
    day    = DayOfMonth(),
    hour   = Hour(),
    minute = Minute(),
}
```

指定しなくても問題ないですが、関数呼び出し時の時刻となるため正確性に欠けます。

**！この関数は次期バージョンで挙動が変わります。(YA_VER:Core() >= 18)**

### YA_SHARE:Url(_PlayerNumber_ p1, _table_ p2)
**p1 : プレイヤー定数**

**p2(optional) : 日時が格納されたテーブル**

**return : _table_ {Url = _string_, Query = _string_, Error = _string_}**

リザルト共有連携システムへのURLと必要なクエリを生成して返却します。

成功した場合はUrlに連携システムへのURLが、Queryにクエリ文字列が、Errorにnilが返却されます。

失敗した場合はUrlに連携システムへのURLが、Queryにnilが、Errorにエラーメッセージが返却されます。

p2にはリザルト画面へ遷移した時刻をテーブルにして渡してください。
テーブル内容は以下の通りです。

```Lua
{
    year   = Year(),
    month  = (MonthOfYear()+1),
    day    = DayOfMonth(),
    hour   = Hour(),
    minute = Minute(),
}
```

指定しなくても問題ないですが、関数呼び出し時の時刻となるため正確性に欠けます。

```Lua
local query = YA_SHARE:Query(PLAYER_1)
if query['Query'] then
    YA_SHARE:Send(query['Query'])                        -- 連携システムのURLを開く
    local fullUrl = query['Url']..'?'..query['Query']    -- 完全なURL
else
    _SYS(query['Error'])             -- エラーメッセージを表示する
end
```

***

## YA_SHARE:Messages(_table_ p1)　＜！＞

**！この関数は次期バージョンで実装されます。(YA_VER:Core() >= 21)**

**p1 : メッセージのテーブル**

**return : _table_**

リザルト連携用URL生成処理で失敗した時のメッセージを定義します。

返却値は、定義後の全メッセージが格納されたテーブルです。

渡されなかったキーのメッセージは変更されません。

指定可能なメッセージのキーとデフォルト値は以下の通りです。

|キー|説明|デフォルト|
|--|--|--|
|Profile|Profileの設定がされていない|この機能を利用するにはPROFILEの設定が必須です。|
|Song|不正な楽曲|楽曲情報の取得に失敗しました。|
|Course|コースモードで呼び出された|この機能はコースモードでは使用できません。|

```Lua
YA_SHARE:Messages({
    -- 直接指定
    Profile = 'PROFILE未設定時のカスタムメッセージ',
    -- 言語ファイルに定義することで多言語対応可能
    Song    = THEME:GetString('ShareResult', 'InvalidSong'),
    -- Courseは未指定なので変更されない
})
```

***

## YA_SHARE:Functions(_table_ p1)　＜！＞

**！この関数は次期バージョンで実装されます。(YA_VER:Core() >= 21)**

**p1 : 関数のテーブル**

**return : _table_**

リザルト連携用URL生成処理でテーマごとで処理が異なる値を渡す関数を登録します。

返却値は、定義後の全関数が格納されたテーブルです。

渡されなかったキーのメッセージは変更されません。

指定可能な関数のキーは以下の通りです。

|キー|引数|期待戻り値|説明|
|--|--|--|--|
|RadarValue|Player p1, string p2|int|グルーヴレーダーの値を設定します。p2にはRadarCategory_Stream等のカテゴリーを表す文字列が渡されます。|
|Judgement|なし|string|判定表記をカスタムできるテーマの場合、判定名を設定します。'StepMania', 'DDR', 'DDR SuperNOVA' のいずれかに対応しています。|
|Meter|Steps p1|int|難易度の数値を設定します。例えば100段階難易度に自動変換しているといった場合にご利用ください。|
|HighScore|Player p1|bool|ハイスコアかどうかを設定します。|
|ScoreType|なし|string|スコアタイプを設定します。デフォルトでは、YA_SCOREを使用している場合はその設定値を、使用していない場合は「Default」を渡します。'Default', 'A', 'SN2', 'Classic', 'Hybrid' のいずれかに対応しています。|
|ThemeColor|なし|string|テーマ内でさらに外観を変えられるような機能を持っている場合、その名前を設定します。通常は空文字（''）です。|
|Ultimate|なし|bool|特殊なライフ設定であるアルティメットライフかどうかを設定します。|

```Lua
-- グルーヴレーダーの値をカスタマイズする
local function customRadarValue(player, radarCategory)
    local steps = GAMESTATE:GetCurrentSteps(player)
    if not steps then
        return 0
    end
    local radar = steps:GetRadarValues(player)
    if not radar then
        return 0
    end
    local val = math.floor(radar:GetValue(radarCategory) * 100)
    -- 加工して返却
    return (val + 50) / 2
end

-- 難易度の数値を2倍にする
local function convertMeter(steps)
    return steps:GetMeter()*2
end

YA_SHARE:Functions({
    RadarValue = customRadarValue,
    Meter      = convertMeter,
    -- 直接定義も可能
    ThemeColor = function()
                     return 'NewColor'
                 end,
})
```