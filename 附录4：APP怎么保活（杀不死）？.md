via：[sinyu1012/AndroidKeepAlive](https://github.com/sinyu1012/AndroidKeepAlive/blob/main/README.md)

## 前言

- 什么是保活？保活就是在用户主动杀进程，或者系统基于当前内存不足状态而触发清理进程后，该进程设法让自己免于被杀的命运或者被杀后能立刻重生的手段。
- 为什么保活：赢得在线时长、实时需求

## 思路

### [进程的优先级分为5级](https://zhuanlan.zhihu.com/p/108312672)：

- **前台进程**
- **可见进程**
- **服务进程** 
- **后台进程**
- **空进程**

### 主流思路有两个：

- 提升进程优先级，降低被杀概率
- 进程被杀后，重新拉起进程

## 保活方案（不互斥）

- [x] startForeground 启动前台服务【官方提供，会有通知，保活性不高】
  - [x] 进阶点：开启前台Service
- [x] 多任务列表窗口加锁【用户自行设置】
- [x] 多任务列表窗口隐藏App【设置路径： `通用设置`→`不在最近任务列表中显示`】
- [ ] ~~多个app关联唤醒【目前不支持，用户自行通过其他方式定时启动APP】~~
- [x] 忽略电池优化开关【设置路径： `通用设置`→`忽略电池优化设置`，适用于 `Android 6.0+`】
- [ ] ~~[无障碍服务](https://developer.android.com/guide/topics/ui/accessibility/service?hl=zh-cn)【PS.此方案暂时不打算搞】~~
- [x] 应用自启动权限(各个系统不一样)【设置路径： `通用设置`→`开机启动`】
- [x] QQ 的 1 像素（**可以使进程的优先级在屏幕锁屏时间由4提升为最高优先级1**）【设置路径： `通用设置`→`1像素透明Activity保活`，适用于 `SmsForwarder v2.4.3+`】
- [x] 后台播放无声音乐【设置路径： `通用设置`→`后台播放无声音乐`，适用于 `SmsForwarder v2.4.3+`】
- [ ] ~~[双进程保活](https://github.com/Marswin/MarsDaemon)，适用于 `Android 6.0` 之前【PS.此方案不打算搞】~~
- [ ] ~~[Tim 流氓保活方案](https://segmentfault.com/a/1190000021579231)，[开源库](https://github.com/tiann/Leoric)【PS.此方案不打算搞，太流氓了】~~
- [ ] ~~[终极方案：跟各大系统厂商建立合作关系，OOM_ADJ](https://www.jianshu.com/p/8897b7e47466) 【PS.此路不通，没有门路搞这个！】~~
- [x] [配置定时执行adb命令](https://github.com/pppscn/SmsForwarder/wiki/%E3%80%90%E5%BF%85%E8%AF%BB%E3%80%91%E4%BD%BF%E7%94%A8%E6%B5%81%E7%A8%8B)【用户自行设置】

**PS. 打勾【✔】表示目前已经支持**