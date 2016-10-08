markdownがうまく掛けてなくて項番がおかしいですが、一旦公開します...  

---

###メリット
 - エディタの選択肢は増えるかと思います

###デメリット
 - さくさく動くGUIだとは言えないかも。。。メモリ増やしてみてください。でも32bitだからなー

###手順  
1. vagrantのスナップショットを取得する
参考:[http://qiita.com/j-imai/items/cc1fc6d96160735da53a]
```
vagrant snapshot push
```
1. vagrant ssh接続してubuntu内で以下を実行（30分〜かかります）  
```
sudo apt-get install ubuntu-desktop
```  
終わったらexitしてvagrantのubuntuから抜ける  
※今後はGUIが欲しいときはVirtualBoxから起動します。vagrantコマンドも引き続き使えます。  

1. VirtualBoxを起動してvagrantユーザとしてログイン  

1. 日本語入力を入れる（たぶんいくつか種類がありますが、私がやったのは以下）  
```
sudo apt install ibus-mozc ibus-anthy  
im-config -n ibus
```  

一旦ログオフして再度vagrantユーザでログイン  

1. GUI操作でubuntuユーザのパスワードを聞かれる場合があるので変更する  
```
sudo passwd ubuntu
```  

1. ログイン後のアップデート通知をオフにする  
```
System Settings -> Software & Updates -> Updatesタブ  
一番下の"Notify me a new ubuntu version”をNeverに変更
```
