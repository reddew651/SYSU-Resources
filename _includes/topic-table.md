{% capture directory %}{% include_relative README.md %}{% endcapture %}
{% assign parts = directory | split: page.start_heading %}
{% assign after_start = parts[1] %}
{% assign bounded = after_start | split: page.end_heading %}
{% if parts.size == 2 and bounded.size == 2 %}
{{ bounded[0] | strip }}
{% else %}
目录正在维护，请返回[全部资源]({{ '/' | relative_url }})查看。
{% endif %}
