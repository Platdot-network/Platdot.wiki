
# 从源码更新
## 首先进入Platdot目录
```shell
cd Platdot/
```

## 获取最新的Platdot代码
```shell
git pull https://github.com/Platdot-network/Platdot main
```

## 编译最新的Platdot可运行程序
```shell
make build
```

## 运行Platdot
```shell
./build/platdot --config config1.json
```

**注意**：配置文件中的endpoint可能会有变动
Polka的endpoint第一个已经无法使用，将最后一个放到第一去用,再运行Platdot
![config.json](https://cdn.jsdelivr.net/gh/hacpy/PictureBed@master/Document/16377444459851637744445958.png)
