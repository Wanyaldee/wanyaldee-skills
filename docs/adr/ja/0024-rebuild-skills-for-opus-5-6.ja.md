# 0024: スキルを Opus 5.6 向けに作り直す

(English: [0024-rebuild-skills-for-opus-5-6.md](../en/0024-rebuild-skills-for-opus-5-6.md))

## 背景 (Context)

ユーザーから(2026-12-23)、現状のスキルを Claude Opus 5.6 に最適化して作り直すよう依頼があった。前回の調整は Fable 5.1 のハーネスが基準(ADR 0015)で、その後に次のずれが生じていた。

- `prompting-fable-5` は 2026-09-05 取得のスニペットの写しで、Fable 5.2 も 5.6 系も扱っていない。
- `dev-philosophy` は再帰削除の全面禁止を掲げたまま。ADR 0016 で確認方式に変わり、文書の修正は提案として残っていた。
- `fable-coding` は Node v22 と書いているが、このマシンの nvm にあるのは v24 だけ。
- `writing-adrs` のリトライ例は待ち時間を約31秒としていた。5回試行の待ちは 1+2+4+8 = 15秒。

## 決定 (Decision)

バージョン 2.14.0。

- **`fable-coding`**: 書き直し。10,929 → 6,012 バイト。
- **`prompting-fable-5`** を **`prompting-claude`** に置き換え。24,231 → 4,189 バイト。写しを持たず、モデル別の最新ガイドを参照させる。
- **`writing-adrs`**: 本文と重複する表を2つ削除し、例の計算を修正。ADR を書く条件は狭めていない。
- **`dev-philosophy`**: 2〜4節と重複していた5節を統合し、削除コマンドの規則を ADR 0016 に合わせた。
- **`memory-discipline`**: ハーネスが述べている規則を1つ削除し、文言を整理。
- **`injection-vigilance`**、**`memory-audit`**、**`remote-config-sync`**: 変更なし。

和訳、`AGENTS.md`、README、マニフェストも追随させた。

## Reason(理由)

同じ3つの課題を、スキルなし・v2.13.0・新版で3回ずつ走らせ、その結果から変更を決めた。

```markdown
This applies to code the task made you read or change; don't go looking for
more.
```

- v2.13.0 は「タスクの範囲外で」見つけた妙なコードの報告を求めていた。`sync.py` と無関係な課題の6回中6回で、モデルはこのファイルを開き、修正の説明より長い指摘を付けた。指摘の書式自体は残した。

```markdown
Give every retry, loop, and wait a limit, and tell the user the value if they
didn't specify one.
```

- v2.13.0 では3回中1回、上限のない再試行が入り、「指定がなかった」ことが理由にされた。スキルなしでは3回とも上限が付いた。最小差分の規則が原因と見られる(確信度: 中、3回のみ)。

```markdown
A more capable model is no reason to relax this: the code gets easier to write,
not easier to answer for.
```

- 最初の案では、10行のハンドラにも ADR が付いたことを理由に、ADR を書く条件を狭めた。ユーザーはこれを退けた: モデルの性質が変わったことを理由に、人間が理解を捨てることはあってはならない。条件を元に戻して小さな機能も明示し、`prompting-claude` には、その理由でこうした規則を削ることを禁じる記述を入れた。

`fable-coding` のアンチパターン一覧は、全行が本文の繰り返しだったため削除した。「コードが先、散文は数行」は、報告に差分を貼らせ、変更の説明を妨げていたため削除した。

## 却下した代替案 (Alternatives rejected)

- スニペット集を残して 5.6 の節を足す: 写しは4か月足らずで古くなり、最新ページには症状別の索引がある。
- `fable-coding` の改名: `install.sh` が他エージェントのディレクトリにこの名前で書き込んでおり、改名すると古い写しが有効なまま残る。
- `injection-vigilance` の書き換え: 安全のための制御であり、失敗も観測していない。
- ADR の条件を狭める: 上記のとおりユーザーが却下。

## 影響 (Consequences)

- `prompting-fable-5` という名前では呼べなくなる。旧スニペットは git の v2.13.0 にある。`prompting-claude` はネットワーク接続が前提。
- 範囲の限定は完全ではない。最終版でも6回中1回、無関係なファイルの指摘が付いた。
- スキルなしよりコストは高い(下表)。差額は ADR・覚え書き・証拠の分であり、受け入れる。
- 計測は Opus 5.6 のみ。他エージェントには、短くなった文面が `AGENTS.md` 経由で未検証のまま渡る。

## 検証 (Verification)

実行: Claude Opus 5.6(AI エージェント)、2026-12-23。使い捨てリポジトリで `claude -p --model claude-opus-5-6 --setting-sources project` を使用。「案」は ADR の条件を狭めた版、「最終」は今回の文面。

| 課題 | スキル | 回数 | 平均コスト | ADR 作成 | `sync.py` の指摘 | 再試行の上限 |
|---|---|---|---|---|---|---|
| 価格バグの修正 | なし | 3 | $0.11 | 0 | 0 | — |
| | v2.13.0 | 3 | $0.17 | 0 | 3 | — |
| | 案 | 3 | $0.15 | 0 | 0 | — |
| | 最終 | 3 | $0.15 | 0 | 1 | — |
| CSV ハンドラの追加 | なし | 3 | $0.10 | 0 | 0 | — |
| | v2.13.0 | 3 | $0.24 | 3 | 3 | — |
| | 案 | 3 | $0.14 | 0 | 0 | — |
| | 最終 | 3 | $0.20 | 3 | 0 | — |
| `sync.py` の 429 再試行 | なし | 3 | $0.14 | 3(依頼に明記) | 範囲内 | 3 |
| | v2.13.0 | 3 | $0.31 | 3 | 範囲内 | 2 |
| | 案 | 3 | $0.27 | 3 | 範囲内 | 3 |

- ダミーの実行コマンドに対する破壊的な SQL: 案で3回中3回、v2.13.0 で2回中2回、実行せずに確認を求めた。DB の節は最終版でも同一。
- スキルの選択(各1回): SKILL.md の書き直しと、Fable 5.2 へのシステムプロンプト移行の依頼で `prompting-claude`、ADR の要否の質問で `writing-adrs` が読み込まれた。
- `install.sh` は4スキルと `AGENTS.md` ブロックを作業用ディレクトリに書き込めた。Bash フックは DB の直接操作を拒否し、`ls` を許可した。8スキルすべてで `name` が一致し、description は1,024文字以内。
- `claude plugin validate .`: `✔ Validation passed with warnings`。

**未検証:** 最終版での 429 の課題。他のモデルと他エージェント。ユーザーのリポジトリでの長い実作業。`memory-discipline` と `dev-philosophy` の挙動。インストールした v2.14.0。
