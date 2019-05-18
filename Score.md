# YA_SCORE

あくまで内部的なスコアが変更されるだけで、ゲーム中の表示はテーマ製作者側で調整する必要があります。

## YA_SCORE:InternalScoring()
**return : _bool_**

スコア機能を有効にするためにMetrics.iniに記載します。

この記載によって、通常ゲームモードでは任意のスコア計算式となります。

（コースモードは非対応のためStepManiaデフォルトの計算式となります。）

### Metrics.ini
```ini
[Gameplay]
UseInternalScoring=YA_SCORE:InternalScoring()
```

***

## YA_SCORE:Actor(_string_ p1)
**p1(optional) : 計算式を表す文字列（`A, SN2, Classic, HYBRID`のいずれか）**

**return : _ActorFrame_**

スコア処理を行うActorFrameを返却します。

p1が未指定の場合、`A`が選択されます。大文字小文字は区別しません。

|値|計算式|
|---|---|
|A|100万点満点、全オブジェ同じスコア、W2は100%-10点、W3は60%、W4は20%（本家Aと同等）|
|SN2|100万点満点、全オブジェ同じスコア、W2は100%-10点、W3は50%、W4は0点（本家SuperNOVA 2と同等）|
|Classic|StepMania 3.9のデフォルトと同じ計算式、難易度の値ごとに最高得点が変わる（本家EXTREMEと同等）|
|HYBRID|難易度が10以上の時のClassic計算式と同等|

### BGAnimations/ScreenGameplay ○○○
```Lua
return Def.ActorFrame{
    YA_SCORE:Actor('hybrid');
}
```

***

## YA_SCORE:GetType()　＜！＞
**！この関数は次期バージョンで実装されます。(YA_VER:Core() >= 21)**

**return : _string_**

現在のスコア計算式を表す文字列を返却します。

`YA_SCORE:Actor()`を使用していない場合はnilが返却されます。
