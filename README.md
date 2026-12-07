# 文件转换工具 · File Converter

[![This site is powered by Netlify](https://www.netlify.com/img/global/badges/netlify-color-accent.svg)](https://www.netlify.com)

免费在线办公文件转换工具，33 种转换，全部在浏览器本地完成，文件不会上传到任何服务器。

A free online office file converter with 33 conversions. Everything runs locally in your browser — your files are never uploaded to any server.

在线使用 / Live demo: （部署后把链接填在这里 / add the deployed URL here）

## 功能 · Features

33 种转换，覆盖日常办公最常用的格式：

- **文档互转**：Word（.docx）、PDF、PPT（.pptx）、Markdown、HTML、TXT 互转
- **表格互转**：Excel、CSV、JSON 互转（含转 PDF）
- **图片处理**：图片格式转换与压缩、多图合成 PDF
- **PDF 工具**：PDF 合并、拆分、转图片
- **文本工具**：Base64 编解码、JSON 格式化、字数统计、文本处理

33 conversions for everyday office work:

- **Documents**: Word (.docx), PDF, PowerPoint (.pptx), Markdown, HTML and TXT, converted between each other
- **Spreadsheets**: Excel, CSV and JSON, converted between each other (including export to PDF)
- **Images**: image format conversion and compression, multiple images to one PDF
- **PDF tools**: merge, split, and convert PDF pages to images
- **Text tools**: Base64 encode/decode, JSON formatting, character counting, text processing

## 使用方法 · Usage

直接用浏览器打开 `index.html` 就能用，不用安装任何软件，Windows 和安卓手机都能打开。

Just open `index.html` in a browser. No installation needed; works on Windows and Android phones.

也可以一键部署到 Netlify（或任何静态托管）：把这个仓库连上 Netlify 即可。

You can also deploy it to Netlify (or any static host) by connecting this repository.

## 隐私 · Privacy

所有转换都在你自己的设备上完成，文件不会上传到任何服务器。关掉页面即清除，不保存你的任何文件。

All conversions run on your own device. Your files are never uploaded to any server, and nothing is kept after you close the page.

## 已知限制 · Known limits

- 老版 `.doc` / `.ppt`（Office 2003 及更早格式）转不了
- 扫描版 PDF 没有文字识别（OCR），没有可选文字的 PDF 转出来是空的
- 版式特别复杂的 PDF 转 Word 不能保证完全保真
- 没有页数上限，限制在浏览器和设备内存上；上百页的大文件在安卓手机上可能变慢甚至失败，电脑上好很多

- Legacy `.doc` / `.ppt` (Office 2003 and earlier) are not supported
- Scanned PDFs have no OCR — a PDF without selectable text converts to nothing
- Very complex PDF layouts may not convert to Word with full fidelity
- No page limit in the tool itself; the limit is your browser and device memory. Very large files (hundreds of pages) can be slow or fail on Android phones, and work much better on a computer.

## 参与贡献 · Contributing

欢迎提 issue 和 pull request。参与本项目即表示同意遵守 [行为准则](CODE_OF_CONDUCT.md)。

Contributions are welcome via issues and pull requests. By participating you agree to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## 开源协议 · License

MIT License，详见 [LICENSE](LICENSE)。
