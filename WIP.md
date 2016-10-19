# モバイル研修のいろいろ

## Alcatraz入れる

```
$ curl -fsSL https://raw.githubusercontent.com/supermarin/Alcatraz/deploy/Scripts/install.sh | sh
``` 

### 入れたプラグイン

- AutoIndentWithSpace
- GitDiff
- KZLinkedConsole
- XcodeColors
- XVim

### テーマ設定

- Theme: Solarized Dark
- Font: Rectry Diminished Regular 16  

### Load bundle skippしてもうた

``` 
$ defaults delete com.apple.dt.Xcode DVTPlugInManagerNonApplePlugIns-Xcode-<xcodeのバージョン>
```

↑であかんときは↓

```
$ defaults read /Applications/Xcode.app/Contents/Info DVTPlugInCompatibilityUUID
$ find ~/Library/Application\ Support/Developer/Shared/Xcode/Plug-ins -name Info.plist | xargs -IFILE defaults write FILE DVTPlugInCompatibilityUUIDs -array-add <上のコマンドででたUID>
```

### Carthage入れる

- [Carthageを使ってビルド時間を短縮しよう](http://qiita.com/yutat93/items/97fe9bc2bf2e97da7ec1)
  - コマンドは`carthage update --platform iOS`

### チーム開発

- storybordは一緒に編集しない
- [mergepbx](https://github.com/simonwagner/mergepbx): projectファイルをいい感じにしてくれるっぽい

### その他

- [複数のViewController](http://swiftfe0.hatenablog.com/entry/2016/07/22/235638)
- [開発が爆速になるSwift用Xcodeプラグインをまとめてみた](http://qiita.com/tattn/items/238b2b813be16f830bd4)
- [ビルド時間の対策](http://techblog.timers-inc.com/entry/2016/07/06/183632)
- [画像キャッシュ](http://qiita.com/Masaaki/items/231b1f6226c807a658bf)
- [2016年 新規iOSアプリ開発で採用した技術・プロセス](http://techblog.lclco.com/entry/2016/08/25/161201)