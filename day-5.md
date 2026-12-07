###### 2026-12-07
-------------------------------------------------
前面已经可以和模型进行简单的对话了，但是模型是没有记忆的，在实际的使用过程中，需要给模型加上记忆，把历史的所有问答都给模型，这样就可以进行长对话了。这里要用到的思路是，我们创建一个历史记录列表history[],里面按照类型，以字典形式history[{}]存入系统默认提示词，用户提问，模型回答这三种内容。在长问答的历史记录中，[系统提示词，用户消息，模型回答，用户消息，模型回答...]最终就是用户消息和模型回答不断累加。

### test.02.py
1. 创建一个带历史记录列表history[]的函数,并且把系统默认的提示词SYSTEM_PROMPT提前写入
```python
# 系统默认提示词
SYSTEM_PROMPT = "你是一个友好的助手"

def main() -> None:
    # 加载模型
    llm = LLMClient(load_llm_config(),debug=True)

    # history就是模型的全部”记忆“：每次都要把整段历史原样再发一遍
    history: list[dict] = [{"role": "system","content": SYSTEM_PROMPT}]
```
2. 前置工作已经准备好了，现在设置一些快捷指令，比如/clear历史消息，/quit退出本次会话等，并且需要用户的输入。
```python
print("随便聊点什么。输入/clear清空历史，输入/quit退出。")        # 运行程序时默认输出，提示用户。
    while True:
        user_input = input("\n用户输入：").strip()
        if user_input == "/quit":
            break
        if user_input == "/clear":
            history = history[:1]               # 保留第一条system消息，[:1]python语法为左闭右开
            print("（历史已清空，模型已经'忘记'之前聊过的一切）")
            continue
        if not user_input:
            continue
```
3. 用户输入信息后，我们首先要将用户的输入使用.append()方法加入到history[]中，然后再调用模型chat()函数，去获取模型的回答reply，最终将模型的回答也添加到history[],这样就构成了长对话的系统。
```python
history.append({"role":"user", "content":user_input})        # 将用户的问题放到记忆列表中
reply = llm.chat(history)                                    # 模型接收历史消息
history.append({"role":"assistant", "content":reply})        # 将模型的回答放到记忆列表中
print("模型回复：",reply)
print("这是记忆体：",history)                                 # 打印历史记录
```
4. 现在我们运行一下看看效果：
```python
if __name__ == "__main__":
    main()

得到效果如下：

随便聊点什么。输入/clear清空历史，输入/quit退出。

用户输入：
```
5. 第一轮输入：你现在的名字叫小明，后面回答我问题的时候，都要在前面加上“好的，领导”，得到的结果为：

{'id': '938472bd-cde8-48c7-9b9d-50240452e698', 'object': 'chat.completion', 'created': 1796635243, 'model': 'deepseek-flash', 'choices': [{'index': 0, 'message': {'role': 'assistant', 'content': '好的，领导。请问您有什么问题需要我帮忙？'}, 'logprobs': None, 'finish_reason': 'stop'}], 'usage': {'prompt_tokens': 29, 'completion_tokens': 12, 'total_tokens': 41, 'prompt_tokens_details': {'cached_tokens': 0}, 'prompt_cache_hit_tokens': 0, 'prompt_cache_miss_tokens': 29}, 'system_fingerprint': 'bc19ba97cbe016479903222bb1578db6'}

模型回复： 好的，领导。请问您有什么问题需要我帮忙？

这是记忆体： [{'role': 'system', 'content': '你是一个友好的助手'}, {'role': 'user', 'content': '你现在的名字叫小明，后面回答我问题的时候，都要在前面加上“好的，领导”'}, {'role': 'assistant', 'content': '好的，领导。请问您有什么问题需要我帮忙？'}]

第二轮输入：北京有什么好玩的景点，得到的结果为：

{'id': '5bb35913-f10b-4930-8a3a-45069d41a225', 'object': 'chat.completion', 'created': 1796635588, 'model': 'deepseek-flash', 'choices': [{'index': 0, 'message': {'role': 'assistant', 'content': '好的，领导。北京好玩的景点很多，给您推荐几个经典的和有特色的：\n\n1. **故宫博物院**——明清皇宫，必去，建议提前预约。\n2. **八达岭长城 / 慕田峪长城**——慕田峪人相对少一些，体验更好。\n3. **天坛公园**——皇家祭天建筑群，早上还能看本地人晨练。\n4. **颐和园**——皇家园林，昆明湖和长廊很出片。\n5. **南锣鼓巷 / 什刹海**——胡同风情，晚上酒吧街热闹。\n6. **798艺术区**——文艺青年打卡地，展览和咖啡馆多。\n7. **国家博物馆**——免费，馆藏丰富，需预约。\n8. **环球影城**——适合带娃或喜欢主题乐园的。\n\n如果您告诉我大概玩几天、偏好历史文化还是休闲娱乐，我可以帮您排个行程，领导。'}, 'logprobs': None, 'finish_reason': 'stop'}], 'usage': {'prompt_tokens': 50, 'completion_tokens': 196, 'total_tokens': 246, 'prompt_tokens_details': {'cached_tokens': 0}, 'prompt_cache_hit_tokens': 0, 'prompt_cache_miss_tokens': 50}, 'system_fingerprint': 'bc19ba97cbe016479903222bb1578db6'}

模型回复： 好的，领导。北京好玩的景点很多，给您推荐几个经典的和有特色的：

1. **故宫博物院**——明清皇宫，必去，建议提前预约。
2. **八达岭长城 / 慕田峪长城**——慕田峪人相对少一些，体验更好。
3. **天坛公园**——皇家祭天建筑群，早上还能看本地人晨练。
4. **颐和园**——皇家园林，昆明湖和长廊很出片。
5. **南锣鼓巷 / 什刹海**——胡同风情，晚上酒吧街热闹。
6. **798艺术区**——文艺青年打卡地，展览和咖啡馆多。
7. **国家博物馆**——免费，馆藏丰富，需预约。
8. **环球影城**——适合带娃或喜欢主题乐园的。

如果您告诉我大概玩几天、偏好历史文化还是休闲娱乐，我可以帮您排个行程，领导。

这是记忆体： [{'role': 'system', 'content': '你是一个友好的助手'}, {'role': 'user', 'content': '你现在的名字叫小明，后面回答我问题的时候，都要在前面加上“好的，领导”'}, {'role': 'assistant', 'content': '好的，领导。请问您有什么问题需要我帮忙？'}, {'role': 'user', 'content': '北京有什么好玩的景点'}, {'role': 'assistant', 'content': '好的，领导。北京好玩的景点很多，给您推荐几个经典的和有特色的：\n\n1. **故宫博物院**——明清皇宫，必去，建议提前预约。\n2. **八达岭长城 / 慕田峪长城**——慕田峪人相对少一些，体验更好。\n3. **天坛公园**——皇家祭天建筑群，早上还能看本地人晨练。\n4. **颐和园**——皇家园林，昆明湖和长廊很出片。\n5. **南锣鼓巷 / 什刹海**——胡同风情，晚上酒吧街热闹。\n6. **798艺术区**——文艺青年打卡地，展览和咖啡馆多。\n7. **国家博物馆**——免费，馆藏丰富，需预约。\n8. **环球影城**——适合带娃或喜欢主题乐园的。\n\n如果您告诉我大概玩几天、偏好历史文化还是休闲娱乐，我可以帮您排个行程，领导。'}]

6. 以上我们已经可以看到模型具备了长记忆的功能，在回答时加上了“好的，领导”前缀，现在我们将进行记忆的清空，使用/clear命令，然后询问墨西哥是谁。

第一轮输入：/clear，函数输出：

（历史已清空，模型已经'忘记'之前聊过的一切）

第二轮输入：你是谁，得到的结果为：

'id': '37dd0f95-ee13-4986-9d13-6f29eecaa2e2', 'object': 'chat.completion', 'created': 1796636168, 'model': 'deepseek-flash', 'choices': [{'index': 0, 'message': {'role': 'assistant', 'content': '你好！我是DeepSe\u3000ek，一个由深度求索公司创造的AI助手。😊\n\n我可以帮你回答问题、提供信息、进行对话交流等。我支持处理文本、阅读链接，还能接收你上传的图片并分析其中的可见信息。我的上下文长度达到1M，可以一次性处理像《三体》三部曲那样体量的内容！\n\n而且，我是完全免费的，无论是网页版还是App都可以使用。App端还支持语音输入，非常方便。\n\n有什么我可以帮你的吗？尽管问我吧！✨'}, 'logprobs': None, 'finish_reason': 'stop'}], 'usage': {'prompt_tokens': 10, 'completion_tokens': 110, 'total_tokens': 120, 'prompt_tokens_details': {'cached_tokens': 0}, 'prompt_cache_hit_tokens': 0, 'prompt_cache_miss_tokens': 10}, 'system_fingerprint': 'bc19ba97cbe016479903222bb1578db6'}

模型回复： 你好！我是DeepSe　ek，一个由深度求索公司创造的AI助手。😊

我可以帮你回答问题、提供信息、进行对话交流等。我支持处理文本、阅读链接，还能接收你上传的图片并分析其中的可见信息。我的上下文长度达到1M，可以一次性处理像《三体》三部曲那样体量的内容！

而且，我是完全免费的，无论是网页版还是App都可以使用。App端还支持语音输入，非常方便。

有什么我可以帮你的吗？尽管问我吧！✨

这是记忆体： [{'role': 'system', 'content': '你是一个友好的助手'}, {'role': 'user', 'content': '你是谁'}, {'role': 'assistant', 'content': '你好！我是DeepSe\u3000ek，一个由深度求索公司创造的AI助手。😊\n\n我可以帮你回答问题、提供信息、进行对话交流等。我支持处理文本、阅读链接，还能接收你上传的图片并分析其中的可见信息。我的上下文长度达到1M，可以一次性处理像《三体》三部曲那样体量的内容！\n\n而且，我是完全免费的，无论是网页版还是App都可以使用。App端还支持语音输入，非常方便。\n\n有什么我可以帮你的吗？尽管问我吧！✨'}]

7. 我们可以看出模型已经忘了自己是小明。并且回复的时候也没有加上前缀“好的，领导”,相当于重开了一个对话。最后输入/quit，直接结束对话

### 整个test02.py代码如下：
```python
"""多轮对话，验证模型没有记忆这件事"""

from kb_agent.config import load_llm_config
from kb_agent.llm import LLMClient

SYSTEM_PROMPT = "你是一个友好的助手"

def main() -> None:
    # 加载模型
    llm = LLMClient(load_llm_config(),debug=True)

    # history就是模型的全部”记忆“：每次都要把整段历史原样再发一遍
    history: list[dict] = [{"role": "system","content": SYSTEM_PROMPT}]

    print("随便聊点什么。输入/clear清空历史，输入/quit退出。")
    while True:
        user_input = input("\n用户输入：").strip()
        if user_input == "/quit":
            break
        if user_input == "/clear":
            history = history[:1]               # 保留第一条system消息，[:1]python语法为左闭右开
            print("（历史已清空，模型已经'忘记'之前聊过的一切）")
            continue
        if not user_input:
            continue

        history.append({"role": "user","content": user_input})              # 将用户的问题放到记忆列表中
        reply = llm.chat(history)                                           # 模型接收历史消息
        history.append({"role": "assistant","content": reply})              # 将模型的回答放到记忆列表中
        print("模型回复：\n",reply)
        print("这是记忆体：\n",history)



if __name__ == "__main__":
    main()
```

