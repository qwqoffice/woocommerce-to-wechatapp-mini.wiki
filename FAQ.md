### 使用这个小程序需要准备什么？

如果需要上线，需要一个非个人主体的小程序，通过微信认证并且开通微信支付，还有一个安装好WordPress和WooCommerce的网站，域名需要配置HTTPS和备案。
如果只用来在微信开发者工具中调试，只需要注册一个小程序，在开发工具中勾选不校验合法域名即可（个人主体小程序微信支付无法调试）。

### 服务器要求？

伪静态、PHP 5.4或以上（最好7.0或以上） 启用OpenSSL扩展，WordPress 4.7或以上、WooCommerce 3.2或以上。

### 是否支持支付宝、Paypal或其他在线支付？ 

不支持。微信小程序内在线支付只支持微信支付，其它支付方式有货到付款，银行转账。

### 是否兼容XX主题？可以通过主题更换小程序的模板吗？

只要不对WooCommerce功能修改的主题都兼容，网站的主题只决定网站前端的布局样式，小程序端的布局样式由小程序的wxml和wss决定，和网站主题没有任何联系。

### 如何添加产品、设置配送区域？如何添加首页轮播图及跳转链接？ 

有关添加产品、优惠券、设置配送区域，这些功能属于WooCommerce，如果你还没有使用过WooCommerce，建议先去尝试使用一下，并配合文档实践，当然我也会为一些WooCommerce基础的功能编写使用方法。 
我的教程：[https://www.qwqoffice.com/article.php?mod=view&tid=31 ]https://www.qwqoffice.com/article.php?mod=view&tid=31 
官方英文文档：[https://docs.woocommerce.com/ ]https://docs.woocommerce.com/ 
国内爱好者汉化版本：[http://woocommerce.chongyuan.cc/]http://woocommerce.chongyuan.cc/

有关首页轮播图的设置，这些是本程序提供的功能，使用教程请看链接[https://www.qwqoffice.com/article.php?mod=view&tid=31]https://www.qwqoffice.com/article.php?mod=view&tid=31

### 配置教程中插件安装后，`/wp-json/w2w/v1/` 无法正常访问

请确保在后台插件设置中填写了AppID和AppSecret、配置好伪静态、并且没有安装具有`禁用REST API`功能的插件，如`WPJAM BASIC`。

### 提示“加载失败”如何解决？

请确认使用`https`，并且把网址添加到`request合法域名`、`downloadFile合法域名`、`uploadFile合法域名`和`业务合法域名`。

### 支付的时候提示“支付暂时出现问题，请稍候再试”怎么解决？

首先确保你已在网站后台WooCommerce - 设置 - 结算 - 微信支付中填写了小程序对应的微信支付的商户号、商户密钥和支付简要说明，请再三检查是否填写正确，这个可以解决99%的问题。
如果还是出错，查看Console（控制台）输出，找到支付参数这一行展开，会告诉你具体的问题所在。

### 后台语言已设置为中文，但是小程序中部分操作还是会有英文的提示出现

请检查是否有使用类似`WPJAM BASIC`的可以禁用前台语言包加载的插件，如果有请关闭这个功能或禁用这个插件（WPJAM BASIC在优化设置 - 清理优化 - 前台不加载语言包 去掉勾保存即可 ）

### 分类页右侧空白，没有内容

分类页右侧是二级分类，而不是产品。如果不喜欢现有布局，可以在小程序`/pages/category/category.js`，初始数据`data`中的`style`，将`mi`改为`default`即可换成另外一种布局