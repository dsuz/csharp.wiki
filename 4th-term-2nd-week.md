# 今回のテーマ

- 外積 (Cross Product) と法線ベクトル (Normal Vector)
- 線分の交差判定

# 準備
[CSharp4-2.unitypackage](https://github.com/dsuz/csharp-2022/raw/master/Files/CSharp4-2.unitypackage) をダウンロードして Unity のプロジェクトにインポートする。Assets/4-2 Cross Product/ 以下に今回の内容がある。

# 外積とは

[外積](https://ja.wikipedia.org/wiki/%E3%82%AF%E3%83%AD%E3%82%B9%E7%A9%8D)は数学用語であり、高校数学の範囲外だが問題を解くのに役立つため教える高校も多い。定義については調べれば見つかるが、今回重要なのは「２つのベクトルから求められる外積ベクトルはその２つのベクトルの両方と直交する」ということである。

ということは外積ベクトルは２つのベクトルで作られる平面に直交しているということである。平面に直交するベクトルの事を法線ベクトルという。

法線 (Normal) は頻出の言葉・概念であるため覚えておくこと。

また、外積ベクトルの求め方は Unity を使っている場合はとりあえず覚えなくてよい。[Unity には外積ベクトルを計算するメソッドが用意されている](https://docs.unity3d.com/ja/2018.4/ScriptReference/Vector3.Cross.html)ためである。[C# の標準ライブラリにも用意されている](https://learn.microsoft.com/ja-jp/dotnet/api/system.numerics.vector3.cross)。

# 外積を見てみる

/1 What Is Cross Product/Cross Product シーンを実行し、Hierarchy 上のオブジェクト "A" と "B" の座標を動かしてみましょう。この時に表示される黄色いベクトルが外積です。

# 法線ベクトルを使う

/2 Use NORMAL/Keep it up シーンを実行し、画面をドラッグして線を引くとその上をカプセルが移動します。この時、カプセルは接線と垂直つまり法線ベクトルの方向に直立して移動します。

なお、Unity でコライダー（トリガーではない）を使って衝突を判定した時には以下の API により法線ベクトルを取得できます。

- 3D の場合 - [ContactPoint.normal](https://docs.unity3d.com/ScriptReference/ContactPoint-normal.html)
- 2D の場合 - [ContactPoint2D.normal](https://docs.unity3d.com/ScriptReference/ContactPoint2D-normal.html)

# 線分の交差を判定し、交点の座標を求める

/3 Simple Intersection (Crossing Lines)/Crossing Lines シーンを実行し、画面の説明に従って点 A, B, P, Q をドラッグすると、線分 AB と PQ の交差判定をして交差している時は交点座標を計算し、黒い点が交点に表示される。

![](https://user-images.githubusercontent.com/4126881/207079651-ff2bcacc-8d78-45ed-be56-4405e96cec7d.gif)

このサンプルにより「外積を使って線分の交差を判定し、交点の座標を求める）方法を学ぶ。

# 応用（線が閉じていることを判定する）

/4 Enclosure/Enclosure シーンを実行し、画面をドラッグして線で囲むと、その中のオブジェクトが消えます。これはプログラムとしては以下のことをしています。

1. ドラッグした座標に曲線を描く
2. 曲線を線分の集まりとして、線分が交差していることを判定する（ここで外積を使う）
3. 線分が交差していたら、曲線が閉じていると判定し、閉じた曲線を構成する座標から Polygon Collider 2D を構成する
4. Polygon Collider 2D と接触しているコライダーをすべて破棄する

# 参考
~[コロプラ エンジニア 技術テスト 過去問 2021](https://be-ars.colopl.co.jp/company/test2021.html)~

~過去問1 が外積を使った衝突判定の問題です~