# YA_QRCODE ＜！＞

**！この機能は次期バージョンで実装されます。(YA_VER:Core() >= 18)**

好きな文字を指定してQRコードを表示することができます。

リザルト連携システムへのURL表示や、選択中の楽曲情報表示にご利用ください。

※説明で使用する「セル」とはQRコードの黒い部分1ドット分のことを指します。

## YA_QRCODE:Actor(_mixed_ p1, _int_ p2, _int_ p3, _int_ p4)
**p1 : 識別用ID（任意の数値または文字列）**

**p2(optional) : サイズ（デフォルト50）**

**p3(optional) : 余白の太さ（デフォルト0）**

**p4(optional) : 1辺あたりの最大セル数（デフォルト50）**

**return : _ActorFrame_**

QRコードの表示を行うActorFrameを返却します。

SetQrメッセージを送信して内容を書き換えます。

p2で指定するサイズは余白を含む大きさです。p3の余白の太さを0以下に設定すると、4セル分の余白が自動的に確保されます。

p4を大きくすればするほど長い文字列のQRコード生成ができますが、処理が重くなるので注意してください。

```Lua
-- 任意の文字を表示するコード
t[#t+1] = Def.ActorFrame{
    YA_QRCODE:Actor('ID', 100)..{
        OnCommand = function(self)
            -- 同じActorFrame内ならplaycommandで可能
            self:playcommand('SetQr', {Id = 'ID', Text = '任意の文字'})
        end
    };
}
```
```Lua
-- YA_QRCODE:Actor()を別ファイルに書いている場合
t[#t+1] = Def.ActorFrame{
    Def.Quad{
        OnCommand = function(self)
            self:zoomto(250,50)
            -- Broadcastを使用
            MESSAGEMAN:Broadcast('SetQr', {Id = 'ID', Text = '任意の文字'})
        end
    };
}
```
```Lua
-- YA_SHAREとの連携
t[#t+1] = Def.ActorFrame{
    -- QRコードのセル数（第4引数）はデフォルトの50では足りないので85くらいにしておく
    YA_QRCODE:Actor('ShareResult', 200, 0, 85)..{
        InitCommand = cmd(Center;visible,false);
        CodeCommand = function(self, params)
            local shareUrl = YA_SHARE:Url(params.PlayerNumber)
            -- CodeShowQRで定義したキーが押された
            if params.Name == 'ShowQR' and shareUrl then
                if shareUrl.Query then
                    -- QRコードを表示
                    self:visible(true)
                    MESSAGEMAN:Broadcast('SetQr', {
                        Id    = 'ShareResult',
                        Text  = shareUrl.Url .. '?' .. shareUrl.Query,
                    })
                else
                    -- エラー
                    _SYS(shareUrl.Error)
                end
            end
        end;
    };
}
```

SetQrメッセージにはId（識別ID）とBefore（生成前コマンド）、After（生成後コマンド）を渡すことができます。

これを利用してセルの部分をアニメーションさせることができます。

```Lua
-- アニメーション用コマンド
local afterFunction = function(self, params)
    self:diffuse(Color('Black'))
    self:linear(20)
    self:diffuse(HSV((params.Index*0.25)%360, 1, 0.75))
end

Def.ActorFrame{
    YA_QRCODE:Actor('Sample', 150);
    OnCommand = function(self)
        MESSAGEMAN:Broadcast('SetQr', {
            Id    = 'Sample',
            Text  = 'カラフルなコード',
            After = afterFunction,    -- SetQrメッセージ後に実行
        })
    end;
}
```

上記コードでは、QRコードのセルの色が黒色から虹色に20秒かけて変化します。

（Beforeは各セルの位置が確定する前に実行されるため、基本的にあまり使わないものと思ってください）

After、Beforeではparamsを受け取ることができます。それぞれ以下の値が格納されています。

    params.Id      QRコード識別ID
    params.Clear   trueなら下地のみ（QRコード生成不可能な状態）
    params.HCount  縦のセル数
    params.WCount  横のセル数
    params.Size    1セルあたりの大きさ
    params.Index   左上→右→次の行とカウントした時のセルの番号

***

## YA_QRCODE:Static(_string_ p1, _int_ p2, _int_ p3)
**(YA_VER:Core() >= 22)**

**p1 : QRコードの内容**

**p2(optional) : サイズ（デフォルト50）**

**p3(optional) : 余白の太さ（デフォルト0）**

**return : _ActorFrame_**

QRコードの表示を行うActorFrameを返却します。

Actorと異なり、後から内容を変更することはできません。

変更できない代わりに余計なメモリ確保を行わないので、比較的軽い処理にすることができます。

p2で指定するサイズは余白を含む大きさです。p3の余白の太さを0以下に設定すると、4セル分の余白が自動的に確保されます。

```Lua
-- 任意の文字を表示するコード
t[#t+1] = Def.ActorFrame{
    YA_QRCODE:Static('QRコードサンプル', 100);
}
```

***

## YA_QRCODE:Color(_color_ p1, _color_ p2)
**p1(optional) : 下地の色（デフォルト白）**

**p2(optional) : セルの色（デフォルト黒）**

次に生成するQRコードの色を設定します。

好きな色を指定できますが、下地のほうが薄くなるようにしないと認識されなくなるので注意してください。

```Lua
-- 下地：白、セル：赤
YA_QRCODE:Color(Color('White'), Color('Red'))
```
```Lua
-- RGBA値で指定
YA_QRCODE:Color(color('#ffeeddcc'), color('#553311ff'))
```
