# 字体说明 · To Yingying

网站现在用的是两种自托管拉丁字体（放在 `src/assets/fonts/`，共约 148KB）：

| 字体 | 用在哪 |
| --- | --- |
| Dancing Script | 英文手写体大标题（To my dearest Yingying、章节标题） |
| Cormorant Garamond | 英文衬线体（日期、数字、小标签） |

中文字体使用系统字体回退，顺序是：
`楷体 Kaiti SC / STKaiti / KaiTi` → `宋体 Songti SC / STSong / Noto Serif SC`。
所以在 iPhone / Mac 上会呈现手写感的楷体，在 Windows 上是宋体，都是正经的纸感字体。

## 想换成别的字体

1. 把字体文件（woff2 优先）放进 `src/assets/fonts/`。
2. 打开 `src/styles/global.css`，在最上面的 `@font-face` 区域添加：

```css
@font-face {
  font-family: 'My Font';
  src: url('../assets/fonts/my-font.woff2') format('woff2');
  font-display: swap;
}
```

3. 在同一个文件的 `@theme` 里，把 `--font-script` 或 `--font-serif`
   的第一项改成 `'My Font'`。

中文手写字体体积很大（通常 3～10MB），如果一定要用，
建议只做「用到的字」的子集，或者直接用 CDN 的按需分片字体。

这个目录本身可以放你下载的字体的原始文件（不会被自动加载），
真正会被打包的是 `src/assets/fonts/` 里的文件。
