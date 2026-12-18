---
layout: resources
topic: true
topic_order: 2
topic_label: "智能科学与技术"
heading: "中山大学智能科学与技术专业课程资料"
title: "中山大学智能科学与技术专业课程资料｜中大资源库"
description: "智能工程学院智科与智慧交通课程资料：大三深度学习、计算机视觉、分布式计算、移动机器人规划、数据结构及往届学习经验。亦收录相关人工智能、电子信息学院资源。"
permalink: /intelligent-science/
start_heading: "### 智能工程学院（智能科学与技术、智慧交通）、人工智能与电子信息"
end_heading: "### 综合及计算机、软件工程"
section_heading: "智能工程学院及相关专业课程资料"
---

{% capture directory %}{% include_relative README.md %}{% endcapture %}
{% assign parts = directory | split: page.start_heading %}
{% assign after_start = parts[1] %}
{% assign bounded = after_start | split: page.end_heading %}
## {{ page.section_heading }}

如果正在准备大三课程，建议先查看 OpenISE 的学期目录和 sysu-junior-ise-study，再按课程名称查阅笔记。往届作业仅供学习参考，不替代当前课程要求。

{% if parts.size == 2 and bounded.size == 2 %}
{{ bounded[0] | strip }}
{% else %}
目录正在维护，请返回[全部资源]({{ '/' | relative_url }})查看。
{% endif %}

中大资源库为学生维护的非官方索引。学校政策、课程安排与资料授权以原始来源为准。
