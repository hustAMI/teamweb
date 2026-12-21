---
layout: page
permalink: /publications/patents/
title: 专利
description: 课题组相关专利及公开申请
---

{% include publication_categories.liquid %}

{% include bib_search.liquid %}

专利按优先权年份归入成立前后，未列优先权的条目按申请记录年份归类。条目中另标已核实的公开或授权日期。

<div class="publications" markdown="1">

## 课题组成立以来

{% bibliography -q @misc[era=post] %}
<hr>

## 2023 年 6 月 · 课题组成立

### 成立前相关成果

{% bibliography -q @misc[era=pre] %}

</div>
