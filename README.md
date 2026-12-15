# Lophine 自定义服务端语言包

每个 Minecraft 版本使用一个 `ver/<版本>` 分支，每种语言单独发布一个 ZIP。加载器按服务端实际版本读取分支根目录的 [release.json](release.json)，再按语言代码查找对应的 GitHub Release。

在 26.3 服务端上，将 `function.language.lang` 设为 `zh_jqm` 即可使用[极其猫](26.3/zh_jqm/)。`en_us` 使用内置英文，索引之外的其他语言沿用 Mojang 加载流程。

## 1. 添加语言

以下用 `zh_doge` 演示如何在 `ver/26.3` 新增语言。更新已有语言时，直接编辑它的目录。

1. 选一个未占用的语言代码，避开 `en_us` 和已有的 Mojang 语言代码。用小写英文字母开头，各段可包含小写字母和数字，段之间用 `_` 或 `-` 连接。
2. 将整个 [26.3/zh_jqm/](26.3/zh_jqm/) 复制为同级目录 `26.3/zh_doge/`。用 UTF-8 编辑译文，保留文件名、翻译键和占位符。
3. 将新目录提交到 `ver/26.3`，或通过 PR 合入该分支。等 Release 发布并校验通过后再更新索引。

| 文件 | 编辑要求 |
| --- | --- |
| `vanilla.json` | 翻译 JSON 字符串值，保留 `%s`、`%1$s` 等占位符。必须包含 `death.attack.player` 和 `chat.type.advancement.task`。 |
| `markdown/lophine.command.tps.*.md` | 翻译 TPS 模板中的文字，保留 `{players}`、`{uptime\|util}` 等参数和样式标记。必须包含 `lophine.command.tps.server.report.md`。 |

## 2. 打包并创建标签

在仓库根目录打开 PowerShell，以下命令在同一会话中执行。确认 `origin` 指向 `LophineLabs/custom-lang`，当前分支为 `ver/26.3`，且 `HEAD` 是要发布的源码提交。

- 标签格式为 `<版本>-<语言代码>-r<修订号>`。每种语言从 `r1` 开始，更新时依次使用 `r2`、`r3`。
- 附件名为 `lophine-<版本>-<语言代码>.zip`。更新时沿用同一文件名。

```powershell
$mcVersion = '26.3'
$localeCode = 'zh_doge'
$revision = 'r1'
$tag = "$mcVersion-$localeCode-$revision"
$asset = "lophine-$mcVersion-$localeCode.zip"
$zip = Join-Path (Split-Path -Parent $PWD.Path) $asset
$commit = git rev-parse HEAD

git archive --format=zip --prefix=locale/ "--output=$zip" $commit -- "$mcVersion/$localeCode"
if ($LASTEXITCODE -ne 0) { throw '打包失败，请检查版本和语言目录' }
$sha256 = (Get-FileHash -Algorithm SHA256 -LiteralPath $zip).Hash.ToLowerInvariant()
$zip
$sha256
```

ZIP 输出到仓库上一级目录。打开压缩包，确认文件路径如下。ZIP 文件大小和解压后文件总大小各自不得超过 2 MiB。

```text
locale/26.3/zh_doge/vanilla.json
locale/26.3/zh_doge/markdown/lophine.command.tps.server.report.md
```

确认内容后，为打包时使用的同一提交创建标签。推送成功后再创建 Release。

```powershell
git tag $tag $commit
if ($LASTEXITCODE -ne 0) { throw '创建标签失败，请检查修订号是否已使用' }
git push origin "refs/tags/$tag"
```

## 3. 发布 Release 并校验

1. 在 [新建 Release](https://github.com/LophineLabs/custom-lang/releases/new) 页面选择刚推送的标签，例如 `26.3-zh_doge-r1`。
2. 填写标题和变更说明。只上传 `lophine-26.3-zh_doge.zip`，无需额外的 `.sha256` 附件。发布 Release。
3. 在刚才的 PowerShell 会话中核对 GitHub 附件的 `digest`。若找不到附件或摘要不一致，先检查标签、文件名和上传的 ZIP。

```powershell
$release = Invoke-RestMethod "https://api.github.com/repos/LophineLabs/custom-lang/releases/tags/$tag"
$upload = $release.assets | Where-Object { $_.name -ceq $asset }
if ($upload.digest -cne "sha256:$sha256") { throw '附件缺失或 SHA-256 不匹配' }
"校验通过：$tag / $asset"
```

## 4. 更新索引并验证

校验通过后，在 [release.json](release.json) 的 `languages` 中添加新条目，保留其他语言的映射。以下是发布示例语言后的内容。

```json
{
  "languages": {
    "zh_jqm": "26.3-zh_jqm-r1",
    "zh_doge": "26.3-zh_doge-r1"
  }
}
```

将索引提交到 `ver/26.3`。确认[加载器读取的索引](https://raw.githubusercontent.com/LophineLabs/custom-lang/refs/heads/ver/26.3/release.json)已更新，再在独立实例中将 `function.language.lang` 设为 `zh_doge` 并重启。检查日志中的 `Verified Release 26.3-zh_doge-r1`，再执行 `tps` 核对模板。空缓存首次下载会显示 `downloaded`，复用已校验的 ZIP 会显示 `cache hit`。

更新已有语言时，只改该语言对应的标签。需要回滚时，将它改回上一个可用标签并提交，重启服务端后生效。
