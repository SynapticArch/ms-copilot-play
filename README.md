# microsoft-copilot-play
## 简介

**Cloudflare Worker 的 Microsoft Copilot 加速服务。**

**Microsoft Copilot 是基于 OpenAI GPT-4 的强大 AI 并且能够使用 Bing 搜索来解答问题。**

**简单部署即可在国内高速使用原滋原味的 Microsoft Copilot 的几乎全部功能，聊天，笔记本，插件，图像生成，分享等等..**


![335075014-0ca073cb-f6b8-47ff-befd-8876399a2b3e](https://github.com/jianjianai/microsoft-copilot-porxy/assets/59829816/7d7b54f0-1298-4094-9764-156eb77ad709)
![屏幕截图 2024-06-11 150121](https://github.com/jianjianai/microsoft-copilot-porxy/assets/59829816/c547568b-1bc3-4a3a-bb8f-be50d8a8c403)
![336297043-308f7113-e5b0-4d6c-a958-ef67639323f8](https://github.com/jianjianai/microsoft-copilot-porxy/assets/59829816/1a2571f5-1512-4ef7-9f92-0ccee08b6bd7)




## 亮点
- 🎉可在国内高速访问
- 🚀cloudflare worker一件部署无需其他操作，完全免费无限制
- ⚡高速访问，cloudflare是全球最大的CDN

## 特色功能
- 🧱过滤大量用于统计的无意义请求，节约 80% cloudflare worker 请求次数。


## 演示站
密码：123456
- Copilot -> https://copilot.6m6c.cn/
- Copilot(新版) -> https://copilot.6m6c.cn/?dpwa=1
- Designer -> https://copilot.6m6c.cn/images/create

## 登录方式

---------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| ```BYPASS_SERVER```    | 如果为空或者没配置则使用内置pass服务通过验证，如果配置了则使用配置的pass服务器通过验证。本项目将 [Harry-zklcdc/go-bingai-pass](Harry-zklcdc/go-bingai-pass) 打包在一起一键部署，一般情况下此环境变量无需配置。 |
| ```XForwardedForIP```  | 如果配置了此环境变量，则使用此IP作为X-Forwarded-For头部，不配置则使用随机USIP                                                                                         |
| ```MCP_PASSWD```       | 密码授权，如果配置了此环境变量则需要输入正确的密码才能使用                                                                                                             |
| ```LOGIN_PROMPT_MSG``` | 登录提示消息，显示在标题下方，可以是html，配置了MCP_PASSWD才起作用。                                                                                                       |

## 鸣谢
- 通过机器验证认证使用隔壁 [Harry-zklcdc/go-proxy-bingai](go-proxy-bingai ) 同款技术 [Harry-zklcdc/go-bingai-pass](Harry-zklcdc/go-bingai-pass)。 感谢 [Harry-zklcdc](https://github.com/Harry-zklcdc) 大佬的付出。


## 交流社区
- QQ群: 829264603
> [!CAUTION]  
> This branch is only for personal development, study and research. Please do not use any attachments directly. The author is not responsible for any problems with the source attachments.
# Statement

> [!CAUTION]  
> 本分支仅用于个人开发提供学习研究，请勿直接使用任何附件。如出现任何有关源附件问题，本作者概不负责。

---

> [!CAUTION]  
> This branch is only for personal development, study and research. Please do not use any attachments directly. The author is not responsible for any problems with the source attachments.
