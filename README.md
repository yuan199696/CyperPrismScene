# CyberPrism 共创场景库

本仓库是 **CyberPrism 共创场景库** 的元数据仓库。任何用户都可以通过 Pull Request 把自己的场景仓库登记到这里，让其他 CyberPrism 用户浏览并一键导入。

## 文件说明

- `scenes.json`：共创场景库元数据文件，场景列表和客户端展示内容都从这里读取。
- `README.md`：本说明文件。

## 提交自己的场景仓库

### 1. 准备自己的场景仓库

在自己的 GitHub 仓库根目录放置：

- **一个或多个 `.CPS` 场景包**（必须）；
- **最多一个 README 文件**（可选，例如 `README.md`）。

除了 `.git` 目录、`.CPS` 文件和这个 README 外，仓库根目录不能包含任何其他文件或子目录，否则 CyberPrism 会判定仓库不合法并停止导入。

`.CPS` 由 CyberPrism 的「场景管理 → 导出场景」生成。一个 `.CPS` 可以包含一个或多个场景，但必须符合以下格式：

```text
scenes/<场景 UID>/
  <场景 UID>.js
  <场景 UID>.cpp
```

每个场景目录必须且只能包含一个 JS 和一个 C++ 文件；场景元数据写在 JS 的 `CYBERPRISM_SCENE_PACKAGE` 标记块中，不需要 `manifest.json`。

### 2. 在 scenes.json 中登记

Fork 本仓库，在 `scenes.json` 数组中追加一条记录：

```json
{
  "author": "你的昵称",
  "show_name": "列表展示名称，建议使用场景名称",
  "category": "场景分类/子分类",
  "github_repo_url": "https://github.com/你的用户名/你的场景仓库.git",
  "type": "scene"
}
```

字段说明：

| 字段 | 必填 | 说明 |
|---|---|---|
| `author` | 是 | 作者昵称 |
| `show_name` | 是 | 场景库列表展示名称，建议使用场景名称 |
| `category` | 是 | 场景分类，多个分类用 `/` 分割，最多 3 个 |
| `github_repo_url` | 是 | 你自己的场景仓库的 HTTP(S) 地址，建议使用 `.git` 结尾地址 |
| `type` | 是 | 固定为 `scene` |

示例：

```json
[
  {
    "author": "fanfanfan",
    "show_name": "雨夜霓虹",
    "category": "特效/城市",
    "github_repo_url": "https://github.com/example/cyberprism-scene-rain.git",
    "type": "scene"
  }
]
```

同一个 `github_repo_url` 不要重复登记；重复项会被客户端忽略。

### 3. 提交 Pull Request

提交修改后的 `scenes.json`，发起 Pull Request。合并后，其他 CyberPrism 用户刷新「共创场景库」即可看到并一键导入你的场景。

## 更新已登记的场景

直接在自己的场景仓库中提交新的 `.CPS` 文件或修改场景内容即可。CyberPrism 客户端会记录导入时的 commit id，用户下次刷新共创场景库时如果发现仓库有更新，会显示「更新」按钮，点击后重新导入。

如果只是修改 `scenes.json` 中的展示名称、分类或作者，不需要更新场景仓库本身。

## 使用镜像地址

CyberPrism 客户端支持设置 Git 镜像前缀，执行克隆或更新时会自动把镜像地址追加到仓库地址前面。镜像地址由客户端用户自行填写，不需要在本仓库配置。

## 许可

提交 PR 即表示你同意将场景仓库的导入和使用授权给 CyberPrism 用户。请确保你拥有场景内容的发布权利。
