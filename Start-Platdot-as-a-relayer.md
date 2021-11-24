# PlatDot

## 后端Relayer配置

### 1. 测试网络环境

Alaya、PlatON的测试网络采用官方提供的节点，[文档](https://forum.latticex.foundation/t/topic/4419)

Kusama、Polkadot的测试采用自行部署的测试网络

```json
"Alaya-testnet": "ws://devnetchainx.alaya.network",
"Platon-testnet": "ws://devnetchainx.platon.network",
"Kusama-testnet": "wss://supercube.pro",
"Polkadot-testnet": "wss://dot.supercube.pro",
```

### 2. 见证人要求

1. 服务器配置好go语言环境，能够运行PlatDot程序（Relayer进程），一个Relayer能续连接Alaya、PlatON、Kusama、Polkadot四个网络的见证人账户
2. 每个网络分别准备一个持有私钥的见证人账户
3. 修改Relayer进程的启动配置

### 3. 配置PlatDot进程（Relayer）运行环境

#### 3.1 安装Golang

1.下载Go语言环境

```powershell
wget https://golang.org/dl/go1.16.2.linux-amd64.tar.gz
```

2.将下载的压缩包解压到/usr/local，在/usr/local/go中创建Go目录。

> 重要提示：此步骤将在解压之前删除位于/usr/local/go的先前安装(如果有)，请先备份所有数据，然后再继续。

```powershell
sudo rm -rf /usr/local/go && sudo tar -C /usr/local -xzf go1.16.2.linux-amd64.tar.gz
```

3.添加 `/usr/local/go/bin` 到 `$PATH`

```powershell
export PATH=$PATH:/usr/local/go/bin
```

> 立即应用更改，只需生效配置，如`source~/.bashrc`

4.运行下列命令验证go环境是否安装完成

```powershell
go version
```

#### 3.2 安装 GCC

```powershell
sudo apt update
sudo apt install build-essential
gcc --version
```

#### 3.3 从源安装PlatDot

1.下载PlatDot源码

```sh
sudo apt install git
git clone https://hub.fastgit.org/Platdot-network/Platdot.git
# 或 git clone https://github.com/Platdot-network/Platdot.git
```

2.编译PlatDot

```powershell
cd Platdot && make build
```

编译完成后能在`./build/`目录下找到PlatDot可执行文件

3.验证是否编译成功

```powershell
./build/platdot --version
# 目前使用v1.0.9版本，请检查版本是否一致
```

### 4. 编辑PlatDot启动配置

#### 4.1 安装cfgBuilder

1. 进入PlatDot的目录，下载cfgBuilder源码
   ```powershell
   cd Platdot
   git clone https://hub.fastgit.org/Platdot-network/platdot-deploy.git
   ```
2. 编译PlatDot
   ```sh
   cd platdot-deploy && make build
   ```
3. 验证是否编译成功
   ```sh
   ./build/cfgBuilder -h
   ```

#### 4.2 根据默认配置修改相应参数

共有四个网络需要配置，其中Alaya和PlatON需要配置，Kusama、Polkadot网络需要配置

|测试网络|配置内容|
|:--:|:--:|
|Alaya，PlatON|见证人地址，合约地址|
|Kusama,Polkadot|见证人地址，多签地址|

> Alaya,PlatON合约地址已经生成完毕，默认按照初始配置，不进行修改
> 
> Kusama，Polkadot多签地址需要等所有见证人准备完毕再生成，最后统一修改即可

##### 4.2.1 Alaya配置说明

![Alaya-relayer](https://cdn.jsdelivr.net/gh/RJman-self/resources@master/assets/1623214522476-1623214522474.png)

|字段|说明|
|--|--|
|name|不作改动|
|chainId|不作改动|
|endpoint|可根据情况添加同步节点|
|bridge|合约地址，部署后不作改动|
|erc20Handler|合约地址，部署后不作改动|
|http|不作改动|
|prefix|Alaya网络地址前缀，不作改动|
|networkId|Alaya网络Id,不作改动|
|relayers|`填入Alaya网络的见证人账户地址`|

> Alaya网络配置如上所述，只改动relayer地址即可

##### 4.2.2 PlatON配置说明

![PlatON-relayer](https://cdn.jsdelivr.net/gh/RJman-self/resources@master/assets/1623214552572-1623214552571.png)

> PlatON网络和Alaya网络相似，只改动relayers字段内容即可

##### 4.2.3 Kusama配置说明

![Kusama](https://cdn.jsdelivr.net/gh/RJman-self/resources@master/assets/1623157485690-1623157485687.png)

|字段|说明|
|--|--|
|name|不作改动|
|chainId|不作改动|
|endpoint|可根据情况添加同步节点|
|multiSigAddress|`多签地址，由见证人共同生成的地址，商定后统一填入`|
|totalRelayer|见证人数量，根据情况设定，不作改动|
|multiSigThreshold|多重签名阈值，根据情况设定，不作改动|
|maxWeight|不作改动|
|relayers|`填入Kusama网络的见证人账户地址`|

> Kusama网络如上所述，只改动relayer地址和多签地址即可

##### 4.2.4 Polkadot配置说明

![polkadot](https://cdn.jsdelivr.net/gh/RJman-self/resources@master/assets/1623157510203-1623157510200.png)

> Polkadot网络和Kusama网络相似，只改动relayers和multiSigAddress字段内容即可

#### 4.2.5 生成Platdot运行配置

1. 进入Platdot下的`platdot-deploy`目录
   ```sh
   cd platdot-deploy
   ```
2. 根据上述说明修改`RawConfig`
3. 根据`RawConfig`运行`cfgBuilder`生成运行配置`config.json`
   ```sh
   # 在上级目录Platdot中生成config1.json，这就是可运行配置
   ./build/cfgBuilder RawConfig.json ../
   ```

> 按照如上方法生成的配置，能够独立运行作测试，但实际运行配置还需要修改运行配置中的relayerId、otherRelayer字段，这一点最后会统一商定，请根据最终配置运行

### 5. 根据运行配置运行PlatDot

1. 启动PlatDot
   ```sh
   # 进入Platdot目录
   cd Platdot
   # 运行platodot, --config指定运行配置
   ./build/platdot --config ./config1.json
   ```
   > 上述结果会报错，因为启动Platdot进程需要连接到各个见证人账户，因此需要导入私钥并设定密码，生成`keystore`，启动时输入设定的密码连接见证人账户
2. 导入私钥生成keystore文件
   - 导入你的Alaya/PlatON账户私钥，生成`.key`文件，可以在`/platdot/keystore`目录下看到
   ```powershell
   ./build/platdot accounts import --privateKey "your-private-key" --secp256k1
   # 如果不希望显式输入私钥，可以输入如下命令导入
   ./build/platdot accounts import --privateKey manual --secp256k1
   ```
   > Alaya，PlatON网络的见证人如果用的是同样的私钥，导入一次即可
   - 导入你的Kusama/Polkadot账户私钥，生成`.key`文件，可以在`/platdot/keystore`目录下看到
   ```powershell
   ./build/platdot accounts import --privateKey "your-private-key" --sr25519
   # 如果不希望显式输入私钥，可以输入如下命令导入
   ./build/platdot accounts import --privateKey manual --sr25519
   ```
3. 再次根据运行配置文件运行PlatDot
   ```sh
   ./build/platdot --config config1.json
   ```
4. 运行成功