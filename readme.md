# 开机卡控制中心
基于微联云IoT开机卡API，用doubao辅助编写的一个轻量级的开机卡远程控制html页面，支持Token加密解密、多语言切换、设备远程开关机/重启/状态查询，且提供直连API模式规避CORS跨域限制，纯前端实现无需后端部署。


```
基于该链接
https://open.iot.vlinkc.com/device/control?action=&token=
需要改功能自己改
```
## 功能特性
✅ **核心控制**：开机/关机/重启/强制关机/状态查询  
✅ **Token安全**：AES加密/解密Token，保护敏感信息  
✅ **跨域兼容**：直连API模式（新开标签页），彻底规避CORS限制  
✅ **多语言支持**：中文/English/日本語 一键切换  
✅ **响应式设计**：适配PC/移动端，操作体验一致  

## 快速使用
### 1. 下载使用
```bash
# 克隆仓库
git clone https://github.com/你的用户名/开机卡控制中心.git
```

# 直接打开index.html即可使用（无需部署服务器）

修改html中js内 encryptedTokenInput.value = 为自己需要的密文  
之后就可以只输密码就能解出token然后操作了

报网络错误是正常的，因为CORS导致网页收不到返回数据，但是开机卡能反应


### 2. 核心操作流程
#### 🔑 Token管理
- **加密Token**：输入原始Token + 加密密码 → 生成加密字符串（可复制保存）
- **解密Token**：输入加密字符串 + 解密密码 → 自动填充并保存原始Token

#### 🎮 设备控制
- **默认模式**：AJAX请求API（可能触发CORS跨域限制）
- **直连API模式**：开启「直连API」开关，点击控制按钮自动新开标签页访问API，无跨域限制
  - 开机/关机/强制关机：立即打开对应API标签页
  - 重启：先打开强制关机API，3秒后自动打开开机API
  - 状态查询：打开状态查询API，直接查看设备在线/开关机状态

#### 🌐 语言切换
页面右上角可一键切换中文/English/日本語，所有操作按钮、提示文字自动适配。

## 解决CORS跨域问题
### 问题背景
直接通过AJAX请求设备API时，浏览器会因同源策略触发CORS限制，表现为控制台报错：  
`Access to fetch at 'https://open.iot.vlinkc.com/xxx' from origin 'null' has been blocked by CORS policy`

### 解决方案
本项目提供两种兼容方案：
1. **直连API模式（推荐）**  
   开启页面中「直连API(新开标签页)」开关，所有操作会通过新开标签页直接访问API，完全规避CORS限制，无需任何额外配置。

2. **浏览器跨域插件（临时测试）**  
   安装Chrome插件 `Allow CORS: Access-Control-Allow-Origin`，启用后可正常使用AJAX模式（仅适合个人测试使用）。

3. **本地代理（进阶）**  
   如需恢复AJAX模式且无跨域限制，可搭建极简Node.js代理：
   ```javascript
   // proxy.js
   const http = require('http');
   const url = require('url');

   const server = http.createServer(async (req, res) => {
       res.setHeader('Access-Control-Allow-Origin', '*');
       const parsedUrl = url.parse(req.url, true);
       const { action, token } = parsedUrl.query;
       const targetUrl = `https://open.iot.vlinkc.com/device/control?action=${action}&token=${token}`;
       
       try {
           const response = await fetch(targetUrl);
           const data = await response.json();
           res.writeHead(200, { 'Content-Type': 'application/json' });
           res.end(JSON.stringify(data));
       } catch (e) {
           res.writeHead(500);
           res.end(JSON.stringify({ status: 1, msg: '代理失败' }));
       }
   });
   server.listen(8080, () => console.log('代理运行在 http://localhost:8080'));
   ```
   启动代理后，修改页面中`sendRequest`函数的API地址为 `http://localhost:8080` 即可。

## 技术细节
### 加密规则
- 加密算法：AES-CBC模式（PKCS7填充）
- 密钥生成：MD5(密码) 作为密钥
- IV生成：MD5(密码 + 'iv') 截取前16位作为偏移量
- 加密结果：Base64编码字符串

### 目录结构
```
├── index.html  # 主页面（所有功能集成，无需其他文件）
└── README.md   # 使用说明
```

### 依赖说明
- 加密解密：CryptoJS（CDN引入，无需本地安装）
- 无其他第三方依赖，纯原生HTML/CSS/JS实现

## 注意事项
1. Token为设备唯一标识，请妥善保管，加密密码建议使用复杂字符串
2. 直连API模式下，新开标签页会显示API原始返回结果，操作完成后可关闭
3. 生产环境如需对外提供使用，建议搭建后端代理避免跨域问题
4. 自动刷新功能仅在AJAX模式下生效，直连模式下需手动点击「状态查询」

## 兼容性
- 浏览器：Chrome/Firefox/Edge/Safari（现代浏览器均可）
- 设备：PC/手机/平板（响应式布局适配）

## 常见问题
### Q1: 解密失败提示「请检查密码或加密字符串」？
A1: 请确认：① 加密/解密密码一致 ② 加密字符串未被修改 ③ 加密规则与本项目一致（非其他工具加密）

### Q2: 直连API模式下无响应？
A2: 检查Token是否正确保存，或直接在新开标签页的URL中手动替换Token后刷新。

### Q3: 生产环境部署后仍报CORS错误？
A3: 生产环境下AJAX模式仍受跨域限制，建议使用直连API模式或搭建后端代理。

## 许可证
WTFPL
because written by doubao with man