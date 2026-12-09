# Hello Java

標準出力に表示する Hello World と、Swing のウィンドウに表示する Hello World がある。

## 標準出力版を JVM で実行

### ソースファイルを直接実行

```text
java HelloConsole.java
```

### コンパイルして実行

```text
javac -d out/classes HelloConsole.java
java -cp out/classes HelloConsole
```

### JAR を作って実行

```text
javac -d out/classes HelloConsole.java
jar --create --file out/HelloConsole.jar --main-class HelloConsole -C out/classes HelloConsole.class
java -jar out/HelloConsole.jar
```

## jpackage で標準出力版をパッケージ化

配布先と同じ OS で JDK 21 以降を使ってビルドする。配布するフォルダーは `out/jpackage/HelloConsole`。Java ランタイムもこのフォルダーに入る。[jpackage のパッケージ形式](https://docs.oracle.com/en/java/javase/25/jpackage/packaging-overview.html)

### JAR を作成

```text
javac -d out/jpackage-input HelloConsole.java
jar --create --file out/jpackage-input/HelloConsole.jar --main-class HelloConsole -C out/jpackage-input HelloConsole.class
```

### Linux でビルドして実行

```sh
jpackage --type app-image --name HelloConsole --input out/jpackage-input --main-jar HelloConsole.jar --add-modules java.base --dest out/jpackage
./out/jpackage/HelloConsole/bin/HelloConsole
```

### Windows でビルドして実行

```bat
jpackage --type app-image --name HelloConsole --input out/jpackage-input --main-jar HelloConsole.jar --add-modules java.base --dest out/jpackage --win-console
out\jpackage\HelloConsole\HelloConsole.exe
```
