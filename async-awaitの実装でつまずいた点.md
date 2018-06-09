# async/awaitの実装でつまずいた点
元々非同期処理が全くなされていないWPF C#のソフトをForkして開発していたのですが、機能を追加してある程度は便利になった反面、ソートの回数も初期から比べると何倍にも増え次第にUIが固まっていくようになりました。　処理の見直しは行っていましたが、デフォルトで250ms以内に応答する必要がある以上非同期処理を学ぶ必要がありました。

[async/await C#](https://www.google.com/search?q=async/await+C%23)でググりながらやっていってC#初心者がつまずいた点を書いていきます。　尚、未だに完全に理解した訳ではないので間違っている部分もあるかもしれません...

## awaitをどこにつければ良いか分からない
解説記事等では既存の非同期処理対応メソッドにawaitをつけていましたが、今回ネットワークやらファイルI/Oやら関係なく同期的な処理を非同期にしたかっただけな為、awaitをどこにつければ良いか分かりませんでした。
~~結局、この問題は**既に完了したタスクを待つ**という方法で解決しました(これで大丈夫なのかどうかは知らない...)~~

```cs
private async Task MethodAsync()
{
    //awaitを付けられない処理を書く
    //最後に
    await Task.CompletedTask;
}
```

~~こうやって作ったメソッドはawaitで終わるのを待つことができます(この辺りは理解していた)~~

```cs
private async Task MainWindow()
{
    //何かしらの処理
    await MethodAsync(); //MethodAsyncを誰かに任せて、自分はUIを担当する(?)
    //なんてろ〜〜
}
```

~~メソッドに名前をつけて後で終わっていなかったら待つこともできます~~

```cs
private async Task MainWindow()
{
    Task SeparateTask = MethodAsync(); //開始だけしておく
    //何かしらの処理
    //何かしらの処理
    await Task.WhenAll(SeparateTask); //ここで待つ(終わっていたら待ち時間なし(?))
    Task SeparateTask2 = Method2Async();
    Task SeparateTask3 = Method3Async(); //複数扱うこともできる
    //何かしらの処理
    await Task.WhenAll(SeparateTask2,SeparateTask3); //2つのタスクを終わっていなかったら待つ
}
```

~~重要なのはawaitという単語で既に待っているという点です。　他のサイトでもあるようにTask.Runはまず使いません。~~

# 誤解だったーーー
既にasyncに対応しているメソッドをわざわざTask.Runする必要は無いという話であって、自分でメソッドを作る際はTask.Run()を使わないとスレッドが生成されないようです...