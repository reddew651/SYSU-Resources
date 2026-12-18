---
layout: resources
topic: true
topic_order: 5
topic_label: "论文与报告模板"
heading: "中山大学毕业论文、实验报告与答辩模板"
title: "中山大学毕业论文、实验报告与答辩模板｜中大资源库"
description: "汇总中山大学本科毕业论文、研究生学位论文、实验报告及答辩演示的 LaTeX、Typst 与 PowerPoint 模板。"
permalink: /templates/
start_heading: "## 论文、报告与演示模板"
end_heading: "## 图书馆与科研"
section_heading: "论文、报告与演示模板"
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
