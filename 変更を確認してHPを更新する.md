本リポジトリでは、プルリクエスト（以下、PR）をMergeする前に、最低1人（PRを立てた人以外）にレビューを承認（Approve）してもらう必要があります。

本記事では、PRをMergeする際の、レビューおよび承認の流れについて解説します。更新をしてくれた人が「レビューお願いします！」と言っていたら、本記事の手順に沿って、積極的に協力してあげましょう。
また、PRを立てた側も、この流れを理解して、スムーズに修正を適用できるようにしましょう。

## PRのレビュー
### 変更点を確認する
[PR一覧](https://github.com/nitmic/nitmic.club.nitech.ac.jp/pulls) から、対象のPRをクリックして開きます。

![PRの画面](https://github.com/nitmic/nitmic.club.nitech.ac.jp/wiki/img_howto/pull_request_1.webp)

恐らく建てられた直後にはこの画面になっていると思います。

`Review required`と、`Merging is blocked`という記述があります。この状態ではまだPRをMergeできません。

まず変更点を確認しましょう。上部にある`Files changed`をクリックすると、変更内容の一覧を示すページを開くことが出来ます。見終わったファイルは、`Viewed`にチェックを入れると折りたたまれます。

![変更点表示画面](https://github.com/nitmic/nitmic.club.nitech.ac.jp/wiki/img_howto/pull_request_change_1.webp)

問題がなければ、[Approveする](#Approveする) に進みましょう。

### 修正点・気になるところが見つかったとき
![気になる部分を選択](https://github.com/nitmic/nitmic.club.nitech.ac.jp/wiki/img_howto/pull_request_review_1.webp)

まず気になる部分を選択します。隣に「+」マークが出現するのでこれをクリックしましょう。そうすると、コメントの入力ができるようになります。修正案や気になる点をコメントで残しましょう。`Start a review`をクリックするとコメントが保存されます。（2件目以降は`Add review comment`となります。）

![変更の提案](https://github.com/nitmic/nitmic.club.nitech.ac.jp/wiki/img_howto/pull_request_review_2.webp)

修正内容を直接提案したい場合は、`Add a suggestion` ボタン（赤丸）を押してください。コメント入力欄に選択した部分の内容がコピーされます。これを編集してコメントすることで、修正案を提示することが出来ます。`Write`の隣にある`Preview`を押せば、自分が提案する変更点をわかりやすく表示してくれます。

![変更の提案](https://github.com/nitmic/nitmic.club.nitech.ac.jp/wiki/img_howto/pull_request_review_3.webp)

確認が終わったら、画面上部の`Finish your review`をクリックしましょう。レビューの終了をします。

このとき、終了処理の種類では`Comment`を選択します。`Approve`してしまうとそのままMergeできてしまうので、これは修正が特にないときに選択します。`Request changes`は変更に強制力が生まれてしまうため、NITMicホームページの運用上は使わなくて良いと思います。変更提案が受け入れ、あるいはDismissされるまで、誰かがPRを承諾したとしてもマージができなってしまうためです。

![requested change があると Merge できなくなる](https://github.com/nitmic/nitmic.club.nitech.ac.jp/wiki/img_howto/pull_request_blocked.webp)

↑こんなふうになります。ちなみにマージ阻止以外の機能差はありません。

レビューが済んだら、PRを立てた人に連絡し、レビュー内容の確認や修正をしてもらいましょう。

### (レビューされる側の人) レビュー結果を確認する
PRがApproveされなかったということは、何かしら修正したい点が見つかったということです。コメントを確認しましょう。

![レビュー内容の表示](https://github.com/nitmic/nitmic.club.nitech.ac.jp/wiki/img_howto/pull_request_reviewed_comment.webp)

このようにコメントが付いています。この画面において、上のコメントはレビュー全体に対するもので、下のコメントはREADME.mdの表示された部分に対するものです。

修正する場合は、該当するブランチのファイルを編集してコミットします。修正をした旨を`Reply...`のところにコメントしておくと親切です。

修正しない場合は、修正しない旨を`Reply...`のところにコメントしましょう。

修正するかしないかにかかわらず、内容に関する議論が終わったら`Resolve conversation`を必ずクリックしてください。Resolveされてない議論内容が残っているとMergeできません。

このコメント欄上で議論をしても良いですし、Discordなど他のツールで議論しても良いでしょう。他のツールで議論した場合は、議論の要点をこのコメントに書いてからResolvedとすると、後々の人の参考になるかもしれません。

![レビュー内容の表示](https://github.com/nitmic/nitmic.club.nitech.ac.jp/wiki/img_howto/pull_request_reviewed_suggested.webp)

このように変更を直接提案される場合もあります。

提案された変更をそのまま採用する場合は、`Commit suggestion`をクリックし、コミットメッセージを入力して`Commit changes`をクリックします。これで、通常と同じようにコミットが作成され、変更が適用されます。変更提案が複数ある場合は、`Files changed`タブに移動し、各提案箇所の`Add suggestion to batch`をクリックします。その後、画面上部の`Commit suggestions`をクリックし、まとめて1コミットにすることができます。

変更提案をそのまま採用しない場合は、コメントのみの場合と同様に処理しましょう。

いずれの場合も、`Resolve conversation`を押して議論を終了しましょう。

レビュー内容の確認がすべて終わったら、もう一度レビューしてもらい、`Approve`してもらいましょう。

## Approveする
PRの内容に特に修正すべき点がなければ、PRを承認（Approve）しましょう。`File changed`タブを開き、右上の`Review changes`をクリックします。ここで`Approve`を選択して`Submit review`を押せば、晴れてPRのMergeができるようになります。

![Mergeが可能なときの表示](https://github.com/nitmic/nitmic.club.nitech.ac.jp/wiki/img_howto/pull_request_approved.webp)

この表示になっていれば問題ありません。特に問題がなく、すぐに公開して良さそうであれば、`Squash and merge`をしましょう。

表示が`Pull request successfully merged and closed`になれば、正常にPRが`main`ブランチにMergeされています。数分後にはホームページが更新されていると思います。

お疲れ様でした！