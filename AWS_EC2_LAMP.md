# EC2インスタンスでLAMP構成
 * AWS EC2インスタンスでLAMP構成を作成する。
 * 併せてWorkPressもインストールする。

![](https://github.com/shibino/home/blob/main/wiki/image/AWS_EC2_LAMP.png)

## yumのアップデート
 * EC2インスタンスにsshでログインし、以下コマンドを実行する。
   * sudo yum update -y

## Apacheインストール
 * 以下コマンドを実行
   * sudo yum install -y httpd
 * インストール完了確認のために以下コマンドを実行
   * systemctl status httpd
     * 初期状態は"inactive"である
 * 以下コマンドでApacheを起動
   * sudo systemctl start httpd
     * activeになっているのを確認
   * 出来たらEC2インスタンスに割り当てたElastic IPを指定してブラウザからアクセスしてみる
     * http://< Elastic IP >
       * It works!という画面が表示されたらApacheは起動している
 * 以下コマンドで自動起動設定をしておく
   * sudo systemctl enable httpd
 * 以下コマンドで自動起動設定確認
   * systemctl is-enabled httpd
     * enabledになっていたら設定OK

## MySQLインストール
 * Amazon Linux 2023の場合、以下手順でコマンド実行することでインストールできた
   * sudo dnf -y localinstall  https://dev.mysql.com/get/mysql80-community-release-el9-1.noarch.rpm
   * sudo dnf -y install mysql mysql-community-client
   * sudo yum install mysql mysql-devel mysql-server
 * インストール完了したら以下コマンドでバージョン確認
   * mysql --version
     * バージョン表示されたらインストールはOK
 * 以下コマンドでMySQLを起動
   * sudo systemctl start mysqld
 * 以下コマンドでMySQLの起動確認
   * systemctl status mysqld
     * activeになっていることを確認
 * 以下コマンドでMySQL初期パスワードを確認
   * sudo grep 'temporary password' /var/log/mysqld.log
     * 以下のようにパスワードが表示されるので確認しておく
       * A temporary password is generated for root@localhost: <初期パスワード>
   * 初期パスワードを用いてrootユーザでログインしてみる
     * mysql -u root -p
       * パスワードの入力を求められるので、上記初期パスワードを入力してログイン
       * ログイン出来るのを確認出来たらexitでログアウトする
 * 以下コマンドでMySQLのセットアップを実施する
   * mysql_secure_installation
     * Enter password for user root: 上記デフォルトパスワード
     * New password: 新しいパスワード
     * Re-enter new password: 上記新しいパスワード再入力
     * Change the password for root ? ((Press y|Y for Yes, any other key for No) : 未入力でエンター
     * Remove anonymous users? (Press y|Y for Yes, any other key for No) : y を入力してエンター
     * Disallow root login remotely? (Press y|Y for Yes, any other key for No) : y を入力してエンター
     * Remove test database and access to it? (Press y|Y for Yes, any other key for No) : y を入力してエンター
     * Reload privilege tables now? (Press y|Y for Yes, any other key for No) : y を入力してエンター
     * All done! と出たら設定OK
 * 新しいパスワードでログインしてみる
   * ログイン出来るのを確認出来たらexitでログアウトする
 * 以下コマンドで自動起動設定をしておく
   * sudo systemctl enable mysqld
 * 以下コマンドで自動起動設定確認
   * systemctl is-enabled mysqld
     * enabledになっていたら設定OK

## PHPインストール
 * 以下コマンドを実行してインストール
   * sudo dnf update -y
   * sudo dnf install php8.1 -y
 * バージョン確認
   * php -v
 * テストファイルを作成
   * /var/www/html 直下に phpinfo.php というファイルを作成する
   * sudo vi /var/www/html/phpinfo.php
   * 以下内容の1行を記載し保存
     * <?php phpinfo(); ?>
 * 以下コマンドでApacheを再起動
   * sudo systemctl restart httpd
 * ブラウザから以下URLにアクセス
   * http://< Elastic IP >/phpinfo.php
     * PHP情報ページが表示されたらインストールOK

## Appendex
 * ここまででLAMP構成はできているが、追加としてWordPressもインストールしてみる

## WordPressインストール
 * 以下コマンドでWordPress のダウンロード
   * wget https://wordpress.org/latest.tar.gz
 * 以下コマンドでダウンロードした WordPress の解凍
   * tar -xzf latest.tar.gz
 * 以下手順でMySQL にログインし、 WordPress 用のユーザーを作成する
   * mysql -u root -p
   * CREATE USER wordpress@localhost IDENTIFIED BY '<wordpressユーザ用パスワード>';
 * MySQL に WordPress 用のデータベース作成
   * CREATE DATABASE `wordpress-db`;
 * WordPress 用のユーザーにデータベースへのアクセス権限を付与
   * GRANT ALL PRIVILEGES ON `wordpress-db`.* TO wordpress@localhost;
 * 変更を有効化
   * FLUSH PRIVILEGES;
 * exitでMySQLからログアウト
 * 以下コマンドでWordPress の設定ファイルをコピーする
   * cp wordpress/wp-config-sample.php wordpress/wp-config.php
 * コピーした設定ファイルを編集
   * vi wordpress/wp-config.php
   * 以下項目を編集して保存
     * DB_NAME : wordpress-db
     * DB_USER : wordpress
     * DB_PASSWORD : <wordpressユーザ用パスワード>
 * 設定ファイル編集後、WordPressのファイル一式をApacheルートにコピー
   * sudo cp -r wordpress/* /var/www/html/
 * 以下コマンドで必要なライブラリをインストール
   * sudo dnf install -y php-fpm php-mysqli php-json php-devel
 * Apacheを再起動
   * sudo systemctl restart httpd

## WordPressインストール確認
 * 以下URLにWebブラウザからアクセス
   * http://< Elastic IP >/
 * 以下WordPressの初期設定をし、"Install WordPress"をクリック
   * Site Title : テスト用WordPress
   * Username : ユーザ名
   * Password : パスワード
   * Your Email : メールアドレス
   * Search engine visibility : チェック
 * Successと表示されたら"Log In"をクリック
 * 上記で設定したユーザ、パスワードでログインを実施
 * ダッシュボード画面が表示されたらインストール成功