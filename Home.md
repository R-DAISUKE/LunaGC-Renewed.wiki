# About

## にほんご

英語の文章についてはGoogle翻訳を使用しています。予めご了承ください。

私が修正した内容については自由に他のバージョンのLunaGCに移植してもらって大丈夫です。



### Issueを設けていない理由について

起動できない,ログインに失敗するといった初歩的な部分のサポート作業をしたくないからです。

## English

Please note that Google Translate is used for the English text.

Feel free to port the changes I made to other versions of LunaGC.

### Regarding the reason for not setting up Issues

It is because I do not want to handle support tasks for basic issues, such as the system failing to start or login failures.

## Bug

### にほんご

#### ユーザ側で応急処置できるバグ

- Columbinaをチームに加入させると攻撃,スキルなどができなくなる
  - リソースの`BinOutput/Ability/Temp/AvatarAbilities/ConfigAbility_Avatar_ColumbinaRP01.json`を削除する
    - 特殊な条件下で使用されるスキル定義ですが、GCの仕様でこれが通常のColumbinaのスキル定義に上書きされてしまいます。
- ナド・クライ地域のフィールドエネミーが倍になっている
  - `data/CustomSpawns.json`の内容を空にする
    - 一部箇所の地脈の花から出現したエネミーについてはLuaリソースの修正が必要になります。

### English

#### Bugs that can be addressed by the user with a temporary workaround

- Adding Columbina to your team prevents you from performing attacks, using skills, and the like.
  - Delete the resource file `BinOutput/Ability/Temp/AvatarAbilities/ConfigAbility_Avatar_ColumbinaRP01.json`.
    - This is a skill definition intended for use under special conditions; however, due to GC specifications, it gets overwritten by Columbina's standard skill definition.
- The number of field enemies in the Nad-Kurai region has doubled.
  - Clear the contents of `data/CustomSpawns.json`.
    - Modifications to Lua resources are required for enemies that appear from Ley Line Blossoms in certain locations.