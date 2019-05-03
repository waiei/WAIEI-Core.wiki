# YA_FILE
ファイル入出力関連の関数です。

`Open`または`Profile`を行うまで`Read, File, Close, Parameter`は使用できません。

## YA_FILE:Open(_string_ p1)
**p1 : ファイルパス**

**return : _(FILE)_**

指定したパスのファイルを開き、`Read, File, Close, Parameter`を利用できるようにします。

`File, Parameter`の利用後は必ず`Close`を使用して閉じてください。

`Read`を使用した場合は自動的に`Close`が呼び出されます。

ファイルが取得できなかった場合はnilが返却されます。

    local file = YA_FILE:Open('Sample.txt')    // StepManiaフォルダ直下のSample.txtを読み取る準備
    if file then
        _SYS(file:Parameter('TEST'))    // ファイル内の#TEST:＜この部分を取得＞;
        file:Close()    // 最後は閉じること
    end
　

    local file = YA_FILE:Open('Sample.txt')    // StepManiaフォルダ直下のSample.txtを読み取る準備
    if file then
        _SYS(file:Read())    // ファイルの中身をすべて取得して閉じる（Closeは不要）
    end

***

## YA_FILE:Profile(_string_ p1, _PlayerNumber_ p2)
**p1 : ファイルパス**

**p2(optional) : プレイヤー定数**

**return : _(FILE)_**

p2で指定したプレイヤーのセーブデータからファイルを読み取ります。

`StepMania/Save/LocalProfiles/＜プレイヤーのProfile＞/`の中にあるファイルが読み取られます。

ファイルが取得できなかった場合、またはp2を指定しなかった場合、マシンPROFILE（`StepMania/Save/MachineProfile/`）が読み取られます。

それでも取得できなかった場合はnilが返却されます。

    local file = YA_FILE:Profile('SpeedMods.txt', PLAYER_1)    // プレイヤー1のSpeedMods.txtがあれば取得
    if file then
        _SYS(file:Read())    // ファイルの中身をすべて取得して閉じる
    end

***

## (FILE):Read()
**return : _string_**

ファイルの中身をすべて取得し、ファイルを閉じます。

ファイルの内容をすべて変数に渡したり、画面に表示させたいときに使います。

    local file = YA_FILE:Open('Sample.txt')
    if file then
        local data = file:Read()
        if #data >= 100 then
            // 100バイト以上
        end
    end