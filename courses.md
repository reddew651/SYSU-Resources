---
layout: resources
topic: true
topic_order: 1
topic_label: "课程与期末复习"
heading: "中山大学课程资料、复习笔记与历年试卷"
title: "中山大学课程资料、复习笔记与历年试卷｜中大资源库"
description: "按学院查找中山大学课程笔记、期末复习资料、历年试卷索引与选课经验。资料由学生整理，使用前请核对学期、课程版本与授权。"
permalink: /courses/
start_heading: "## 课程与复习资料"
end_heading: "## 留学申请与绩点工具"
section_heading: "课程与复习资料"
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
