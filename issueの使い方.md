(とりあえずで作ったので後に画像付きで詳しく解説します)  

## 簡単な使い方
### issueの作り方
1. リポジトリを開きます(基本はideaかゲームを作成してるリポジトリになるかと)  
2. 上にあるissuesの部分を押します  
<img src="https://github.com/user-attachments/assets/b0c5afa0-58b5-4422-9d54-6bebea6dd51d" width="90%">  
  
3. `New issue`のところを押します  
<img src="https://github.com/user-attachments/assets/5c5452e0-8002-45c2-a088-94f2e711a89e" width="90%">  

4. 該当する選択肢を選びます  
(この際下にある`Open a blank issue`ってのを押すと自由記述できるissueが使えます)  
<img src="https://github.com/user-attachments/assets/72dd5b8f-6d6f-4eaf-85c5-9ecf0b7a51c3" width="90%">  
  
5. 中身を書きます  
<img src="https://github.com/user-attachments/assets/4c572949-61da-4b85-91e3-2d96536098c2" width="60%">  
  
6. おわり！  

## issueを書く場所
アイデア用: [ここ](https://github.com/nanahatich/idea/issues)  
バグ報告など: [ここ](https://github.com/nanahatich/LineRunner/issues)   

## 少し詳しい使い方
- issueを見るときはnew issueを押したときの画面で既に立てられたものが見れます。また、該当箇所でテキストチャットすることが可能です。  
- issueの右側にある下記の画像部分ではフィルタリングに便利な機能がついています。  
<img src="https://github.com/user-attachments/assets/dc6a4485-8e46-4ddc-bfb4-43957b90ed67" width="30%">  
  
上から順に  
- 担当者  
作成する人を割り当て  
- ラベル  
issueを項目ごとに仕分け  
- プロジェクト  
issueなどのステータスを確認できるもの  

です。  
ちなみにプロジェクトを使うと下記のようにタスクの見える化が進みます。便利。  
<img src="https://github.com/user-attachments/assets/5f87016c-80d2-4acb-ba30-2eb3e4750b12" width="80%">  

## コミットメッセージとissueを紐づける

<img src="https://github.com/user-attachments/assets/85b57d71-9b47-4151-b242-b4fcae0e9146" width="35%">  

画像のように、コミット時に書くメッセージに`#`の後にissueの番号を書くとissueと連携できます。  
ちなみに`#`を入れるとissueのタイトルが出てくるので番号を暗記する必要はないです。  
  
連携しているとこのようにissueのところにコミットしたメッセージが自動で送信されます。便利。  
(ここもしかしたらちょっと違うかもしれないので要チェック)  
<img src="https://github.com/user-attachments/assets/46d53751-54ca-46c8-bc69-d1a1ebe8cb61" width="75%">  


## 更に詳しい使い方(今後GitHubで色々やりたいと思ってる人向け)
デフォルト状態だと自由記述のissueフォームしか使えません。そのためissue templateというものを使うことで指定したフォーマットの中で入力させることができます。  
公式から[リファレンス](https://docs.github.com/ja/communities/using-templates-to-encourage-useful-issues-and-pull-requests/configuring-issue-templates-for-your-repository)が出ているのでここを参考にするとよいでしょう。  
きちんと作成できると上部にあった画像のように、指定された書式で入力してもらうことができます。  