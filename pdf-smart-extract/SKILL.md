---
name: pdf-smart-extract
description: >
  Token-efficient PDF reading skill for legal workflows. ALWAYS use this skill
  when processing any PDF file to minimize token consumption — especially for
  legal documents such as 裁判文书, 合同, 法规, 尽调材料, 仲裁裁决书, or any
  batch PDF processing task. Works universally across Claude.ai (Linux) and
  Cowork (Windows) with no platform-specific configuration needed. Uses pure
  Python libraries (pdfplumber, pypdf) instead of Linux CLI tools, achieving
  80–90% token savings vs direct PDF upload. Handles text-based PDFs, Chinese
  encoding issues (GB2312/GBK), and scanned/image-based PDFs via OCR fallback.
  Use whenever the user uploads or references a .pdf file and wants to read,
  summarize, extract, or analyze its contents.
---

# PDF Smart Extract — Token高效PDF读取（Claude.ai / Cowork 通用版）

## 核心原理

| 方式 | Token消耗/页 | 备注 |
|------|-------------|------|
| 直接上传PDF（视觉处理） | ~1,600 | 默认行为 |
| pdfplumber文本提取 | ~200–400 | **本skill采用** |
| OCR扫描件 | ~400–600 | 图片型PDF降级方案 |

目标：**先转换，再读取，用缓存**。同一份PDF第二次读取几乎零额外token。

---

## 首次使用：安装依赖

**Claude.ai（Linux沙箱）** — pdfplumber/pypdf已预装，通常无需操作：
```bash
pip install pdfplumber pypdf --break-system-packages -q
# OCR扫描件时额外需要：
apt-get install -y tesseract-ocr-chi-sim tesseract-ocr-chi-tra
pip install pdf2image pytesseract --break-system-packages -q
```

**Cowork（Windows）** — 在PowerShell中执行：
```powershell
pip install pdfplumber pypdf pdf2image pytesseract
```
OCR扫描件时还需安装：
- **Tesseract**（含中文语言包）：https://github.com/UB-Mannheim/tesseract/wiki
  安装时勾选 Chinese Simplified，记下安装路径
- **Poppler**：https://github.com/oschwartz10612/poppler-windows/releases
  解压后将 `bin\` 目录加入系统 PATH，或在代码中指定路径

---

## 平台自动检测（所有函数共用）

```python
import sys, os, tempfile, re

# ── 平台检测 ──────────────────────────────────────────────
IS_WINDOWS = sys.platform == "win32"

def _setup_tesseract():
    """自动配置Tesseract路径，无需手动修改。"""
    import pytesseract
    if IS_WINDOWS:
        default = r"C:\Program Files\Tesseract-OCR\tesseract.exe"
        if os.path.exists(default):
            pytesseract.pytesseract.tesseract_cmd = default
        else:
            # 尝试从PATH中查找
            import shutil
            found = shutil.which("tesseract")
            if found:
                pytesseract.pytesseract.tesseract_cmd = found
            else:
                raise FileNotFoundError(
                    "未找到Tesseract。请安装后重试：\n"
                    "https://github.com/UB-Mannheim/tesseract/wiki"
                )
    # Linux/Mac：tesseract在PATH中，pytesseract自动找到，无需配置

# ── 缓存路径（自动适配平台）──────────────────────────────
def get_cache_path(pdf_path: str, suffix: str = "_extracted.txt") -> str:
    cache_dir = os.path.join(tempfile.gettempdir(), "claude_pdf_cache")
    os.makedirs(cache_dir, exist_ok=True)
    base = os.path.splitext(os.path.basename(pdf_path))[0]
    return os.path.join(cache_dir, base + suffix)

def cache_exists(pdf_path: str, suffix: str = "_extracted.txt") -> bool:
    cache = get_cache_path(pdf_path, suffix)
    return os.path.exists(cache) and os.path.getmtime(cache) > os.path.getmtime(pdf_path)
```

---

## 第一步：快速诊断（必做）

```python
from pypdf import PdfReader

def triage_pdf(pdf_path: str) -> str:
    """
    诊断PDF类型，返回值：
    'text'    → 文字型PDF，走第二步A
    'ocr'     → 图片型/扫描件，走第二步B
    'garbled' → 编码问题，走第二步C
    """
    reader = PdfReader(pdf_path)
    total = len(reader.pages)
    print(f"共 {total} 页")

    sample = "".join(reader.pages[i].extract_text() or "" for i in range(min(2, total)))

    if len(sample.strip()) < 30:
        print("诊断：图片型/扫描件 → OCR路径")
        return "ocr"

    garbage = len(re.findall(
        r'[^\u4e00-\u9fff\u0020-\u007e\u3000-\u303f\uff00-\uffef\n\r]', sample
    ))
    ratio = garbage / max(len(sample), 1)

    if ratio > 0.15:
        print(f"诊断：疑似编码问题（乱码率{ratio:.0%}）→ 编码修复路径")
        return "garbled"

    print(f"诊断：文字型PDF（采样{len(sample)}字，乱码率{ratio:.0%}）→ 文本提取路径")
    return "text"
```

> ⚠️ **注意**：图片型PDF在诊断时 `pdffonts` 可能仍显示字体（PDF元数据），
> 真正的判断标准是 `pdfplumber/pypdf` 能否提取到实质内容。

---

## 第二步A：文字型PDF提取（最常用）

```python
import pdfplumber

def extract_text_pdf(pdf_path: str) -> tuple[str, str]:
    """提取文字型PDF，返回 (全文文本, 缓存路径)。第二次访问直接读缓存。"""
    cache_path = get_cache_path(pdf_path)

    if cache_exists(pdf_path):
        print(f"[缓存命中] {os.path.basename(cache_path)}")
        with open(cache_path, encoding="utf-8") as f:
            return f.read(), cache_path

    all_text = []
    with pdfplumber.open(pdf_path) as pdf:
        total = len(pdf.pages)
        for i, page in enumerate(pdf.pages, 1):
            print(f"  提取第{i}/{total}页...", end="\r")
            text = page.extract_text() or ""
            all_text.append(f"{'='*20} 第{i}页 {'='*20}\n{text}")

    full_text = "\n\n".join(all_text)
    with open(cache_path, "w", encoding="utf-8") as f:
        f.write(full_text)

    print(f"\n✓ 提取完成 → {cache_path}")
    print(f"  估算节省：~{total * 1300:,} tokens（{total}页）")
    return full_text, cache_path


def extract_with_tables(pdf_path: str) -> tuple[str, list, str]:
    """含表格时：同时提取文本和表格数据，缓存为JSON。"""
    import json
    cache_path = get_cache_path(pdf_path, "_parsed.json")

    if cache_exists(pdf_path, "_parsed.json"):
        print(f"[缓存命中] {os.path.basename(cache_path)}")
        with open(cache_path, encoding="utf-8") as f:
            data = json.load(f)
        return data["text"], data["tables"], cache_path

    pages_data = []
    with pdfplumber.open(pdf_path) as pdf:
        for i, page in enumerate(pdf.pages, 1):
            pages_data.append({
                "page": i,
                "text": page.extract_text() or "",
                "tables": page.extract_tables() or []
            })

    all_text = "\n\n".join(
        f"{'='*20} 第{p['page']}页 {'='*20}\n{p['text']}" for p in pages_data
    )
    all_tables = [t for p in pages_data for t in p["tables"]]

    with open(cache_path, "w", encoding="utf-8") as f:
        json.dump({"text": all_text, "tables": all_tables}, f,
                  ensure_ascii=False, indent=2)

    print(f"✓ 解析完成（含{len(all_tables)}个表格）→ {cache_path}")
    return all_text, all_tables, cache_path
```

---

## 第二步B：图片型/扫描件PDF的OCR

```python
def ocr_pdf(pdf_path: str, dpi: int = 250,
            poppler_path: str = None) -> tuple[str, str]:
    """
    OCR提取图片型/扫描件PDF。
    poppler_path: Windows下若poppler未加入PATH，在此指定bin目录路径。
                  Linux下忽略此参数。
    """
    cache_path = get_cache_path(pdf_path, "_ocr.txt")

    if cache_exists(pdf_path, "_ocr.txt"):
        print(f"[缓存命中] {os.path.basename(cache_path)}")
        with open(cache_path, encoding="utf-8") as f:
            return f.read(), cache_path

    # 自动配置tesseract路径
    _setup_tesseract()

    from pdf2image import convert_from_path
    import pytesseract

    kwargs = {"dpi": dpi}
    if IS_WINDOWS and poppler_path:
        kwargs["poppler_path"] = poppler_path

    print(f"正在将PDF转为图像（dpi={dpi}）...")
    pages = convert_from_path(pdf_path, **kwargs)
    print(f"共 {len(pages)} 页，开始OCR...")

    all_text = []
    for i, img in enumerate(pages, 1):
        print(f"  OCR第{i}/{len(pages)}页...", end="\r")
        text = pytesseract.image_to_string(img, lang="chi_sim+eng",
                                            config="--psm 6")
        all_text.append(f"{'='*20} 第{i}页 {'='*20}\n{text.strip()}")

    full_text = "\n\n".join(all_text)
    with open(cache_path, "w", encoding="utf-8") as f:
        f.write(full_text)

    print(f"\n✓ OCR完成 → {cache_path}")
    return full_text, cache_path


### OCR识别效果说明（实测结论）
#
# ✅ 高可靠：正文段落（查明事实/本院认为/判决主文）、法院名称、当事人名称
# ⚠️ 需核对：案号（地名简称易误读，如"沪"→"污"）
# ❌ 不可靠：全角大写数字金额（"五百万元"等大写格式极易乱码）
# ⚠️ 不稳定：宽间距格式文字（"原　告："）、落款日期、审判员信息
#
# OCR结果中案号/金额/日期等关键字段须与原PDF图像人工核对。
```

---

## 第二步C：中文编码修复

```python
def fix_encoding_pdf(pdf_path: str) -> tuple[str, str]:
    """pdfplumber内置编码处理，能应对大多数GBK/GB2312问题。"""
    cache_path = get_cache_path(pdf_path)

    if cache_exists(pdf_path):
        with open(cache_path, encoding="utf-8") as f:
            return f.read(), cache_path

    all_text = []
    with pdfplumber.open(pdf_path) as pdf:
        for i, page in enumerate(pdf.pages, 1):
            all_text.append(f"{'='*20} 第{i}页 {'='*20}\n{page.extract_text() or ''}")

    full_text = "\n\n".join(all_text)

    # 仍有乱码则改用PyMuPDF
    ratio = len(re.findall(r'[^\u4e00-\u9fff\u0020-\u007e\n]', full_text)) / max(len(full_text), 1)
    if ratio > 0.15:
        print("pdfplumber仍有乱码，切换PyMuPDF...")
        import fitz  # pip install pymupdf
        doc = fitz.open(pdf_path)
        full_text = "\n\n".join(
            f"{'='*20} 第{i+1}页 {'='*20}\n{page.get_text()}"
            for i, page in enumerate(doc)
        )

    with open(cache_path, "w", encoding="utf-8") as f:
        f.write(full_text)

    print(f"✓ 提取完成 → {cache_path}")
    return full_text, cache_path
```

---

## 一键完整流程

```python
def process_pdf(pdf_path: str, poppler_path: str = None) -> tuple[str, str]:
    """
    完整流程：诊断 → 提取 → 缓存 → 返回文本。
    自动适配 Claude.ai（Linux）和 Cowork（Windows）。

    参数：
        pdf_path:     PDF文件路径（Windows或Linux均可）
        poppler_path: （可选）Windows下poppler的bin目录路径
    返回：
        (提取的文本, 缓存文件路径)
    """
    print(f"[{'Windows' if IS_WINDOWS else 'Linux'}] 处理：{os.path.basename(pdf_path)}")

    # 命中任意缓存则跳过所有处理
    for suffix in ["_extracted.txt", "_ocr.txt"]:
        if cache_exists(pdf_path, suffix):
            cache_path = get_cache_path(pdf_path, suffix)
            print(f"[缓存命中] {os.path.basename(cache_path)}")
            with open(cache_path, encoding="utf-8") as f:
                return f.read(), cache_path

    pdf_type = triage_pdf(pdf_path)

    if pdf_type == "text":
        return extract_text_pdf(pdf_path)
    elif pdf_type == "ocr":
        return ocr_pdf(pdf_path, poppler_path=poppler_path)
    else:
        return fix_encoding_pdf(pdf_path)


# ── 使用示例 ──────────────────────────────────────────────
# Claude.ai:
#   pdf_path = "/mnt/user-data/uploads/判决书.pdf"
# Cowork (Windows):
#   pdf_path = r"C:\Users\用户名\Documents\判决书.pdf"

pdf_path = "判决书.pdf"   # 替换为实际路径
text, cache = process_pdf(pdf_path)
```

---

## 法律文书专用提取工具

```python
def extract_legal_metadata(text: str) -> dict:
    """
    提取裁判文书/仲裁裁决书结构化元数据。
    兼容文字型PDF（干净文本）和OCR文本（含噪声）。
    """
    patterns = {
        "案号":     r'[（(\(]\s*\d{4}\s*[）)\)][^\n]*?第\s*\d+\s*号',
        "法院":     r'([\u4e00-\u9fff]{2,15}(?:人民法院|仲裁委员会|仲裁院))',
        "原告":     r'原\s*告\s*[：:]\s*([^\n，,。]{2,30})',
        "被告":     r'被\s*告\s*[：:]\s*([^\n，,。]{2,30})',
        "申请人":   r'申\s*请\s*人\s*[：:]\s*([^\n，,。]{2,30})',
        "被申请人": r'被\s*申\s*请\s*人\s*[：:]\s*([^\n，,。]{2,30})',
        "案由":     r'([\u4e00-\u9fff]{2,20}纠纷)',
        "裁判日期": r'\d{4}年\d{1,2}月\d{1,2}日',  # OCR结果须人工核对
    }
    result = {}
    for key, pat in patterns.items():
        m = re.search(pat, text)
        if m:
            result[key] = m.group(0) if not m.lastindex else m.group(1)
    return result


def extract_judgment_sections(text: str) -> dict:
    """将裁判文书拆分为标准章节。"""
    markers = {
        "查明事实": ["经审理查明", "本院查明", "经查明"],
        "本院认为": ["本院认为", "仲裁庭认为", "经审查认为"],
        "判决主文": ["判决如下", "裁定如下", "裁决如下", "判决：", "裁决："],
    }
    sections = {}
    for name, keywords in markers.items():
        for kw in keywords:
            idx = text.find(kw)
            if idx != -1:
                sections[name] = text[idx: idx + 3000]
                break
    return sections
```

---

## 决策流程图

```
收到PDF任务
    │
    ├─ 缓存已存在? ──YES──→ 直接读缓存，结束
    │
    NO
    ↓
  自动检测平台（IS_WINDOWS）
    │
  triage_pdf() 诊断
    │
    ├─ 提取内容≥30字 + 乱码率<15% ──→ extract_text_pdf()    [A]
    ├─ 提取内容≥30字 + 乱码率≥15% ──→ fix_encoding_pdf()   [C]
    └─ 提取内容<30字               ──→ ocr_pdf()            [B]
         └─ _setup_tesseract() 自动适配Linux/Windows路径
    │
    ↓
  缓存写入 {tempdir}/claude_pdf_cache/
    │        Linux:   /tmp/claude_pdf_cache/
    │        Windows: %TEMP%\claude_pdf_cache\
    ↓
  从缓存读取并完成任务
  （OCR结果：案号/金额/日期须人工核对）
```

---

## Token节省估算

```python
def estimate_token_savings(pdf_path: str):
    pages = len(PdfReader(pdf_path).pages)
    direct, extract = pages * 1_600, pages * 300
    print(f"页数：{pages} | 直接视觉处理：~{direct:,} | 提取后：~{extract:,} | 节省：~{direct-extract:,} ({(direct-extract)/direct:.0%})")
```
