---
layout: site
title: 技术笔记
---
{% assign categories = site.categories | sort %}
<header class="hero">
  <h1>技术笔记</h1>
  <p>服务器、网络、开发工具和日常排障。</p>
</header>

<section id="categories" aria-label="文章分类">
  <div class="tools">
    <label for="search">搜索文章</label>
    <input id="search" type="search" placeholder="按标题、分类或标签搜索">
  </div>
  <div class="filters" aria-label="按分类筛选">
    <button type="button" data-filter="" aria-pressed="true">全部 <small>{{ site.posts.size }}</small></button>
    {% for category in categories %}
    <button type="button" data-filter="{{ category[0] | escape }}" aria-pressed="false">{{ category[0] | escape }} <small>{{ category[1].size }}</small></button>
    {% endfor %}
  </div>
</section>
<section id="archives" aria-labelledby="archive-heading">
  <h2 id="archive-heading">文章归档</h2>
  <p id="empty" role="status" hidden>没有符合条件的文章。</p>
  <div class="entries">
  {% for post in site.posts %}
    <article class="entry" data-category="{{ post.categories | first | escape }}" data-search="{{ post.title | escape }} {{ post.tags | join: ' ' | escape }}">
      <div class="meta"><span>{{ post.categories | first | escape }}</span><time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: '%Y-%m-%d' }}</time></div>
      <h3><a href="{{ post.url | relative_url }}">{{ post.title | escape }} <span aria-hidden="true">↗</span></a></h3>
      <p>{{ post.description | default: post.excerpt | strip_html | normalize_whitespace | truncate: 115 | escape }}</p>
    </article>
  {% endfor %}
  </div>
</section>

<script>
  const search = document.querySelector('#search');
  const filters = Array.from(document.querySelectorAll('[data-filter]'));
  const entries = Array.from(document.querySelectorAll('.entry'));
  const empty = document.querySelector('#empty');
  let category = '';
  function filterPosts() {
    const query = search.value.trim().toLowerCase();
    let count = 0;
    entries.forEach((entry) => {
      const searchable = (entry.dataset.search + ' ' + entry.dataset.category).toLowerCase();
      entry.hidden = Boolean(category && entry.dataset.category !== category) || !searchable.includes(query);
      if (!entry.hidden) count++;
    });
    empty.hidden = count !== 0;
  }
  filters.forEach((button) => button.addEventListener('click', () => {
    category = button.dataset.filter;
    filters.forEach((item) => item.setAttribute('aria-pressed', String(item === button)));
    filterPosts();
  }));
  search.addEventListener('input', filterPosts);
</script>
