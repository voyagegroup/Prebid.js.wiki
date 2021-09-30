本家リポジトリ
https://github.com/prebid/Prebid.js

Forkした社内リポジトリ
https://github.com/voyagegroup/Prebid.js

基本的には `prebid/Prebid.js` に変更を取り込むための運用がメインなので [CONTRIBUTING.md](https://github.com/voyagegroup/Prebid.js/blob/bid-strap/CONTRIBUTING.md) をよく読み、 `master` からブランチを切って、本家にPRを出しましょう。

## ブランチ運用方針

* `master`: 本家 `master` と同じHEADを示す（更新が追いついていない場合もあるので、その場合は本家のmasterに追従する）

## 社内の各プロダクトで　`voyagegroup/Prebid.js` を利用したい場合

* `master` は本家の `master` に常に追従するため、特定のタグや本家にマージしない変更を施したものを利用したい場合、プロダクト専用にブランチを切って運用している
    * 例) fluct社のプロダクトであるBidStrapでは `bid-strap` ブランチを切って利用している


