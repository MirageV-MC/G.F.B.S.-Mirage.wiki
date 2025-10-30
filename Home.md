欢迎访问 G.F.B.S.-Mirage 的 Wiki

- Mod Loader：Minecraft Forge
- Mod Loader Version：47.4.9+

### 本模组因MirageV服务器而生
- 开发者和服务器管理者们如何使用它？
这个模组大部分的功能可以使用命令方块；
所有的命令：

### 1. **`MirageCallScript <script_id>`**
- **功能**：执行预存储的自定义脚本。
- **参数**：
  - `<script_id>`：脚本的唯一ID（字符串，不区分大小写，例如 `quest_1`）。
- **权限**：OP Level 2+ 或特权玩家

### 2. **`MirageUploadedScript <script_id> <file_path>`**
- **功能**：上传脚本文件到服务器。
- **参数**：
  - `<script_id>`：自定义脚本ID（不可重复）。
  - `<file_path>`：服务器本地脚本文件**绝对路径**（例如 `D:\mirage\scripts\demo.txt`）。
- **权限**：OP Level 3+ 或特权玩家

### 3. **`MirageDeleteScript <script_id>`**
- **功能**：删除已上传的脚本文件。
- **参数**：
  - `<script_id>`：要删除的脚本ID。
- **权限**：OP Level 3+ 或特权玩家
- **反馈**：
  - 成功：`成功删除脚本: <script_id>`
  - 失败：`删除脚本失败: <script_id> (脚本可能不存在)`

### 4. **`CameraShake <targets> <speed> <maxAmplitude> <duration> <riseTime> <fallTime>`**
- **功能**：触发玩家镜头震动（类似地震效果）。
- **参数**：
  - `<targets>`：玩家选择器（`@a`、`@p`）或玩家名。
  - `<speed>`：振动频率（单位：Hz，建议值 `5.0`）。
  - `<maxAmplitude>`：最大偏移像素（建议值 `10.0`）。
  - `<duration>`：总持续时间（单位：秒，例如 `8.0`）。
  - `<riseTime>`：效果淡入时间（单位：秒，例如 `2.0`）。
  - `<fallTime>`：效果淡出时间（单位：秒，例如 `2.0`）。
- **权限**：OP Level 2+ 或特权玩家
- **限制**：上升时间和下降时间之和不能大于总持续时间

### 5. **`CameraShakeStop <targets>`**
- **功能**：立即停止指定玩家的镜头震动效果。
- **参数**：
  - `<targets>`：玩家选择器或玩家名。
- **权限**：OP Level 2+

### 6. **`playsoundglobal <sound_id> [volume] [sound_source]`**
- **功能**：向所有玩家播放全局音效（**可能与某些音频模组冲突**）。
- **参数**：
  - `<sound_id>`：音效资源路径（格式 `命名空间:音效名`，如 `mirage:alarm`）。
  - `[volume]`：可选，音量（0.0~1.0），默认1.0。
  - `[sound_source]`：可选，音源类别（`master`、`music`、`record`等），默认`master`。
- **权限**：OP Level 2+ 或特权玩家
- **特性**：支持音效ID自动补全和相关性排序

### 7. **`Notification <targets> <tick> <title> <message>`**
- **功能**：在玩家屏幕右下角显示通知（类似快捷栏上方提示）。
- **参数**：
  - `<targets>`：玩家选择器或玩家名。
  - `<tick>`：通知显示时长（单位：游戏刻，20刻=1秒）。
  - `<title>`：通知标题（支持颜色代码，如 `§c警报`）。
  - `<message>`：通知内容（支持换行符 `\n`）。
- **权限**：OP Level 2+ 或特权玩家

### 8. **`miragefog`** - 雾效果控制系统
- **功能**：控制全局自定义雾效果，包括颜色、范围和启用状态。
- **权限**：OP Level 2+ 或特权玩家
- **子命令**：

  - **`toggle [status]`** - 启用或禁用效果
    - 参数：`[status]` - 可选，true/false，不提供参数时切换状态
  
  - **`color <r> <g> <b>`** - 设置雾的RGB颜色
    - 参数：
      - `<r>` - 红色分量 (0.0~1.0)
      - `<g>` - 绿色分量 (0.0~1.0)
      - `<b>` - 蓝色分量 (0.0~1.0)
  
  - **`range <start> <end>`** - 设置雾的起始和结束距离
    - 参数：
      - `<start>` - 雾开始的距离 (≥0)
      - `<end>` - 雾达到最大浓度的距离 (≥起始距离)

  - **`status`** - 显示当前雾效果状态
    - 输出示例：`雾效果状态: 启用, 颜色: R=0.50 G=0.50 B=0.50, 范围: 0.0-1.0, 渐变时间: 1000毫秒`

  - **`transition <duration>`** - 设置雾效果渐变时间
    - 参数：`<duration>` - 渐变持续时间（毫秒，0~10000）

  - **`sync`** - 强制同步雾效果设置给所有客户端

### 9. **`MirageGFBsEvent`** - 自定义事件系统
- **功能**：执行预注册的自定义事件处理器
- **权限**：OP Level 2+
- **子命令**：

  - **`exec <eventId>`** - 执行指定事件
    - 参数：`<eventId>` - 事件唯一标识符

  - **`list`** - 列出所有已注册的事件ID
    - 输出示例：`已注册的事件列表(3个): 1. quest_start 2. boss_spawn 3. area_unlock`

### 10. **`mirageprivilege`** - 特权玩家管理系统
- **功能**：管理特权玩家白名单和自动OP权限
- **权限**：OP Level 3+
- **子命令**：

  - **`add <targets|username>`** - 添加玩家到特权白名单
    - 参数：玩家选择器或具体用户名

  - **`remove <targets|username>`** - 从特权白名单移除玩家
    - 参数：玩家选择器或具体用户名

  - **`list`** - 显示当前特权玩家列表
    - 输出示例：`特权玩家列表 (2): player1, player2`

  - **`autoop`** - 自动OP权限管理
    - **`enable`** - 启用自动OP权限
    - **`disable`** - 禁用自动OP权限  
    - **`status`** - 查看自动OP状态
    - **`setlevel <level>`** - 设置特权玩家OP等级（0-4）


- 所有的命令的具体功能自己看代码去吧！