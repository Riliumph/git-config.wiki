# Git Messageの作法

## 先頭に`#xx`を入れる

Githubのpull requestなどを用いると、先頭にpull requestを`#番号`の形で書き込むことが多い。  
ただし、以下のエラーが発生することがある。

```console
$ git commit --amend
Aborting commit due to empty commit message.
```

GitではBashなどのスクリプトと同じで行頭が#で始まる文をコメントとして扱われる。  
そのため、空メッセージと誤認されてエラーとなる。

Gitのコメント文字を変更することで解決できる

```console
$ git config core.commentChar auto
$ git commit --amend
#25 Release 3.4.3

; Please enter the commit message for your changes. Lines starting
; with ';' will be ignored, and an empty message aborts the commit.
; ... ... ...
```

先頭行が`#`から始まっていることを判定して、コメント文字列が`#`から`;`に変更されたことが確認できる。

> 文字列を固定にしてもいいけど、自動判定機能あるのすごいね