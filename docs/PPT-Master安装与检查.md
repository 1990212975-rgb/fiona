# PPT Master 安装与检查

已安装官方 PPT Master 7.4.0。

- 官方来源：https://github.com/hugohe3/ppt-master
- 源提交：`54e7cf09fe9ce31d82360ab84c9e54a20865c460`
- 仓库技能目录：`.agents/skills/ppt-master/`
- 当前环境入口：`/home/agent/.agents/skills/ppt-master`（链接至本仓库技能目录）
- 当前环境 Python：`/workspace/ppt-master-venv/bin/python`
- 许可证：MIT，完整保留官方 LICENSE 与归属信息。

## 检查结果

- 13,225 个源文件逐一 SHA-256 比较一致；未包含上游 Git 历史。
- 官方 attribution_guard.py：退出码 0。
- 官方 requirements.txt 已安装至独立虚拟环境；pip check 无依赖冲突。
- test_data_visual_export：2 项通过，涵盖图表、表格的 SVG 与原生数据导出检查。
- test_pptx_opc_validation：7 项通过，涵盖 PPTX 内部关系、对象标识与旁白结构检查。
- 运行缓存、虚拟环境及实际 .env 文件不提交。

## 在当前环境使用

```bash
source /workspace/ppt-master-venv/bin/activate
python /home/agent/.agents/skills/ppt-master/scripts/attribution_guard.py
```

随后按 SKILL.md 的流程使用。可在对话中说：“使用 ppt-master 制作一份关于……的演示文稿”。新会话是否自动展示技能取决于宿主的技能发现机制，必要时重新加载会话。

## 在其他环境安装依赖

在克隆后的仓库根目录运行：

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r .agents/skills/ppt-master/requirements.txt
```

本次验证覆盖本地导出核心功能；未调用付费生图接口、在线旁白服务，也未进行 PowerPoint 桌面端视觉验收。此技能文件安装不等于安装 Microsoft PowerPoint。
