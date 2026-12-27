This repository contains source codes for https://qsw.phys.s.u-tokyo.ac.jp/

### Preview

Execute

```
docker-compose up
```

and open `http://localhost:4000`.

## サイトの公開

開発用リポジトリの `main` に push すると、ビルドチェックだけが実行されます。
公開するには、開発用リポジトリで次の手順を実行します。

### 初回のみ必要な設定

1. [Fine-grained personal access token の作成画面](https://github.com/settings/personal-access-tokens/new)で、次の項目を設定します。

   | 項目 | 設定値 |
   | --- | --- |
   | Token name | 例：`qsw-site-publish` |
   | Resource owner | `utokyo-qsw` |
   | Repository access | **Only select repositories** で公開用の `utokyo-qsw.github.io` のみを選択 |
   | Repository permissions → Contents | Read and write |
   | Repository permissions → Workflows | Read and write（`.github/workflows/` の変更も公開するため） |

2. 有効期限を設定し、**Generate token** を押してトークンをコピーします。
3. [開発用リポジトリの Actions secrets](https://github.com/utokyo-qsw/utokyo-qsw.github.io-dev/settings/secrets/actions) で **New repository secret** を押します。
4. **Name** に `PUBLIC_REPO_TOKEN`、**Secret** にコピーしたトークンを入力し、**Add secret** を押します。

組織の承認が必要な場合は、承認後に公開できます。トークンの期限が切れたら、新しいトークンで同じシークレットを更新してください。

### 公開手順

1. 開発用の `main` に公開したい変更がすべて反映され、未公開にしたい変更や機密情報がコミット履歴に含まれていないことを確認します。
2. [開発用リポジトリの Actions](https://github.com/utokyo-qsw/utokyo-qsw.github.io-dev/actions/workflows/jekyll.yml) で **Build Jekyll and publish site** を開きます。
3. **Run workflow** を押し、ブランチに `main` を選んで **Run workflow** を押します。
4. 開発用の `build` と `publish` が成功したことを確認します。ビルドに成功すると、手動実行時点のコミットが履歴ごと公開用の `main` に push されます。
5. [公開用リポジトリの Actions](https://github.com/utokyo-qsw/utokyo-qsw.github.io/actions) で `deploy` の成功を確認し、[公開サイト](https://qsw.phys.s.u-tokyo.ac.jp/) で変更を確認します。
