# Sources of the requirements

The words of the maintainer from which each [requirement](../requirements.md) was taken, in the original Japanese, from December 2026. If the two differ, these words count.

The maintainer has called a Japanese summary of the requirements broadly right. The English wording is not reviewed word by word.

## Requirements

| No. | Words of the maintainer |
|---|---|
| 1 | 「sandbox 関連の操作で繰り返し失敗し、無駄なトークンを使い込む」 |
| | 「消える問題は良いが、減る とした問題が気になる。十分に減らない懸念がある」 |
| 2 | 「それではホスト環境から切り離されて、ホストの調査・変更ができなくなるからです」 |
| | 「sudo を使えなくてもホストの調査や変更はできる。sudo が必要なところは、いまのsandboxだって私に依頼している。それが劣化するのか？しないなら問題ですらない」 |
| 3 | 「ホストも操作でき、かつ、Claude Code のミスを誘発する状況を消し去る方法を追求する」 |
| | 「コマンドラインの引数の順番が違うだけで sandbox excluded command になるかどうかの判断が行われて、Claude Code が手探りでどちらのモードか毎回調査するといったことを撲滅します」 |
| 4 | 「uid を作った場合、そのコマンドがファイルを作成すると、cage から消せないファイルになったりしませんか」 |
| 5 | 「独自の shell なのでエラーメッセージも親切であり」 |
| 6 | 「「文字列パターン」による sandbox excluded command ルール記載方法にも問題があると思っているので、この仕組みは破棄して、独自の sandbox excluded command のメカニズムを確立し、安全なコマンドだけをホストで実行できるようにします」 |
| | 「cage 外から cage 内には環境変数を持ち込んでもよいが、cage 内から cage 外へは持ち出すときに税関がいるというのは承知できます。そもそも、プロセスツリーで、親プロセスに環境変数を伝搬させたらダメでしょう」 |
| 7 | 「例えば、bash の改造をして、exec() 直前に実行する内容のパターンを抽出し、安全判定することで AST レベルでチェックするなども検討範囲に入ります」 |
| | 「明記は文字列マッチではなく、argv や regex を使ったある程度の精度と汎用性が求められる。最初から bash の AST を利用する話をしただろ？」 |
| | 「そうしないとパイプやサブシェル表記、＄(...) などで判定誤りが増えて使い物にならない」 |
| 8 | 「サービス経由の抜け道は、cage外に出すことを明記する仕組みになっていれば、その範囲で受け入れるのが妥当」 |
| | 「本来は「ローカルマシンの同じユーザーにみえるかもしれないが、制限されたユーザーからのアクセス」と見えるべきだと思います」 |
| | 「そういう区別されたユーザーを定義する方法はないのか？ もしできないのなら、ネットワークの名前空間を隔離するしかないと思います」 |
| | 「uid やラベルの必要性は、システムで稼働しているサービスに作業を移譲して cage を抜けることをどうやって考えるかだった」 |
| 9 | 「gh は cage 外コマンドにすべきだろ。故に credential は cage 外にあるのだから関係ないのでは」 |
| 10 | 「sudo は Claude Code から許したらダメだろ。それを許すと、cage の意味ないとは考えなかった？」 |
| 11 | 「Claude Code 本体はホストで実行します」 |
| | 「Claude Code からの credential 読み取りは、settings.json で拒否できるようになっているはず。この部分は無効にはしない」 |
| | 「credential 部分を filesystem アクセス範囲外にできるのではないのか？ 許可した中に穴をあけることにはならないのでは？ もう少し検討してほしい」 |
| 12 | 「標準の sandbox の仕組みを OFF にし、自分で sandbox の仕組みを組み込み」 |
| 13 | 「llsh は sandbox shell 機能を持つどのエージェントからも利用可能であるべき」「Claudeを第一ユーザーとしつつ、特化の書き方はバグです」 |
| | 「Claude からの使い方は十分かかれていない（ユースケース不在）」 |
| 14 | 「llsh を使うのに MCP が必須というのは許可していないし、設計が怪しい」「新たな attack surface を生み出したように見える」 |
| 15 | 「docker や VM といった仮想環境を使うことは解になりえません」 |
| 16 | 「Ubuntu 24.04 と 26.04 が最初のターゲットとする」「Debian12 は当面 target ではなくてよい」 |
| | 「WSL2 上の Claude Code に移動して、再度調査してもらいたい」 |
| 17 | 「新しいレポジトリで汎用コマンドとして考えてほしい。terminal configs に逆依存させない」 |
| 18 | 「もっとシンプルに同じ要件を満たせないか、もっと深く検討してください」「変に複雑にしたくない」 |
| 19 | 「設定項目が多すぎる。特に sandbox の excluded command に相当するリストが深刻な設計バグを暗示している」 |
| | 「git の仕様が少し変わったら、設定項目を追加するようでは保守性の悪さが懸念される。ssh も同様。ssh ごときに設定や特別扱いが必要なのは、基本設計が根本的に間違っている可能性がある」 |
| | 「もちろん、lsh の設定ファイルにするのがスマート」 |
| 20 | 「言語は、実行時の高速性と小ささを考える。Cで十分かもしれない」 |
| 21 | 「検証で見つかった欠陥は、重さに関係なく、直すことを考えること」「深刻なものが1件でもあれば、新設計は破綻している」 |
| 22 | 「沢山検出している問題を、原理的に発生し得ない設計にしないと、パッチを当て続けてソフトウェアが複雑化し、さらに壊れやすくなるのでは」 |
| | 「問題を解決せず、問題の形を変えただけなのか？」 |
| 23 | 「これまで検討してきた仕様を元に」「フルスクラッチで開発する必要がある。README.md やデザイン、仕様、解決する課題など、必要なドキュメントの検討と整備も必要です」「基本は英語で行ってください」 |
| 24 | 「マイルストーンでフェーズリリースすることは認めない。ファーストリリースが完成リリース」 |
| 25 | 「価値のない歴史情報は全てバグだ。レポジトリに含まれていない prototype などについて書くことも厳禁」 |
| | 「あなたの判断は単なる判断であり、accept でも reject でもない」 |

## Not the task of llsh

| Point | Words of the maintainer |
|---|---|
| services that execute anything for anybody | 「入口をオープンにしておいて、かつ何でも実行できるという状況は、この llsh が解決する問題ではないのでは？」「それらのサービスは、適切に入口に制限をかけているものとします」 |
| two agents in one working tree | 「もしそれが必要なら強制する仕組みが必要。llsh とは無関係なので、terminal-configs の agent-coord に作り込みが必要では」 |

## About the means

| Point | Words of the maintainer |
|---|---|
| installation | 「インストール時には、root 権限が必要でよい。もしくは uv install でも良いが、変に複雑にしたくない」 |
| namespaces, bubblewrap, socat | 「活用できる部分があるなら、landlock と組み合わせて活用して良い（.so で組み込むなども含む）」 |
| privileges | 「「特権の部品なし」は私の指示ではない」 |
| the form of the broker | 「この形（broker の下には bash はない。broker は sidecar 的なプロセスで cage 外で動く）だったはず」 |
| the network | 「ネットワークのドメイン制御は、socat も併用すればよいのでは？」「そのうえで、第一段階では受け入れても良い」 |
| comparison | 「llsh が完成したら、WSL2 でトークン数を比べるのは良い案ですね」 |
| Docker | 「docker は、rootless で使えればよい。rootful docker は閉じてよい。privileged も閉じてよい」 |
| programs with a sandbox of their own | 「docker / codex / agy は、それぞれで独自の制限をかけ、二重で書けなくても良い」 |
