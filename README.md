# Git 課題 git_01

## 1. 自己紹介ページを作成し、ファイルごとにコミット

`index.html` と `style.css` を別々にコミットしました（自己紹介関連のコミットは 4 回）。

```
git add index.html
git commit -m "自己紹介ページ index.html を作成"
git add style.css
git commit -m "style.css を作成"
git add index.html
git commit -m "index.html に style.css を読み込む"
```

## 2. 履歴の確認

### git log --oneline

```
637659f 自己紹介に出身の項目を追加
9eb7011 memo.txt を .gitignore で除外
b52e409 index.html に style.css を読み込む
77a8f77 style.css を作成
4ec6230 自己紹介ページ index.html を作成
a2d8eda コメント
```

### git show 77a8f77

```
commit 77a8f776adb627eac917bf79a1143e342037ae01
Author: yamamototaiga_ncc <kss-25070301@nsgcl.jp>
Date:   Tue Nov 17 14:56:56 2026 +0900

    style.css を作成

diff --git a/style.css b/style.css
new file mode 100644
index 0000000..f8e9569
--- /dev/null
+++ b/style.css
@@ -0,0 +1,18 @@
+body {
+  font-family: sans-serif;
+  max-width: 600px;
+  margin: 40px auto;
+  padding: 0 16px;
+  line-height: 1.7;
+  color: #333;
+  background: #fafafa;
+}
+
+h1 {
+  border-bottom: 3px solid #4a90e2;
+  padding-bottom: 8px;
+}
+
+h2 {
+  color: #4a90e2;
+}
```

## 3. .gitignore で memo.txt を除外

`.gitignore` に `memo.txt` と書きました。

除外前の `git status --short`:

```
?? memo.txt
?? sub
```

除外後の `git status --short`（memo.txt が表示されなくなった）:

```
?? .gitignore
?? sub
```

## 4. 壊した index.html を restore で戻す

```
echo "こわれた" > index.html   # わざと壊す
git status --short             #  M index.html
git restore index.html         # 最後のコミットの状態に戻る
git status --short             # index.html の変更が消えた
```

## 5. git add . したファイルを restore --staged で外す

```
git add .
git status --short
M  README.md
A  sub

git restore --staged .
git status --short
 M README.md
?? sub
```

ファイルの中身はそのままで、ステージ（コミット予定）からだけ外れました。

## 6. 直前のコミットを reset --soft で取り消して再コミット

```
git commit -m "出身をついか（まちがい）"
git log --oneline -1
775b14d 出身をついか（まちがい）

git reset --soft HEAD~1      # コミットだけ取り消す（変更はステージに残る）
git status --short
M  index.html

# 内容を書き直して再コミット
git add index.html
git commit -m "自己紹介に出身の項目を追加"
git log --oneline -1
637659f 自己紹介に出身の項目を追加
```

## まとめ

| コマンド | 役割 |
| --- | --- |
| `git log --oneline` | 履歴を1行ずつ表示 |
| `git show <ID>` | コミットの詳しい内容（差分）を表示 |
| `.gitignore` | Git で管理しないファイルを指定 |
| `git restore <file>` | 作業中の変更を捨てて元に戻す |
| `git restore --staged <file>` | ステージから外す（変更は残る） |
| `git reset --soft HEAD~1` | 直前のコミットを取り消す（変更はステージに残る） |
