I’m a software architect and fractional CTO in Bordeaux, France, with 20 years in SaaS and banking systems. I make PDFKiln, an open-source replacement for wkhtmltopdf, and build and run three APIs: Conv2pdf, MailProbe and Obsignus. Each one has its own organization, [pdfkiln](https://github.com/pdfkiln), [conv2pdf](https://github.com/conv2pdf), [mailprobe](https://github.com/mailprobe) and [obsignus](https://github.com/obsignus), with its integrations and SDKs; this account holds a few other open-source tools.

## PDFKiln

PDFKiln is a drop-in replacement for wkhtmltopdf, which is archived: the same command line, so pdfkit, knp-snappy, laravel-snappy, wicked_pdf and Rotativa keep working unchanged, on a current Chromium with its sandbox on. The [Proxmox VE community scripts](https://github.com/community-scripts/ProxmoxVE) install it for Odoo and ERPNext. MIT license.

[pdfkiln.org](https://pdfkiln.org) · [Migration guides](https://pdfkiln.org/migrate/) · [PDFKiln Services](https://pdfkiln.org/services/)

- [pdfkiln](https://github.com/pdfkiln/pdfkiln), the program and its packages: APT (Debian, Ubuntu), Windows installer, winget, Chocolatey, Docker, npm
- [setup](https://github.com/pdfkiln/setup), GitHub Action
- [php](https://github.com/pdfkiln/php), Composer package
- [homebrew-tap](https://github.com/pdfkiln/homebrew-tap), Homebrew tap
- [scoop](https://github.com/pdfkiln/scoop), Scoop bucket

## Conv2pdf

Conv2pdf has 24 PDF tools, on its site and through its API: it converts Office documents, images, e-books and web pages to PDF, and PDFs to Word or images, and merges, splits, compresses and protects PDFs. Files are processed on servers in the EU and deleted after one hour, or after 72 hours when a conversion fails.

[conv2pdf.com](https://conv2pdf.com/en/) · [API](https://conv2pdf.com/en/api/)

## MailProbe

MailProbe checks whether an email address exists and can receive mail, without sending anything to it. Addresses are processed in real time on servers in the EU and are not stored.

[mailprobe.dev](https://mailprobe.dev) · [API](https://mailprobe.dev/api-docs/)

## Obsignus

Obsignus gives documents a qualified eIDAS time stamp, through its API or in the browser: their date is then valid as evidence throughout the European Union. You can send only their hashes, so the documents themselves do not have to leave your servers. Files sent whole are processed on servers in the EU and are not stored.

[obsignus.com](https://obsignus.com) · [API](https://obsignus.com/api/)

## API integrations

| | Conv2pdf | MailProbe | Obsignus |
| --- | --- | --- | --- |
| MCP server and Claude Code plugin | [mcp](https://github.com/conv2pdf/mcp) | [mcp](https://github.com/mailprobe/mcp) | [mcp](https://github.com/obsignus/mcp) |
| n8n node | [n8n](https://github.com/conv2pdf/n8n) | [n8n](https://github.com/mailprobe/n8n) | [n8n](https://github.com/obsignus/n8n) |
| Zapier integration | [zapier](https://github.com/conv2pdf/zapier) | [zapier](https://github.com/mailprobe/zapier) | [zapier](https://github.com/obsignus/zapier) |
| Make app | [make](https://github.com/conv2pdf/make) | [make](https://github.com/mailprobe/make) | [make](https://github.com/obsignus/make) |
| PHP SDK | [php](https://github.com/conv2pdf/php) | | |
| WordPress and WooCommerce plugin | | [wordpress](https://github.com/mailprobe/wordpress) | |

## Other open source

- [php-eol-security](https://github.com/jamalofski/php-eol-security), unofficial Windows builds of end-of-life PHP versions (5.6, 7.2, 7.3, 7.4, 8.0, 8.1) with security fixes applied
- [simple-qrcode](https://github.com/jamalofski/simple-qrcode), a maintained fork of simplesoftwareio/simple-qrcode, the QR code generator for Laravel: same API, and it installs next to Laravel Fortify and the official starter kits
- [libmongoc-binaries](https://github.com/jamalofski/libmongoc-binaries), prebuilt binaries of the MongoDB C Driver for Windows and Linux, with the DLL names Delphi FireDAC expects

## Other products

- [AskQuiz](https://askquiz.co), a free tool to write, share and score quizzes
- [Praticulus](https://praticulus.com), 31 developer tools that run in the browser ([source](https://github.com/jamalofski/praticulus))

## Contact

[tantaoui.com](https://tantaoui.com/), for freelance work in software architecture and as a fractional CTO
