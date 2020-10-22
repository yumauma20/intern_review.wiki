
https://qiita.com/ayasamind/items/abadb9737e9d6480806b
ここらへんの初期設定いりそう

composerでこちらのプラグインをインストールします。

$ php composer.phar require tymon/jwt-auth 1.0.0-rc3
jwt-authのドキュメントに従って、初期設定をしていきます。

$ php artisan vendor:publish --provider="Tymon\JWTAuth\Providers\LaravelServiceProvider"
$ php artisan jwt:secret