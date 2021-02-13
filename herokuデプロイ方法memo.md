# herokuデプロイ方法memo

- エラー文
>Mixed Content: The page at 'https://intern-review.herokuapp.com/' was loaded over HTTPS, but requested an insecure script 'http://intern-review.herokuapp.com/js/app.js'. This request has been blocked; the content must be served over HTTPS.
intern-review.herokuapp.com/:11 Mixed Content: The page at 'https://intern-review.herokuapp.com/' was loaded over HTTPS, but requested an insecure stylesheet 'http://intern-review.herokuapp.com/css/app.css'. This request has been blocked; the content must be served over HTTPS.
intern-review.herokuapp.com/:1 Mixed Content: The page at 'https://intern-review.herokuapp.com/' was loaded over HTTPS, but requested an >insecure stylesheet 'http://intern-review.herokuapp.com/css/app.css'. This request has been blocked; the content must be served over HTTPS.

~httpでAPI読んでるからだめかも~

URL的にやっぱり違うかも

## 参考記事
https://qiita.com/ProjectEuropa/items/db71aa5658333abf967f

https://qiita.com/fujiab/items/ca79dabad06bbd75ba39

>3-2 herokuにデプロイする(master以外のブランチにいる時)
>
>`$ git push heroku <現在いるブランチ名>:master`

## asset配下のやつらがビルドされてないのが原因？？？
