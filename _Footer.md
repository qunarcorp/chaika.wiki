v1.1.5更新
* 修改 install 命令, 增加可以按平台进行批量下载. 例: chaika install -p [wx,ali,bu....]
* 需要在业务主包的 package.json 中增加配置: [platform]_modules. 例:
```
"modules": { 
  "qunar_common": "1.0.0" 
}, 
"wx_modules": {
  "qunar_bus": "2.0.0", 
  "qunar_hotel": "2.0.0" 
}, 
"ali_modules": {
  "qunar_bus": "1.0.0" 
}
```

v1.0.2更新
* 修复重复注入路由问题

v1.0.1更新
* 增加 init 命令, 可根据提示设置配置
* 内部人员可使用 chaika init -c 输入密码即可使用内部配置, 联系人: guoxing.ji