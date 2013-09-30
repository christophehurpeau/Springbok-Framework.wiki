Scss : Global classes
==================


```css
.center{text-align:center}
.centered{margin:0 auto !important}
.clear{clear:both}
.pointer{cursor:pointer}
.bold{font-weight:bold}
.italic{font-style:italic}
.underline{text-decoration:underline;}
.alignRight{text-align:right}
.alignLeft{text-align:left}
.alignJustify{text-align:justify}
.faR{float:right;text-align:right}
.context{ overflow:auto; overflow-x:hidden; position:relative }
.nowrap{white-space:nowrap}
html body .hidden{display:none}
.hiddenText{text-indent:-99999px; @if $IE_COMPATIBILITY{ *text-indent:0; *font-size:0; *line-height:0; *overflow:hidden;} }

.floatR{float:right}
.floatL{float:left}

.aposR{position:absolute;right:0}
.aposT{position:absolute;top:0;left:0}
.aposTR{position:absolute;right:0;top:0}
.aposB{position:absolute;right:0;left:0;bottom:0}

.w1{width:1px;white-space:nowrap}


.smallinfo{font-size:0.88em}
.biginfo{font-size:1.18em}
.hugeinfo{font-size:1.4em}



.sepTop,ul.cSepTop li{margin-top:8px;padding-top:8px;}
.sepBot{margin-bottom:8px;padding-bottom:8px;}
.sepTop,.sepT,.sepTB,ul.cSepTop li{border-top:$SEP_BORDER;}
.sepL{border-left:$SEP_BORDER;}
.sepR{border-right:$SEP_BORDER;}
.sepBot,.sepB,.sepTB{border-bottom:$SEP_BORDER;}
```