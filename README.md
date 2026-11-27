# engine-image

engine-image 是 Peck、Pith、Pomelo 共用的图片引擎（独立 Rust 库，计划中）：图片交给模型之前的处理（HEIC 等格式转换、缩放到模型的上限、按 EXIF 转正、截图）、图片的本机 OCR（Vision，和 engine-pdf 的做法一致）、`image_find`（在图里找字，靠 OCR）。界面、文件权限、业务数据归 App。

> 只建了仓库，还没开工（问卷里是「以后再说」）。开工时先问站主程度，从 v0.1.0 计划写起。版本大纲见 `ROADMAP.md`，规则见 `CLAUDE.md`。
