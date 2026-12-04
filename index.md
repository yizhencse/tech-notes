---
layout: null
title: 技术笔记
---
<!doctype html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>{{ page.title }}</title>
<meta name="description" content="{{ site.description | escape }}">
<style>
:root{color-scheme:light dark;--bg:#f8f9fc;--panel:#fff;--text:#15243a;--muted:#4c5c72;--line:#dbe2eb;--accent:#125c60}
@media(prefers-color-scheme:dark){:root{--bg:#101722;--panel:#172131;--text:#eff5ff;--muted:#aebdd2;--line:#304056;--accent:#82e0d2}}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--text);font:16px/1.65 system-ui,sans-serif}
a{color:var(--accent);text-underline-offset:.22em}
.shell{max-width:72rem;margin:auto;display:grid;grid-template-columns:15rem minmax(0,1fr);min-height:100vh}
aside{padding:3rem 1.75rem;border-right:1px solid var(--line)}
.brand{font-size:1.25rem;font-weight:750;text-decoration:none}
nav{display:flex;flex-direction:column;gap:.7rem;margin-top:2rem}
nav a{color:var(--muted)}
main{padding:clamp(1.5rem,5vw,4.5rem)}
h1,h2,h3{line-height:1.25;margin:0 0 .65rem}
h1{font-size:clamp(2.4rem,5vw,4rem);letter-spacing:-.055em}
h2{font-size:1.35rem;margin-top:2.8rem}
h3{font-size:1.12rem}
p{margin:.3rem 0;color:var(--muted)}
article{padding:1.35rem 1.5rem;margin:.9rem 0;background:var(--panel);border:1px solid var(--line);border-radius:.8rem}
article a{color:var(--text)}
time,.topics{color:var(--muted);font-size:.88rem}
ul{padding-inline-start:1.25rem}
@media(max-width:42rem){.shell{display:block}aside{padding:1rem 1.5rem;border-right:0;border-bottom:1px solid var(--line)}nav{flex-direction:row;margin-top:.55rem;flex-wrap:wrap}main{padding:1.5rem}}
</style>
</head>
<body>
<div class="shell">
<aside>
<a class="brand" href="{{ '/' | relative_url }}">技术笔记</a>
<nav aria-label="站点导航">
<a href="#recent">文章</a>
<a href="#categories">分类</a>
<a href="#archives">归档</a>
</nav>
</aside>
<main>
<h1>技术笔记</h1>
<p>服务器、网络和开发工具的实践记录。</p>
<section id="recent">
<h2>近期文章</h2>
{% for post in site.posts limit: 12 %}
<article>
<time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%Y-%m-%d" }}</time>
<h3><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></h3>
<p>{{ post.excerpt | strip_html | normalize_whitespace | truncate: 120 | escape }}</p>
<div class="topics">{{ post.categories | join: " · " | escape }}{% if post.tags.size > 0 %} · {{ post.tags | join: " · " | escape }}{% endif %}</div>
</article>
{% endfor %}
</section>
<section id="categories">
<h2>分类</h2>
{% assign categories = site.categories | sort %}
{% for category in categories %}
<h3>{{ category[0] | escape }}</h3>
<ul>
{% for post in category[1] %}
<li><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></li>
{% endfor %}
</ul>
{% endfor %}
</section>
<section id="archives">
<h2>归档</h2>
<ul>
{% for post in site.posts %}
<li><time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%Y-%m-%d" }}</time> <a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></li>
{% endfor %}
</ul>
</section>
</main>
</div>
</body>
</html>
