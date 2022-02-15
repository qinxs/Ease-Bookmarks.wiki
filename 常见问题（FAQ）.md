Welcome to the Ease-Bookmarks wiki!

Please use the translation if this document is not in your normal language.

## 是否支持 Firefox？

暂不支持

在扩展升级 `Manifest V3` 时，会尝试兼容

> 注：firefox 推荐使用 `userChrome` 方式自动隐藏书签

## 与其他同类扩展（比如 quick 书签菜单）的区别？

1. 本扩展的目的是替代浏览器原有书签栏，
所以会尽量去实现书签栏的功能（比如新增、编辑、删除、排序等）
2. 设计简洁、操作高效（比如多列显示、快捷键支持）
3. 一些特殊功能（比如完美支持js小书签、设置从任意文件夹启动，书签地址更新为当前网址等）
4. 本扩展没有明显的BUG...

> 注：本扩展设计时，参照了部分同类扩展（感谢 quick 书签菜单，vBookmarks，卡片书签等）

## 窗口宽度没跟随内容自动变化？

扩展宽度默认是只会变大，增大了后不会减小回去，

因为窗口大小变化会有明显的抖动（尝试了增加动画，但效果都不太好）

不过可以通过扩展控制台开启

参考 [keepMaxCols][keepMaxCols]

后面窗口大小变化抖动问题解决后 再改变这个默认值

## 为什么改为后台运行？

为了优化启动延迟问题

从 `v1.3.5` 版本开始，扩展改为后台运行了

尝试了其他各种方法，但效果都不明显，无奈~

## 为何没有 复制/粘贴 功能？

因为扩展支持拖拽排序，具体情况如下：

1. 当前文件夹下书签排序
2. 将当前文件件下的书签移动到当前目录的子文件夹中

而对于跨文件夹移动（类似的还有批量操作），

建议使用浏览器自带的书签管理器操作（比如Chrome：用快捷键 `Ctrl + Shift + O` 打开）

因为本扩展的书签不是以树形结构显示全部书签的，所以实现跨文件夹移动比较难

## 如何使用自定义样式？

1. 你需要了解 `css` 相关知识（[CSS 教程][CSS 教程]）
2. 打开 `popup` 窗口，在 `header` 区域 `右键 -> 检查` 查看 DOM 结构

> 注：如果修改的值存在css变量，直接修改该变量，如：

```css
:root {
  --color-theme: red;
}
```

## 扩展不能处理的问题

- 书签同步功能（[#2][#2]）
- 如 `chrome://restart` 这类书签，扩展无权限执行

## 我还有问题或者建议

如果你还有其他问题或者任何建议

欢迎提 [GitHub Issue][GitHub Issue]，请尽量清晰地描述你的想法...

[CSS 教程]: https://www.runoob.com/css/css-tutorial.html
[GitHub Issue]: https://github.com/qinxs/Ease-Bookmarks/issues
[keepMaxCols]: https://github.com/qinxs/Ease-Bookmarks#keepmaxcols
[#2]: https://github.com/qinxs/Ease-Bookmarks/issues/2
