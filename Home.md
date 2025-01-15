# JavSP-NotRename 修改内容
### 1. 增加可以保持原始文件名不变的选项
**修改`config.yml`**、 **`config.py`**、**`__main__.py`** ，**新增 `restore.py`**

**新增选项 `config.yml -> file -> enable_restore`**，控制文件名的处理方式。

- **`false`**：按程序设置的方式重命名文件，**不恢复原始文件名**。

- **`true`**：处理完文件后，**恢复原始文件名**。

### 2. 调整nfo格式以适配Jvedio
**修改 `nfo.py`**
- 调整了 `num` 和 `cid` 字段的写入格式，以适配 [Jvedio](https://github.com/hitchao/Jvedio)。

### 3. 禁用功能
- 禁用了 **自动检测更新** 功能。
- 禁用了从源代码运行时对 **Git** 的依赖。
