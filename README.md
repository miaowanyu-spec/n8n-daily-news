<img width="2758" height="152" alt="image" src="https://github.com/user-attachments/assets/3d7cfe65-4fb8-4b17-87d1-0a6fd75dd39e" /># n8n-daily-news
你可以根据自己关注的方向来获得每日新闻，并且根据你的日程安排来规划每日学习安排推荐以及实战项目
# 📰 Daily News Agent
基于 n8n 和deepseek大语言模型构建的自动化新闻采集、分析与推送系统。
# 系统架构
```mermaid
flowchart LR
    A(每日定时触发) --> B(多源新闻采集)
    B --> C(数据清洗与去重)
    C --> D(大模型分析与摘要)
    D --> E(新闻分类与排序)
    E --> F(生成每日简报)
    F --> G(消息推送)

    classDef green fill:#DCFCE7,stroke:#BBE5CD,color:#166534,stroke-width:1px;
    class A,B,C,D,E,F,G green;
```
