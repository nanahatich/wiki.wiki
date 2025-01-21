# はじめに
色々と集めた情報を乗せておきます。要はメモです。  

# 入力の種類について
ゲームコントローラーにおける入力方法は2つあります。  
`DirectInput`と`XInput`です。それぞれ特徴があります。  

## DirectInputの特徴
- 昔から使われている入力方法  
- ボタン配列を格納する32個の要素を持った配列があり、その中にボタンが押されているかどうかのデータが入る  
  
  特に規格が決まっているわけではないので、どの位置にどのボタンが対応しているかどうかはメーカー(コントローラー)によってランダムである。  
  また、昔にできた規格であるが故に、デフォルトでスティック2つ入力に対応していない。  
  そのため、スティックの軸を扱う部分(x,y,z)と、スティックの回転(x,y,z)を扱う部分のうち、スティックの軸を扱う部分のzとスティックの回転を扱うx,y,zの部分にもう片方のスティックのデータをいれることが多い(大体はz,zのパターンと回転の方のx,yに入れていることが多い)  
  **なんでこんなところに値はいってんねんってときはだいたいこれ。**
- 昔から使われているが故にほぼすべてのコントローラーがこの規格を使用している  
  
(ちなみにこっちの入力方式はすでに作成済みです。ほしかったら投げます)  
## XInputの特徴
- 新しい入力方法  
- 基本的にXbox用途に作成されたため、Xboxのコントローラーに対応したボタン配列しか使えない→拡張性↓  
(すなわち、XBoxのコントローラーと比較した際に、ボタンの数が多いなどがあったら入力を受け付けないボタンが出る形になる)  
- 作成が非常に容易(公式リファレンス見たらすぐに分かるくらいには)  
また、キー情報もDirectInputとは異なり、もともとAや矢印キーなどに割り当てられているためデバイス間で違うなんてことはなくなる。  
- まだ対応しているコントローラーが少ない(Xbox,PS5くらい?)  

# んじゃあどっちで作ればいいのさ?
結論: 両方作ったほうが多分いい。  
というか、XInputの方が簡単なのでまあなんとかなる。  
ちなみにコントローラーの初期化周りはまだ詰めれてないのでそのあたりはDirectInputも試行錯誤の余地あり。  
賞味展示するだけならコントローラーの数が足りるならそれでええ。  

## 一点大事なところ
Nintendo Switchのコントローラー規格はDirectInputを使用しているようなのですが、デフォルトだとスイッチで使う出力モード(?)になっているらしく、DirectInputでデータを取ったとしても正常に動作していません[参考](https://www.reddit.com/r/Controller/comments/122s6k8/im_having_an_issue_when_using_a_nintendo_switch/)  
実際に、[DirectXが出しているサンプル](https://github.com/walbourn/directx-sdk-samples/tree/main/DirectInput/Joystick)に対しコントローラーをつなげると入力がおかしくなっていることがわかると思います。  
このモードを変更する理由が調べてもよくわからなかったため別途対策を取る必要があります。  
そのため、Switchのコントローラー(プロコン、ジョイコン)を使う場合は基本的に入力を読み取れるように変えてあげる外部ツールが必要になってくるわけです。  
下記のサイト群に乗せておくので参考にしてみてね。  

# 参考にしたサイト群

## 両方
[公式ドキュメント(DInputとXInputの比較)](https://learn.microsoft.com/ja-jp/windows/win32/xinput/xinput-and-directinput)  

## DirectInput
[初期化、入力部](https://yttm-work.jp/directx/directx_0024.html)  
[入力情報を使う](https://yttm-work.jp/directx/directx_0027.html)  
ちなみに上2つのサイトに張ってあるサンプルはDirectXのverが低い関係でそのまま使えないので気をつけてね。  
[公式SDK(サンプル)](https://github.com/walbourn/directx-sdk-samples/tree/main/DirectInput/Joystick)  
[DirectInput公式ドキュメント(英語)](https://learn.microsoft.com/ja-jp/previous-versions/windows/desktop/ee416842(v=vs.85))  
[公式ドキュメント(DirectInputのフロー)](https://learn.microsoft.com/ja-jp/previous-versions/windows/desktop/ee418998(v=vs.85))  
[公式ドキュメント(DirectInputで取れるデータの種類)](https://learn.microsoft.com/ja-jp/previous-versions/windows/desktop/ee416627(v=vs.85))  
ちなみにこのデータの種類はシンプル版で、詳細に取れる構造体が別にあります。  

直接つくる際には使ってないけどここにも情報は載っている  
[参考1](http://marupeke296.com/DI_InitDirectInput.html)  

## XInput
[公式ドキュメント(XInputの概要)](https://learn.microsoft.com/ja-jp/windows/win32/xinput/getting-started-with-xinput)  
調べたらなんか出てくると思う。そんな調べてなかった。  
[ちょっと細かい説明(英語](https://katyscode.wordpress.com/2013/08/30/xinput-tutorial-part-1-adding-gamepad-support-to-your-windows-game/)  

## Switchコントローラーを入力形式に対応させる
[詳しく説明してるサイト](https://bakkyalo.hatenablog.jp/entry/2022/03/07/123103)  
おそらく一番参考になる。  
[プロコンの仕様説明(英語)](https://www.pcgamingwiki.com/wiki/Controller:Nintendo_Switch_Pro_Controller)  
プロコンのあれこれが書いてあったよ。入力形式とか規格とか仕様とか。  
[BetterJoy](https://github.com/Davidobot/BetterJoy)  
スイッチの入力をXInputに変換できるらしい。けどよくわからんかった。試行錯誤が足りてないだけかも。  
[DS4Windows](https://github.com/Ryochan7/DS4Windows)  
説明しているサイトの最有力候補がこれらしい。  
public archive化したのでこれ以上のサポートはないが。  
[BetterJoy使い方参考(ちょい例外より)](https://www.hoyolab.com/article/295232)  
中身自体は原神をスイッチのコントローラーでプレイできる方法なのだが、BetterJoyの使い方説明と、さり気なくsteam以外のゲームをsteamのライブラリに入れてsteam側の入力機能を使うことによってコントローラーの入力できるかもみたいなこと言ってるので試す価値あり。  