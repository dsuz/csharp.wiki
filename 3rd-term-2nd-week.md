# 今回のテーマ

- リソースの明示的な解放 (using)
- 拡張メソッド

# 準備1
以下のアセットを Unity プロジェクトにインポートします

- [CSharp1-3-5-1.unitypackage](https://github.com/dsuz/csharp-2021/raw/master/Files/CSharp1-3-5-1.unitypackage)
- [CSharp1-3-5-2.unitypackage](https://github.com/dsuz/csharp-2021/raw/master/Files/CSharp1-3-5-2.unitypackage)

以下のファイルを展開し、.sln ファイルを Visual Studio で開きます

- [CSharp1-3-5.zip](https://github.com/dsuz/csharp-2021/raw/master/Files/CSharp1-3-5.zip)

# 拡張メソッド

既存のクラスに自分で作ったメソッドを追加することができる。この時、追加したメソッドを「拡張メソッド」と呼ぶ。拡張メソッドは以下のように書いて追加することができる。

```c#
static class '適当なクラス名'
{
    public static '戻り値の型' 'メソッド名'(this '拡張したいクラスの名前' '引数の変数名', 'メソッドの引数の型1' 'メソッドの引数の変数名1', ...)
    {
        // 拡張メソッドの処理をここに書く
    }
}
```

以下は、Vector3 クラスに、指定した座標との距離を求めるインスタンスメソッド Distance() （※2）を拡張メソッドとして追加するコードである。

```c#
using UnityEngine;

/// <summary>
/// 拡張メソッドを定義する
/// </summary>
static class Vector3Extensions
{
    /// <summary>
    /// インスタンスを起点座標とし、destination を終点座標として起点から終点までの距離を求める
    /// </summary>
    /// <param name="origin">起点座標</param>
    /// <param name="destination">終点座標</param>
    /// <returns></returns>
    public static float Distance(this Vector3 origin, Vector3 destination)
    {
        return Vector3.Distance(origin, destination);
    }
}
```

（※2）Vector3 クラスには、2点間の距離を求める static メソッド Distance() は既にある。

実際は拡張メソッドは既に使っている。例えば、Linq は既存のクラスに追加された拡張メソッドである。DOTween は Transform, Rigidbody, Camera, Light, Material 等に拡張メソッドを追加している。

# 参考資料

- 例外処理 (try, catch)
  - [C#入門編10: 例外処理を理解しよう (paiza)](https://paiza.jp/works/cs/primer/beginner-cs10)
  - 独習 C# 9.2 - 例外処理
- using （リソースの明示的な解放）
  - 独習 C# 5.4.1 テキストをファイルに書き込む の ３ファイルを確実にクローズする
  - 独習 C# 7.4.3 デストラクター の 補足 リソースの明示的な解放
- 拡張メソッド
  - 独習 C# 8.2.9 拡張メソッド