AIGW-kong
API网关+AI网关，除了提供基础的API网关功能：负载均衡、认证鉴权、限流限频、WAF、流量监控等，还提供AI网关功能。统一各厂商如openai、qwen、deepseek的API接入、提示词模版、提示词守卫、API/token监控等功能
项目基于kong + postgres + alloy + loki + prometheus + grafana
promtail进入EOL，项目使用alloy代替
日志收集系统由ELK改为更轻量化、云原生的loki代替

1.运行/关闭容器
docker compose up -d
docker compose down 2.容器说明
kong: API网关、AI网关
postgres: 存储kong相关配置
alloy: 收集kong日志，推送到loki
loki: 日志聚合系统，存储、查询
prometheus: 监控kong相关指标
grafana: 对loki和prometheus的指标进行可视化分析3.文件说明
./alloy/config.alloy: alloy配置文件，发现docker容器并收集日志，只收集kong容器的日志，将日志推送到loki
./grafana/grafana.ini: grafana配置文件，相关主题、免密登录等
./grafana/dashboards: 预设仪表盘.json文件，数据源都为Prometheus，一个显示基础仪表盘，一个显示AI相关仪表盘
./grafana/provisioning/dashboards: 预设仪表盘
./grafana/provisioning/datasouces: 预定义数据源
./kong: kong声明式配置文件
./kong_data: postgresql数据存放目录，这里不用卷，已经定义了相关内容
./loki/local-config.yml: loki配置文件，设置监听端口等
./prometheus/prometheus.yml: prometheus配置文件，监控prometheus本身和kong
.env: docker-compose.yml相关环境变量
docker-compose.yml: 项目部署文件
POSTGRES_PASSWORD: 数据库密码4.相关端口说明
3000: grafana页面端口
3100: loki获取日志端口
8000: kong监听请求http端口
8001: kong admin-api http端口
8002: kong GUI管理界面端口
8443: kong监听请求https端口
8444: kong admin-api https端口
8445: kong GUI管理界面https端口
9090: prometheus页面端口
5.AIGW相关功能
5.1.根据请求头x-llm: {{model_name}}调用不同的模型
示例
调用百度ernie模型
curl -X POST http://localhost:8000/1/chat -H "x-llm: paddle" -H "Content-Type: application/json" -d "{\"messages\":[{\"role\":\"user\",\"content\":\"你好\"}]}"

{"id":"chatcmpl-ad59fd6b-0f2d-4392-a548-dcad679251d4","object":"chat.completion","created":1773305004,"model":"/home/aistudio/30652/f75d969834bf524235896cc2c632fcb3866dcabc/ERNIE-4.5-21B-A3B-Paddle","choices":[{"index":0,"message":{"role":"assistant","content":"你好呀！很高兴见到你～今天有什么想聊的？是工作、学习、生活，还是其他有趣的话题呢？😊","multimodal_content":null,"reasoning_content":null,"tool_calls":null,"prompt_token_ids":null,"completion_token_ids":null,"prompt_tokens":null,"completion_tokens":null},"logprobs":null,"draft_logprobs":null,"finish_reason":"stop"}],"usage":{"prompt_tokens":9,"total_tokens":37,"completion_tokens":28,"prompt_tokens_details":{"cached_tokens":0,"image_tokens":0,"video_tokens":0},"completion_tokens_details":{"reasoning_tokens":0,"image_tokens":0}}}

调用qwen3-max模型
curl -X POST http://localhost:8000/1/chat -H "x-llm: qwen3-max" -H "Content-Type: application/json" -d "{\"messages\":[{\"role\":\"user\",\"content\":\"你好\"}]}"

{"choices":[{"finish_reason":"stop","index":0,"message":{"content":"你好！有什么我可以帮你的吗？😊","role":"assistant"}}],"created":1773305057,"id":"chatcmpl-fcc46621-d107-98f8-9e9b-49d8108671f4","model":"qwen3-max","object":"chat.completion","usage":{"completion_tokens":9,"prompt_tokens":9,"prompt_tokens_details":{"cached_tokens":0},"total_tokens":18}}

调用qwen3.5-plus模型
curl -X POST http://localhost:8000/1/chat -H "x-llm: qwen3.5-plus" -H "Content-Type: application/json" -d "{\"messages\":[{\"role\":\"user\",\"content\":\"你好\"}]}"

{"choices":[{"message":{"content":"你好！有什么我可以帮你的吗？无论是回答问题、写作、编程还是其他事情，都可以告诉我哦！👋","reasoning_content":"Thinking Process:\n\n1. **Analyze the Input:**\n * Input: \"你好\" (Nǐ hǎo)\n * Language: Chinese (Simplified)\n * Meaning: \"Hello\" / \"Hi\"\n * Intent: Greeting, starting a conversation.\n\n2. **Determine the Appropriate Response:**\n * Tone: Friendly, polite, helpful.\n * Language: Chinese (Simplified) to match the input.\n * Content: Acknowledge the greeting, offer assistance.\n\n3. **Drafting Responses:**\n * Option 1 (Simple): 你好！有什么我可以帮你的吗？ (Hello! Is there anything I can help you with?)\n * Option 2 (Friendly): 你好呀！今天过得怎么样？ (Hello there! How's your day going?)\n * Option 3 (Professional): 您好，我是 AI 助手。请问有什么需要？ (Hello, I am an AI assistant. What do you need?)\n * Option 4 (Balanced): 你好！很高兴见到你。有什么我可以帮你的吗？ (Hello! Nice to meet you. Is there anything I can help you with?)\n\n4. **Selecting the Best Response:**\n * Option 4 is a good balance of friendliness and helpfulness.\n * Keep it concise and open-ended.\n\n5. **Final Polish (in Chinese):**\n * \"你好！很高兴为你服务。有什么我可以帮你的吗？\" (Hello! Glad to serve you. Is there anything I can help you with?)\n * Or simply: \"你好！有什么我可以帮你的吗？\" (Hello! Is there anything I can help you with?)\n\n6. **Final Decision:**\n * \"你好！有什么我可以帮你的吗？\" (Standard, polite, helpful)\n * Add a friendly emoji if appropriate (optional, but adds warmth). Let's keep it text-focused but warm.\n\n * Refined: \"你好！很高兴见到你。有什么我可以帮你的吗？\" (Hello! Nice to meet you. Is there anything I can help you with?)\n\n7. **Output Generation:** (Matching the selected response)\n 你好！很高兴见到你。有什么我可以帮你的吗？\n (Hello! Nice to meet you. Is there anything I can help you with?)\n\n *Self-Correction during thought process:* Since I am an AI, \"Nice to meet you\" is a bit anthropomorphic, but it's standard conversational filler. A slightly more neutral but still friendly approach is better.\n *Revised:* \"你好！有什么我可以帮你的吗？\" (Hello! Is there anything I can help you with?)\n *Adding a bit more warmth:* \"你好呀！有什么我可以帮你的吗？\" (Hello there! Is there anything I can help you with?)\n\n Let's go with a standard, polite, and helpful greeting.\n\n \"你好！有什么我可以帮你的吗？\"\n\n Wait, I can also offer specific types of help (writing, coding, analysis, etc.) to guide the user.\n But for a simple \"Hello\", a simple response is best.\n\n Final choice: \"你好！有什么我可以帮你的吗？\" (Hello! Is there anything I can help you with?)\n Or slightly more engaging: \"你好！很高兴为你服务。今天有什么想聊的或者需要帮忙的吗？\" (Hello! Glad to serve you. Anything you want to chat about or need help with today?)\n\n Let's keep it simple and direct.\n \"你好！有什么我可以帮你的吗？\"\n\n *Wait, one more consideration:* As an AI model, I should be inviting.\n \"你好！👋 有什么我可以帮你的吗？无论是回答问题、写作、编程还是其他事情，都可以告诉我哦！\" (Hello! 👋 Is there anything I can help you with? Whether it's answering questions, writing, coding, or other things, just let me know!)\n\n This is better because it sets expectations.\n\n *Final Plan:*\n 1. Greet back.\n 2. Offer help.\n 3. Give examples of capabilities (optional but helpful).\n\n *Draft:* 你好！👋 有什么我可以帮你的吗？无论是查资料、写代码、翻译还是闲聊，我都可以试试！\n\n *Simpler version:* 你好！有什么我可以帮你的吗？\n\n Let's stick to the simpler version to avoid overwhelming, but add a friendly tone.\n\n \"你好！有什么我可以帮你的吗？\"\n\n *Actually, let's make it slightly warmer.*\n \"你好！很高兴见到你。有什么我可以帮你的吗？\"\n\n Okay, ready to output.cw","role":"assistant"},"finish_reason":"stop","index":0,"logprobs":null}],"object":"chat.completion","usage":{"prompt_tokens":11,"completion_tokens":1071,"total_tokens":1082,"completion_tokens_details":{"reasoning_tokens":1041,"text_tokens":1071},"prompt_tokens_details":{"text_tokens":11}},"created":1773305117,"system_fingerprint":null,"model":"qwen3.5-plus","id":"chatcmpl-98170be6-be04-9f49-aa43-75efbb0d3158"}

5.2. LLM对请求/响应进行处理
示例: 上游服务为httpbin.org/post，返回请求原文，完整请求路线：原始请求->LLM对请求处理->上游服务->LLM对相应处理->最终响应，下面示例为中译英译中
curl -X POST http://localhost:8000/2/chat -H "Content-Type: application/json" -d "{\"messages\":[{\"role\":\"user\",\"content\":\"我爱洗澡皮肤好好\"}]}"

{
"args": {},
"data": "{\"messages\":[{\"role\":\"user\",\"content\":\"我喜欢泡澡；我的皮肤感觉棒极了！\"}]}",
"files": {},
"form": {},
"headers": {
"Accept": "_/_",
"Content-Length": "84",
"Content-Type": "application/json",
"Host": "httpbin.org",
"User-Agent": "curl/8.16.0",
"X-Amzn-Trace-Id": "Root=1-69b27d99-118cfbe9713f2a58328c66ce"
},
"json": {
"messages": [
{
"content": "我喜欢泡澡；我的皮肤感觉棒极了！",
"role": "user"
}
]
},
"origin": "52.77.226.107",
"url": "http://httpbin.org/post"
}

5.3.提示词守卫+提示词扩展
示例: 提示词守卫设置检查messages中是否包含"Java"，包含则不通过，之后检查是否包含"Python"，包含则通过，之后对在消息前添加系统提示词“如果请求要求返回相关代码，只返回代码”
拒绝消息
curl -X POST http://localhost:8000/3/chat -H "Content-Type: application/json" -d "{\"messages\":[{\"role\":\"user\",\"content\":\"写一个Java版本的hello world\"}]}"

{"error":{"message":"bad request"}}

生成代码
curl -X POST http://localhost:8000/3/chat -H "Content-Type: application/json" -d "{\"messages\":[{\"role\":\"user\",\"content\":\"写一个Python版本的hello world\"}]}"

{"choices":[{"finish_reason":"stop","index":0,"message":{"content":"```python\nprint(\"Hello, World!\")\n```","role":"assistant"}}],"created":1773305711,"id":"chatcmpl-f8227cec-a813-946c-abe5-7a93eff6d52f","model":"qwen3-max","object":"chat.completion","usage":{"completion_tokens":10,"prompt_tokens":31,"prompt_tokens_details":{"cached_tokens":0},"total_tokens":41}}

5.4.提示词模版
创建提示词模版，
{ "template": "{\n\t\"messages\": [\n\t\t{ \"role\": \"system\", \"content\": \"你是一个翻译助手\" },\n\t\t{\n\t\t\t\"role\": \"user\",\n\t\t\t\"content\": \"将下面的文本翻译成{{language}}，文本：{{text}}\"\n\t\t}\n\t]\n}\n", "name": "translate" }

示例
curl -X POST http://localhost:8000/4/chat -H "Content-Type: application/json" -d "{\"messages\":\"{template://translate}\",\"properties\":{\"text\":\"我爱洗澡皮肤好好\",\"language\":\"英语\"}}"

{"choices":[{"finish_reason":"stop","index":0,"message":{"content":"I love taking baths—my skin feels great!","role":"assistant"}}],"created":1773305796,"id":"chatcmpl-eb6f5421-5e90-9e27-9056-312a7359f5bb","model":"qwen3-max","object":"chat.completion","usage":{"completion_tokens":10,"prompt_tokens":32,"prompt_tokens_details":{"cached_tokens":0},"total_tokens":42}}
