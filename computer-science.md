---
layout: resources
topic: true
topic_order: 3
topic_label: "计算机与软件工程"
heading: "中山大学计算机科学与技术、软件工程课程资料"
title: "中山大学计算机科学与技术、软件工程课程资料｜中大资源库"
description: "中大计算机学院和软件工程学院的本科课程笔记、历年考试资料与复习资源索引，包含学生维护的开源课程仓库。"
permalink: /computer-science/
start_heading: "### 综合及计算机、软件工程"
end_heading: "### 数学与公共基础课"
section_heading: "计算机、软件工程及全校考试资料"
---

{% capture directory %}{% include_relative README.md %}{% endcapture %}
{% assign parts = directory | split: page.start_heading %}
{% assign after_start = parts[1] %}
{% assign bounded = after_start | split: page.end_heading %}
## {{ page.section_heading }}

期末复习可先按课程名称在综合试卷索引中查找，再结合计算机或软件工程专业仓库的笔记。注意核对课程内容和版本。

{% if parts.size == 2 and bounded.size == 2 %}
{{ bounded[0] | strip }}
{% else %}
目录正在维护，请返回[全部资源]({{ '/' | relative_url }})查看。
{% endif %}

中大资源库为学生维护的非官方索引。学校政策、课程安排与资料授权以原始来源为准。
