Git をインストールしたら
-----------------------

### Git のバージョンをチェック

	$ git --version
	git version 1.9.4.msysgit.2

### ユーザー名とメールアドレスを設定する

ユーザー名とメールアドレスを設定します。 (これは表示のためのもので、自由な値を設定して構いません。)

```git config --global``` を使用して設定を行いましょう。  
設定値がユーザーのホームディレクトリの ~/.gitconfig ファイルに書き込まれます。  
(see: [git-config(1) Manual Page](http://www.kernel.org/pub/software/scm/git/docs/git-config.html))

	git config --global user.name "Hatena Tarou"
	git config --global user.email "gituser@example.com"

### 便利な設定をしておく

以下のコマンドを Git Bash や ターミナル などの画面に流してください。  
Git の操作を快適にします。  
一気に流しても大丈夫です。また、既に設定している人が実行しても問題ありません。

	git config --global color.diff   auto
	git config --global color.status auto
	git config --global color.branch auto
	git config --global color.grep   auto
	
	git config --global core.excludesfile $HOME/.gitignore
	git config --global push.default current
