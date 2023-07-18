## 如何自动化快速启动（免去参数配置）？

请参考[Wiki](https://github.com/ZianTT/bilibili-hyg/wiki/关于快速启动（自动化启动）配置的说明)

## 本脚本常见错误情况
请参考[Wiki](https://github.com/ZianTT/bilibili-hyg/wiki/%E5%85%B3%E4%BA%8E%E9%83%A8%E5%88%86%E9%94%99%E8%AF%AF%E6%83%85%E5%86%B5%E7%9A%84%E8%A7%A3%E9%87%8A)

## 脚本显示抢到了却没有成功下订单？
请参考 [#2](https://github.com/ZianTT/bilibili-hyg/issues/2)
隔壁项目的解释是：假票(同时锁定一张票，但是被其他人抢走了)

##  能不能蹲回流票
可以，本脚本实时检测api，可以实时检测当前票数

## 成功准备订单了，没票啊？
成功准备订单只是准备好了token，并不是在抢票

## 输入有误，请重新输入
这里有两点说明一下：
1. 同上，这个链接并不是抢到票了，而是准备订单的信息预览，准备好了token（只有票种信息和个数）
2. 这个链接通常最后有个.，请注意甄别

## 使用快速启动，有了cookie就闪退了
咱不支持urlencode，所以如果有%XX格式的cookie请先URLDecode