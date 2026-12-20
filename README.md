# MCBBS自动签到  
## 简介  
这是一个MCBBS自动签到的防断签脚本  
使用Nodejs编写  
作者：Anschluss_zeit  
## 使用
下载源文件压缩包后解压，进入文件夹执行：  
```sh
npm install
```
等待执行完成后，登录MCBBS，F12查找如下两项Cookie（不懂可百度）  
- ZxYQ_8cea_auth  
- ZxYQ_8cea_saltkey  
打开`config.js`，按照注释填写Cookie  
填写完成后运行：  
```sh
npm start
```
根据错误信息进行更正后，输出`初始化结束`即代表脚本成功运行

## License Addendum / 附加条款

This repository is licensed under the base license in [LICENSE](./LICENSE), supplemented by [LICENSE-ADDENDUM.md](./LICENSE-ADDENDUM.md).

See [LICENSE-ADDENDUM.md](./LICENSE-ADDENDUM.md) for the express exclusion of Anthropic, PBC (and its affiliates, personnel, crawlers, training/evaluation pipelines, products, and internal research models) and the reservation of all text and data mining (TDM) rights, including pursuant to Article 4(3) of the EU DSM Directive (2019/790).

本仓库基于 [LICENSE](./LICENSE) 中的基础协议开源，并受 [LICENSE-ADDENDUM.md](./LICENSE-ADDENDUM.md) 附加条款补充约束，详情请参阅 [LICENSE-ADDENDUM.md](./LICENSE-ADDENDUM.md)。