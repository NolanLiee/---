# 细致到每一次鼠标点击的教程：阿里云部署本地大模型

> 有时候我们手头没有足够的显存资源部署大模型，但是又存在一些细致琐碎的模型调用需求，想要的模型又没有开放api，直接调用huggingface api又存在各种奇怪的网络问题，这个时候就可以考虑先把模型下载到本地，再把本地模型部署到云服务器。阿里云赠送的免费资源足以支持完成基于llama3 7B这种模型开展的十几个小时的科研工作。
> 

## 1. 云计算资源准备

### a.免费计算时领取

1. 找到阿里云-权益- 免费试用主页


    <img width="1411" height="485" alt="image" src="https://github.com/user-attachments/assets/60e0cca1-5537-44b9-bcfc-c18425e28c6e" />


    
3. 申领DSW250个免费计算时，并根据模型需要选择参数，这里我选择的是一个A10，30G显存
    
    <img width="368" height="432" alt="image 1" src="https://github.com/user-attachments/assets/31c7e19a-7765-4bf1-85c7-7dee3798a79c" />



### b.开通PAI功能

1. 在阿里云官网找到PAI工作台
    
  <img width="1026" height="448" alt="image 2" src="https://github.com/user-attachments/assets/1c2b497b-2787-42b3-bab2-a852e17289c2" />


    
2. 创建一个交互式建模实例DSW
    
<img width="1371" height="632" alt="image 3" src="https://github.com/user-attachments/assets/deac823b-e05f-40c5-872e-32561f1a8047" />

    
3. 选择你想使用的资源和配置环境，7B的模型用图示的资源方案即可，可根据模型参数量调整资源投入

<img width="974" height="442" alt="image 4" src="https://github.com/user-attachments/assets/a71c99a0-87e4-408c-ba83-de9b4c649a71" />



4. 启动工作台

<img width="1145" height="373" alt="image 5" src="https://github.com/user-attachments/assets/fbf92639-43cd-41a9-92b6-96875d318583" />


## 2. 上传本地模型

<aside>
👨🏻‍💻

如果从huggingface上下载模型发现速度太慢，可以使用hf-mirror网站提供的镜像，网站也提供下载器可提高将模型下载到本地的效率。[https://hf-mirror.com/](https://hf-mirror.com/)

</aside>


<img width="1410" height="655" alt="image 6" src="https://github.com/user-attachments/assets/b376bad2-4884-41b5-9688-ae3e29d78482" />



打开后，在左侧文件栏上传自己的本地模型，并可保存在类似于localmodel文件夹中

如果模型的safetensors文件比较大，可以逐个上传，不要一起拖到服务器文件夹，防止文件损坏。（上传缓存有限）

## 3.配置大模型部署依赖

根据你的工作需要，在terminal界面调出的终端中使用终端指令安装各类包，如torch、transformer中的Autotokenizer, AutoModelForcausalLM等

<img width="1424" height="661" alt="image 7" src="https://github.com/user-attachments/assets/a0284eec-6e1e-43b0-acfd-fe32065253d0" />



## 4.编写部署脚本，可参考：test.py

```python
import gc
import oss2
from transformers import AutoTokenizer, AutoModelForCausalLM
import torch
from transformers import LlamaForCausalLM

# 指定本地模型路径

HF_HUB_OFFLINE=1

tokenizer = AutoTokenizer.from_pretrained("./localmodel")
model = AutoModelForCausalLM.from_pretrained("./localmodel" , device_map="auto")
input_text =
```

其中必须设置HF_HUB_OFFLINE=1，或在终端中全局设置，否则会出现网络报错。终端中全局设置方法可参考hf-mirror网站的教程。

# 5.运行脚本，享受结果
