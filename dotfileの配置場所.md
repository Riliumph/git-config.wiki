# dotfilesの配置場所

VSCodeのdevcontainerを使っているが、動作の順番が以下になっている。

1. dotfilesのインストールコマンド
2. ローカルの.gitconfigのコピー

dotfilesのインストールでは、できるだけユーザーに関することは行いたくない。  
各環境で異なるユーザーを使用する可能性が否定できないからだ。  
それは、本当に別のユーザーがありがたいことにこれを利用してくれている可能性が微粒子レベルで存在しているかもしれないし、仕事環境でユーザーが違う可能性もある。

しかし、上記の順番で処理されてしまうと、1の段階で`.gitconfig`への追記処理によりファイルが生成されてしまうため、ローカルの`.gitconfig`のコピーに失敗する。  
詳しくはログを見てほしい。

そこで、`vim`や`bash`のように別のディレクトリを見てくれたりしないだろうか？と調べてみた。  
どうやら、`$XDG_CONFIG_HOME`が採用されているようなので、それを利用してみる。

## ドキュメントの内容

> --global  
> For writing options: write to global ~/.gitconfig file rather than the repository .git/config, write to $XDG_CONFIG_HOME/git/config file if this file exists and the ~/.gitconfig file doesn’t.  
> For reading options: read only from global ~/.gitconfig and from $XDG_CONFIG_HOME/git/config rather than from all available files.  
> See also FILES.

（意訳）  
オプションを書き込む場合: リポジトリの.git/configファイルではなく、グローバルな~/.gitconfigファイルに書き込みます。もし~/.gitconfigファイルが存在しない場合、$XDG_CONFIG_HOME/git/configファイルに書き込みます。  
オプションを読み取る場合: 利用可能なすべてのファイルからではなく、グローバルな~/.gitconfigおよび$XDG_CONFIG_HOME/git/configからのみ読み取ります。  
また、FILESも参照してください。

> [XDG Base Directory](https://wiki.archlinux.jp/index.php/XDG_Base_Directory)

## ログ

```console
[12876 ms] Submodule path 'wiki': checked out 'ce5f63235166ce534bd2079167229d20d0c37fe2'
[12878 ms] installing git-prompt ...
[12913 ms] Local copy mode
installing ...
 /etc/bash_completion.d/git-prompt
 -> /home/vscode/dotfiles/bash/.local/git/git-prompt.sh
[12913 ms] installing git-completion ...
[12940 ms] Download mode
installing ...
 https://raw.githubusercontent.com/git/git/master/contrib/completion/git-completion.bash
 -> /home/vscode/dotfiles/bash/.local/git/git-completion.bash
[12944 ms]   % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
[12964 ms] [08:39:38] Extracted extension to file:///home/vscode/.vscode-server/extensions/ms-azuretools.vscode-docker-1.26.1: ms-azuretools.vscode-docker
[12975 ms] [08:39:38] Renamed to /home/vscode/.vscode-server/extensions/ms-azuretools.vscode-docker-1.26.1
[12984 ms] [08:39:38] Extracting extension completed. ms-azuretools.vscode-docker
[12996 ms] [08:39:38] Extension installed successfully: ms-azuretools.vscode-docker
[12997 ms] [08:39:38] Extension 'ms-azuretools.vscode-docker' v1.26.1 was successfully installed.
[13043 ms] Port forwarding connection from 58034 > 40915 > 40915 in the container.
[13044 ms] Start: Run in Host: docker exec -i -u vscode -e VSCODE_REMOTE_CONTAINERS_SESSION=fa1d5718-9e60-4ed3-ae55-daf0e433e4c51695544765587 64eb08e9957de51d8b3ae3b47cd2ee536c653a231805693ca4daceec434ebc5e /home/vscode/.vscode-server/bin/abd2f3db4bdb28f9e95536dfa84d8479f1eb312d/node -e 
 16 82451   16 13226    0     0  52449      0  0:00:01 --:--:--  0:00:01 52276
100 82451  100 82451    0     0   314k      0 --:--:-- --:--:-- --:--:--  313k
[13202 ms] setting bashrc ...
[13206 ms] Checking git ...
Setting diff-highlight ...
Setting bash ...
[13207 ms] DONE!!
[13207 ms] 
[13207 ms] 
[13216 ms] Start: Run in container: # Test for /home/vscode/.gitconfig and git
[13218 ms] /home/vscode/.gitconfig exists
[13218 ms] 
[13218 ms] Exit code 1
```

## 参考

- [dotfilesリポジトリで管理したgitconfigはHOMEではなくXDG_CONFIG_HOME配下に置くとよい](https://horimisli.me/entry/git-config-location/)
- [document](https://git-scm.com/docs/git-config#Documentation/git-config.txt---global)
