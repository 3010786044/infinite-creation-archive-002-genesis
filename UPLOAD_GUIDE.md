# Zenodo / GitHub 上传材料说明

## 一、GitHub

建议仓库名：`infinite-creation-archive-002-genesis`  
仓库简介：`《无限创造档案》002：创世号——未来文明设计的开放思想档案。`  
建议可见性：Public。

上传本发行目录全部文件（含 HTML 分册、README、LICENSE、COPYRIGHT、CITATION.cff、`.zenodo.json` 等）。在仓库首页确认 README、许可和目录正常显示。可启用 GitHub Pages，将发布源设置为 `main` 分支根目录，以 `index.html` 作为阅读入口。

建议首次发布 Tag：`v1.0`，Release 标题：`《无限创造档案》002：创世号 v1.0 正式公开发行版`。Release 描述可直接使用 `RELEASE_NOTES.md`。

## 二、Zenodo 手动上传

1. 登录 <https://zenodo.org/>，选择 New upload。
2. 上传本目录中的完整发行 ZIP（建议同时上传 README.md、COPYRIGHT.md 和 RELEASE_NOTES.md，方便记录页直接阅读）。
3. Resource type 选择最贴近作品的 Publication / Other（如界面选项变化，以实际可选项为准）。
4. Title：`无限创造档案 002：创世号`。
5. Creators：`小明`（仅在作者确认为此署名时使用；如需 ORCID 或机构信息再补充，不要编造）。
6. Description：可使用 README.md 的项目简介。
7. Version：`1.0`；Language：Chinese；Access：Open。
8. License：选择 `CC BY-NC-SA 4.0`。请核对 Zenodo 实际显示的许可名称和标识。
9. Keywords 建议：未来文明；创造力；人工智能；Agent；脑启发计算；科技史；科学想象；文明设计。
10. 预览记录页，检查文件、标题、作者、许可、可见性及说明无误后再发布。
11. 发布后记录 DOI 与公开 URL，并将 DOI 回填到 README.md、CITATION.cff 和 GitHub Release。

注意：Zenodo 发布后文件不可随意覆盖；修订文件应按平台流程创建新版本。请在发布前完成权利审查与 ZIP 预览。

## 三、GitHub 与 Zenodo 联动

可以在 Zenodo 设置中连接 GitHub 并为目标仓库启用归档。之后通过 GitHub Release 触发归档与版本 DOI。首次联动前请确认 `CITATION.cff`、`LICENSE` 和 `.zenodo.json` 的元数据彼此一致；不要在尚未核对第三方权利前自动发布。

## 四、正式发布后需要回填

- Zenodo Version DOI：`待填写`
- Zenodo Concept DOI：`待填写（如平台提供）`
- GitHub Repository URL：`待填写`
- GitHub Pages URL：`待填写`
- 发布日期：`实际发布日期`
