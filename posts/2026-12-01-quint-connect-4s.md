---
title: "quint-connect を Scala 3 に移植した"
date: "2026-12-01"
tags:
  - Scala
  - Quint
  - 形式手法
  - Model-Based Testing
  - JitPack
---

quint-connect は, Quint の仕様から生成したトレースを実装に流し, 各ステップの状態を比べるライブラリです.
トレースを再生する部分は Rust で書かれ, Rust のテストに組み込む前提になっています.
Scala から直接呼ぶには JNI が必要で, アクションのパラメータを Scala の型で扱うにも境界を作り直す必要があります.
そこで, 再生側を Scala 3 に移植しました.

トレースの生成は Quint の CLI に任せ, Scala 側は ITF のトレースを読んで実装に流す役に絞っています.

リポジトリは `quint-connect-4s` として公開しています.

[![usabarashi/quint-connect-4s のリポジトリカード](https://opengraph.githubassets.com/d0c2861850057b2ad504485421daac09817dc3016912ffdf82fe1472cc4a7252/usabarashi/quint-connect-4s)](https://github.com/usabarashi/quint-connect-4s)

## テストから呼ぶ

テストからは, `QuintConnect.run` に仕様とドライバのファクトリを渡します.

```scala
QuintConnect.run(
  QuintSpec.Run("examples/tictactoe/spec/tictactoe.qnt", maxSamples = Some(10)),
  () => new TicTacToeDriver
)
```

`QuintSpec.Run` は `quint run` でトレースを生成し, `QuintSpec.Test` は `quint test` を使います.
ドライバのファクトリはトレースごとに呼ばれるので, ドライバに持たせた状態が次のトレースに残りません.

## トレースを Scala の型で受ける

ドライバに渡る `Step` は, アクション名とピック, 生の ITF の状態を持ちます.
ピックは, 仕様の `nondet` で選ばれた値です.
たとえば `nondet corner = oneOf(corners)` なら, その回に選ばれた座標が `mbt::nondetPicks` に残ります.
ピックは `ItfValue` なので, 実装のメソッドにはそのまま渡せません.
`step.param[A]("coordinate")` で型付きの値を取り出し, `step.opt[A]("corner")` で記録されなかったピックを `None` として扱います.
同じアクション名でも分岐によってピックの有無が変わる場合は, `opt` で組み合わせを読みます.
記録されているのにデコードできないピックは, `None` ではなくエラーになります.

型の変換は `Decoder[A]` が担います.
プリミティブ, `List`, `Vector`, `Set`, `Map`, タプル, `Option` のデコーダが用意されていて, ケースクラスと enum は `derives Decoder` で導出できます.
導出は Scala 3 の `Mirror` を使い, フィールド名で ITF のレコードを読みます.
ネストした型に明示的な `given` があれば, 導出より優先されます.

```scala
final case class GameState(board: Map[Int, Map[Int, Square]], nextTurn: Player) derives Decoder
```

`Square` や `Player` のような enum も `derives Decoder` で読めます.
Quint の直和型は `{ "tag": "...", "value": ... }` の形で書かれるので, `Decoder` は `tag` を見て variant を選びます.
ケースクラスのフィールドが足りないときは, `Option` のデコーダだけが `None` を返し, それ以外はエラーになります.
デコードに失敗したときは, レコードのフィールドをたどったパスで場所を示します.

ピックをまとめて扱いたい場合は, アクションを ADT にして `step.dispatch` で受けることもできます.

```scala
enum OAuthAction derives Decoder:
  case Authorize(clientId: String, redirectUri: String)
  case Revoke(token: String, clientId: String)

def step(step: Step): Unit = step.dispatch[OAuthAction] match
  case OAuthAction.Authorize(clientId, redirectUri) => ...
  case OAuthAction.Revoke(token, clientId)          => ...
```

`dispatch` は `actionTaken` を variant 名として選び, ピックのレコードを variant のフィールドとしてデコードします.
`step` の分岐名と ADT の variant 名を揃えると, そのまま分岐できます.
1 つの分岐の中でピックの組が変わる場合は, `dispatch` ではなく `step.opt` で組み合わせを読みます.
ピックが 1 つの variant も, 現在の実装では `dispatch` で受けられないため, `step.param` を使います.

状態の型は値の等価性を持つ必要があり, `Array` は参照の等価性しかないため, コレクションは `Vector` などを使います.
`Driver.state` は実装の内部型ではなく, 仕様の変数に対応する型で状態を返します.

仕様には, 不変条件を書くためだけの ghost 変数が入ることがあります.
実装には対応する状態がないので, ドライバがその変数を持ち, `step` の中で更新します.

`Config` は, チェックする状態の位置と, アクションを記録している場所を指定します.
`quint run --mbt` のトレースは既定の設定で読めます.
`quint test` のトレースには `mbt::` のフィールドがないため, 仕様側でアクションを記録し, `Config(nondet = ...)` でその場所を指します.
状態の一部だけを比べたいときは, `Config(state = ...)` で状態のパスを指定します.

## ITF の読み取り

ITF は Quint がトレースを書くための JSON 形式です.
整数やタプル, 集合, マップは `#bigint`, `#tup`, `#set`, `#map` のようなタグ付きのオブジェクトで表現され, 直和型は `tag` と `value` で表されます.

ITF の値は `ItfValue` に変換して読みます.
null と浮動小数は Quint の値ではないので, 変換の時点でエラーにします.
`ItfValue` は Quint の値の種類をそのまま並べた enum で, `Bool`, `Num`, `Str`, `Tuple`, `ListV`, `SetV`, `MapV`, `Rec` を持ちます.

整数はすべて `BigInt` で読みます.
Quint の整数は上限がないので, `Int` や `Long` に収まるかをデコーダの側で確認します.

Quint は `Some(x)` を `{ "tag": "Some", "value": x }`, `None` を `{ "tag": "None", "value": {"#tup": []} }` と書きます.
`value` のない `Some` は壊れたトレースなので, 欠落として扱わずにエラーにします.
`step.opt` が `None` を返すのは, ピックが記録されていないときだけです.

`quint run` のトレースは, 状態のレコードに `board` や `nextTurn` のような仕様の変数と, `mbt::` で始まる 2 つのフィールドを持ちます.
`Step.fromState` は `mbt::` のフィールドを取り除き, 残りを状態としてデコーダに渡します.
`#meta` のような `#` で始まるフィールドは, レコードの読み取りで無視されます.

あるステップの `mbt::` のフィールドだけを取り出すと, 次のようになります.

```json
"mbt::actionTaken": "MoveO",
"mbt::nondetPicks": {
  "coordinate": { "tag": "Some", "value": { "#tup": [{ "#bigint": "3" }, { "#bigint": "1" }] } },
  "corner": { "tag": "None", "value": { "#tup": [] } },
  "pattern": { "tag": "None", "value": { "#tup": [] } }
}
```

このステップでは `MoveO` が選ばれ, `coordinate` に `(3, 1)` が入っています.
`corner` と `pattern` は `None` なので, `step.opt` で読むと `None` が返ります.

## 状態の差分を読める形で出す

状態の比較そのものは `!=` で足りますが, それだけでは「違う」としか分かりません.
ドライバを書く人は, どのフィールドがどう違うかを見て, 実装かドライバのどちらを直すかを決めます.
そこで, 失敗メッセージには状態の木と unified diff を入れています.

`Pretty` は, ケースクラス, enum, コレクションをインデントした木として出力します.
フィールドや要素ごとに 1 行を出し, `Map` はキーで並べ, `Set` は出力した文字列で並べます.
文字列は引用符とバックスラッシュ, 制御文字をエスケープするので, 別の文字列が同じ見た目になりません.
`Map` と `Set` の順序を固定するのは, 同じ状態が実行ごとに違う行順で出ると, diff が読めなくなるためです.

`Diff` は最長共通部分列を使って unified diff を作ります.
ヘッダは `--- specification` と `+++ implementation` で, 変更の前後 3 行を文脈として残します.
1 つのフィールドが変わったときの差分は, その行の `-` と `+` の組になります.
状態が極端に大きいと diff の表も大きくなるため, どちらかの行数が 1200 を超えたら両方の状態をそのまま出します.

## quint を子プロセスとして動かす

`quint` は CLI なので, JVM から子プロセスとして起動します.
`Process.run` はコマンドと作業ディレクトリ, タイムアウトを受け取り, 標準出力と標準エラーをまとめて読きます.
子プロセスの出力を待ってから読むと, パイプのバッファがあふれたときに子が止まり, 親も待ち続けます.
そのため, 出力の読み取りスレッドを先に起動し, そのあとで終了を待ちます.

子プロセスが終了しても, パイプが EOF にならないことがあります.
`quint` が起動したバックエンドの子孫プロセスが, パイプを継承したまま残るためです.
`OutputCapture` は終了後に EOF を待ち, 期限までに届かなければ途中までの出力を返さずにエラーにします.
途中までの JSON を読むと, パースエラーという形で原因が分かりにくくなるからです.

タイムアウトは既定で 10 分です.
超えたときと割り込まれたときは, 子プロセスとその子孫を強制終了します.
標準入力は起動直後に閉じます.
子が入力を待っていると, 出力も終了も進まないためです.

一時ディレクトリは, トレースの生成と再生が終わったら削除します.
削除に失敗したときは, 元の失敗があれば suppressed 例外として付け, 削除だけが失敗した場合はその失敗を報告します.

シードは Quint の `--seed` に渡します.
Quint の評価器は符号なしの 64 ビット整数を期待するので, Scala の `nextLong` が返す負の値をそのまま渡せません.
`nextLong() >>> 1` で非負にして渡し, 明示されたシードと `QUINT_SEED` の値は, 数字だけか, 64 ビットの上限を超えていないかを確認します.
失敗したときは, そのシードを `QUINT_SEED=<seed>` としてメッセージに残します.

`QuintConnect.available()` は `quint --version` を実行して, CLI があるかを確認します.

`quint test` を使うときは, `--match` に渡すテスト名を正規表現のメタ文字からエスケープし, `^` と `$` で囲みます.
Quint の `--match` は正規表現なので, テスト名の一部が別のテストに一致しないようにするためです.

## JitPack で配布する

Scala のライブラリは JitPack で配布しています.
タグを push すると, そのタグの最初の解決時に JitPack がビルドします.
JitPack はリポジトリ名をそのまま artifact 名にするので, Scala のクロスバージョンの接尾辞は付きません.
依存を書くときは `%%` ではなく `%` を使います.

```scala
resolvers += "jitpack" at "https://jitpack.io"
libraryDependencies += "com.github.usabarashi" % "quint-connect-4s" % "v0.1.0"
```

artifact は Scala 3.10.1 でビルドされます.
JitPack のビルドでは, 環境変数の `GROUP` と `VERSION` が organization と version になります.
ローカルのビルドでは, organization は `dev.usabarashi`, version は `0.1.0-SNAPSHOT` です.
この切り替えは `build.sbt` で, `JITPACK=true` のときだけ環境変数を使うようにしています.

## おわりに

移植した範囲は, トレースの読み取り, 状態の比較, ドライバの型付けです.
Rust 版と同じ仕組みを, Scala の型で扱えるようになりました.
Scala のプロジェクトでは, 既存のテストフレームワークから `QuintConnect.run` を呼び, ドライバを用意すれば MBT を足せます.

## References

- [Quint](https://quint-lang.org/)
- [quint-connect](https://github.com/quint-co/quint-connect)
- [quint-connect-4s](https://github.com/usabarashi/quint-connect-4s)
- [JitPack](https://jitpack.io/#usabarashi/quint-connect-4s)
