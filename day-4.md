###### 2026-12-03
---------------------------------------------
1. 前期工作已经准备好了，现在要准备连接大模型，并向大模型发送消息，验证是否可正常使用。在这里我们先使用HTTP请求，使用POST方法得到响应结果，这里复习一下POST方法必须的参数：请求地址（url），请求体（payload），请求头（headeeers）。在当前的环境中，请求地址就是模型地址（LLM_BASE_URL+/chat/completions），请求体包含了调用模型的类型（LLM_API_MODEL）和要发送的消息（messages），请求头中需要包含模型的密钥（LLM_API_KEY）。有了这几样东西就可以给模型发消息，得到响应内容即模型回答（responses）。
2. 首先先创建一个模型客户端：class LLMClient，给这个客户端类添加一个初始化函数,这个初始化函数的作用是在，只要这个类被调用，就会自动去获取所想要加载的模型参数（LLMConfig）
```python
class LLMClient:
    def __init__(self,config:LLMConfig,debug: bool = False):
        self.config = config                                # 将获取到的模型参数赋给config对象
        self.debug = debug
        # base_url 是服务地址（如 https://api.deepseek.com），真正的对话接口在 /chat/completions。所以提前拿出来，拼接好
        self.url = config.base_url.rstrip("/") + "/chat/completions"
```
3. 以上已经拿到了模型的参数信息，现在就要发送HTTP请求去获取回答内容。创建一个对话请求chat,这里面messages就是我们需要发送的内容，遵循规则为一个系统提示词和一条用户信息组成最基本单元[{"role": "system", "content": "这是系统默认提示词"},{"role": "user", "content": "这是用户问题。"}],payload目前只需要填两个参数：模型名称和用户输入信息，headers则需要包含身份认证信息，即api密钥。至此已组成HTTP协议下，POST请求的最小单元，即可调用函数发起请求得到响应信息response
```python
    def chat(self,messages: list[dict])-> str:
        """把一段对话（messages）发给模型，返回模型的回复文本。"""
        payload = {
            "model": self.config.model,
            "messages": messages
        }
        headers = {"Authorization":  f"Bearer {self.config.api_key}"}
        responses = requests.post(self.url, json=payload, headers=headers,timeout= 60 )
```
4. 得到响应信息后，我们需要对响应信息进行判断是不是我们需要的，正常情况下，响应码responses.status_code为200，即为响应成功，模型有返回内容。这里我就踩了一个坑，我在.env文件中，模型配的是deepseek的，但是url写的是智谱大模型的连接，所以一直返回的500
```python
        if responses.status_code != 200:                                                    # 判断接口状态是否是200，不是的话就抛出异常返回状态码以及响应体前500字
            raise LLMError(f'接口返回HTTP{responses.status_code}: {responses.text[:500]}')
        data = responses.json()
        if self.debug:                                                                      # 判断debug是否开启为Ture，是的话打印响应内容
            print(data)
```
5. 有时候我们会遇到这种情况，status_code显示为200，但是响应结果中的内容不对，比如显示{'code': 500, 'msg': '返回失败'}等等。这时候我们就需要多加一层判断，通过上面的返回我们可以看见content就被包围在这个这段内容里面，我们发现它是在chioces的值里面，那么我们就判断chioces是否在响应结果中，在的话就继续取值，不在就直接报错。
```python
        # 有些网关返回 HTTP 200 但 body 里是错误信息（比如 {'code': 500, 'msg': '404 NOT_FOUND'}），
        # 只查状态码会漏掉，导致后面 KeyError: 'choices'，所以这里再确认一次
        if "choices" not in data:
            raise LLMError(f"响应中没有 choices 字段，接口可能报错了：{str(data)[:500]}")
        return data["choices"][0]["message"]["content"]            # 通过上面的返回内容可以发现，获取content的路径为data["choices"][0]["message"]["content"]  
```
6. 至此以上已经构造好了一个简单的对话系统，我们在当前文件下进行测试
```python
if __name__ == "__main__":
    LCM = LLMClient(load_llm_config(),debug=True)
    LCM.chat( messages = [
        {"role": "system", "content": "你是一个简洁的技术助手，回答不超过 50 个字。"},
        {"role": "user", "content": "用一句话解释什么是 Agent（智能体）。"},
    ])
```
以上的响应结果为：
```
{'id': '22bac0cb-80ca-4f28-a4fc-98197f552144', 'object': 'chat.completion', 'created': 1796288941, 'model': 'deepseek-flash', 'choices': [{'index': 0, 'message': {'role': 'assistant', 'content': 'Agent 是能感知环境、自主决策并采取行动以完成目标的智能系统。'}, 'logprobs': None, 'finish_reason': 'stop'}], 'usage': {'prompt_tokens': 27, 'completion_tokens': 18, 'total_tokens': 45, 'prompt_tokens_details': {'cached_tokens': 0}, 'prompt_cache_hit_tokens': 0, 'prompt_cache_miss_tokens': 27}, 'system_fingerprint': 'bc19ba97cbe016479903222bb1578db6'}
```
成功获取到了响应内容，说明以上代码无误。
### 整个llm.py文件代码如下：
```python
import requests

from kb_agent.config import LLMConfig, load_llm_config

class LLMError(Exception):
    """调用大模型的时候抛出的异常."""

class LLMClient:
    def __init__(self,config:LLMConfig,debug: bool = False):
        self.config = config                                    # 将获取到的模型参数赋给config对象
        self.debug = debug
        # base_url 是服务地址（如 https://api.deepseek.com），真正的对话接口在 /chat/completions,所以提前拿出来，拼接好
        self.url = config.base_url.rstrip("/") + "/chat/completions"

    def chat(self,messages: list[dict])-> str:
        """把一段对话（messages）发给模型，返回模型的回复文本。"""
        payload = {
            "model": self.config.model,
            "messages": messages
        }
        headers = {"Authorization":  f"Bearer {self.config.api_key}"}
        responses = requests.post(self.url, json=payload, headers=headers,timeout= 60 )
        if responses.status_code != 200:                                                    # 判断接口状态是否是200，不是的话就抛出异常返回状态码以及响应体前500字
            raise LLMError(f'接口返回HTTP{responses.status_code}: {responses.text[:500]}')
        data = responses.json()
        if self.debug:
            print(data)
        # 有些网关返回 HTTP 200 但 body 里是错误信息（比如 {'code': 500, 'msg': '404 NOT_FOUND'}），
        # 只查状态码会漏掉，导致后面 KeyError: 'choices'，所以这里再确认一次
        if "choices" not in data:
            raise LLMError(f"响应中没有 choices 字段，接口可能报错了：{str(data)[:500]}")
        return data["choices"][0]["message"]["content"]                             # 通过打印data的值可以发现，获取content的路径为data["choices"][0]["message"]["content"]

if __name__ == "__main__":
    LCM = LLMClient(load_llm_config(),debug=True)
    LCM.chat( messages = [
        {"role": "system", "content": "你是一个简洁的技术助手，回答不超过 50 个字。"},
        {"role": "user", "content": "用一句话解释什么是 Agent（智能体）。"},
    ])
```
现在要进行第一次的模型对话测试，在demos文件夹下新建一个py文件：test01.py
### test01.py
7.  创建一个方法，先创建LLMClient客户端对象，并告诉它使用哪个模型，然后再调用chat()方法，传入messages就好。
```python
def main()->None:
    llm = LLMClient(load_llm_config(),debug=True)
    messages = [
        {"role": "system", "content": "你是一个简洁的技术助手，回答不超过 50 个字。"},
        {"role": "user", "content": "用一句话解释什么是 Agent（智能体）。"},

    ]
    reply = llm.chat(messages)
    print("\n模型回复:",reply)
```
在本地运行：
```python
if __name__ == "__main__":
    main()
```
响应结果为：
```
{'id': 'a890e888-8451-4551-82d6-2fd2c985e620', 'object': 'chat.completion', 'created': 1796290409, 'model': 'deepseek-flash', 'choices': [{'index': 0, 'message': {'role': 'assistant', 'content': 'Agent 是能感知环境、自主决策并采取行动以完成目标的智能系统。'}, 'logprobs': None, 'finish_reason': 'stop'}], 'usage': {'prompt_tokens': 27, 'completion_tokens': 18, 'total_tokens': 45, 'prompt_tokens_details': {'cached_tokens': 0}, 'prompt_cache_hit_tokens': 0, 'prompt_cache_miss_tokens': 27}, 'system_fingerprint': 'bc19ba97cbe016479903222bb1578db6'}

模型回复: Agent 是能感知环境、自主决策并采取行动以完成目标的智能系统。
```
### 整个test01.py文件完整代码如下：
```python
"""第一次和大模型对话"""
from kb_agent.config import load_llm_config
from kb_agent.llm import LLMClient


def main()->None:
    llm = LLMClient(load_llm_config(),debug=True)

    messages = [
        {"role": "system", "content": "你是一个简洁的技术助手，回答不超过 50 个字。"},
        {"role": "user", "content": "用一句话解释什么是 Agent（智能体）。"},

    ]

    reply = llm.chat(messages)
    print("\n模型回复:",reply)

if __name__ == "__main__":
    main()
```
以上就是一个简单的大模型问答系统
