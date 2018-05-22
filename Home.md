Welcome to the dongri wiki!

# ビルド方法
Ubuntu14でのdongriサーバーのビルド方法

```
sudo apt-get update
sudo apt-get install git build-essential pkg-config libtool autoconf libdb++-dev libboost-all-dev libevent-dev libssl-dev
git clone https://github.com/dongriproject/dongri.git
ACLOCAL_PATH=/usr/share/aclocal ./autogen.sh
./configure --enable-cxx --disable-shared --with-pic --prefix=$HOME/local --with-incompatible-bdb
make
make install
```

※ この例ではPREFIXを $HOME/local に指定して作業ユーザーのディレクトリ内で完結するようにしています。PREFIXは運用環境により各自調整してください。

----
## Virtual環境でメモリが足りなければswapの追加
AWSやVirtual Boxで libbitcoin_server_a-init.o 近辺でメモリー不足によりビルドエラーが起きる事がある
```
> sudo su -
# dd if=/dev/zero of=/swapfile bs=1M count=1024
# chmod 600 /swapfile
# mkswap /swapfile
# swapon /swapfile
# vi /etc/fstab
/swapfile                                 swap                    swap    defaults        0 0
```

## 設定ファイルを設置
```
> mkdir $HOME/local/dongri
> vi $HOME/local/dongri/dongri.conf
-----------------------------
server=1
rpcuser=<admin>
rpcpassword=<adminpass>
rpcallowip=127.0.0.1
rpcport=8332
port=9402
gen=0
-----------------------------
```

## デーモン起動
```
> $HOME/local/bin/dongrid -datadir=$HOME/local/dongri --daemon --debug
```

## 動作確認
```
> $HOME/local/bin/dongri-cli -datadir=$HOME/local/dongri getblockchaininfo
これで以下のようなJSONが返ってくれば動作OKです。
{
  "chain": "main",
  "blocks": 0,
  "headers": 20,
  "bestblockhash": "039bcb0e9c9540be6dc0e62b9eb6dfa838293a78d16f097b86415e4a932e90ec",
  "difficulty": 0.000244140625,
  "mediantime": 1388479472,
  "verificationprogress": 1.751465569071488e-07,
  "chainwork": "0000000000000000000000000000000000000000000000000000000000100010",
  "pruned": false,
  "softforks": [
    (略)
  }
}
```

## うまくいかない場合
$HOME/local/dongri/debug.log を参照してください。わからない場合はエラー箇所を添えてIssueかDiscordへご連絡ください。

## デーモンの終わらせ方
```
killall dongrid
```
もしくは
```
ps ax |grep dongrid
kill -TERM <PID>
```

# CentOS7でのビルド
```
sudo yum -y install git autoconf automake libtool zlib-devel openssl-devel libevent-devel gcc-c++ libdb-devel libdb-cxx-devel boost-devel epel-release libdb4-devel libdb4-cxx-devel
mkdir work && cd work
git clone https://github.com/dongriproject/dongri.git
cd dongri
./autogen.sh
./configure --enable-cxx --disable-shared --with-pic --prefix=$HOME/local --with-incompatible-bdb
make
make install
```
