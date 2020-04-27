# YA_VER

## YA_VER:Core()
**return : _int_**

WAIEI Coreのバージョンを返却します。

単純な数値で返却されるため、新しいバージョンを使用しているかどうかを大なり小なりで比較できます。

```Lua
if YA_VER:Core() > 10 then
    -- version 10 より新しいバージョンを使用している
end
```

***

## YA_VER:Display()
**return : _string_**

WAIEI Coreのバージョンを文字列で返却します。

書式は`メインバージョン.コアバージョン.日付`です。

```Lua
_SYS(YA_VER:Display())    -- 画面上部にバージョンを表示（例：0.13.20190106）
```

***

## YA_VER:Version()
**return : _int_**

StepManiaのバージョンを演算できる数値で返却します。

以下の通りに返却されます。

| 返却値 | StepManiaのバージョン |
|---|---|
| 5300 | 5.3.x |
| 5200 | 5.2.x |
| 5100 | 5.1.x |
| 100| 5.0.10 - 5.0.12 |
| 70| 5.0.7 - 5.0.9 |
| 50| 5.0.5 - 5.0.7rc |
| 40 | 5.0 beta4, 5.0 beta4a |
| 30 | 5.0 beta1 - 5.0 beta3 |
| 0 | 上記以外 |。

```Lua
if YA_VER:Version() >= 100 then
    -- 5.0.10以降での処理
end
```