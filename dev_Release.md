# リリース手順

* nbmバイナリを作成する
* タグをつける
```
$ git tag -a v1.0.0 -m "my first release"
```
* tagをpushする
```
$ git push --tags
```
* githubのリリースページに移動
* ReleasesとTagsにpushしたtagが表示されていることを確認する
* Tagsのタブに移動
* 「Add release notes」をクリック
* タイトルと説明を入れる
* バイナリをテキストエリアの下の方にdrag&drop
* 「Publish release」ボタンを押す
* Releasesのタブで、リリース物がダウンロードできるようになる

