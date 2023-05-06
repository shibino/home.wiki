# 踏み台サーバの導入
 * 以下を実施し踏み台サーバを導入し、Webサーバへ直接sshできないようにする
   * パブリックサブネットに踏み台サーバを新規作成
   * WebサーバからカスタムAMIを作成
   * カスタムAMIからプライベートサブネットにWebサーバを作成

![](https://github.com/shibino/home/blob/main/wiki/image/AWS_AMI.png)

## Elastic IPの取得
 * EC2メニューの左メニューからElastic IPを選択し、"Elastic IP アドレスを割り当てる"をクリック
 * 以下を設定し、"割り当て"をクリック
   * ネットワークボーダーグループ : ap-northeast-1
   * パブリックIPv4アドレスプール : AmazonのIPv4アドレスプール
   * グローバル静的IPアドレス : 特になにもしない
   * タグ：以下3つ追加
     * Project : Test
     * Environment : Dev
     * Name : test-dev-eip-bastion

## EC2インスタンスの起動
 * EC2メニューの左メニューからEC2ダッシュボードを選択し、中ほどの"インスタンスを起動"をクリック
 * 以下を設定し、割り当てをクリック
   * 右部概要 - インスタンス数 : 1
   * 名前：test-dev-ec2-bastion
   * AMI : Amazon Linux 2023 AMI
   * アーキテクチャ : 64ビット（x86）
   * インスタンスタイプ : t2.micro
   * キーペア：先ほど作成したキーペア（test-dev-keypair）
   * ネットワーク設定
     * VPC : 先に作成したVPC(test-dev-vpc-web)
     * サブネット : 先に作成したpublicサブネット（test-dev-subnet-public-a）
     * パブリックIPの自動割り当て：無効化
     * ファイアウォール(セキュリティグループ) : セキュリティグループを作成する
     * セキュリティグループ名 : test-dev-sg-bastion
     * 説明 : test-dev-sg-bastion
     * セキュリティグループルール1:
       * タイプ : ssh
       * プロトコル : TCP
       * ポート範囲 : 22
       * ソースタイプ : 任意の場所
   * ストレージを設定
     * 1 × 8 Gib gp3
   * 高度な詳細は変更なし
 * インスタンスを表示をクリックし、一覧にインスタンスが表示されれば作成成功

## Elastic IPの紐づけ
 * EC2メニューの左メニューからElastic IPを選択し、"Elastic IP アドレスを割り当てる"をクリック
 * 一覧から先に作成したElastic IP(test-dev-eip-bastion)をチェックし、画面上部のアクション > Elastic IPアドレスの関連付けを選択
 * 以下を選択して、"関連付ける"をクリック
   * リソースタイプ : インスタンス
   * インスタンス : 先に作成したインスタンスを選択（test-dev-ec2-bastion）
   * プライベートIPアドレス : 選択できるものを選択
   * このElastic IPアドレスの再関連付けを許可する : チェック

## セキュリティグループ編集
 * EC2メニューの左メニューからセキュリティグループを選択し、以前作成したセキュリティグループ（test-dev-sg-webapp）にチェック
 * 下部に表示されるタブからインバウンドルールを選択し、インバウンドルールを編集をクリック
 * 登録済みのセキュリティグループルールIDを編集しようとすると警告が出るので、SSHの行をいったん削除する
 * 以下行を新規追加する
   * sshの設定を以下の通り編集する
   * タイプ : SSH
   * プロトコル : TCP
   * ポート範囲 : 22
   * ソース : カスタム
   * ソース : 先に作成したセキュリティグループ(test-dev-sg-bastion)
   * 説明 : 未入力
 * 編集完了したらルールを保存をクリック

## コンソールへのログイン確認
 * Webサーバへssh接続"できない"ことの確認
   * Windows Power Shellを起動し、以下コマンドを実行
     * ssh -i <キーペアファイルのフルパス> ec2-user@WebサーバのIPアドレス
     * ssh: connect to host 52.68.22.148 port 22: Connection timed out と表示される（外部ネットワークからのSSH接続を拒絶したため）
 * 踏み台サーバへssh接続できることの確認
   * Windows Power Shellを起動し、以下コマンドを実行
     * ssh -i <キーペアファイルのフルパス> ec2-user@踏み台サーバのIPアドレス
     * 初回は認証を求められるのでyesを選択
     * ec2-userで踏み台サーバにログインできていればOK
 * 踏み台サーバを経由してWebサーバへssh接続できることの確認
   * Windows Power Shellを起動し、以下コマンドを実行
     * ssh -L 10022:WebサーバのプライベートIPアドレス:22 -i <キーペアファイルのフルパス> ec2-user@踏み台サーバのIPアドレス
     * 踏み台サーバへのログインができるのを確認出来たらもう一つPower Shellを開き以下コマンドを実行
     * ssh -i <キーペアファイルのフルパス> ec2-user@localhost -p 10022
     * 初回は認証を求められるのでyesを選択
     * ec2-userでWebサーバにログインできていればOK
