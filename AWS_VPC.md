# VPC環境構築
 * 新規にAWS上にVPC環境を作成する構成は下図のように1VPC、2アベイラビリティゾーン、3サブネットの構成とする

![](https://github.com/shibino/home/blob/main/wiki/image/AWS_VPC.png)

 
## VPC作成
 * マネージメントコンソールの上部検索ボックスに"VPC"と入力してVPCメニューを選択
 * VPCを選択、VPCを作成ボタンをクリック
 * 以下を設定し、VPCを作成ボタンをクリック
   * 作成するリソース：VPCのみ
   * 名前タグ：適切な名前(例.test-dev-vpc-web)
   * IPv4 CIDRブロック：IPv4 CIDRの手動入力
   * IPv4 CIDR：10.0.0.0/16
   * IPv6 CIDRブロック：ブロックなし
   * テナンシー：デフォルト
   * タグ：以下2つ追加
     * Project : Test
     * Environment : Dev

## サブネット
 * VPCメニューの左メニューからサブネットを選択し、サブネットを作成をクリック
 * 以下を設定し、サブネットを作成をクリック
   * VPC ID : 先ほど作成したVPC(test-dev-vpc-web)
   * サブネット1
     * サブネット名 : test-dev-subnet-public-a
     * アベイラビリティゾーン : アジアパシフィック（東京）ap-northeast-1a
     * IPv4 CIDRブロック : 10.0.0.0/24
     * タグ：以下2つ追加
       * Project : Test
       * Environment : Dev
   * サブネット1同様に以下を追加(タグはすべて同じ値)
   * サブネット2
     * サブネット名 : test-dev-subnet-public-c
     * アベイラビリティゾーン : アジアパシフィック（東京）ap-northeast-1c
     * IPv4 CIDRブロック : 10.0.1.0/24
   * サブネット3
     * サブネット名 : test-dev-subnet-protected-a
     * アベイラビリティゾーン : アジアパシフィック（東京）ap-northeast-1a
     * IPv4 CIDRブロック : 10.0.10.0/24
   * サブネット4
     * サブネット名 : test-dev-subnet-protected-c
     * アベイラビリティゾーン : アジアパシフィック（東京）ap-northeast-1c
     * IPv4 CIDRブロック : 10.0.20.0/24
   * サブネット5
     * サブネット名 : test-dev-subnet-private-a
     * アベイラビリティゾーン : アジアパシフィック（東京）ap-northeast-1a
     * IPv4 CIDRブロック : 10.0.100.0/24
   * サブネット6
     * サブネット名 : test-dev-subnet-private-c
     * アベイラビリティゾーン : アジアパシフィック（東京）ap-northeast-1c
     * IPv4 CIDRブロック : 10.0.200.0/24

## インターネットゲートウェイ
 * VPCメニューの左メニューからインターネットゲートウェイを選択し、インターネットゲートウェイの作成をクリック
 * 以下を設定し、サブネットを作成をクリック
   * 名前タグ : test-dev-igw-web
   * タグ：以下2つ追加
     * Project : Test
     * Environment : Dev
 * 作成成功したら表示される成功バーのVPCへアタッチボタンをクリック
 * 使用可能なVPCから、作成したVPC (test-dev-vpc-web)を選択し、インターネットゲートウェイのアタッチをクリック

 ## ルートテーブル
 * VPCメニューの左メニューからルートテーブルを選択し、ルートテーブルを作成をクリック
 * 以下を設定し、ルートテーブルを作成をクリック
   * 名前タグ : test-dev-rt-web
   * VPC : 作成したVPC (test-dev-vpc-web)を選択
   * タグ：以下2つ追加
     * Project : Test
     * Environment : Dev
 * 作成完了後、ルートテーブル詳細下部のルートタブからルートを編集ボタンをクリック
 * ルートを追加ボタンをクリックし、以下行を追加してから変更を保存をクリック
   * 送信先 : 0.0.0.0/0
   * ターゲット : 先ほど作成したインターネットゲートウェイ（test-dev-igw-web）
 * ルートテーブル詳細下部のサブネットの関連付けを選択し、サブネットの関連付けを編集をクリック
 * 以下２つのサブネット行をチェックし、関連付けを保存をクリック
   * サブネット1(test-dev-subnet-public-a)
   * サブネット2(test-dev-subnet-public-c)
