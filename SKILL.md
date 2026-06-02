# 法律文件脱敏处理

## 描述
完全离线的法律文档脱敏工具。将法律文档中的敏感信息智能识别并替换为脱敏标记，生成可对外分享的脱敏版本。支持脱敏和还原两大核心功能。

## 触发条件
当用户需要处理包含敏感信息的法律文档时使用此技能，包括：
- 对法律文档进行脱敏处理
- 还原脱敏后的文档
- 管理脱敏规则和词库
- 批量处理多个法律文件

## 使用方式

### 浏览器界面（主要）
打开 `assets/index.html`，通过可视化界面进行脱敏/还原操作。

### 命令行
```bash
# 脱敏
python scripts/redact.py <input.docx> [output.docx] [-c compare.md]

# 还原
python scripts/restore.py <redacted.docx> <compare.md> [output.docx]
```

### 右键菜单
安装后右键 .docx 文件即可使用。

## 核心能力
1. 15类敏感信息自动识别
2. 批量模式统一编号
3. 白名单/黑名单/自定义类型
4. 词库导入导出（Excel）
5. 实时预览（黄色高亮）
6. 格式保留（含修订和批注）
7. 还原功能（基于比对文件）
8. 完全离线，数据不上传

## 技术栈
- 前端：HTML + CSS + JavaScript (mammoth.js, JSZip, SheetJS)
- 后端：Python 3.7+ (python-docx)
