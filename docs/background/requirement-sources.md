# Sources of the requirements

This is background: it shows from which words of the maintainer each [requirement](../requirements.md) was taken. The words are quoted in the original, Japanese; the requirement gives their meaning. If the two differ, the requirement holds.

The quotes come from the discussion of the design between 2026-12-21 and 2026-12-28.

## Requirements

| No. | Words of the maintainer | Date |
|---|---|---|
| 1 | 「sandbox 関連の操作で繰り返し失敗し、無駄なトークンを使い込む」 | 12-21 |
| | 「問題行動そのものが消滅して、スムーズな開発になる」 | 12-23 |
| | 「減る とした問題が気になる。十分に減らない懸念がある」 | 12-24 |
| 2 | 「それではホスト環境から切り離されて、ホストの調査・変更ができなくなるからです」 | 12-21 |
| 3 | 「ホストも操作でき、かつ、Claude Code のミスを誘発する状況を消し去る方法を追求する」 | 12-21 |
| | 「手探りでどちらのモードか毎回調査するといったことを撲滅します」 | 12-21 |
| 4 | derived from 3, and from the question 「cage から消せないファイルになったりしませんか」 | 12-28 |
| 5 | 「独自の shell なのでエラーメッセージも親切であり」 | 12-21 |
| 6 | 「この仕組みは破棄して、独自の sandbox excluded command のメカニズムを確立し、安全なコマンドだけをホストで実行できるようにします」 | 12-21 |
| 7 | 「exec() 直前に実行する内容のパターンを抽出し、安全判定することで AST レベルでチェックする」 | 12-21 |
| | 「ちゃんと引数解析する前提でOK」 | 12-21 |
| | 「文字列マッチではなく、argv や regex を使ったある程度の精度と汎用性が求められる」 | 12-27 |
| 8 | 「サービス経由の抜け道は、cage外に出すことを明記する仕組みになっていれば、その範囲で受け入れるのが妥当」 | 12-27 |
| | 「制限されたユーザーからのアクセス」 | 12-28 |
| 9 | 「gh は cage 外コマンドにすべきだろ」 | 12-27 |
| 10 | 「sudo は Claude Code から許したらダメだろ」 | 12-27 |
| 11 | 「Claude Code 本体はホストで実行します」 | 12-21 |
| | 「Claude Code からの credential 読み取りは、settings.json で拒否できるようになっているはず。この部分は無効にはしない」 | 12-21 |
| 12 | 「標準の sandbox の仕組みを OFF にし、自分で sandbox の仕組みを組み込み」 | 12-21 |
| 13 | 「sandbox shell 機能を持つどのエージェントからも利用可能であるべき」 | 12-27 |
| 14 | 「llsh を使うのに MCP が必須というのは許可していない」「新たな attack surface を生み出したように見える」 | 12-27 |
| 15 | 「docker や VM といった仮想環境を使うことは解になりえません」 | 12-21 |
| 16 | 「Ubuntu 24.04 と 26.04 が最初のターゲットとする」. WSL 2 is added, because the maintainer works there | 12-21 |
| 17 | 「新しいレポジトリで汎用コマンドとして考えてほしい。terminal configs に逆依存させない」 | 12-21 |
| 18 | 「もっとシンプルに同じ要件を満たせないか」 | 12-27 |
| | 「変に複雑にしたくない」 | 12-21 |
| 19 | 「設定項目が多すぎる」「git の仕様が少し変わったら、設定項目を追加するようでは保守性の悪さが懸念される。ssh も同様」 | 12-27 |
| 20 | 「実行時の高速性と小ささを考える」 | 12-21 |
| 21 | 「検証で見つかった欠陥は、重さに関係なく、直すことを考えること」「深刻なものが1件でもあれば、新設計は破綻している」 | 12-24 |
| 22 | 「原理的に発生し得ない設計にしないと、パッチを当て続けてソフトウェアが複雑化し、さらに壊れやすくなる」 | 12-25 |
| 23 | 「フルスクラッチで開発する必要がある。README.md やデザイン、仕様、解決する課題など、必要なドキュメントの検討と整備も必要です」 | 12-26 |
| | 「基本は英語で行ってください」 | 12-26 |
| 24 | 「ファーストリリースが完成リリース」 | 12-27 |
| 25 | 「価値のない歴史情報は全てバグだ」「あなたの判断は単なる判断であり、accept でも reject でもない」 | 12-27 |

## Not the task of llsh

| Point | Words of the maintainer | Date |
|---|---|---|
| services that let anybody in | 「入口をオープンにしておいて、かつ何でも実行できるという状況は、この llsh が解決する問題ではないのでは？」「それらのサービスは、適切に入口に制限をかけているものとします」 | 12-28 |
| two agents in one working tree | 「llsh とは無関係なので、terminal-configs の agent-coord に作り込みが必要」 | 12-26 |

## Allowed

| Point | Words of the maintainer | Date |
|---|---|---|
| root rights | 「インストール時には、root 権限が必要でよい」 | 12-21 |
| | 「「特権の部品なし」は私の指示ではない」 | 12-28 |
| namespaces, bubblewrap, socat | 「活用できる部分があるなら、landlock と組み合わせて活用して良い」 | 12-21 |
| | 「ネットワークの名前空間を隔離するしかない」, if a restricted user cannot be expressed | 12-28 |
| rootless Docker only | 「docker は、rootless で使えればよい。rootful docker は閉じてよい。privileged も閉じてよい」 | 12-21 |
| programs with a sandbox of their own | 「docker / codex / agy は、それぞれで独自の制限をかけ、二重で書けなくても良い」 | 12-21 |
| environment variables | 「cage 外から cage 内には環境変数を持ち込んでもよいが、cage 内から cage 外へは持ち出すときに税関がいる」 | 12-27 |
| the broker beside bash | 「broker は sidecar 的なプロセスで cage 外で動く」 | 12-27 |

## What changed

| Point | First | Now |
|---|---|---|
| `sudo` | 「閉じてよい」 (12-21) | must not be possible (12-27) |
| Docker | left to its own limits (12-21) | rootless; the rest can be closed (12-21) |
| control of the hosts that a command can reach | 「第一段階では受け入れても良い」, to do without it (12-21) | open, because there are no stages (12-27) |
| checks for git in a shim | to be considered (12-21) | no special treatment (12-27) |

## Conditions that are not requirements

Each of these has been taken for a requirement. None of them was asked for.

- no part of llsh has privileges
- llsh uses no namespaces
- the way out through a service is accepted as a limit
- llsh protects only against accidents, or: llsh protects against an attacker
- *no new failures* counts more than *closed services*
- agents with a sandbox of their own run with it switched off
- the broker is the parent of bash
- llsh is used only if a comparison shows fewer failures. The comparison itself was welcome: 「llsh が完成したら、WSL2 でトークン数を比べるのは良い案ですね」 (12-26)
