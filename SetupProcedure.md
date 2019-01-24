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
Windows環境に不慣れなので、より良い方法がある可能性があります。
ご存知の方は修正案をご提案してください。
または、ご自分で環境構築をお願いします。

#### Anacondaのインストール
Anacondaとは、Pythonのディストリビューションの一つで、科学技術計算関連のパッケージがひとまとめになっています。
jupyterlabやコンソールなども使えるので、WindowsではAnacondaを使って環境を構築します。  
ちなみに、MacやLinuxでも使えます。

Anacondaの公式ダウンロードサイトからインストーラをダウンロードします。  
https://www.anaconda.com/download

2019年1月現在で最新の「Python3.7version」をダウンロードします。
Downloadボタンを押すと、メールアドレスの入力を促されるwindowがポップアップしますが、無視してXボタンで閉じてよいです。

ダウンロードが完了したらインストーラを実行します。
デフォルトの状態で、特に何も変更する必要無くインストールを実行します。
インストール先等、こだわりがあれば変更してください。

インストールが終わると、スタートメニューに「Anaconda Navigator」が作られているので起動します。
起動できたら、インストールは完了です。

#### pymc3のインストール
次に、Anacondaに含まれていないパッケージをインストールします。

インストールはAnaconda NavigatorからGUIでインストールできます。

サイドバーの「Environments」をクリックし、
右側のパネルの「Installed」と表示されているドロップダウンリストからAllを選択します。
この中からpymc3を検索してApplyボタンを押下します。

#### Anaconda以外の方法
##### 公式のPython
以下のPythonの公式ページからインストーラをダウンロードして実行。  
https://www.python.jp/install/windows/install_py3.html

パッケージは、本リポジトリのrequirements.txtをpipでインストールする。

##### WinPython
削除などが楽らしい

### インストールの確認
コンソール等でPythonを起動。
以下を入力し、エラーが出なければインストールは完了。

```
import pymc3 as pm
```
