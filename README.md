# git_study
操作步骤（GitHub Desktop）：

在 VS Code 或资源管理器里打开仓库根目录，创建或编辑 .gitignore 文件。
示例：
my_folder/
回到 GitHub Desktop，会看到 .gitignore 的改动出现在 “Changes” 里。
写提交说明，点击 “Commit to main”。
点击 “Push origin”。
如果这个文件夹之前已经提交过：
只改 .gitignore 不够，需要先取消跟踪。
最简单方式是在 GitHub Desktop 打开 “Repository” → “Open in Command Prompt/Terminal”，运行：

git rm -r --cached my_folder
然后回到 GitHub Desktop，再提交即可。
（如果你不想用命令行，也可以在文件列表里右键删除，再通过 “Discard changes” 恢复本地文件，但这通常更麻烦。）

如果你告诉我目录名，我可以把 .gitignore 规则直接写给你。
