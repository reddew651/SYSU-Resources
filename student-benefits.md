---
layout: resources
topic: true
topic_order: 6
topic_label: "免费软件与教育权益"
heading: "中山大学正版软件、MATLAB 与学生教育权益"
title: "中山大学正版软件、MATLAB 与学生教育权益｜中大资源库"
description: "查找中山大学正版软件与云服务、MATLAB 校园许可、GitHub Student Developer Pack 和 JetBrains 学生教育优惠。"
permalink: /student-benefits/
start_heading: "## 正版软件与学生教育权益"
end_heading: "## 公开课程与自主学习"
section_heading: "正版软件与学生教育权益"
---

{% capture directory %}{% include_relative README.md %}{% endcapture %}
{% assign parts = directory | split: page.start_heading %}
{% assign after_start = parts[1] %}
{% assign bounded = after_start | split: page.end_heading %}
## {{ page.section_heading }}

{% if parts.size == 2 and bounded.size == 2 %}
{{ bounded[0] | strip }}
{% else %}
目录正在维护，请返回[全部资源]({{ '/' | relative_url }})查看。
{% endif %}

中大资源库为学生维护的非官方索引。学校政策、课程安排与资料授权以原始来源为准。
