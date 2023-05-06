# NAT Gateway
 * NAT Gatewayを利用することで、プライベートサブネットからインターネットアクセスできるようにする

![](https://github.com/shibino/home/blob/main/wiki/image/AWS_NAT_Gateway.png)

## Elastic IPの取得
 * EC2メニューの左メニューからElastic IPを選択し、Elastic IP アドレスを割り当てるをクリック
 * 以下を設定し、割り当てをクリック
   * ネットワークボーダーグループ : ap-northeast-1
   * パブリックIPv4アドレスプール : AmazonのIPv4アドレスプール
   * グローバル静的IPアドレス : 特になにもしない
   * タグ：以下3つ追加
     * Project : Test
     * Environment : Dev
     * Name : test-dev-eip-natgw

## NAT Gateway作成
 * VPCメニューの左メニューからNATゲートウェイを選択し、NATゲートウェイを作成をクリック
 * 以下を入力し、"イメージを作成"をクリック
   * 名前: 適切な名前（test-dev-natgw-a）
   * サブネット: 以前作成したパブリックサブネット(test-dev-subnet-public-a)
   * 接続タイプ : パブリック
   * Elastic IP割り当てID：先に作成したElastic IP（test-dev-eip-natgw）
   * 追加設定 : なし
   * タグ：以下2つ追加
     * Project : Test
     * Environment : Dev  
 * 作成したてはステータスが"保留中"となる。しばらくすると作成完了し、"利用可能"に変わればOK

## Webサーバーサブネット用ルートテーブルの作成
 * VPCメニューの左メニューからルートテーブルを選択し、ルートテーブルを作成をクリック
 * 以下を入力し、ルートテーブルを作成をクリック
   * 名前: 適切な名前（test-dev-rt-protected）
   * サブネット: 以前作成したVPC(test-dev-vpc-web)
   * タグ：以下2つ追加
     * Project : Test
     * Environment : Dev  
 * 作成できた画面下部のルートタブ > ルートを編集をクリック
 * ルートを追加ボタンをクリックし、以下を設定の上変更を保存をクリック
   * 送信先: 0.0.0.0/0
   * ターゲット: 先に作成したNATゲートウェイ（test-dev-natgw-a）
 * 画面下部のサブネットの関連付けタブ > サブネットの関連付けを編集をクリック
 * 以下２つを選択し、関連付けを保存をクリック
   * test-dev-subnet-protected-a
   * test-dev-subnet-protected-c

## 設定の確認
 * 以下の手順で踏み台サーバからプロテクテッドサブネットに作成したEC2インスタンスにssh アクセス
   * ssh -L 10023:プロテクテッドサーバのプライベートIPアドレス:22 -i <キーペアファイルのフルパス> ec2-user@踏み台サーバのIPアドレス
   * 踏み台サーバへのログインができるのを確認出来たらもう一つPower Shellを開き以下コマンドを実行
   * ssh -i <キーペアファイルのフルパス> ec2-user@localhost -p 10023
   * ssh -i C:\work\dev\keypair\test-dev-keypair.pem ec2-user@localhost -p 10023
   * 以下コマンドで外部ネットワークにアクセスできることが確認できればOK
     * curl https://google.com
