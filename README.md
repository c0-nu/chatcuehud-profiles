# Chat Cue HUD profiles

Shared profiles (rule sets) for [Chat Cue HUD](https://github.com/c0-nu/chatcuehud), a client-side,
display-only Minecraft mod. In the game, open the settings (Right Shift or `/cue`) → **Online** to
browse this list and add a profile. Every profile goes through the import check screen first.

All profiles here are CC0 (see [LICENSE](LICENSE)).

## Sharing your profile

1. In the game, press **Export** on the profile list. The file is saved to
   `config/chatcuehud/exports/<name>-<time>.json`.
2. Rename it to `profiles/<id>.json`. The id uses lowercase letters, numbers and `-`
   (for example `hypixel-healer`). It becomes the file name and the address, so it can't change later.
3. Open a pull request that adds (or changes) only that file. Don't edit `profiles/index.json`;
   it is made automatically after the merge.

Please make sure that:

- the `description` says what the profile is for, in a sentence or two;
- `servers` lists the servers it is made for (empty means everywhere);
- it uses no images (`show.image`), because images can't be shared here;
- every regex works and isn't slow (the check tells you);
- it contains no personal information (your own name, friends' names, coordinates of your base, …);
- you agree to share it under CC0.

Profiles that hide or rewrite chat (`cancelMessage`, `chatReplace`, `chatColor`) get the
`changes-chat` label and are read carefully before merging.

---

# Chat Cue HUD のプロファイル集

クライアント専用・表示のみの MOD [Chat Cue HUD](https://github.com/c0-nu/chatcuehud) で使う
プロファイル（ルールのまとまり）を集めたリポジトリです。ゲーム内で設定（右 Shift か `/cue`）→
**オンライン** を開くと、この一覧から追加できます。追加する前に、必ず読み込み確認の画面が出ます。

ここにあるプロファイルはすべて CC0 です（[LICENSE](LICENSE)）。

## 投稿のしかた

1. ゲーム内のプロファイル一覧で **エクスポート** を押します。
   `config/chatcuehud/exports/<名前>-<時刻>.json` に保存されます。
2. ファイル名を `profiles/<id>.json` にします。id は小文字・数字・`-` だけです（例: `hypixel-healer`）。
   ファイル名と取得先になるので、あとから変えられません。
3. そのファイルだけを追加（または変更）するプルリクエストを送ってください。
   `profiles/index.json` は触らないでください。マージ後に自動で作られます。

次を確かめてください。

- `description` に、何のためのプロファイルかを 1〜2 文で書く
- `servers` に、対象のサーバーを書く（空ならどこでも動きます）
- 画像（`show.image`）を使わない（画像はここでは配れません）
- 正規表現が正しく、遅くない（自動の確認で分かります）
- 個人情報を入れない（自分や友人の名前、拠点の座標など）
- CC0 で提供することに同意する

チャットを隠す・書き換える（`cancelMessage`・`chatReplace`・`chatColor`）プロファイルには
`changes-chat` のラベルが付き、マージ前に念入りに確認します。
