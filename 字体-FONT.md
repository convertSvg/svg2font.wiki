### TrueType

**TrueType**是由[美国](https://zh.wikipedia.org/wiki/美国)[苹果公司](https://zh.wikipedia.org/wiki/苹果公司)和[微软](https://zh.wikipedia.org/wiki/微软)公司共同开发的一种[计算机](https://zh.wikipedia.org/wiki/电脑)[轮廓](https://zh.wikipedia.org/w/index.php?title=轮廓&action=edit&redlink=1)[字体](https://zh.wikipedia.org/wiki/字体)（[曲线描边字](https://zh.wikipedia.org/wiki/襯線字)）类型标准。这种类型字体文件的[扩展名](https://zh.wikipedia.org/wiki/扩展名)是`.ttf`，类型代码是`tfil`。

早在1980年代末，苹果公司为了对抗[Adobe](https://zh.wikipedia.org/wiki/Adobe)公司的[Type 1](https://zh.wikipedia.org/w/index.php?title=Type_1&action=edit&redlink=1)[PostScript](https://zh.wikipedia.org/wiki/PostScript)字体，设计开发了TrueType。之后[微软](https://zh.wikipedia.org/wiki/微软)加入了开发，[Windows](https://zh.wikipedia.org/wiki/Windows)操作系统的字体格式基本上都统一成TrueType，而在苹果的[Mac OS](https://zh.wikipedia.org/wiki/Mac_OS)却成了PostScript和TrueType对立的局面。TrueType后来也被[Linux](https://zh.wikipedia.org/wiki/Linux)等系统使用，成为标准字体。TrueType的主要强项在于它能给开发者提供关于字体显示、不同字体大小的像素级显示等的高级控制。

在新开发的[OpenType](https://zh.wikipedia.org/wiki/OpenType)类型字体中，可以选择PostScript还是TrueType作为记述方式。

### OpenType

**OpenType**，是一种可缩放字体（scalable font）[计算机字体](https://zh.wikipedia.org/wiki/电脑字体)类型，采用[PostScript](https://zh.wikipedia.org/wiki/PostScript)格式，是[美国](https://zh.wikipedia.org/wiki/美國)[微软公司](https://zh.wikipedia.org/wiki/微软公司)与[Adobe](https://zh.wikipedia.org/wiki/Adobe)公司联合开发，用来替代[TrueType](https://zh.wikipedia.org/wiki/TrueType)字体的新字体。这类字体的[文件扩展名](https://zh.wikipedia.org/wiki/文件扩展名)有`.otf、.ttf、.ttc`，类型代码是`OTTO`，现行标准为OpenType 1.8.2。

OpenType也叫Type 2字体，是由Microsoft和Adobe公司开发的另外一种字体格式。它也是一种轮廓字体，比TrueType更为强大，最明显的一个好处就是可以在把PostScript字体嵌入到TrueType的软件中。并且还支持多个平台，支持很大的字符集，还有版权保护。可以说它是Type 1和ueType的超集。 

OTF主要优点：

1）增强的跨平台功能

2）更好的支持Unicode标准定义的国际字符集

3）支持高级印刷控制能力

4）生成的文件尺寸更小

5）支持在字符集中加入数字签名，保证文件的集成功能

OTF——opentype 苹果机与PC机都能很好应用的兼容字体！ 

TTF——truetype PC机应用较好，苹果机兼容性很差！ 

06、07年开始OT全面普及，到现在，很多设计师已经不提供TT版本的作品了，市面上的TT都是历史遗留产。adobe在02年就把旗下产品全部换成OT

### 网页开放字体格式(WOFF)

WOFF （网页开放字体格式） 是由 Mozilla 与 Type Supply, LettError 及其他组织协同开发的一种新的网页字体格式。它使用了一种压缩版本，类似于 TrueType, OpenType, Open Font 所采用的 SFNT 结构，不过还添加了共用数据及用户私有数据结构，其中包括了自定义空间，其允许厂家和经销商提供许可证。

以下是使用 WOFF 的三个好处：

1. 字体采用压缩格式，相对于使用不压缩的 TrueType, OpenType 的网站，将占用更少的带宽，获得更快的加载速度。
2. 许多字体经销商并不愿意将 TrueType 或 OpenType 的许可证颁发给网站，他们更愿意颁发 WOFF 的许可证。这对于网站开发者来说将是一个福音。
3. 无论是收费还是免费的浏览器厂家都喜欢 WOFF 格式，因此它很可能成为未来的主流与跨平台字体格式。

通过 [`@font-face`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/@font-face) 这个 CSS 属性来为你的网站使用 WOFF 字体。它的工作方式与 OpenType 和 TrueType 十分相似，除了因使用压缩技术而使你的内容更快地加载。

### color fonts（扩展）

什么是颜色字体?

- 带来了多种颜色，色调，纹理和透明度
- 包括矢量形状，位图图像，甚至包括字体文件

彩色字体代表了数字排版的关键演变，在字体文件中引入了丰富的图形功能。由于采用了新的字体格式，彩色字体终于成为数百万广告素材的现实。

颜色字体可以影响任何类型的文本，因为它们可能包含任何类型的字符，包括表情符号和图标。

颜色字体有时被称为彩色字体，实际上颜色字体更准确，因为它们可能包括多色，灰色或甚至单色字符。

Resources：

[colorfonts](https://www.colorfonts.wtf/#section6)

[how-to-use-opentype-svg-fonts](https://www.pixelsurplus.com/blog/how-to-use-opentype-svg-fonts)

[SVG — The SVG (Scalable Vector Graphics) table](https://docs.microsoft.com/zh-cn/typography/opentype/spec/svg)

[SVG & colors in OpenType fonts](https://hacks.mozilla.org/2014/10/svg-colors-in-opentype-fonts/)

[OpenType-SVG color fonts](https://helpx.adobe.com/fonts/using/ot-svg-color-fonts.html#application-support)

[fontself](https://www.fontself.com/)

### OpenType 工具

[opentype.js](https://opentype.js.org/) 是一个 OpenType 和 TrueType 字体解析器，检查原始字体元数据，`glyph`拆分。

### other source

[WOFF File Format 2.0](https://www.w3.org/TR/WOFF2/)

[WOFF File Format 1.0](https://www.w3.org/TR/WOFF/)

[Web开放字体格式 WOFF]([https://zh.wikipedia.org/wiki/Web%E9%96%8B%E6%94%BE%E5%AD%97%E5%9E%8B%E6%A0%BC%E5%BC%8F](https://zh.wikipedia.org/wiki/Web開放字型格式))

[Web 字体简介: TTF, OTF, WOFF, EOT & SVG](https://zhuanlan.zhihu.com/p/28179203)

[TrueType](https://zh.wikipedia.org/wiki/TrueType)

[OpenType](https://zh.wikipedia.org/wiki/OpenType)

[网页开放字体格式(WOFF)](https://developer.mozilla.org/zh-CN/docs/WOFF)

