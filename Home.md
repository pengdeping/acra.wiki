Welcome to the acra wiki!

[ACRA功能介绍与分析](https://blog.csdn.net/vshuang/article/details/88744929)
https://blog.csdn.net/vshuang/article/details/88744929

ACRA概述
介绍
在Android开源库和开源项目一文中，介绍了不少开源项目。其中ACRA是一个Android平台程序崩溃信息收集的开源库，用于嵌入到Android Project中，当该程序崩溃的时候ACRA能够在进程彻底结束前收集崩溃状态时的该应用和设备的各种信息，生成崩溃报告，保存到本地，并在合适的时机发送报告到服务端。使得开发者能进行程序错误信息的收集，可以更好的改进程序以提高兼容性，目前只能支持采集java层的crash，要采集native层需要考虑集成breakpad

github
https://github.com/ACRA/acra

wiki
https://github.com/ACRA/acra/wiki

历史版本
目前的最新版本是5.3.0 （2019年3月23日）

ACRA设计