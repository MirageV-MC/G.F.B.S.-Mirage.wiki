欢迎访问 G.F.B.S.-Mirage 的 Wiki

- Mod Loader：Minecraft Forge
- Mod Loader Version：47.4.9+

### 本模组因MirageV服务器而生
- 开发者和服务器管理者们如何使用它？
这个模组大部分的功能可以使用命令方块；
所有的命令：
1. **`MirageCallScript <script_id>`**  
   - 功能：执行预存储的自定义脚本。  
   - 参数：  
     - `<script_id>`：脚本的唯一ID（字符串，不区分大小写，例如 `quest_1`）。  
   - 权限：OP Level 2+

2. **`MirageUploadedScript <script_id> <file_path>`**  
   - 功能：上传脚本文件到服务器。  
   - 参数：  
     - `<script_id>`：自定义脚本ID（不可重复）。  
     - `<file_path>`：服务器本地脚本文件**绝对路径**（例如 `D:\mirage\scripts\demo.txt`）。  
   - 权限：OP Level 3+

3. **`CameraShake <targets> <speed> <maxAmplitude> <duration> <riseTime> <fallTime>`**  
   - 功能：触发玩家镜头震动（类似地震效果）。  
   - 参数：  
     - `<targets>`：玩家选择器（`@a`、`@p`）或玩家名。  
     - `<speed>`：振动频率（单位：Hz，建议值 `5.0`）。  
     - `<maxAmplitude>`：最大偏移像素（建议值 `10.0`）。  
     - `<duration>`：总持续时间（单位：秒，例如 `8.0`）。  
     - `<riseTime>`：效果淡入时间（单位：秒，例如 `2.0`）。  
     - `<fallTime>`：效果淡出时间（单位：秒，例如 `2.0`）。  

4. **`playsoundglobal <sound_id> <volume> <sound_source>`**  
   - 功能：向所有玩家播放全局音效（**可能与某些音频模组冲突**）。  
   - 参数：  
     - `<sound_id>`：音效资源路径（格式 `命名空间:音效名`，如 `mirage:alarm`）。  
     - `<volume>`：音量（0.0~1.0）。  
     - `<sound_source>`：音源类别（可选 `master`、`music`、`record` 等）。  
   - 权限：OP Level 2+

5. **`Notification <targets> <tick> <title> <message>`**  
   - 功能：在玩家屏幕右下角显示通知（类似快捷栏上方提示）。  
   - 参数：  
     - `<targets>`：玩家选择器或玩家名。  
     - `<tick>`：通知显示时长（单位：游戏刻，20刻=1秒）。  
     - `<title>`：通知标题（支持颜色代码，如 `§c警报`）。  
     - `<message>`：通知内容（支持换行符 `\n`）。  
   - 权限：OP Level 2+

6. **`miragefog`**
   - 功能：控制全局自定义雾效果，包括颜色、范围和启用状态。
   - 权限：OP Level 2+
   - 子命令：
     - **`toggle [status]`** - 启用或禁用效果
       - 参数：`[status]` - 可选，true/false，不提供参数时切换状态
     
     - **`color <r> <g> <b>`** - 设置雾的RGB颜色
       - 参数：
         - `<r>` - 红色分量 (0.0~1.0)
         - `<g>` - 绿色分量 (0.0~1.0)
         - `<b>` - 蓝色分量 (0.0~)
     
     - **`range <start> <end>` - 设置雾的起始和结束距离
       - 参数：
         - `<start>` - 雾开始的距离 (≥0)
         - `<end>` - 雾达到最大浓度的距离 (≥起始距离)


- 所有的命令的具体功能自己看代码去吧！