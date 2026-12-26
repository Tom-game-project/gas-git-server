# ほかの作業者に push してもらう手順

このサーバーのリポジトリに、オーナー以外の人が clone・push するまでの手順です。
権限の仕組みの詳細は [ACCESS_CONTROL.md](ACCESS_CONTROL.md) を参照してください。

- 作業者の本人確認は、サーバーが発行するアクセストークン（`gast_…`）で行います。
- Web アプリを「全員（匿名を含む）」で公開していれば、作業者は Google へのログインも `clasp` も要りません。
  「Google アカウントを持つ全員」で公開している場合は、Google の入口を通るために Google アカウントでの認証も必要です（[ACCESS_CONTROL.md](ACCESS_CONTROL.md) の「git の設定」）。サーバーの権限は、どちらの場合もトークンで判定します。

## 1. 管理者がすること

1. **ユーザーを登録する**: Web UI の「管理画面」→「ユーザーを追加」
   - 作業者の Gmail アドレスを入力し、リポジトリごとに権限を選んで「保存」します。

     | 権限 | できること |
     | :--- | :--- |
     | 読み取り | clone / fetch / 閲覧 |
     | fork | 読み取りに加えて、自分の `forks/<自分のメール>/…` の下にだけ push。本体への取り込みは write 権限の人が merge する |
     | 読み書き (write) | `main` などのブランチに直接 push |

   - まだ作成していないリポジトリにも、表の下の行から権限を付けられます。
   - 「保存時に招待メールを送る」をオンにすると、Web UI の URL と使い方が本人の Gmail に届きます。トークンは含みません。
2. **トークンを用意する**: 次のどちらかです。
   - 本人に発行してもらう（設定「ユーザー自身のトークン発行」がオンのとき。既定はオン）。
   - 管理画面の「ユーザーにトークンを発行」で発行し、表示された値を安全な方法で渡す。トークンは一度しか表示されません。
3. **作業者に伝える**:
   - Web UI の URL: `https://script.google.com/macros/s/<DEPLOYMENT_ID>/exec`
   - リポジトリの URL: `gas::https://script.google.com/macros/s/<DEPLOYMENT_ID>/exec/<repo>.git`
   - `git-remote-gas` の入手方法（このリポジトリの [`tools/git-remote-gas`](../tools/git-remote-gas)。Python 3 のスクリプト 1 ファイル）

## 2. 作業者がすること

### 準備（最初の 1 回）

1. **Python 3 と Git を入れる**: 追加のライブラリは要りません。
2. **`git-remote-gas` を PATH の通った場所に置く**:
   ```bash
   install -m 755 git-remote-gas ~/.local/bin/    # ~/.local/bin が PATH に入っていること
   command -v git-remote-gas    # 場所が表示されれば OK
   ```
3. **Web UI にログインする**: Web UI を開き、「Gmail でログイン」に登録されたアドレスを入れて「コードを送る」を押します。Gmail に届いた 6 桁のコードを入力して「ログイン」します。
4. **トークンを発行する**: ヘッダーの「アカウント / トークン」→「新しいトークンを発行」で、ラベル（例: `laptop`）を付けて「発行」します。表示された `gast_…` を控えます。
   - 端末ごとに別のトークンを発行すると、なくした端末のトークンだけを失効できます。
5. **git にトークンを設定する**: どれか 1 つです（上ほど優先）。
   ```bash
   export GAS_GIT_ACCESS_TOKEN=gast_...                # そのシェルだけ
   git config remote.origin.gasAccessToken gast_...    # そのリポジトリのリモートだけ
   git config --global gas.accessToken gast_...        # すべてのリポジトリ
   ```

### clone と push

```bash
git clone gas::https://script.google.com/macros/s/<DEPLOYMENT_ID>/exec/<repo>.git
cd <repo>
```

**読み書き (write) 権限の場合**は、ふつうの Git と同じです。

```bash
git commit ...
git push origin main
```

**fork 権限の場合**は、本体のブランチには push できません。自分の fork の領域で作業します。

1. Web UI のリポジトリ一覧で「Fork を作成」を押します。既定ブランチの先頭を指す `forks/<自分のメール>/main` ができ、作業用のコマンドが表示されます。
2. fork のブランチで作業して push します。
   ```bash
   git fetch origin
   git switch -c forks/alice@gmail.com/main origin/forks/alice@gmail.com/main
   git commit ...
   git push origin HEAD:forks/alice@gmail.com/main      # 別の作業ブランチなら HEAD:forks/alice@gmail.com/topic
   ```
3. 取り込んでほしいときは、write 権限の人にブランチ名を伝えます。取り込む人は次のようにします。
   ```bash
   git fetch origin
   git merge origin/forks/alice@gmail.com/topic
   git push origin main
   ```

自分の fork の領域では、force push もブランチの削除もできます。他人の fork の領域には push できません。

## 3. うまくいかないとき

| 症状 | 確認すること |
| :--- | :--- |
| `'remote-gas' is not a git command` | `git-remote-gas` が PATH にない、または実行権限がない |
| `was not found, or you do not have access to it` | トークンが設定されていない・期限切れ・失効している。管理者がそのリポジトリの権限を付けているか |
| `you may only push to your fork` | fork 権限なので、本体のブランチには push できない。`HEAD:forks/<自分のメール>/<ブランチ>` に push する |
| `protected branch (...)` | ブランチ保護で拒否された。force push・削除をやめるか、管理者にルールを確認してもらう |
| `read-only mode` | 管理者がサーバー全体を読み取り専用にしている |
| ログインコードのメールが届かない | 管理者に登録されたアドレスか確認（未登録でも同じ画面になる）。再送は 1 分後から |
| 「このサーバーではトークンは管理者だけが発行できます」 | 管理者にトークンを発行してもらう |
| タイムアウト・メモリ不足（大きな push） | `export GAS_GIT_TIMEOUT=600` で待ち時間を延ばす。`GAS_GIT_CHUNK_OBJECTS` などで 1 回に送る量を減らす |

トークンが漏れたときは、「アカウント / トークン」画面でそのトークンを失効させてください。管理者は、管理画面の「トークン・セッションを失効」でその人のトークンをまとめて無効にできます。
