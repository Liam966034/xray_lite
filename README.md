# xray_lite
Xray Lite 项目摘要  

一、项目概况  
• 官方原版OpenWrt上的 Xray 透明代理插件（VLESS + Reality），带管理页面。  
• 纯 JavaScript（luci.js）+ rpcd，运行在官方最新版 OpenWrt 25.12.x    
•	后台：rpcd 插件 /usr/libexec/rpcd/xray-lite，通过 ubus 调用。  
•	权限与菜单：ACL 与 menu 文件，分别为 acl-xray-lite.json 与 menu-xray-lite.json。  
•	前端：/www/luci-static/resources/view/xray-lite/ 下每页一个 JS 文件，共 6 个页面（基本设置、节点、黑白名单、更新、状态、日志），含节点编辑页。  

二、DNS 方案  
•	使用 Xray 自带 DNS 模块（境外DNS经代理出站），写入 JS 版的 gen_config.lua  
•	境内：主 223.5.5.5，备 119.29.29.29，直连。  
•	境外：主 1.1.1.1，备 8.8.8.8，经 proxy 出站。  
•	Xray DNS 按顺序尝试服务器，备用只在主服务器失败时生效。  

三、运行环境与依赖  
•	目标固件：官方 OpenWrt 25.12.x，apk 包管理器，测试机为 x86_64 软路由。  
•	必需包：xray-core、kmod-nft-tproxy、curl。  
•	官方默认已带：nftables、ip、crond、dnsmasq。  
•	unzip 仅用于升级 Xray，可改用apk包管理器升级。  

四、功能概述  
•	运行模式：GFW 列表、绕过大陆 IP、全局模式。  
•	socks服务器：可与主服务器选择不同节点独立运行。  
•	QUIC：保持屏蔽（UDP 443），不加开关。  
•	UDP：由 TPROXY 接管，节点需支持 UDP 转发。  
•	BT：往防火墙加了BT直连规则，并置于最前。  
•	订阅：仅支持VLESS协议，包括json格式的VLESS节点订阅。推荐优先使用json格式的订阅。  
•	不加 DNS 下拉菜单，不加 QUIC 开关。  

如果你用的是VLESS节点，对复杂的参数设置不感兴趣，不爱折腾只想要极简的操作，这款客户端就适合你。  

















