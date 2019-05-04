# YA_GROUP

Group.iniの書式そのものについては別途まとめてありますのでそちらをご覧ください。

[waiei / Group.iniコマンドリスト](https://sm.waiei.net/other/group.html)

基本的に`Open, Value`はリザルト画面のような読み込みに時間のかかってもいい画面で使用する想定です。

選曲画面のように速度が求められる画面では`Scan`関連の関数を使用してください。

## YA_GROUP:Open(_string_ p1)
**p1 : グループ名**

**return : _[(FILE)](File)_**

指定したグループのGroup.ini開き、`Read, File, Close, Parameter`を利用できるようにします。

`Read, File, Close, Parameter`は[YA_FILE](File)と同じ方法で使用できます。

`File, Parameter`の利用後は必ず`Close`を使用して閉じてください。

ファイルが取得できなかった場合はnilが返却されます。

この関数は、呼び出されるたびにファイルへアクセスするため処理に時間がかかります。

METERTYPE、MENUCOLOR等、リアルタイムかつできるだけ高速に呼び出したい場合は後述の`YA_GROUP:Scan()`関連をご利用ください。

    local group = YA_GROUP:Open('FIXED Project')    -- 「FIXED Project」のGroup.iniを読み取る準備
    if group then
        _SYS(group:Parameter('url'))                -- #URLを取得
        group:Close()                               -- 最後は閉じること
    end

***

## YA_GROUP:Value(_string_ p1, _string_ p2)
**p1 : (FILE):Parameterで取得した内容**

**p2 : 検索文字**

**return : _string_**

MENUCOLOR等、複数値を記述できる書式のパラメータから指定したテキストの情報を読み取ります。

p1に渡すテキストは`#パラメータ:値A|楽曲フォルダ1|楽曲フォルダ2...:値B|楽曲フォルダ1|楽曲フォルダ2...;`形式を`(FILE):Parameter()`で取得した値となります。
検索文字の情報がない場合、最初の値が返却されます。

    local group = YA_GROUP:Open('FIXED Project')         -- 「FIXED Project」のGroup.iniを読み取る準備
    if group then
        local names = group:Parameter('OriginalName')    -- ORIGINALNAMEを取得
        _SYS(YA_GROUP:Value(names, 'white_spring'))      -- white_springのORIGINALNAMEを取得
        group:Close()                                    -- 最後は閉じること
    end

***

## YA_GROUP:FolderName(_Song_ p1)
**p1 : 楽曲**

**return : _string_**

Song型から楽曲のフォルダ名を返却します。

Group.iniで楽曲単位で情報を記載する場合は基本的にフォルダ名が使用されるため、この関数でSong型からフォルダ名を取得します。

    local group = YA_GROUP:Open('FIXED Project')         -- 「FIXED Project」のGroup.iniを読み取る準備
    if group then
        local colors = group:Parameter('MenuColor')                       -- MENUCOLORを取得
        local folder = YA_GROUP:FolderName(GAMESTATE:GeuCurrentSong())    -- 現在の楽曲を取得
        _SYS(YA_GROUP:Value(colors, folder))                              -- 楽曲のMENUCOLORを取得
        group:Close()                                                     -- 最後は閉じること
    end

***

## YA_GROUP:Scan()

すべての楽曲をチェックし、Group.iniの情報をメモリ上に読み込みます。

選曲画面をできるだけ高速に処理するために、全楽曲の`NAME, ORIGINALNAME, MENUCOLOR, METERTYPE`を取得します。

この処理を行うことで後述の`GroupName, OriginalName, MenuColor, MeterType`が高速に呼び出せます。

この処理は非常に時間がかかるため、選曲画面に入る前に一度だけ実行するようにしてください。

ActorではないのでDef.ActorFrame内での呼び出しはできません。

メモリ上に読み込むという特性上、Ctrl+F2でスクリプトの再読み込みが行われるとクリアされてしまうのでご注意ください。

### BGAnimations/ScreenSelectMusic ○○○
    YA_GROUP:Scan()
    return Def.ActorFrame{(省略)}

***

## YA_GROUP:GroupName(_string_ p1)
**p1 : グループ名**

**return : _string_**

指定したグループ名のGroup.iniに記載されている#NAMEの内容を返却します。

#NAMEが定義されていない場合はグループ名がそのまま返却されます。

事前に`YA_GROUP:Scan()`が行われていない場合は、この関数呼び出し時に`YA_GROUP:Scan()`が実行されます。

    local song = GAMESTATE:GetCurrentSong()    -- 現在の楽曲を取得
    if song then
        local group = song:GetGroupName()      -- グループ名（フォルダ名）を取得
        _SYS(YA_GROUP:GroupName(group))        -- Groupo.iniに#NAMEが定義されていればそれを取得
    end

***

## YA_GROUP:OriginalName(_Song_ p1)
**p1 : 楽曲**

**return : _string_**

指定した楽曲の#ORIGINALNAMEを返却します。

#ORIGINALNAMEが定義されていない場合は楽曲のグループフォルダ名が返却されます。

これは、グループフォルダ名を変更しても#ORIGINALNAMEで指定したフォルダとして扱うためのパラメータであり、[YA_SHARE](Share)等グループ名が変更されると挙動に影響が出る場合の回避策として使用します。

事前に`YA_GROUP:Scan()`が行われていない場合は、この関数呼び出し時に`YA_GROUP:Scan()`が実行されます。

    local song = GAMESTATE:GetCurrentSong()    -- 現在の楽曲を取得
    if song then
        _SYS(
            song:GetGroupName()..'(グループフォルダ名)\n'
            ..YA_GROUP:OriginalName(song)..'(パッケージ制作者が想定しているグループフォルダ名)\n'
            ..YA_GROUP:GroupName(song)..'(画面上に表示させたいグループ名)'
        )
    end

***

## YA_GROUP:MenuColor(_Song_ p1)
**p1 : 楽曲**

**return : _Color_**

指定した楽曲の#MENUCOLORを返却します。

#MENUCOLORが定義されていない場合は`Color('White')`が返却されます。

事前に`YA_GROUP:Scan()`が行われていない場合は、この関数呼び出し時に`YA_GROUP:Scan()`が実行されます。

### MusicWheelItem Song NormalPart
    local song = params.Song    -- 現在の楽曲を取得
    if song then
        self:diffusealpha(YA_GROUP:MenuColor(song))    -- 楽曲カラーを取得
        self:settext(song:GetDisplayFullTitle())
    end

***

## YA_GROUP:MeterType(_Song_ p1)
**p1 : 楽曲**

**return : _string_**

指定した楽曲の#METERTYPEを返却します。

#METERTYPEが定義されていない場合は`DDR`が返却されます。

事前に`YA_GROUP:Scan()`が行われていない場合は、この関数呼び出し時に`YA_GROUP:Scan()`が実行されます。

    local song = GAMESTATE:GetCurrentSong()    -- 現在の楽曲を取得
    if song then
        if YA_GROUP:MeterType(song) == 'DDR' then
            -- 10段階難易度
        elseif YA_GROUP:MeterType(song) == 'DDR X' then
            -- 20段階難易度
        else
            -- その他の難易度（ITG等）
        end
    end

***

## YA_GROUP:SortSongs(_string_ p1)
**p1 : ソート名**

**return : _string_**

Group.iniの`#SortList_Front, #SortList_Rear`に記載された順序に沿って楽曲が並ぶようにソート定義ファイルを作成します。

定義したデータは`Themes/テーマ名/Other/SongManager ソート名.txt`に保存され、`SONGMAN:SetPreferredSongs()`で指定後に選曲画面で「ユーザーソート」（Preferred）を選択すると定義通りの順序に並んで表示されます。

※すべての楽曲フォルダ名が記載されるので、テーマ配信時に消し忘れの無いようご注意ください。

### BGAnimations/ScreenSelectMusic ○○○
    YA_GROUP:SortSongs('Sample')           -- 定義ファイルを作成
    SONGMAN:SetPreferredSongs('Sample')    -- カスタムソートを指定
    return Def.ActorFrame{(省略)}