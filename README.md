# 入学式改善提案資料

入学式ウェビナー（全5回）のデータ分析に基づく改善提案。  
実践コース参加導線の再設計を目的とした内部向けプロポーザル資料。

---

## ファイル構成

```
/
├── index.html     # 本体（自己完結型HTML）
├── README.md      # このファイル
└── .nojekyll      # Jekyll処理を無効化
```

---

## ローカルでの確認方法

`index.html` をブラウザで直接開くだけで確認できます。  
外部依存（CDN・フォント・API）は一切ありません。

---

## GitHub Pages 公開手順

1. このフォルダの内容を新規リポジトリにpushする

```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/<username>/<repo>.git
git push -u origin main
```

2. GitHub の当該リポジトリを開く

3. **Settings** → **Pages** を開く

4. **Source** を `Deploy from a branch` に設定

5. **Branch** を `main`、**Folder** を `/ (root)` に設定

6. **Save** をクリック

7. 数分後、`https://<username>.github.io/<repo>/` で公開される

---

## 注意事項

- 公開前にリポジトリの公開設定（Public / Private）を確認してください
- 社内向け資料のため、不特定多数が閲覧できる Public 公開の場合は関係者に確認してください
