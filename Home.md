欢迎访问 G.F.B.S.-Mirage 的 Wiki

- Mod Loader：Minecraft Forge
- Mod Loader Version：47.4.9+

### 本模组因MirageV服务器而生
- 开发者和服务器管理者们如何使用它？
这个模组大部分的功能可以使用命令方块；
所有的命令：
- MirageCallScript <script_id> --- 需OP2+权限,功能：模组内有一个自制脚本语言执行器，这个就是用来触发的(根据存储的脚本id)。
- MirageUploadedScript <script_id> <file_path> --- 需OP3+权限,功能：给自动脚本执行器上传脚本的指令，第二个参数使用Windows绝对路径。
- MirageDeleteScript <script_id> --- 需OP3+权限,功能：删除存储的脚本(使用id)。
- CameraShake <targets> <speed> <maxAmplitude> <duration> <riseTime> <fallTime> --- 摄像机振动(类似于地震)器的触发指令。
- playsoundglobal <sound_id> <volume> <sound_source> --- 需OP2+权限,功能：全局播放音频到主线路(所有客户端)；自称史山，有的模组不兼容
- Notification <targets> <tick> <title> <message> --- 需OP2+权限,功能：我勒个，右下角小QS弹窗！

- 所有的命令的具体功能自己看代码去吧！