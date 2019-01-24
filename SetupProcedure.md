# 環境構築手順
ここで紹介する手順はもっともシンプルな一例です。
Readme.mdに記載の通り、requirements.txtを使ってライブラリをインストールすれば良いので、
ご存知の方は独自に構築してください。

## 全体の流れ
1. Python3のインストール
2. pip3で必要なパッケージをインストール

具体的な手順は利用するOSによって手順は異なります。
Linuxについては記載していませんが、概ねMacの手順と近いので独自で構築してください。

### Mac
terminalで作業します。

#### Python3のインストール
はじめに、インストールされているPythonのバージョンを確認します。
```
$ python --version

または

$ python3 --version
```
バージョンが3.6以上であることを確認してください。
3.6未満、または、Pythonがインストールされていない場合には、以下の手順でインストールします。

[Homebrew](https://brew.sh/index_ja)がインストールされていない場合は、はじめにHomebrewをインストールします。  
[公式ページ](https://brew.sh/index_ja)を参考にインストールを実行してください。
参考に、以下のコマンドを入力すればインストールができます。
```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

Homebrewが使える状況になったら、以下のコマンドでPython3をインストールします。

```
$ brew install python3
```

確認します。
```
$ python3 --version
Python 3.7.0
```

#### 必要なパッケージのインストール
続いて、必要なパッケージのインストールを行います。
本リポジトリに置いてあるrequirements.txtをダウンロードするなどして、コマンドを実行するディレクトリに配置してください。

以下のコマンドでインストールが実施されます。
```
$ pip3 install -U pip
$ pip3 install -r requirements.txt
```

### Windows

#### Python3のインストール
はじめに、インストールされているPythonのバージョンを確認します。

Pythonの[公式ページ](https://www.python.jp/install/windows/install_py3.html)

起動
> py

>py --version
Python 3.7.2

