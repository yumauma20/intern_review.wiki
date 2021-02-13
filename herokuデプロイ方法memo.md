# # herokuデプロイ方法memo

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

masterブランチにdeveloyブランチをマージして`npm run dev`うったら下記のエラーは無くなった

>ERROR in ./resources/js/asset/404notfound.png
Module build failed (from ./node_modules/img-loader/index.js):
Error: ENOENT: no such file or directory, open '/var/www/resources/js/asset/404notfound.png'
 @ ./resources/js/pages/NotFoundPage.js 41:13-48
 @ ./resources/js/components/App.js
 @ ./resources/js/app.js
 @ multi ./resources/js/app.js ./resources/sass/app.scss
ERROR in ./resources/js/asset/headericon.png
Module build failed (from ./node_modules/img-loader/index.js):
Error: ENOENT: no such file or directory, open '/var/www/resources/js/asset/headericon.png'
 @ ./resources/js/components/Header.js 55:13-47
 @ ./resources/js/pages/MainPage.js
 @ ./resources/js/components/App.js
 @ ./resources/js/app.js
 @ multi ./resources/js/app.js ./resources/sass/app.scss
ERROR in ./resources/js/asset/profileImg.png
Module build failed (from ./node_modules/img-loader/index.js):
Error: ENOENT: no such file or directory, open '/var/www/resources/js/asset/profileImg.png'
 @ ./resources/js/components/MyInfoCard.js 103:13-47
 @ ./resources/js/pages/MyPage.js
 @ ./resources/js/components/App.js
 @ ./resources/js/app.js
>@ multi ./resources/js/app.js ./resources/sass/app.scss

### これか？　
- エラー発生位置的にassetあたりがあやしい
https://qiita.com/e_tyubo/items/c25df0c545b1af8494c7 

### とりあえずmasterブランチは本番運営したいから、デプロイ系のやつやる時は今後はmasterをいじっていく