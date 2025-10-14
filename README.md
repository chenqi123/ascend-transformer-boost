# Ascend Transformer Boost

## 🔥Latest News

- [2025/10] Ascend Transformer Boost项目首次上线。

## 🚀概述

Ascend Transformer Boost加速库（下文简称为ATB加速库）是[CANN](https://hiascend.com/software/cann) （Compute Architecture for Neural Networks）提供的是一款高效、可靠的加速库，基于华为Ascend AI处理器，专门为Transformer模型的训练和推理而设计。架构图如下：  
![架构图](docs/images/架构图.png)

## 🔍目录结构
```
ascend-transformer-boost
├── 3rdparty            //第三方依赖库文件夹
├── build               //可存放构建生成的文件
├── ci                  //持续集成相关的配置文件
├── docs                //文档文件
├── example             //算子调用示例代码，包含可直接运行的Demo
├── include             //存放公共头文件
├── ops_configs         //存放算子输入输出数据规格约束文件
├── ops_customize       //存放自定义操作相关的文件
├── output              //编译输出文件夹
├── scripts             //脚本文件存放目录
├── src                 //主体源代码目录
│   ├── atb
│   ├── kernels
│   │   ├── configs     //支持的配置说明
│   │   ├── include     //存放各算子的头文件
│   │   ├── kernels     //单算子存放目录
│   │   ├── lcal        //通信算子存放目录
│   │   ├── mixkernels  //融合算子存放目录
│   │   ├── tbe_adapter //TBE 适配器相关的源代码
│   │   └── CMakeLists.txt
│   ├── ops
│   │   ├── ops_common
│   │   ├── ops_infer   //推理OP
│   │   └── ops_train   //训练OP
│   ├── torch_atb       //与PyTorch相关的atb库文件
│   └── CMakeLists.txt
├── tests               //测试代码
└── torch_atb
```

## ⚡️快速入门

若您希望快速体验算子的调用和开发过程，请访问如下文档获取简易教程。
- [快速上手](docs/快速上手.md)：介绍了如何快速安装部署环境，以及编译ATB源码。
  
- [算子调用](docs/算子调用.md)：介绍调用算子的基本步骤，快速搭建环境，实现算子编译执行。
- [从开发一个简单算子开始](docs/从开发一个简单算子出发.md)：以简单的Add算子的增加为例，介绍了ATB算子开发的交付件和开发流程，适合新入门的选手。

## 📖学习教程

若您希望深入体验项目功能并修改算子源码，请访问如下文档获取详细教程。
- [编译与构建](docs/编译与构建.md)：介绍了更多的ATB编译命令。
- [开发指南](docs/开发指南.md)：以一个融合算子为例，详细介绍了ATB算子开发的流程，以及如何对算子进行功能、精度、性能测试。  
- [ATB日志与调试](docs/日志与调试.md)：介绍ATB的日志变量以及算子调试和调优方法，如DumpTensor、msProf等。
- [API文档](https://www.hiascend.com/document/detail/zh/CANNCommunityEdition/83RC1alpha002/API/ascendtbapi/ascendtb_01_0098.html)：介绍了ATB库的接口和相关术语。

## 📝相关信息

- [贡献指南](docs/贡献指南.md)
- [安全声明](SECURITY.md)
- [许可证](LICENSE)
