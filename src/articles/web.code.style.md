---
title: 不再为代码格式分心：前端工程化配置实践
shortTitle: 前端代码风格统一实践
description: 从缩进、引号和 CRLF 带来的日常摩擦出发，记录一次使用 Prettier、EditorConfig、Husky 与 GitHub Actions 搭建前端代码格式化流水线的实践。
isOriginal: true
category:
  - web
tag:
  - config
  - code style
sticky: false
star: true
breadcrumbExclude: false
order: 2
article: true
---

代码格式本不该成为开发时需要反复惦记的事情。它应该像保存文件一样自然：规则提前约定好，编辑器负责执行，Git 负责守住底线，CI 负责最后一道检查。

<!-- more -->

这次，我从一个几乎没有格式约束的 VuePress 项目开始，逐步搭起了 EditorConfig、Prettier、lint-staged、Husky 和 GitHub Actions 组成的完整链路。

## 背景：为什么代码格式总在消耗精力

这次改造前，项目里的格式基本靠编辑器默认行为和个人习惯决定：

- 有人使用 2 个空格缩进，有人使用 4 个；有人按 Tab 键时插入真正的 `\t`，有人插入空格。
- 字符串有时使用单引号，有时使用双引号；语句有时带分号，有时不带。
- Windows 工作区可能保存为 CRLF，Linux 和 CI 环境则使用 LF。
- 某些文件末尾没有换行，另一些文件却带有多余空行。
- 本地看起来没有问题的提交，到了 CI 中可能因为文件格式不同而失败。

这些问题单独看都很小，但它们会持续打断开发思路。更麻烦的是，只要规则只存在于某个人的编辑器设置里，团队就很难得到完全一致的结果。

所以这次的目标不是“写一套很复杂的规范”，而是让格式问题尽可能变成默认行为。

## 预期目标

最终希望达到以下状态：

- 使用 2 个空格缩进，不使用 Tab 字符。
- 所有文本文件统一使用 UTF-8 和 LF 换行。
- 文件末尾保留一个换行，删除多余行尾空格。
- JavaScript、TypeScript 等代码优先使用双引号，语句末尾保留分号。
- 保存文件时自动格式化。
- 提交前只格式化本次暂存的文件。
- CI 在构建和部署前再次检查格式。
- 不再依赖个人的编辑器设置来维持项目规范。

整个流程可以概括为：

```text
编辑并保存
  -> EditorConfig 约束基础文本格式
  -> Prettier 格式化代码
git commit
  -> Husky 触发 lint-staged
  -> lint-staged 只检查暂存文件
git push
  -> GitHub Actions 执行 format:check
  -> 构建并部署 GitHub Pages
```

## 一、用 EditorConfig 统一基础文本格式

EditorConfig 是一个跨编辑器的配置规范，主要管理缩进、编码、换行符、文件末尾换行和行尾空格。

项目根目录的 `.editorconfig` 配置如下：

```ini
root = true

[*]
charset = utf-8
indent_style = space
indent_size = 2
insert_final_newline = true
trim_trailing_whitespace = true
end_of_line = lf

[*.md]
trim_trailing_whitespace = false
```

其中几个配置需要特别说明：

- `root = true`：停止向父目录继续查找 EditorConfig。
- `indent_size = 2`：一级缩进使用 2 个空格。
- `end_of_line = lf`：与 Linux、Docker 和 CI 环境保持一致。
- `insert_final_newline = true`：文件最后一行后保留一个换行符。
- `trim_trailing_whitespace = true`：保存时删除行尾空格。

Markdown 单独关闭了行尾空格清理，因为两个连续空格在 Markdown 中可能表示强制换行。

这里有一个容易忽略的问题：**EditorConfig 是规范，不代表每个编辑器都会原生支持它。** IDEA 和 Visual Studio 通常可以直接读取，但在 VS Code 中需要安装 `EditorConfig for VS Code` 扩展。

安装扩展后，VS Code 才会把 EditorConfig 中的缩进、换行和保存行为映射到编辑器中。没有扩展时，`.editorconfig` 可能只会被 Prettier 读取，而不会影响 VS Code 自身的保存动作。

另外，EditorConfig 只影响之后的保存行为，不会在打开文件时主动重写已有内容。修改配置后，已有文件仍需要重新格式化或保存一次。

## 二、用 Prettier 负责代码外观

EditorConfig 管不到引号、分号、对象换行和代码行宽，这些交给 Prettier。

先在项目中安装 Prettier：

```powershell
npm install --save-dev prettier
```

创建 `.prettierrc.json`：

```json
{
  "singleQuote": false,
  "semi": true,
  "jsxSingleQuote": false,
  "proseWrap": "preserve"
}
```

这表示：

- JavaScript 和 TypeScript 字符串优先使用双引号。
- 语句末尾添加分号。
- JSX 属性使用双引号。
- Markdown 尽量保留原始段落换行。

缩进宽度和使用空格还是 Tab，并没有在这里重复配置。Prettier 默认会读取 `.editorconfig`，因此 `tabWidth` 和 `useTabs` 可以继续由 EditorConfig 统一提供。

### 配置 `.prettierignore`

Prettier 不应该处理依赖、构建产物、锁文件、缓存和第三方资源。项目中的 `.prettierignore` 配置如下：

```text
# 依赖
node_modules/

# 构建产物和缓存
src/.vuepress/dist/
src/.vuepress/.temp/
src/.vuepress/.cache/
coverage/

# 锁文件
package-lock.json
yarn.lock
pnpm-lock.yaml
bun.lockb

# 生成文件和压缩文件
*.min.js
*.min.css

# Husky 生成目录
.husky/_/

# 静态资源
src/.vuepress/public/assets/

# 日志和临时文件
*.log
tmp/
```

这里要注意：**Prettier 不会自动读取 `.gitignore`。** 被 Git 忽略的文件仍然可能被 Prettier 扫描，所以需要单独维护 `.prettierignore`。

最后在 `package.json` 中增加两个脚本：

```json
{
  "scripts": {
    "format": "prettier --write .",
    "format:check": "prettier --check ."
  }
}
```

`format` 用于主动修复格式，`format:check` 用于 CI 中只检查、不修改文件。

## 三、让 VS Code 在保存时自动格式化

安装 VS Code 的 `Prettier - Code formatter` 扩展后，在项目 `.vscode/settings.json` 中配置：

```json
{
  "editor.formatOnPaste": true,
  "editor.detectIndentation": false,
  "editor.comments.insertSpace": true,
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode"
}
```

这几个配置的职责分别是：

- `editor.formatOnSave`：保存时触发格式化。
- `editor.formatOnPaste`：粘贴内容时触发格式化。
- `editor.defaultFormatter`：指定使用 Prettier。
- `editor.detectIndentation`：禁止 VS Code 根据文件内容自动猜测缩进。

需要区分 VS Code 配置与 Prettier 配置的优先级：

```text
VS Code 决定什么时候格式化、调用哪个格式化器
Prettier 配置文件决定具体格式规则
```

当项目中存在 `.prettierrc` 时，Prettier 会优先使用项目配置，而不是 VS Code 中的通用格式选项。这样做的好处是：无论通过编辑器、命令行还是 CI 执行 Prettier，结果都一致。

如果团队处在无法安装扩展的内网环境，也可以在 `.vscode/settings.json` 中补充 `editor.tabSize`、`editor.insertSpaces`、`files.eol`、`files.trimTrailingWhitespace` 和 `files.insertFinalNewline` 作为兜底。扩展提供更好的体验，但项目规范不应该完全依赖扩展是否安装成功。

## 四、用 lint-staged 和 Husky 守住提交入口

保存时格式化依赖个人编辑器。如果某台机器没有配置好，或者有人通过其他工具修改了文件，仍可能把未格式化的内容提交进仓库。

因此需要把检查前移到 Git 提交阶段。

安装依赖：

```powershell
npm install --save-dev lint-staged husky
```

初始化 Husky：

```powershell
npx husky init
```

创建 `.lintstagedrc.json`：

```json
{
  "*.{js,cjs,mjs,jsx,ts,tsx,vue,html,css,scss,json,md,yml,yaml}": "prettier --write"
}
```

在 `.husky/pre-commit` 中写入：

```sh
npx lint-staged
```

lint-staged 的特点是只处理本次已经进入暂存区的文件，而不是每次提交都格式化整个项目。格式化完成后，它会将修改重新加入暂存区。

`package.json` 中还需要保留：

```json
{
  "scripts": {
    "prepare": "husky"
  }
}
```

当其他人克隆项目并执行 `npm install` 或 `npm ci` 时，npm 会执行 `prepare` 生命周期脚本，重新建立 Husky 的 Git Hook。

这条链路并不替代保存时格式化，而是提供提交层面的保障：

```text
保存格式化：提高开发体验
lint-staged：阻止明显未格式化的内容进入提交
```

## 五、用 Git 属性统一换行符

换行符是最容易被忽略、也最容易在不同系统之间产生差异的部分。

Windows 常用 CRLF，也就是 `\r\n`；Linux、macOS 和大多数 Web 构建环境常用 LF，也就是 `\n`。如果没有明确规则，同一个文件在不同系统中可能被反复识别成“整文件修改”。

这次决定统一使用 LF，并在根目录添加 `.gitattributes`：

```gitattributes
* text=auto eol=lf
```

这表示：

- Git 自动识别文本文件。
- 文本文件进入仓库时规范化为 LF。
- 检出到工作区时也使用 LF。
- 二进制文件不会被当作文本转换。

即使本机仍保留 `core.autocrlf=true`，对于匹配该规则的文件，`.gitattributes` 中的 `eol=lf` 仍会优先生效。

添加规则后，已有文件不会立刻改变。需要先规范化并提交：

```powershell
git add --renormalize .
git diff --cached --stat
git commit -m "chore: normalize line endings to LF"
```

可以用下面的命令检查当前工作区是否还存在 CRLF：

```powershell
git ls-files --eol | Select-String "w/crlf"
```

如果没有任何输出，就说明已跟踪文本文件都使用了 LF。

这里还要区分两个容易混淆的概念：

- `insert_final_newline = true` 表示文件末尾保留一个换行符。
- 空行表示最后一个换行符之后还有额外内容行，通常需要额外的 `\n`。

因此，文件末尾带换行，并不等于文件末尾多出一个空行。

## 六、在 CI 中加入格式检查

本地配置可以提高效率，但真正能阻止问题进入主分支的，仍然是 CI。

部署工作流在正式构建前增加了格式检查：

```yaml
- name: 构建文档
  env:
    NODE_OPTIONS: --max_old_space_size=8192
  run: |-
    npm run format:check
    npm run docs:build
    > src/.vuepress/dist/.nojekyll
```

这段配置的作用是：

1. 执行 `prettier --check .`。
2. 只要发现未格式化文件，当前任务立即失败。
3. 格式检查通过后才执行 VuePress 构建。
4. 创建 `.nojekyll`，避免 GitHub Pages 忽略以下划线开头的资源目录。

最终，代码格式检查、构建和部署串成了一条完整的自动化流程：

```text
保存文件 -> 自动格式化
提交代码 -> lint-staged 再检查暂存文件
推送代码 -> GitHub Actions 检查整个项目并部署
```

## 注意事项与排查思路

配置完成后，仍有一些细节需要留意。

### 1. 未修改的文件可能不会触发保存动作

如果只是重新打开文件并直接保存，VS Code 可能认为文件没有变化，不会真正写盘执行清理动作。需要让文件进入已修改状态后再保存。

### 2. 配置必须真正写入磁盘

在 VS Code 中修改配置文件后如果没有保存，Git 和 Prettier 看到的仍然是旧版本。排查配置不生效时，先确认文件没有未保存状态。

### 3. Prettier 检查失败不一定代表代码有实质问题

如果大量文件同时失败，很可能只是 CRLF 尚未转换为 LF。使用 `git ls-files --eol` 可以快速区分换行问题和实际格式问题。

### 4. `.gitattributes` 不会主动重写历史文件

它只影响之后的 Git 操作。已有文件需要重新格式化、重新检出或执行规范化命令。

### 5. `prettier.configPath` 会覆盖项目配置查找

一般情况下，让 Prettier 自动查找项目根目录的 `.prettierrc` 即可。如果显式设置 `prettier.configPath`，它会始终使用指定配置，并忽略项目自己的配置，使用时需要谨慎。

## 结语

这次改造最重要的收获，不是学会了几个配置项，而是理解了它们各自的职责边界：

```text
EditorConfig：编辑器保存时的基础文本规则
Prettier：代码格式化规则
lint-staged：提交前的暂存文件处理
Husky：Git Hook 管理
.gitattributes：Git 仓库和检出时的换行规范
GitHub Actions：最终检查与自动化部署
```

单独使用其中任何一个工具都能解决一部分问题，但只有把它们串起来，才能形成真正稳定的工程约束。

代码风格规范不应该依靠开发者在每次写代码时反复提醒自己。好的配置应该让正确格式成为默认结果，让开发者把注意力重新放回业务、设计和写作本身。

至此，格式问题终于从一件需要经常留意的事情，变成了一条默认运行的流水线。
