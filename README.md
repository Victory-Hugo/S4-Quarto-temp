# Quarto Templates Collection

这个仓库用于托管多个 Quarto 模板。每个模板放在独立子目录中。

## 可用模板

- `ctexart_1`: 中文 XeLaTeX 预印本模板
- `ctexart_2`: IEEE 风格中文双栏文章模板（纯 LaTeX，支持 ORCID）
- `cbook_1`: 中文 XeLaTeX 书籍模板（三国演义）
- `cjcart`: 中文 XeLaTeX 文章模板
- `CQMU-week-report`: 重医科研周报（进度汇报）XeLaTeX 模板
- `beamer_dark_colorful`: 深紫霓虹风 Beamer 幻灯片模板（XeLaTeX）
- `beamer_white_simple`: 白底简洁 Beamer 幻灯片模板（XeLaTeX）
- `letter_1`: 纯 LaTeX 四季装饰信纸模板（Seasonal Letters，pdfLaTeX）

## 使用方法

```bash
quarto use template Victory-Hugo/S4-Quarto-temp/ctexart_1
quarto use template Victory-Hugo/S4-Quarto-temp/ctexart_2
quarto use template Victory-Hugo/S4-Quarto-temp/cbook_1
quarto use template Victory-Hugo/S4-Quarto-temp/cjcart
quarto use template Victory-Hugo/S4-Quarto-temp/CQMU-week-report
quarto use template Victory-Hugo/S4-Quarto-temp/beamer_dark_colorful
quarto use template Victory-Hugo/S4-Quarto-temp/beamer_white_simple
```

生成后可渲染：

```bash
quarto render <你的文件名>.qmd --to pdf
```

`ctexart_2` 需要华文中宋和 Times New Roman。进入生成的目录后，运行 `latexmk -xelatex template.tex` 编译正文和参考文献。

`letter_1` 使用 LaTeX 编译：进入目录后运行两次 `pdflatex main.tex`。

## 展示

### ctexart_1

![ctexart_1_1|200](https://picturerealm.oss-cn-chengdu.aliyuncs.com/obsidian/20260228151354476.png)

![ctexart_1_2|200](https://picturerealm.oss-cn-chengdu.aliyuncs.com/obsidian/20260228151453867.png)

### cbook_1

![cbook_1_1|200](https://picturerealm.oss-cn-chengdu.aliyuncs.com/obsidian/20260228151643841.png)

![image_1_2|200](https://picturerealm.oss-cn-chengdu.aliyuncs.com/obsidian/20260228151723764.png)

![image_1_3|200](https://picturerealm.oss-cn-chengdu.aliyuncs.com/obsidian/20260228151740657.png)

![cbook_1_4|200](https://picturerealm.oss-cn-chengdu.aliyuncs.com/obsidian/20260228151752270.png)
