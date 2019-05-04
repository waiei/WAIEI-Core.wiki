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

    local file = YA_FILE:Open('Sample.txt')    -- StepManiaフォルダ直下のSample.txtを読み取る準備
    if file then
        _SYS(file:Parameter('TEST'))           -- ファイル内の#TEST:＜この部分を取得＞;
        file:Close()                           -- 最後は閉じること
    end
　

    local file = YA_FILE:Open('Sample.txt')    -- StepManiaフォルダ直下のSample.txtを読み取る準備
    if file then
        _SYS(file:Read())                      -- ファイルの中身をすべて取得して閉じる（Closeは不要）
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

    local file = YA_FILE:Profile('SpeedMods.txt', PLAYER_1)    -- プレイヤー1のSpeedMods.txtがあれば取得
    if file then
        _SYS(file:Read())                                      -- ファイルの中身をすべて取得して閉じる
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
            -- 100バイト以上
        end
    end

***

## (FILE):Parameter(_string_ p1)
**p1 : 取得したいパラメータ名**

**return : _string_**

ファイル内の`#＜p1の値＞:内容;`行を取得し、内容を取得します。p1に指定する文字は大文字小文字を区別しません。

Group.iniやcrs書式を取得することができます。

ただし、Group.iniは専用の関数があるためそちらを使用することを推奨します。

同じパラメータが複数行に書かれている場合、最初の1行が取得されます。

    local file = YA_FILE:Open('Courses/Sample/Example.crs')
    if file then
        _SYS(file:Parameter('COURSE'))    -- コース名を取得
        file:Close()
    end

***

## (FILE):File()
**return : _RageFile_**

OpenしたファイルをStepMania側で用意されている関数で使用できるようにするためのRageFileハンドルを返却します。

ただし、Openで開いたファイルは読み取りモードで開いているため、ファイルの保存はできません。

    local file = YA_FILE:Open('Courses/Sample/Example.crs')
    if file then
        local rageFile = file:File()
        _SYS(rageFile:GetLine())    -- 1行取得
        rageFile:Close()    -- file:Close()は不要
    end

***

## (FILE):Close()

Openしたファイルを閉じます。

CloseをしないとStepManiaを終了するまでメモリ上に残り続けるので注意してください。