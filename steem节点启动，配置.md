# 节点启动
1. 代码下载 [steem下载地址](https://github.com/steemit/steem)
2. 必要依赖库下载安装
``` 
    apt-get update && \
    apt-get install -y \
        autoconf \
        automake \
        autotools-dev \
        bsdmainutils \
        build-essential \
        cmake \
        doxygen \
        gdb \
        git \
        libboost-all-dev \
        libyajl-dev \
        libreadline-dev \
        libssl-dev \
        libtool \
        liblz4-tool \
        ncurses-dev \
        pkg-config \
        python3 \
        python3-dev \
        python3-jinja2 \
        python3-pip \
        nginx \
        fcgiwrap \
        awscli \
        jq \
        wget \
        virtualenv \
        gdb \
        libgflags-dev \
        libsnappy-dev \
        zlib1g-dev \
        libbz2-dev \
        liblz4-dev \
        libzstd-dev \
    git clone https://github.com/steemit/steem.git
    cd steem
    git submodule update --init --recursive 
    mkdir build
    cd build
    cmake \
        -DCMAKE_BUILD_TYPE=Release \
        -DBUILD_STEEM_TESTNET=ON \
        -DLOW_MEMORY_NODE=OFF \
        -DCLEAR_VOTES=ON \
        -DSKIP_BY_TX_ID=ON \
        -DENABLE_MIRA=ON \
        .. 
    sudo make -j$(nproc) steemd
    sudo make -j$(nproc) cli_wallet  #steem自带的命令行钱包
    sudo make -j$(nproc) get_dev_key #用于生成公私钥对的工具
```
3. 启动
```
    cd steem 
    mkdir data
    ./build/programs/steemd/steemd --data-dir ./data 
```
data文件夹存放数据，以及配置文件，首次启动会自动在该文件夹下生成配置文件`config.ini`,每项参数的意义，参照本项目data文件夹下的config.ini
官方代码下载完成后无法挖矿，因为在/steem/libraries/protocal/include/steem/protocol/config.hpp中原始代码
`#define STEEM_INIT_PRIVATE_KEY                (fc::ecc::private_key::regenerate(fc::sha256::hash(std::string("init_key"))))`该行表示使用"init_key"作为账户名，生成私钥，但是
`#define STEEM_INIT_MINER_NAME                 "initminer"`表明，默认的矿工的账户名为initminer,因此公私钥与账户名不匹配，无法挖矿，因此需要对代码中的公私钥进行修改，此时可使用`get_dev_key initminer "" 生成可用公私钥对,并使用一下代码替换原代码
```
#define STEEM_INIT_PRIVATE_KEY                (fc::ecc::private_key::regenerate(fc::sha256::hash(std::string("initminer2"))))
#define STEEM_INIT_PUBLIC_KEY_STR             (std::string("TST8QQ8wVz44d4AMPK5YYa7ZoKvXHccm8KqDrRvHSDgwJUG1Sf2wA"))
#define STEEM_INIT_MINER_NAME                 "initminer2"
```
如要改变默认矿工名称则需将上述代码中的initminer2替换，并将公钥替换
重新编译代码，`cd build  sudo make -j$(nproc) steemd`

设置应分叉需要的节点数，单节点时可设置为1，
`#define STEEM_HARDFORK_REQUIRED_WITNESSES     2 // 17 of the 21 dpos witnesses (20 elected and 1 virtual time) required for hardfork. This guarantees 75% participation on all subsequent rounds.`

启动前需配置config.ini文件：
```
plugin =   该节点启动的插件
shared-file-size = 12G   避免区块数据占用大量空间
webserver-http-endpoint = 101.76.219.253:8090 可使用http链接的端口
webserver-ws-endpoint =101.76.219.253:8091 可使用webserver链接的端口
witness = 矿工名
private-key 矿工的私钥
required-participation = 0 单节点可挖矿
```
启动：`./build/programs/steemd/steemd --data-dir ./data`,现在可正常挖矿

创建账户需要通过cli_wallet
