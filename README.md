# Supabase Skills

Supabaseを安全に設計・運用するためのAgent Skills集です。

## Skills

### `design-direct-to-supabase`

Direct-to-Supabase構成の設計とセキュリティレビューを支援します。

単純なCRUDや行単位の認可はRLSへ任せ、複雑な読み取り、トランザクション、状態遷移、外部連携をView、RPC、Edge Functions、BFFのどこへ配置するか判断します。

Supabase公式Skillsの一般的な製品知識やPostgres最適化を置き換えるものではありません。Direct-to-Supabaseの境界設計、権限設計、Multi-tenant分離、レビューとテストに範囲を限定しています。

## 必要環境

- GitHub CLI 2.94.0以降
- `gh auth login`によるGitHubへのログイン

`gh skill`はpreview機能のため、将来コマンドや挙動が変更される可能性があります。

## インストール

Codexへプロジェクト単位でインストールします。

```bash
gh skill install 0xkohe/supabase-skills \
  design-direct-to-supabase \
  --agent codex
```

すべてのプロジェクトで使用する場合:

```bash
gh skill install 0xkohe/supabase-skills \
  design-direct-to-supabase \
  --agent codex \
  --scope user
```

リポジトリ内のすべてのSkillをインストールする場合:

```bash
gh skill install 0xkohe/supabase-skills \
  --all \
  --agent codex
```

インストール前に内容を確認する場合:

```bash
gh skill preview 0xkohe/supabase-skills \
  design-direct-to-supabase
```

## 使用例

```text
$design-direct-to-supabase を使って、このSupabaseプロジェクトの
RLS、View、RPC、Edge Functionsの責務分担と権限をレビューしてください。
```

## 更新と確認

```bash
gh skill update design-direct-to-supabase
gh skill list --agent codex
```

リリースへ固定してインストールする場合:

```bash
gh skill install 0xkohe/supabase-skills \
  design-direct-to-supabase@v1.0.0 \
  --agent codex
```

## 公開

リポジトリを公開する前にSkillを検証します。

```bash
gh skill publish --dry-run
```

変更をcommitしてGitHubへpushした後、GitHub Releaseを作成します。

```bash
gh skill publish --tag v1.0.0
```

`gh skill install`は、最新のGitHub Releaseが存在する場合はそのtagを、存在しない場合はdefault branchのHEADをインストールします。

## 公式Supabase Skillsとの併用

```bash
gh skill install supabase/agent-skills supabase --agent codex

gh skill install supabase/agent-skills \
  supabase-postgres-best-practices \
  --agent codex
```

公式Skillsを製品仕様とPostgresの一般的なベストプラクティスに使い、このSkillをDirect-to-Supabase固有のアーキテクチャ判断に使います。
