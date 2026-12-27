# Nexus Prime 对 Davflare 的改动记录（2026-12-27）
上游 fanchenggang/Davflare，fork gonghailink/Davflare。升级时合并上游、保留下列改动，禁止点 GitHub「丢弃提交」同步。
- e92f6a7 wrangler.toml SITES_HOST=workbench.333200.xyz（部署不冲掉）
- bdf957e POST /admin/chat 聊天收件箱兜底
- 913adf1 /admin/chat 转发 gw /mesh/workbench-chat（WORKBENCH_CHAT_KEY）
- 1cb528a GET /admin/chat-history + /admin/chat-ws 感应推送代理
- a21acea wb_auth cookie 聊天鉴权
- 43d01ec /admin/login cookie 登录页
- 8c2f27e TS spread 修复（Pages 构建）
- 4446f51 网盘登录接受工作室密码
- 0397916 /admin/logout 退出清 cookie
环境：Pages nexuscloud，WEBDAV_PASSWORD=网盘/工作室/CF 同密码，WORKBENCH_CHAT_KEY secret。
