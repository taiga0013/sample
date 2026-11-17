# git_01 コミット履歴

## git log --oneline

```
aca6d4d README.md に課題の記録をまとめる
637659f 自己紹介に出身の項目を追加
9eb7011 memo.txt を .gitignore で除外
b52e409 index.html に style.css を読み込む
77a8f77 style.css を作成
4ec6230 自己紹介ページ index.html を作成
a2d8eda コメント
```

## git show 637659f

```diff
commit 637659f3cfff1ef826aacfd66e43b203d716c571
Author: yamamototaiga_ncc <kss-25070301@nsgcl.jp>
Date:   Tue Nov 17 14:57:11 2026 +0900

    自己紹介に出身の項目を追加

diff --git a/index.html b/index.html
index cfa48c5..d148933 100644
--- a/index.html
+++ b/index.html
@@ -16,5 +16,7 @@
   </ul>
   <h2>ひとこと</h2>
   <p>Git を勉強中です。よろしくお願いします！</p>
+  <h2>出身</h2>
+  <p>（出身地をここに書く）</p>
 </body>
 </html>
```
