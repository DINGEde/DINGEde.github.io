---
# Leave the homepage title empty to use the site title
title: ''
summary: ''
date: 2022-10-24
type: landing

# 首页 = 一个 block 列表。删掉一条 = 删掉一个板块。
sections:
  - block: resume-biography-3
    content:
      # 对应 data/authors/me.yaml 里的 slug
      username: me
      text: ''
      # 需要 CV 按钮时取消注释，并把文件放到 static/uploads/
      # button:
      #   text: Download CV
      #   url: uploads/resume.pdf
      headings:
        about: ''
        education: ''
        interests: ''
    design:
      background:
        gradient_mesh:
          enable: true
      name:
        size: md # xs | sm | md | lg | xl
      avatar:
        size: medium # small | medium | large | xl | xxl
        shape: circle # circle | square | rounded

  # 写研究方向后取消注释
  # - block: markdown
  #   content:
  #     title: 'Research'
  #     subtitle: ''
  #     text: |-
  #       一两段研究方向介绍。
  #   design:
  #     columns: '1'

  # 有了 publications 之后再启用下面两块
  # - block: collection
  #   id: papers
  #   content:
  #     title: Featured Publications
  #     filters:
  #       folders:
  #         - publications
  #       featured_only: true
  #   design:
  #     view: article-grid
  #     columns: 2
  #
  # - block: collection
  #   content:
  #     title: Recent Publications
  #     text: ''
  #     filters:
  #       folders:
  #         - publications
  #       exclude_featured: false
  #   design:
  #     view: citation
---
