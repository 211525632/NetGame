### 一 、Clone项目到本地 与 初始化

#### 1.1项目Clone与设置：

前提是你安装好了git bash，当然，可以使用其他任何git软件和编译器。

1. 新建一个文件夹用于存放unity项目，请保证对这个文件夹的完全控制.例如：D:/Unity Project

2. 转到Unity Project目录，右键——》（更多选项，可能有）——》Open Git Bash Here

3. 初始化git仓库：`git init`

4. 下载/初始化LFS：`git lfs install`

5. 复制项目的命令 `git clone https://github.com/211525632/ShuMei_Competition.git`

6. 完成复制后，切换到`ShuMei_Competition`目录下打开Gitbash

   1. 第一种方式：不关闭当前界面，输入指令:`cd ShuMei_Competition`即可

   2. 第二种方式：关闭这个界面，在文件管理器中打开刚下载下来的目录，按照步骤2的方式打开。

      最终大概呈现如下：

      ​	注意：必须要看到途中的蓝色（main）或者（master）

      <img src="./MarkdownPhoto/image-20250902210820897.png" alt="image-20250902210820897" style="zoom: 50%;" />

7. 设置远程仓库地址：`git remote add origin https://github.com/211525632/ShuMei_Competition.git` `

   1. 可以使用 `git remote -v`查看是否完成配置

完成上述操作了之后，建议打开 Unity Hub ，导入项目，看看是否有错。

#### 1.2导入项目到Unity：

1. 打开Unity Hub

2. 添加——》从磁盘添加项目

   ![image-20250901221817463](./MarkdownPhoto/image-20250901221817463.png)

3. 转到Unity Project下面的刚刚下载的目录（应该是`ShuMei_Competition`）

4. 点击`ShuMei_Competition`目录 ——》 打开

5. 等待转完。

<img src="./MarkdownPhoto/image-20250901222025979.png" alt="image-20250901222025979" style="zoom: 50%;" />



完成之后会出现这个样子：

<img src="./MarkdownPhoto/image-20250901223037185.png" alt="image-20250901223037185"  />



> 注意：如果”LFS测试“文件，不存在，就有问题。



---

### 二、每一次上传自己'本次提交'时的操作

1. 与当前远程仓库的内容进行同步：直接：`git pull origin` 

   > 第一次clone下来的就不需要，但是之后每次上传本地修改之前都需要这一步

2. 检索并尝试添加大文件进入lfs：

   ```
   find ./Assets -type f -size +99M ! -path './.git/*' -print0 |
     while IFS= read -r -d '' f; do
         [[ $(git check-attr filter "$f" | grep -o 'lfs$') != 'lfs' ]] && printf '%s\n' "$f"
     done
   ```

3. 对于打印出来的结果进行复制，并添加进入LFS追踪(每一条都需要)：

   `git lfs track "你复制的Path/例如/Assests/bigFile.x"`

   如果没有则不用管，这个操作是放置你的资源过大上传不了github。

4. 添加所有修改：`git add .`

   - 或者你很清楚本次提交修改了哪些文件，则可以：`git add ./Assets/到/你修改的目录`

5. 检查是否存在其他没add的文件:`git status`

   - 看到没有红色的文件名的时候就完全add了

6. 提交你的修改：`git commit -m "你的提交信息"`。

   - 这时，你的提交还没有上传的Github远端

   - 如果你此时没做好，可以选择先不向下执行。

   - 尽量完成一次较为完整的功能时，再选择朝下面进行

7. 推送本次提交到远端: `git push origin`，这一步，尽量在打开梯子的环境下执行，会快一些

#### 三、约束：

##### 1、提交信息，

对于提交信息这边进行一些约束：（2.4 的提交信息）

1. 建模同学来说：

   1. 对于模型级别的操作：加上`model`前缀

   2. 对于场景级别的操作：加上`scene`前缀

      例如：`model: 完成了xxx一系列模型的导入`

2. 对于代码：

   1. `feature`前缀代表新的功能

   2. `fix`前缀代表代码整理（即不修改运行时代码的整理性质行为）

   3. `bugfix` 代表bug修复

      

这个规则存在的目的 ：

​	一是为了支持后面回滚的方便性，可以直接回滚到你之前修改的位置。

​	二是让每次提交尽可能的趋于单一 操作/功能/阶段 ，防止提交信息混乱。



目前就先这样，后面有新标准的时候，来修改本文件，同时推送到Github上即可。