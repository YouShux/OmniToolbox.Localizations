# OmniToolbox.Localizations

本仓库保存 Omni Toolbox 本体、公共控件和内置模块的官方多语言词条。`OmniToolbox.Common` 在构建时嵌入各语言编译词库，运行时由 `OmniLoc` 按稳定 ID 与当前界面语言按需解析；本地模块与在线模块的作者词条随模块源码或 DLL 通过 `ModuleLocalization.Create` 交付。

## 语言与资源

| 语言 | 语言代码 | 文件 | 要求 |
| --- | --- | --- | --- |
| 简体中文 | `zh-CN` | `ChineseSimplified.xlf` | 完整源文，词条非空 |
| 繁体中文 | `zh-TW` | `TraditionalChinese.xlf` | 从简体源文转换生成，键集和占位符完整一致 |
| 英语 | `en` | `English.xlf` | 键集和占位符完整一致，译文非空 |
| 韩语 | `ko` | `Korean.xlf` | 键集和占位符完整一致，译文非空 |
| 日语 | `ja` | `Japanese.xlf` | 键集和占位符完整一致，译文非空 |

语言代码、文件名及界面显示名称由 `UILanguages` 集中定义，`Supported` 指定以上 5 种界面语言。`UILanguage` 保留德语、法语既有枚举值以兼容旧配置与模块契约，不在界面列出；韩语定义为 `Korean = 6`。译文文件的 `source-language` 固定为 `zh-CN`，`target-language` 使用对应语言代码；简体源文件不声明 `target-language`。

游戏原有术语按同表、同行的目标客户端原文维护；插件自有说明按功能实际含义自然翻译。语言身份由资源映射与 XLIFF 语言声明确定，不按文本字形推断。翻译时保留格式化占位符、指令、数字、单位及游戏符号。

官方本体词库的键集完整且译文全部非空时，对应界面语言才允许切换。外部扩展模块在当前界面语言拥有完整译文时显示目标语言，缺少或未完成外语译文时自动回退至简体中文或繁体中文，不会因缺少译文暂停模块；仅当当前语言与简繁回退词库均缺少目标键时才明确报错。

## 修改与校验

维护简体源文时保持既有词条 ID、`xml:space`、格式化占位符和指令语义稳定。新增完整句子使用独立词条，修改简体源文后同步各语言 `source` 副本与 `target` 译文，繁体中文由生产转换器统一生成。

在 `OmniToolbox` 主仓库根目录运行：

```powershell
dotnet run --project tools/OmniToolbox.LocalizationTool -c Release -- --generate-traditional OmniToolbox.Localizations
dotnet run --project tools/OmniToolbox.LocalizationTool -c Release -- --validate-localizations OmniToolbox.Localizations
```

校验涵盖资源名称、语言角色、重复 ID、五语种键集与源文副本一致性、非空译文、非法字符、简繁转换一致性及格式化占位符；缺少简繁资源或任一校验失败均返回非零退出码。

## 模块词条契约

- **外部本地与在线模块（API 1）**：使用 `ModuleLocalization.Create(source, translations)`。简体 `source` 必须包含非空的 `Title`、`Description` 及全部实际使用的词条键；宿主自动生成繁体中文，英语、韩语、日语可通过可选 `translations` 字典按需补充。注册时宿主对词库做只读快照复制，不持有外部可变字典引用。
- **内置模块**：使用 `ModuleLocalization.FromResources` 将模块内局部键显式绑定至本仓库的官方稳定资源 ID。界面绘制时按当前语言读取，模块自建的显示或搜索缓存按 `OmniLoc.Revision` 失效刷新；界面语言切换统一经 `TreeHouseManager.SetLanguageAsync` 提交。

`TreeTools` 提供通用简繁转换与拼音搜索能力，`AddonToolkit` 与共享原生界面组件接收调用方传入的显示文本；插件专属词条由 `OmniToolbox.Common` 与各业务模块持有。
