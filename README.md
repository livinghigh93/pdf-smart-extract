# pdf-smart-extract

一个用于 Claude 的 Skill，将 PDF 先转换为文本再提取信息，减少 80–90% 的 token 消耗。

适合需要处理大量 PDF 的法律、研究、文档分析等工作场景。支持 **Claude.ai** 和 **Cowork（Windows）** 双平台，无需额外配置。

---

## 效果对比

| 处理方式 | Token 消耗（每页） |
|---------|-----------------|
| 直接上传 PDF（视觉处理） | ~1,600 |
| 本 Skill 文本提取 | ~200–400 |
| 本 Skill OCR 扫描件 | ~400–600 |

100 页文件从约 160,000 tokens 降至约 30,000 tokens。

---

## 支持的 PDF 类型

- ✅ **文字型 PDF**：裁判文书网下载的判决书、合同、法规文本
- ✅ **中文编码问题**：GBK / GB2312 编码的 PDF 自动修复
- ✅ **图片型 / 扫描件**：OCR 降级处理（需额外安装 Tesseract）

---

## 安装

### 方法一：直接安装（推荐）

1. 下载 [`pdf-smart-extract.skill`](./pdf-smart-extract.skill)
2. 打开 Claude.ai → **Settings → Skills**
3. 上传该文件，点击安装

### 方法二：从源码安装

```bash
# 克隆仓库
git clone https://github.com/你的用户名/你的仓库名.git

# 安装 Claude skill packager（需要 Python 3.10+）
# 参考：https://docs.claude.ai/skills

# 打包
python -m scripts.package_skill pdf-smart-extract/
```

---

## 使用方式

安装后**无需手动调用**，在新对话中自然描述任务即可触发：

> "帮我提取这份判决书的案件信息"
> "读取这个合同并列出主要条款"
> "分析上传的尽调报告"

Skill 会自动：
1. 诊断 PDF 类型（文字型 / 扫描件 / 编码问题）
2. 选择最优提取路径
3. 将结果缓存到本地，同一文件第二次读取直接命中缓存
4. 从文本中提取所需信息

---

## 平台说明

| 平台 | 支持状态 | 备注 |
|------|---------|------|
| Claude.ai（网页 / 移动端） | ✅ | 依赖已预装，开箱即用 |
| Cowork（Windows 桌面端） | ✅ | 普通 PDF 开箱即用 |
| Claude Code | ✅ | 同 Claude.ai |

**Cowork 首次使用**，在 PowerShell 中安装依赖：
```powershell
pip install pdfplumber pypdf
```

**OCR 扫描件额外安装**（两平台）：
- Tesseract（含中文语言包）：https://github.com/UB-Mannheim/tesseract/wiki
- Windows 还需 Poppler：https://github.com/oschwartz10612/poppler-windows/releases

---

## 法律文书专项功能

内置中文裁判文书结构化提取：

- **元数据识别**：案号、法院、原告 / 被告、申请人 / 被申请人、案由、裁判日期
- **章节定位**：自动识别"经审理查明""本院认为""判决如下"等关键段落
- **OCR 兼容**：正则表达式已针对 OCR 噪声优化（宽间距、形近字等）

---

## OCR 识别效果说明

图片型 PDF 经 OCR 提取后，各类内容可靠性如下：

| 内容 | 可靠性 |
|------|-------|
| 正文段落（查明事实 / 本院认为 / 判决主文） | ✅ 高 |
| 法院名称、当事人名称 | ✅ 较高 |
| 案号 | ⚠️ 需人工核对（地名简称易误读） |
| 阿拉伯数字金额 | ✅ 较高 |
| 全角大写数字金额（"五百万元"） | ❌ 不可靠 |
| 落款日期、审判员信息 | ⚠️ 需人工核对 |

---

## 缓存管理

缓存自动写入系统临时目录，清理方式：

```bash
# Linux / Claude.ai
rm -rf /tmp/claude_pdf_cache/

# Windows / Cowork（PowerShell）
Remove-Item "$env:TEMP\claude_pdf_cache" -Recurse -Force
```

---

## 文件结构

```
pdf-smart-extract/
├── SKILL.md               # Skill 核心指令文件
└── pdf-smart-extract.skill  # 可直接安装的打包文件
```

---

## License

MIT
