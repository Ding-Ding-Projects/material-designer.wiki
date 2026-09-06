# Task-resume helper repair

The daemon task-preparation path called `resolveAgentResumePromptPolicy` without
importing it, resulting in `resolveAgentResumePromptPolicy is not defined`.
The repair restores the named import from the existing module. Stored sessions,
resume decisions, and transcript fallback behavior are unchanged.

- Source: [commit 0d0ada9ee](https://github.com/Ding-Ding-Projects/material-designer/commit/0d0ada9ee1665f8a8a87464d3a750730da07c6bb)
- Details: [daemon article](https://github.com/Ding-Ding-Projects/material-designer/blob/main/docs/architecture/daemon.md#task-preparation-and-session-resumption)
- Current verification: [issue #19](https://github.com/Ding-Ding-Projects/material-designer/issues/19)
- Progress: [Discussion #20](https://github.com/Ding-Ding-Projects/material-designer/discussions/20)

The exact missing import was reproduced before repair and verified present after.
Imported-source verification reports 13,224 expected files, 1,320 declarations,
and zero gaps. Both synchronized offline documentation outputs validate 92 articles.
A running installation needs the corrected daemon build and a restart. No
successful installed task or new release is claimed by source verification alone.

## 粵語

伺服器有呼叫續接函式，但漏咗匯入。修正只補返綁定，唔改儲存資料或續接
判斷。來源及92篇離線文件已核對；現有安裝要用修正後版本並重新啟動。
真正安裝執行同發佈結果請睇上面問題及進度記錄，唔會用來源核對冒充完成。