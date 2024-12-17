> [!WARNING]
> チーム用に説明している+完全に理解しているわけではないため一部間違った部分や省略している部分があります。ご了承ください。

(クラス周りのメモを詳細にするかどうかは未定)  

# はじめに
開発で使っているのでメモがてらクラスの説明をしつつ設計の説明をします。  
自己流な部分がちょいちょいあるかもなのでそこは注意されたし。  

# クラスの概要
全ての変数をグローバル変数じゃなくなった構造体で、関数も持たせられる、、っていえばいいのかな、、  
とりあえずとても便利なものです。  
特に後述する、カプセル化や継承、ポリモーフィズムを使うとより使いやすくなります(他にも抽象化とか、インターフェースとかもあるけども)  

# スコープについて
クラスには定義した変数や関数などのスコープを決められる機能があります。  
クラスを定義する際に下記を記載すると干渉できる範囲を制限できます  
- `private`: そのクラス云々を定義しているスコープ(部分)のみ利用可能。インスタンス化などをした実体やポインタからの利用が不可能になる。(うまく説明できてないかも)  
- `protected`: 後に説明する継承をした際、継承先のクラスにprivateとして変数や関数の定義をコピーする。つまるところprivateにしているとコピーできない。  
- `public`: どこからでも参照できる。構造体がまさしくこれ。  

これらを使い分けて、なるべく変数を直接いじらないようにするのがオブジェクト指向において大事になります(確か、、)  
c++では、変数や関数ごとにこの条件を書くのではなく、まとめて記載する形を取ります。  
```.cpp
class TestCase
{
private:
    bool IsEnable; // 定義部分でのみ参照可能
protected:
    int Number; // 継承(後述)した際に引き継がれ、その先でprivateとして動く
public:
    void SetEnable(bool isenable); // どこからでも見れる。
};
```
  
ちなみに使う際は、構造体と同じ感じで実体を作ってあげないといけません。  
```.cpp
TestCase Test; // Testという名前のTestCaseクラスの実体
// 有効化する
Test.SetEnable(true);
```

# 継承について
継承を行うことによって、参照元のクラスに書いてある内容をコピーして使うことができます。  
```.cpp
// 上で書いたTestCaseクラスを継承し、派生クラスを作成
class DerivedClass : public TestCase
{
    // 今回はpublic継承なので特に変更部分はない(protectedやprivate継承をするとそれより上スコープがそのスコープに置き換わる)
    // privateはコピーしないのでprotectedがprivateとして継承され、publicはpublicで継承される。

    // つまりこのクラスは
    // privateのNumberと、publicのvoid SetEnable(isenable);を持っている

    // 派生クラスに追加したい中身があったら追加でかける
private:
    float m_Range = 1.0f;
}
```
> [!caution]
> 基底クラスで変数を宣言する場合は**必ずPrivate**にし、Get/Set関数を使い値を操作してください！！  
> 継承先クラスにも新たに変数が作られる関係でメモリ容量的にも、可読性的にも大変なことになります(1敗)  
  

<details>
<summary><b>どういうこと?</b></summary>  
(自分で検証してこう思っただけなので正確ではないかも)  

先程の例に出したクラスの場合、DerivedClassを実体化すると、`DerivedClassが持つNumber`というメンバ変数と、`TestCaseが持つNumber`というメンバ変数を2つ持つことになります。(VisualStudioでチェックポイントを入れたときにそう見える)  
んで、実体化した中身に対しそのまま変数に値を入れようとすると`DerivedClassのNumber`に値が入るので、`TestCaseが持つNumber`というメンバ変数には値がずっと入らないのにメモリが確保されてしまいます。  
また、基底クラスでGet/Set関数を作っていた場合は<b>基底クラスで定義したメンバ変数に対し</b>Get/Setするので、間違いなく事故ります。2つに値入れられちゃうので正確じゃなくなります。チーム開発ならなおさら。  
なので基底クラスにpublic/protectedなメンバ変数は作らず、privateなメンバ変数を用意しそれに対しGet/Setする関数を作成しそれら関数をpublicで作る必要がありますね。  
</details>  

# 関数のオーバーライド
上の文章を読んだあなた。ちょっとこれだと不便だと思いませんか?そんなあなたに便利な機能、あります。  
それは`関数のオーバーライド`です。文字だけで説明してもなんもわからないので説明します。   
``` scene.cpp
// シーンの基底クラス
class Scene
{
public:
	virtual void SetEnable(bool enable)
        {
            m_EnableThisScene = enable;
        }
        virtual bool GetEnable(void)
        {
            return m_EnableThisScene;
        }
private:
    bool m_EnableThisScene;
}
```
何やら見慣れない文字、`virtual`がありますね。そう、これを基底クラスにつけると関数のオーバーライドというものができます。  
では早速Sceneクラスを継承したGameSceneクラスを作成してみます。  
``` game_scene.cpp
// ゲームシーンクラス
class GameScene : public Scene
{
public:
        void SetEnable(bool enable) override
        {
            m_EnableGameScene = enable;
        }
        bool GetEnable(void) override
        {
            return m_EnableGameScene;
        }
private:
    bool m_EnableGameScene = false;
}
```
また見慣れない文字、`override`が見えます。これをつけることによって、**継承しても関数の中身をコピーせず名前だけをコピーし関数の中身は継承先クラスで変更することができます**  
上の2つのクラスを見てみると、Set/Getで参照するメンバ変数が異なっていることがわかると思います。GameSceneクラスの実体から`GetEnable()`を実行すると`m_EnableThisScene`の中身ではなく、`m_EnableGameScene`の中身が返ってくるようになります。まあ便利だけどあんまり強みがわからないですね。  

なので、新しくTitleSceneクラスを作ることにしましょう。変数名を`m_EnableTitleScene`に変えればokです。  
するとこういう事ができます、、  

```.cpp
// includeは省略

// (もしかしたら間違ってるかもだけど理屈としてはこんな感じ。これをmainのupdateとかの部分でやってる)
Scene* scene_manager;
scene_manager = new TitleScene; // タイトルシーンクラスのインスタンス(ポインタの実体)をscene_managerにいれる
scene_manager->SetEnable(true); // タイトルシーンの変数に対しtrueを設定
scene_manager->GetEnable(); // trueが返ってくる
// 今度はGameSceneを生成
scene_manager = new GameScene;
scene_manager->GetEnable(); // falseが返ってくる
// delete
// deleteしなくていいように本当はスマートポインタを使うべき
delete scene_manager;
```
基底クラスで定義した関数の中身の処理だけ変えることができるようになるため、基底クラスで定義されている関数で且つ、オーバーライドしていれば派生先クラスによって処理を変えることができます。パット見同じ関数を実行しているだけですが関数の中身で参照している変数が違うため結果が異なっているのがわかると思います。  
見やすくなる代わりに可読性はちょっと下がるんだけどね、、まあ派生先クラスの内容を見てその処理に飛ぶってのがわかるっちゃわかるんで見るポインタさえわかれば大丈夫なんだけど。  
これを理解できれば大規模開発は容易になるんじゃない、、かなぁ。  

# 最後に
ここに書いてあることに従っていれば自ずとカプセル化ができているはず。ポリモーフィズムは最後に見せたサンプルとか、すでに作成してあるEnemyクラス及びその派生とかがまさしくそれ。よーわからんかったらしらべてちょ。  