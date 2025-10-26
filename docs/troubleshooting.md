# トラブルシューティング

私が遭遇したエラーと解決法をできるだけ詳しく書きます

## AndroidStudioでのエラー

### 拡張機能`Git Link`を導入しているが、クローン時にgitが存在しないとのエラーになる

<img src="image.png" alt="コックピット" width="600">

私はすでに解決済みなので灰色で表示されていますが、このエラーメッセージの構成ボタンを押すと、このような画面が開きます。

<img src="スクリーンショット 2025-10-26 153010.png" alt="コックピット" width="600">

この画面で、現在赤色の表示されている`C:\Users`というパスを選択し、上部のマイナスボタンを押すと削除できます。  
削除後適応、OKを押すと解決します。  
クローン時に陥るエラーのようですが、実害は感じませんでした。

### 拡張機能`Git Link`を導入しているが、フェッチが失敗し何度もログインを求められる

<img src="images/fetch.png" alt="コックピット" width="600">

このエラーはGitHubのレポジトリのURLが正しく指定できて異なことが問題です。
以下のコマンドを実行してください。

```powershell
# 例: GitHub上のリポジトリ名が S320-BackP だった場合
$correct_url = "https://github.com/tbt-densou/S320-BackP.git"

# リモートURLを修正（リモート名が origin の場合）
git remote set-url origin $correct_url

# 修正されたか確認
git remote -v
```

注意点として、一つ目のコマンドで指定するURLは、GitHubレポジトリのURLそのものではなく、Codeボタンを押しHTTPS欄に表示される、以下の写真のものです。  
このURLは通常のURLの後ろに.gitがついたもので、これで行わないと失敗します。  
成功すると、Gitとの連携画面になるので、同意すれば成功です。

<img src="images/git-url-loc.jpg" alt="コックピット" width="600">

このエラーが出ている場合は、数分おきにGitHubのログインを求められ、非常に面倒です。  
早急に解決するようにしましょう。