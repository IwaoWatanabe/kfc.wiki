[JBang](https://www.jbang.dev/download/)を利用して KFCの開発ができます。

私はまだ GitHub Packageとしての登録の仕方を知らないので、AzureDevOpsのArtifactsのリポジトリを利用した例となっています。

ソースコードの先頭部に次のコメントを入れてください。

```java
//JAVA 8
//COMPILE_OPTIONS -encoding UTF-8
//REPOS central,https://pkgs.dev.azure.com/iwaowatanabe/kt-learning/_packaging/OldVM/maven/v1
//DEPS jp.kyasu:kfc:1.2.0
```

この例では Java8を前提としていますが、Java11やJava21での稼働も確認しています。
Java9の破壊的なAPI修正の影響で、オリジナルのKFCはJava9で動作しませんが、こちらのJARはそれに対する対処を含めています。

