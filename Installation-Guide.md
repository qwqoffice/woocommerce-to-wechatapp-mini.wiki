阅读此安装指南前，请**确保你已具备以下条件**：
1. 已通过微信认证的小程序帐号 （[注册小程序](https://mp.weixin.qq.com/wxopen/waregister?action=step1&token=&lang=zh_CN)，已有通过微信认证的服务号请直接在服务号后台 - 小程序 - 快速注册并认证小程序）
2. 小程序已开通微信支付（小程序后台微信支付中显示已开通）
3. 已完成安装向导的WordPress 4.7+网站
4. 已安装WooCommerce 3.0+ 并完成安装向导
5. 网站已完成 `https` 配置
6. 网站已完成伪静态配置
7. PHP已启用 `openssl` 模块

### 准备

首先[下载小程序及配套插件源码](https://github.com/qwqoffice/woocommerce-to-wechatapp-mini/releases)  
其中`woocommerce-to-wechatapp-mini.app.zip` 为小程序源码  
`woocommerce-to-wechatapp-mini.plugin.zip` 为配套插件

### 后台插件配置

1. 网站后台 - 插件 - 安装插件 - 上传插件 `woocommerce-to-wechatapp-mini.plugin.zip` 并激活
2. 登录[小程序后台](https://mp.weixin.qq.com/)， 设置 - 开发设置，添加你的域名到**request合法域名、uploadFile合法域名、downloadFile合法域名和业务域名**中
3. 同样是小程序后台设置 - 开发设置，找到 `AppID` 和 `AppSecret` 并填写到插件常规设置中
4. 转到网站后台 - WooCommerce - 设置 - 结算/付款 - 微信支付，**填写微信支付的商户号、商户支付密钥和支付简要描述**，一般在开通微信支付的开户邮件中可以找到，如丢失请登录**小程序对应的微信支付**的[微信支付商户平台](https://pay.weixin.qq.com/)进行查询/重置
5. 转到网站后台 - 设置 - 固定链接，选择除朴素之外任意一个保存
6. **检查REST API**，浏览器输入网址：`https://你的网站/wp-json/w2w/v1/`，有类似于[https://wooappdemo.qwqoffice.com/wp-json/w2w/v1/](https://wooappdemo.qwqoffice.com/wp-json/w2w/v1/)即可
7. **模板消息**。转到插件设置 - 模板消息，点击按钮 **一键导入模板** 即可
8. **客服消息**。登录小程序后台，转到客服消息，添加客服人员，打开[https://mpkf.weixin.qq.com/](https://mpkf.weixin.qq.com/) 即可回复用户消息。也可使用第三方的客服平台
9. **首页轮播图**。转到 插件设置 - 常规，点击灰色部分即可选择图片  
下方文本框是点击轮播图时跳转的页面链接，**支持小程序内非tabbar页面及网站URL**。  
**小程序页面路径**从根目录开始。例如：  
`/pages/product-detail/product-detail?id=1`，跳转到id为1的产品页  
`/pages/product-list/product-list?mode=all`，跳转到所有产品页  
具体页面路径和参数可在开发工具中得到，注意页面路径和页面参数之前有一个`?`  
**网站URL** 必须为完整的URL

### 小程序配置
1. 下载微信开发者工具 [https://mp.weixin.qq.com/debug/wxadoc/dev/devtools/download.html](https://mp.weixin.qq.com/debug/wxadoc/dev/devtools/download.html)
2. 新建小程序项目（取消勾选“建立普通快速启动模板”），并解压小程序 `woocommerce-to-wechatapp-mini.app.zip` 到新建项目的目录
3. 返回微信开发者工具 打开编辑 `app.js` 替换 `siteURL` 为你网站的网址


**开始体验！**