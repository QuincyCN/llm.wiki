# 安装过程<br>
安装项目需要python包，执行<br>
pip install -r requirements.txt<br>
国内可以使用清华镜像，执行<br>
pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple<br>

## 1.使用本地模型<br>
如果不想启动时下载模型，可以code中列出模型路径，类似<br>
`text2vec = HuggingFaceEmbeddings(model_name="C:/work/kbot/model/text2vec-base-chinese", model_kwargs={'device': device})`

# 问题解决：
## 1.如果遇到<br>
Failed to build llama-cpp-python<br>
ERROR: Could not build wheels for llama-cpp-python, which is required to install pyproject.toml-based projects<br>
解决办法：<br>
通过<a href="https://visualstudio.microsoft.com/zh-hans/vs/">这里</a>下载 Visual Studio 2022 并且安装<br>

安装时，左边 模块 请选择 <br>
“使用C++桌面开发”，并且 右边请选择 <br>
> --- MSVC v143....<br>
> --- v143生成工具的 C++...<br>
> --- 用于windows的C++ CMake工具<br>
> --- Windows 11 SDK<br>
> 可选<br>
> --- Intellicode<br>
> --- Github Copilot<br>

请将类似如下路径加入到环境变量 PATH 中<br>
C:\Program Files\Microsoft Visual Studio\2022\Community\Common7\IDE\CommonExtensions\Microsoft\CMake\CMake\bin<br>
C:\Program Files\Microsoft Visual Studio\2022\Community\Common7\IDE\CommonExtensions\Microsoft\CMake\Ninja<br>
C:\Program Files\Microsoft Visual Studio\2022\Community\Common7\IDE\VC\Linux\bin\ConnectionManagerExe<br>

在CMD的conda下执行cmake，如果没有出错，说明安装配置正确<br>

# 浏览器测试REST的扩展
微软Edge浏览器有个扩展Boomerang，测试REST API感觉不错，可以尝试一下。<br>
在Edge中扩展，搜索 Rest client，能够在列表中搜索到<br>
可以创建service/folder/request，并且命名和保存<br>
