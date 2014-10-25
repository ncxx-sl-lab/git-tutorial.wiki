Git のインストール！
--------------------

GitはLinux上で動作するバージョン管理システムです。  
そのため、MacとWindowsではインストール方法が異なります。

### Macの場合

最近のMacにはデフォルトでGitがインストールされています。  

### Windowsの場合

Windows環境にGitをインストールする場合、[**msysGit**](http://msysgit.github.io/) を使用するのが一番簡単です。  
Gitを操作する、Git BashとGit GUIが簡単にインストールできます。  
msysGitのサイトに飛んで、Download をクリックしてください。  
最新版 Git-1.9.4-preview20140929.exe のダウンロードが開始されます（2014年10月時点）。  

### インストーラの設定（msysGit）

 1. 下記の環境で説明します。各々の環境に合わせてインストールしてください。
 
 ![Windows環境](http://keepingblog.net/github_images/msysGit_images/vista_spec.png)
 
 2. ダウンロードしたファイルをクリックして、インストーラを開いてください。
 3. 下記を参考にして`Next`をクリック、最後に`Finish`をクリック。
 
 ![msysGit_01](http://keepingblog.net/github_images/msysGit_images/msysGit_01.png)
 ![msysGit_02](http://keepingblog.net/github_images/msysGit_images/msysGit_02.png)
 ![msysGit_03](http://keepingblog.net/github_images/msysGit_images/msysGit_03.png)
 ![msysGit_04](http://keepingblog.net/github_images/msysGit_images/msysGit_04.png)
 ![msysGit_05](http://keepingblog.net/github_images/msysGit_images/msysGit_05.png)
 ![msysGit_06](http://keepingblog.net/github_images/msysGit_images/msysGit_06.png)
 ![msysGit_07](http://keepingblog.net/github_images/msysGit_images/msysGit_07.png)
 ![msysGit_08](http://keepingblog.net/github_images/msysGit_images/msysGit_08.png)
 ![msysGit_09](http://keepingblog.net/github_images/msysGit_images/msysGit_09.png)

 4. インストーラの終了後、Git Bash と Git GUI がインストールされます。

 ![gitbash_gitgui](http://keepingblog.net/github_images/msysGit_images/gitbash_gitgui.png)

最初に！
-------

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

