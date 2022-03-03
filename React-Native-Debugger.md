### リポジトリ
https://github.com/jhen0409/react-native-debugger

# React Native Debugger インストール

### インストール

1. Homebrewをインストール
```
$ /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
```
<br />

2. Homebrewのバージョンを確認する
```
$ brew -v
Homebrew 3.3.10
Homebrew/homebrew-core (git revision 531c5269263; last commit 2022-01-13)
Homebrew/homebrew-cask (git revision dd2bc9a030; last commit 2022-01-13)
```
<br />

3. React Native Debuggerをインストールする  
&nbsp;  
Homebrewのバージョンによってインストールコマンドが異なるため、  
自身のバージョンによってコマンドを選択して実行する。  
&nbsp;  
Homebrewバージョン < Homebrew 2.6.0 の場合
```
$ brew update && brew install --cask react-native-debugger
```

　　 Homebrewバージョン　>= Homebrew 2.6.0 の場合
```
$ brew install --cask react-native-debugger
```
<br />

4. React Native Debugger.app が自動で `/applications/`に置かれる

# React Native Debugger 設定
### デバッガー起動時の初期設定ポートを変更

1. プロジェクトで Expo Server を起動する際のポートを確認  
&nbsp;  
プロジェクトから`.expo/packager-info.json/`を開く
<br />

2. `expoServerPort`の値を確認する
```
{
  "devToolsPort": 19002,
  "expoServerPort": 19000,
  "packagerPort": 19000
}
```
<br />

3. React Native Debugger起動時のデフォルトポートを変更  
&nbsp;  
React Native Debuggerを起動して、メニューバーから「Open Config File」を選択  
&nbsp;  
`.rndebuggerrc`ファイルが開くので、`defaultRNPackagerPorts`の値を`expoServerPort`の値に変更する
```
// RNDebugger will open debugger window with the ports when app launched
defaultRNPackagerPorts: [19000],
```
