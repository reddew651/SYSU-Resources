---
layout: resources
topic: true
topic_order: 4
topic_label: "留学申请与绩点"
heading: "中山大学留学申请经验、GPA 与成绩单办理"
title: "中山大学留学申请经验、GPA 与成绩单办理｜中大资源库"
description: "整理中山大学学生申请海外及港新升学时可参考的公开申请经验、绩点换算工具、电子成绩单和在读证明办理入口。"
permalink: /study-abroad/
start_heading: "## 留学申请与绩点工具"
end_heading: "## 校内常用入口"
section_heading: "留学申请与绩点工具"
---

{% capture directory %}{% include_relative README.md %}{% endcapture %}
{% assign parts = directory | split: page.start_heading %}
{% assign after_start = parts[1] %}
{% assign bounded = after_start | split: page.end_heading %}
## {{ page.section_heading }}

准备申请时可先核实本校成绩与证明办理规则，再查看目标项目及公开申请经验。Open CS Application 与 Global CS 是面向计算机方向的通用社区资料，并非中大专属经验库；中大专属经验仍欢迎补充。

{% if parts.size == 2 and bounded.size == 2 %}
{{ bounded[0] | strip }}
{% else %}
目录正在维护，请返回[全部资源]({{ '/' | relative_url }})查看。
{% endif %}

中大资源库为学生维护的非官方索引。学校政策、课程安排与资料授权以原始来源为准。
