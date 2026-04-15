# 2026 届中山大学航空航天学院硕士学位论文 latex 模板

## 变更

上游：[https://github.com/1FCENdoge/SYSUThesis](https://github.com/1FCENdoge/SYSUThesis)

基于航院硕士学位论文做了一些调整

主要调整了英文目录（虽然用不到了），中英文 caption，页眉横线，中英文摘要格式，参考文献格式

## 编译

如果使用 VSCode 的 latex workshop 插件，没有办法触发 xelatex 编译：

在 `C:\Users\your_username\.vscode\extensions\james-yu.latex-workshop-x.x.x` 找到 package.json

可以在 `"latex-workshop.latex.tools"` 看到

```json
{
    "name": "xelatexmk",
    "command": "latexmk",
    "args": [
        "-synctex=1",
        "-interaction=nonstopmode",
        "-file-line-error",
        "-xelatex",
        "-outdir=%OUTDIR%",
        "%DOC%"
    ],
    "env": {}
},
```

因此直接在 VSCode 终端输入 `latexmk` 即可使用 xelatex 编译

## 使用方法

最终论文取 latex 模板导出的中英文摘要、符号表、正文、附录，和 word 模板中之外的部分拼接

## 踩过的坑

本来想用 latex 的中英文目录的，但是调来调去还是间距比学院 word 模板略宽，算了

要想用 word 模板的中文目录，就要遵循它的目录和正文中对应标题超链接的页码规矩，就要在 word 模板中新加对应的空白页面，使得 word 目录页码和我的 latex 对齐，真的太卡手了

好在 word 模板的英文目录没有超链接，于是可以用英文目录的方式来做中文目录

其中需要注意修改标题名字之后，后面对应的点要手动补充，直到多一个点就触发换行为止。否则标题文字部分的间距会不对

在写长标题的时候触发了第一行间距一直异常的大，不论怎么增删标题后面的点都没有办法改变的情况。此时回退，从一个正常 item 开始，将标题后面的点删得非常的少，然后打长标题，此时就不会触发异常间距

在复制 item 的时候遇到了复制 item 的顶格格式会干扰原始 item 的情况，此时回退，在原始 item 回车，新增一个空白行，然后在空白行复制 item，就不会干扰原始 item 了（因为此时影响的是空白行），最后把空白行删掉就好了

word 模板中，第一页密级和编号需要对齐，编号需要加 []

附录格式要按照这个来，这个是位于一个单独的通知文件中，学院给的 word 模板中的附录格式不对

![](./figures/app.jpg)