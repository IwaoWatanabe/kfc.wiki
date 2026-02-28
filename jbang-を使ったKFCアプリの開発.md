[JBang](https://www.jbang.dev/download/)を利用して KFCの開発ができます。

私はまだ GitHub Packageとしての登録の仕方を知らないので、AzureDevOpsのArtifactsのリポジトリを利用した例となっています。

ソースコードの先頭部に次のコメントを入れてください。

```java
//JAVA 8+
//COMPILE_OPTIONS -encoding UTF-8
//REPOS central,https://pkgs.dev.azure.com/iwaowatanabe/kt-learning/_packaging/OldVM/maven/v1
//DEPS jp.kyasu:kfc:1.2.0
```

この例では Java8を前提としていますが、Java11やJava21での稼働も確認しています。
Java9の破壊的なAPI修正の影響で、オリジナルのKFCはJava9で動作しませんが、こちらのJARはそれに対する対処を含めています。

## 簡易メモ帳の例

以下のコードはKFCを利用した素朴なテキストエディタです。jbangで起動できるようにコメントを入れています。

[GIST/simpleKFC.java](https://gist.github.com/IwaoWatanabe/5df370bd1e28b7d6fe0ab44213c5d26a)

次のような画面が出現します。

<img width="266" height="244" alt="image" src="https://github.com/user-attachments/assets/ab55aed2-940e-4a32-a905-3d89c5e7361c" />

Windows環境では、日本語のインライン入力が可能となっています。

セキュリティ・アプリのポリシー設定とかで外部アプリの実行が遮断されていなければ、次のようにコマンドタイプすることで起動してきます。

```bash
jbang https://gist.github.com/IwaoWatanabe/5df370bd1e28b7d6fe0ab44213c5d26a
```

初回操作時には、このURLを信用するか確認してきます。1回だけ信用する、２回目以後も信頼する、キャンセルするのいずれかを選択します。
２回目以後も信頼するとすれば、以後はこの確認は行われません。

また、次のように alias を定義すると、URLのタイプの代わりに別名の指示（この場合は kedit) のタイプでよくなります。

```bash
jbang alias add --name kedit https://gist.github.com/IwaoWatanabe/5df370bd1e28b7d6fe0ab44213c5d26a
```
