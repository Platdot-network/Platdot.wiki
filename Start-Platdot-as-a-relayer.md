## 后端Relayer配置
### 1. 测试网络环境
Alaya、PlatON的测试网络采用官方提供的节点，[文档](https://forum.latticex.foundation/t/topic/4419)
Kusama、Polkadot的测试采用自行部署的测试网络




### 2. 见证人要求
服务器配置好go语言环境，能够运行PlatDot程序（Relayer进程），一个Relayer能续连接Alaya、PlatON、Kusama、Polkadot四个网络的见证人账户每个网络分别准备一个持有私钥的见证人账户修改Relayer进程的启动配置
### 3. 配置PlatDot进程（Relayer）运行环境
#### 3.1 安装Golang
1.下载Go语言环境




2.将下载的压缩包解压到/usr/local，在/usr/local/go中创建Go目录。
重要提示：此步骤将在解压之前删除位于/usr/local/go的先前安装(如果有)，请先备份所有数据，然后再继续。





3.添加 `/usr/local/go/bin` 到 `$PATH`




立即应用更改，只需生效配置，如`source~/.bashrc`

4.运行下列命令验证go环境是否安装完成




#### 3.2 安装 GCC




#### 3.3 从源安装PlatDot
1.下载PlatDot源码




2.编译PlatDot




编译完成后能在`./build/`目录下找到PlatDot可执行文件
3.验证是否编译成功




### 4. 编辑PlatDot启动配置
#### 4.1 安装cfgBuilder
进入PlatDot的目录，下载cfgBuilder源码



编译PlatDot



验证是否编译成功




#### 4.2 根据默认配置修改相应参数
共有四个网络需要配置，其中Alaya和PlatON需要配置，Kusama、Polkadot网络需要配置




















测试网络配置内容Alaya，PlatON见证人地址，合约地址Kusama,Polkadot见证人地址，多签地址Alaya,PlatON合约地址已经生成完毕，默认按照初始配置，不进行修改
Kusama，Polkadot多签地址需要等所有见证人准备完毕再生成，最后统一修改即可

##### 4.2.1 Alaya配置说明
![Alaya-relayer](https://cdn.jsdelivr.net/gh/RJman-self/resources@master/assets/1623214522476-1623214522474.png)缩放复制




















字段说明name不作改动chainId不作改动endpoint可根据情况添加同步节点bridge合约地址，部署后不作改动erc20Handler合约地址，部署后不作改动http不作改动prefixAlaya网络地址前缀，不作改动networkIdAlaya网络Id,不作改动relayers`填入Alaya网络的见证人账户地址`Alaya网络配置如上所述，只改动relayer地址即可

##### 4.2.2 PlatON配置说明
![PlatON-relayer](https://cdn.jsdelivr.net/gh/RJman-self/resources@master/assets/1623214552572-1623214552571.png)缩放复制
PlatON网络和Alaya网络相似，只改动relayers字段内容即可

##### 4.2.3 Kusama配置说明
![Kusama](https://cdn.jsdelivr.net/gh/RJman-self/resources@master/assets/1623157485690-1623157485687.png)缩放复制




















字段说明name不作改动chainId不作改动endpoint可根据情况添加同步节点multiSigAddress`多签地址，由见证人共同生成的地址，商定后统一填入`totalRelayer见证人数量，根据情况设定，不作改动multiSigThreshold多重签名阈值，根据情况设定，不作改动maxWeight不作改动relayers`填入Kusama网络的见证人账户地址`Kusama网络如上所述，只改动relayer地址和多签地址即可

##### 4.2.4 Polkadot配置说明
![polkadot](https://cdn.jsdelivr.net/gh/RJman-self/resources@master/assets/1623157510203-1623157510200.png)缩放复制
Polkadot网络和Kusama网络相似，只改动relayers和multiSigAddress字段内容即可

#### 4.2.5 生成Platdot运行配置
进入Platdot下的`platdot-deploy`目录



根据上述说明修改`RawConfig`根据`RawConfig`运行`cfgBuilder`生成运行配置`config.json`




按照如上方法生成的配置，能够独立运行作测试，但实际运行配置还需要修改运行配置中的relayerId、otherRelayer字段，这一点最后会统一商定，请根据最终配置运行

### 5. 根据运行配置运行PlatDot
启动PlatDot



上述结果会报错，因为启动Platdot进程需要连接到各个见证人账户，因此需要导入私钥并设定密码，生成`keystore`，启动时输入设定的密码连接见证人账户

导入私钥生成keystore文件导入你的Alaya/PlatON账户私钥，生成`.key`文件，可以在`/platdot/keystore`目录下看到



Alaya，PlatON网络的见证人如果用的是同样的私钥，导入一次即可

导入你的Kusama/Polkadot账户私钥，生成`.key`文件，可以在`/platdot/keystore`目录下看到




再次根据运行配置文件运行PlatDot



运行成功
