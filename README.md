

# CQUThesis_2024
# 此仓库基于CQUThesis，免费开放，谨慎使用，对毕业造成任何影响，本人不负任何责任！
重庆大学毕业论文Latex模板（修改版）
编译时使用本地编译，否则可能导致一些字体格式问题，编译工具：xelatex->bibtex->xelatex->xelatex->xelatex

## 经过众多同学共同努力，该latex项目已基本和word格式一致，目前所发现不一致且未作修改地方如下，可考虑自行修改：
1. 页眉文字和下方下划线对齐方式不一致（word页眉文字没有和下划线左对齐，有一点小空隙；此模板完全左对齐了）
2. 目录中大标题之间行间距偏大一些，word中目录行间距全部20磅
3. 大标题与页面顶端距离不一致，word中空了一行，模板暂未找到在哪实现的距离控制
4. 三线表顶部线和底部线加粗问题，word中比此模板要粗一些
以上问题在格式要求中均没有具体要求，因此未作修改

## 本项目基于以下仓库，使用说明也在以下仓库中：
1. https://github.com/nanmu42/CQUThesis.git
2. https://github.com/neardws/My-Doctoral-Dissertation

感谢重庆大学TeX组以及neardws师兄

## 一些更改内容：
1. 修改目录、图表目录点线连接
2. 修改引用标号左对齐
3. 修改页眉页脚位置
4. 修复xltabular制作跨页表格报错，跨页表格caption请使用\newcommand{\bilingualcaption}[3]{%\caption[#1]{#2 \\ Table \thechapter.\arabic{table} #3}%}
5. 修改mathcal字体与word不一致问题


贡献者@yinguoweiOvO、@[DearCaat](https://github.com/DearCaat)、@[zfhxi](https://github.com/zfhxi)、@[HeTao](https://github.com/TankosTao)
