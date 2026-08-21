日本語/English

・日本語

やり方/直せるエラー/原理

================================================
=====================やり方=====================
================================================

https://github.com/unajyuumoto-python-Js-html-css/buildings-
やり方は単純。上のリンクからZIPなどをダウンロードして展開。exeファイルを実行。
拒否されたら、windowsなら詳細情報→右下の実行で行けるはず。

用意するものは、
MODファイル/map/definition.csv
               provinces.bmp
               bildiings.txt

           history/states/[ID]-[ステート名].txt（必要なだけすべて。）
エラーに出ているIDのステートファイルだけでOK。

チェック開始を押して、あとは数秒待つだけ。10万個くらいあっても1分もかからずに終わるはず。
PCのスペックによる。

================================================
==================直せるエラー===================
================================================

map building(民需工場) location is not within specified state.
Supposed to be '22 - STATE_22'
but was '1084 - Nord Languedoc'
for province 6770.

みたいなエラーに対応可能。

================================================
======================原理=======================
================================================
□□
■■
上みたいなプロヴィンス配置があるとする。左上をプロヴィンス1、右上を2、左下を3、右下を4とする。
白いプロヴィンスはステート1、黒いプロヴィンスはステート2とする。

MOD開発時、ステート境界の変更、もしくは既存ステートの細分化などによって、ステートの境界線が変わる。
hoi4はプロヴィンス建物（実験施設、要塞など）について、map/buildings.txtで、次のように定義している。
State ID（整数）; 建物ID（文字列）; X座標; Y座標; Z座標; 回転; 隣接する海域プロヴィンス（整数）
つまり、一つのプロヴィンス建物に対して、プロヴィンスIDではなく、ステートIDと座標を指定している。よくもこんな複雑な処理にしてくれたな。
ちなみに、Y座標は南北方向ではない。南北はZ座標で、東西がX座標。あとZ座標の+方向も一般的なものとは逆だったり（普通なのかな？）と不思議。

このプログラムだと問題が起きる。
□■
■■
たとえば、上のようにプロヴィンス2をステート1から2へと移すとする。
プロヴィンス2には陸上要塞が立っていたとする。

buildings.txtの定義例はこう。
1;bunker;1;1.2;25;0.2;0

仮に、history/statesをいじったとする。
provinces = {
 3 4
}
から、
provinces = {
 3 4 2
}
へと変えた。そういう風に変えても、
1;bunker;1;1.2;25;0.2;0　ではステートが1のまま。

「普通に変えればいいじゃん。」
違うんだよ。今は、「1;bunker;1;1.2;25;0.2;0」で定義された陸上要塞が、プロヴィンス2の物であるという前提で話が進んでる。
もし、ステート1のプロヴィンス数が2個ではなく10個もあって、建物数も1個ではなく10個あったら？
同じようなエラーが大量に出ていたら？
「1;bunker;1;1.2;25;0.2;0」には、プロヴィンスIDすら定義されていない。つまり、座標からいちいち逆算してそれがプロヴィンス2の物なのか検証しなければならない。
同じステート内に建物が10個もあったら？早ければ1回目で見つけられるけど、運が悪かったら10回もかかる。相当な時間ロス。エラーが100個くらい出てたら日が暮れるどころか、
季節が変わる。（大袈裟）

そこで、面倒くさい座標返還からあぶりだしまでを全てやってもらおうってわけ。

肝心のプログラムの仕組みとしては、
buildings.txtをすべて探し、全ての項目
（例：1;bunker;1;1.2;25;0.2;0）　から座標を抽出。
抽出した座標を今度はprovinces.bmpに照合。
provinces.bmpの指定した座標のRGB値を入手し、
definition.csvでRGB値を検索。
definition.csv内はこんな感じになってる。
13413;171;238;52;land;true;urban;1
（プロヴィンスID;R;G;B;その他の設定...）
そこからプロヴィンスIDを入手。stateをファイルを検索し、
stateファイル内にそのプロヴィンスIDが無かった場合、無視して次のファイル。すべてなかったら無視。
もしあったら、そのstateファイルのIDと、buildings.txt内のステートIDを確認。もし同じステートIDならセーフ。
違ったら最後にログに出す。

80個くらい編集箇所があったら手作業で直すのが面倒くさいので、編集ファイルをダウンロードできる。
ダウンロードしたファイルを、もとのbuildings.txtで置き換えれば全てOK。バグ修正完了。






・English

How to use / Errors it can fix / How it works

================================================
=====================How to use=====================

https://github.com/unajyuumoto-python-Js-html-css/buildings-

The procedure is simple. Download the ZIP file or whatever from the link above and extract it. Then run the .exe file.
If Windows blocks it, you should be able to run it by clicking More info → Run anyway in the bottom-right.

What you need is:

MOD file/map/definition.csv
               provinces.bmp
               bildiings.txt


           history/states/[ID]-[State Name].txt (all of them you need.)

You only need the state files corresponding to the IDs shown in the errors.

Click Start Check, then just wait a few seconds. Even if there are around 100,000 entries, it should finish in less than a minute.
This depends on your PC's specifications.

================================================
==================Errors it can fix===================

It can handle errors such as:

map building (civilian factory) location is not within specified state.
Supposed to be '22 - STATE_22'
but was '1084 - Nord Languedoc'
for province 6770.
================================================
======================How it works=======================

Suppose you have a province arrangement like this:

□□
■■

Let's call the top-left province Province 1, the top-right 2, the bottom-left 3, and the bottom-right 4.
The white provinces belong to State 1, while the black provinces belong to State 2.

During mod development, state borders can change due to things such as modifying state borders or subdividing existing states.

For province buildings in HOI4 (such as experimental facilities, forts, etc.), map/buildings.txt defines them as follows:

State ID (integer); Building ID (string); X position; Y position; Z position; Rotation; Adjacent sea province (integer)

In other words, for each province building, it specifies the State ID and coordinates, rather than the Province ID.

Why did they have to make the system this complicated?

By the way, the Y coordinate is not the north-south direction. North-south is the Z coordinate, while east-west is X. Also, the positive direction of the Z coordinate is apparently the opposite of what you would normally expect. (Is that normal?) It's rather strange.

This is where problems can occur with this program.

□■
■■

For example, suppose we move Province 2 from State 1 to State 2, as shown above.

Let's say Province 2 has a land fort on it.

An example definition in buildings.txt would be:

1;bunker;1;1.2;25;0.2;0

Now suppose we edit history/states.

We change:

provinces = {
 3 4
}

to:

provinces = {
 3 4 2
}

Even after making this change, however,

1;bunker;1;1.2;25;0.2;0

still has the State ID set to 1.

"Can't you just change it normally?"

No, that's not the problem.

Right now, we're assuming that the land fort defined by

1;bunker;1;1.2;25;0.2;0

belongs to Province 2.

But what if State 1 had not two provinces, but ten, and there were not just one building, but ten buildings?

What if you had a huge number of errors like this?

The definition

1;bunker;1;1.2;25;0.2;0

doesn't even contain the Province ID.

That means we have to reverse-engineer the province from the coordinates every single time and check whether the building actually belongs to Province 2.

And what if there are ten buildings in the same state?

If you're lucky, you'll find the correct one on the first try. If you're unlucky, it could take ten attempts.

That's a considerable waste of time.

If you have around 100 errors, you'll not only lose the whole day—

you'll be waiting for the seasons to change.

(Okay, that's an exaggeration.)

So, why not have the program do all the annoying coordinate conversion and identification for us?

The basic mechanism of the program is as follows:

First, it searches through all of buildings.txt and extracts the coordinates from every entry, such as:

1;bunker;1;1.2;25;0.2;0

Next, it compares the extracted coordinates against provinces.bmp.

It obtains the RGB value at the specified coordinates in provinces.bmp, and then searches for that RGB value in definition.csv.

definition.csv looks something like this:

13413;171;238;52;land;true;urban;1
(Province ID; R; G; B; other settings...)

From this, it obtains the Province ID.

Then it searches the state files.

If that Province ID is not present in a state file, it ignores that file and moves on to the next one.
If the Province ID is not found in any of the state files, it simply ignores it.

If it is found, the program compares the ID of that state file with the State ID specified in buildings.txt.

If the two State IDs are the same, everything is fine.

If they are different, the problem is finally output to the log.

If there are around 80 places that need to be edited, fixing them manually is a pain.

That's why the program also lets you download an edited file.

Replace the original buildings.txt with the downloaded file, and that's it.

Bug fixed!