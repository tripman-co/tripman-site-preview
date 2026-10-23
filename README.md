# tripman コーポレートサイト（公開用リポジトリ）

株式会社tripman コーポレートサイト（https://tripman.co.jp/）を、**GitHub Pages** で公開するためのリポジトリです。リポジトリ名の「preview」は、公開前の確認用だったときの名前が残っているだけで、**現在は本番サイトの配信元**です。

- 公開用の静的ファイル（HTML・CSS・JavaScript・画像）だけを置いています。パスワードなどの機密情報は含めません。
- ソースコードの本体（正）は、非公開の `tripman-corporate-site` リポジトリの `site/` フォルダです。
- このリポジトリの中身は、そちらから `scripts/build_public_preview.py` で自動生成しています。**このリポジトリを直接編集しないでください**（次回の更新で上書きされます）。
- お問い合わせフォームは、Google Apps Script で処理しています（サーバー側のプログラムは使いません）。
- 独自ドメイン `tripman.co.jp`（`CNAME` ファイル）と HTTPS は、GitHub Pages の設定で有効にしています。**このリポジトリを非公開にしたり、削除したり、`CNAME` を消したりすると、HP が表示されなくなります。**

## 更新方法（本体を修正したあと）

`tripman-corporate-site` リポジトリ側で:

```bash
python scripts/build_public_preview.py ../tripman-site-preview
```

その後、このフォルダで:

```bash
git add -A
git commit -m "Update site"
git push
```
