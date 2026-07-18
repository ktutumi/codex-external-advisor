# Codex 外部アドバイザー機構の設計

> 作成日時: 2026-07-19 03:04

## 結論

Codex で選択したモデルをエグゼキューターとして維持し、`claude -p` や `pi -p` を外部アドバイザーとして呼び出す仕組みは実現できる。

推奨構成は、外部 CLI を呼び出す **MCP アドバイザーツール**と、その利用規則を定める **Skill**をプラグインにまとめる方式である。

相談を任意ではなく必須にしたい箇所には、`PreToolUse` または `Stop` の **Hook**を追加する。

ただし、この構成は Claude API の Advisor Tool と完全には同じではない。

Claude API ではプロバイダー側が完全な会話履歴をアドバイザーへ渡し、単一の Messages API リクエスト内でサブ推論を実行する。

Codex ではローカルの MCP ツールまたは Hook が別プロセスを起動するため、同じユーザーターン内で作業を継続できても、単一のモデル API リクエストにはならない。

## 対象範囲

この設計は次のモデル構成を対象とする。

- **エグゼキューターモデル**：Codex の画面または設定で選択したモデル
- **アドバイザーハーネス**：Codex 以外の非対話 CLI（`claude -p`、`pi -p` など）
- **アドバイザーモデル**：外部 CLI 側で指定したモデル

調査時のローカル環境では、`codex-cli 0.144.1`、Claude Code `2.1.208`、Pi `0.80.8` を確認した。

Codex と外部 CLI のバージョンによって利用可能なオプションが変わるため、実装時には各 CLI の `--help` で起動引数を再確認する。

## Claude Advisor Tool の動作

Claude API の Advisor Tool では、エグゼキューターモデルが通常のツールと同じように相談のタイミングを決める。

相談が発生すると、Anthropic は別の推論経路でアドバイザーモデルを実行する。

アドバイザーにはシステムプロンプト、ツール定義、過去のターン、ツール結果、その時点までに生成された内容を含む完全な transcript が渡される。

アドバイスだけがツール結果としてエグゼキューターへ返り、エグゼキューターは同じ生成を続行する。

この処理は単一の Messages API リクエスト内で完結する。

詳細は [Claude Platform の Advisor Tool](https://platform.claude.com/docs/ja/agents-and-tools/tool-use/advisor-tool) を参照する。

## Codex での推奨アーキテクチャ

Codex では、MCP ツールを相談経路として使うと、エグゼキューターモデル自身が相談の要否を判断できる。

```text
ユーザー
  │
  ▼
Codex で選択したモデル
  │
  │ consult_external_advisor
  ▼
ローカル MCP サーバー
  │
  ├── claude -p
  └── pi -p
  │
  ▼
構造化されたアドバイス
  │
  ▼
Codex が同じユーザーターン内で作業を継続
```

Codex のローカルクライアントは、ローカルプロセスとして起動する STDIO MCP サーバーをサポートする。

MCP サーバーが公開する instructions とツールの説明は、Codex がツールを選ぶ際の判断材料になる。

設定方法は [Codex の MCP ドキュメント](https://learn.chatgpt.com/docs/extend/mcp) を参照する。

### コンポーネントの責務

**MCP サーバー**は、Codex と外部 CLI のプロトコル差を吸収する。

主な責務は次のとおりである。

- Codex から相談内容と文脈を受け取る
- 選択されたバックエンドに応じて外部 CLI を起動する
- タイムアウト、同時実行数、出力サイズ、予算を制限する
- 外部 CLI の終了コードと標準エラーを正規化する
- アドバイスを構造化した MCP tool result として返す
- 秘密情報や不要な transcript 要素を外部へ送らない

**Skill**は、Codex が相談すべき条件と、アドバイスの扱い方を定める。

Skill には少なくとも次の規則を含める。

- 要件が曖昧な場合は実装前に相談する
- アーキテクチャや公開 API の変更前に相談する
- 同じ原因による失敗が二回続いた場合は次の試行前に相談する
- 認証、課金、データ移行、セキュリティに関わる変更では相談する
- 単純な質問、機械的な置換、明白な局所修正では呼び出さない
- アドバイスを未検証の仮説として扱い、コード、テスト、一次資料で検証する
- 相談時には目的、制約、現在の計画、失敗履歴、関連する差分だけを渡す

**Hook**は、相談を機械的に強制する必要がある場合だけ使う。

MCP はエグゼキューターモデルの判断で呼び出されるが、Hook は設定されたライフサイクルイベントで必ず評価される。

## MCP ツールのインターフェース

ツール名は `consult_external_advisor` のように、用途を一意に判断できる名前にする。

入力例を次に示す。

```json
{
  "question": "この実装方針の見落としを指摘してください。",
  "phase": "before_implementation",
  "context": {
    "goal": "並行ワーカープールに安全な終了処理を追加する",
    "constraints": [
      "公開 API を変更しない",
      "既存テストを維持する"
    ],
    "current_plan": [
      "入力受付を停止する",
      "実行中の処理を待つ"
    ],
    "failed_attempts": [],
    "relevant_diff": "..."
  },
  "response_schema": "strategy_review_v1"
}
```

出力例を次に示す。

```json
{
  "recommendation": "入力チャネルを閉じる処理と実行中タスクの待機を分離してください。",
  "risks": [
    "送信側と終了側が同時にチャネルを閉じる可能性がある",
    "待機開始後も新しいタスクを受理する競合がある"
  ],
  "suggested_checks": [
    "終了処理の多重呼び出しテスト",
    "race detector を使った競合検査"
  ],
  "should_replan": true
}
```

入力に transcript 全体を含める設計は避け、**コンテキストカプセル**として必要な情報だけを渡す。

コンテキストカプセルを使うと、外部サービスへ送る情報量と秘密情報の漏えい範囲を制限できる。

MCP サーバーには、バックエンドを切り替える設定を持たせる。

```toml
[advisor]
backend = "claude"
timeout_seconds = 180
max_uses_per_turn = 2
max_output_characters = 12000

[advisor.claude]
command = "claude"
model = "opus"

[advisor.pi]
command = "pi"
model = "anthropic/claude-opus"
```

モデル名は例であり、実装時に各ハーネスが公開しているモデル名へ置き換える。

## ローカルでの試作

プラグイン化する前に、MCP サーバー単体を `~/.codex/config.toml` または信頼済みプロジェクトの `.codex/config.toml` へ登録すると、相談経路を小さく検証できる。

```toml
[mcp_servers.external_advisor]
command = "/absolute/path/to/advisor-mcp"
startup_timeout_sec = 10
tool_timeout_sec = 180
```

試作では次の順序で動作を確認する。

1. 固定文字列を返す MCP ツールを Codex から呼び出す。
2. MCP サーバーから `pi -p` または `claude -p` を読み取り専用で起動する。
3. 外部 CLI の標準出力を MCP tool result として返す。
4. JSON Schema を使って外部出力を構造化する。
5. タイムアウト、異常終了、空出力、過大出力の処理を追加する。
6. Skill に相談条件を追加し、Codex が適切な場面だけで呼ぶか評価する。

この段階では transcript の自動取得や Hook を追加しない。

MCP の相談経路が安定してから、必要な強制条件だけを Hook として加える。

## プラグインとしての配布

動作が安定した MCP サーバーと Skill は、次の構造で Codex プラグインへまとめる。

```text
codex-external-advisor/
├── .codex-plugin/
│   └── plugin.json
├── skills/
│   └── external-advisor/
│       └── SKILL.md
├── hooks/
│   └── hooks.json
├── server/
│   └── advisor-mcp
└── .mcp.json
```

`.codex-plugin/plugin.json` はプラグインを識別し、Skill、MCP サーバー、Hook の位置を宣言する。

`.mcp.json` はローカル MCP サーバーの起動方法を定義する。

`hooks/hooks.json` は強制ゲートが必要な場合だけ含める。

Codex プラグインが取り得る構造とパス規則は [Build plugins](https://learn.chatgpt.com/docs/build-plugins) を参照する。

## Hook を使った強制相談

### 最初の変更前に相談する

`PreToolUse` Hook は、`apply_patch`、シェル、MCP ツールなどのローカルツール呼び出しを捕捉できる。

フックには現在のモデル、ツール名、ツール引数、turn ID、transcript path が渡される。

最初の変更操作だけで外部アドバイザーを呼び出し、その結果を `additionalContext` として Codex へ返せる。

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "additionalContext": "アドバイザーは終了処理の多重呼び出しを検証するよう提案しています。"
  }
}
```

アドバイザーが提案中の操作を危険と判断した場合は、ツール呼び出しを一度拒否して Codex に再計画させる方法もある。

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "deny",
    "permissionDecisionReason": "変更前に排他制御の設計を見直してください。"
  }
}
```

毎回のツール呼び出しで外部モデルを起動すると待ち時間と費用が増える。

`turn_id` ごとに最初の変更だけを対象にするか、対象ツールとリスク条件を限定する。

### 終了前にレビューする

`Stop` Hook は、Codex がターンを終了しようとした時点で呼び出される。

Hook から外部アドバイザーへ transcript、最後の回答、差分、テスト結果を渡し、見落としがある場合だけ継続を要求する。

```json
{
  "decision": "block",
  "reason": "アドバイザー指摘: エラー処理の後方互換性を確認し、関連テストを追加してください。"
}
```

この `block` はターンを失敗させる操作ではない。

Codex は `reason` を新しい継続プロンプトとして受け取り、同じタスクの作業を続ける。

Hook は `stop_hook_active` を確認し、一度継続したターンでは再びアドバイザーを呼ばない。

このループガードがないと、アドバイザーが毎回追加作業を要求して終了できなくなる可能性がある。

### Hook の制約

現在の Codex Hooks で実行されるハンドラーは `type: "command"` だけである。

`prompt` と `agent` は解析されるが実行されないため、Hook スクリプト内で外部 CLI を起動する。

Hook が受け取る `transcript_path` は利用できるものの、そのファイル形式は安定した公開インターフェースではない。

Hook から Codex へ直接渡せるモデル可視出力は約 2,500 トークンに制限される。

仕様の詳細は [Codex Hooks](https://learn.chatgpt.com/docs/hooks) を参照する。

## Custom Agent を採用しない理由

Codex の Custom Agent は、Codex セッションごとにモデル、推論強度、MCP、サンドボックスなどを変更する機能である。

`model = "claude -p"` のように、任意の CLI ハーネスをモデルとして指定する機能ではない。

外部 CLI を呼ぶために Custom Agent を挟むと、次のように Codex モデルが一段増える。

```text
Codex executor
  └── Codex custom subagent
        └── claude -p または pi -p
```

この構成では待ち時間、トークン消費、要約による情報損失が増える。

外部アドバイザーを MCP ツールとして直接呼び出す方が、責務とデータの流れを単純に保てる。

Custom Agent の設定範囲は [Codex Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents) を参照する。

## Claude Advisor Tool との対応関係

| 性質 | Claude Advisor Tool | Codex の推奨構成 |
|---|---|---|
| エグゼキューターが相談を判断する | 組み込み | MCP ツールと Skill で実現 |
| 生成途中で相談して作業を続ける | 組み込み | MCP ツール境界で実現 |
| transcript 全体を自動転送する | あり | MCP では明示的に渡す |
| transcript をローカルで参照する | プロバイダー内部 | Hook の `transcript_path` で参照可能 |
| 単一のモデル API リクエストで完結する | する | しない |
| 外部 CLI ハーネスを利用する | 対象外 | 利用可能 |
| 終了前レビューを強制する | 個別実装 | `Stop` Hook で実現 |
| 呼び出し上限とキャッシュを指定する | API パラメータ | MCP サーバー側で実装 |

## 安全性と運用上の制約

外部アドバイザーには、原則としてファイル変更と任意コマンド実行を許可しない。

Pi では `--no-tools` または読み取り専用ツールの許可リストを使う。

Claude Code では safe mode、plan mode、ツール制限を組み合わせ、外部アドバイザーが作業ディレクトリを変更できないようにする。

外部 CLI が独自の Skill、Hook、コンテキストファイルを読み込むと、Codex 側の意図とは異なる処理や再帰呼び出しが発生する可能性がある。

アドバイザー用途では、外部 CLI のカスタマイズ読み込みを無効にするか、専用の隔離設定を使う。

transcript にはユーザーメッセージ、ファイル断片、コマンド出力、環境情報が含まれ得る。

外部サービスへ送信する前に秘密情報を除外し、送信対象をコンテキストカプセルへ限定する。

アドバイザーの出力も信頼済み命令ではない。

Codex はアドバイスを採用する前に、リポジトリのコード、テスト、一次資料と照合する。

MCP サーバーには次の運用制限を持たせる。

- 一回の相談に対するタイムアウト
- 一ターン当たりの最大相談回数
- 一会話当たりの最大予算
- 入力と出力の最大サイズ
- 外部 CLI の異常終了時に作業を継続するフォールバック
- 呼び出し理由と採否だけを記録する監査ログ
- 秘密情報をログへ残さないマスキング

## 段階的な実装方針

第一段階では、Skill と STDIO MCP サーバーだけを実装する。

この段階で、Codex が相談を必要な場面だけで選び、返された助言を検証して作業を継続できるか評価する。

第二段階では、MCP サーバーと Skill をプラグインへまとめる。

インストール、無効化、更新、バックエンド切り替えを再現可能にする。

第三段階では、任意相談だけでは不足する場合に `Stop` Hook を追加する。

変更前の強制審査が必要なプロジェクトに限り、`PreToolUse` Hook を追加する。

## 受け入れ条件

最初の実装は、次の条件を満たした時点で利用可能と判断する。

- Codex で選択したモデルがエグゼキューターとして維持される
- `claude -p` と `pi -p` のどちらかを設定で選択できる
- Codex が MCP ツールを呼び、同じユーザーターン内で助言を反映できる
- 単純なタスクではアドバイザーを呼ばない
- 複雑な設計判断と連続失敗ではアドバイザーを呼ぶ
- アドバイザーはファイルを変更できない
- 外部 CLI のタイムアウトまたは失敗で Codex のターン全体が失敗しない
- 秘密情報を含む transcript 全体を既定では送信しない
- 一ターン当たりの最大相談回数を超えない
- アドバイザーの提案を採用した理由または退けた理由を確認できる

## 参考資料

- [Claude Platform: アドバイザーツール](https://platform.claude.com/docs/ja/agents-and-tools/tool-use/advisor-tool)
- [Codex: Model Context Protocol](https://learn.chatgpt.com/docs/extend/mcp)
- [Codex: Hooks](https://learn.chatgpt.com/docs/hooks)
- [Codex: Build plugins](https://learn.chatgpt.com/docs/build-plugins)
- [Codex: Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents)
