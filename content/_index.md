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

  - block: markdown
    id: publications
    content:
      title: 'Publications'
      text: |-
        **Neural Mixture Density Processes**

        **Yi Ding (first author)**, Qi Tao, Xingxing Liang, Longfei Zhang, Yiqin Lv, Weitao Song, Fangjie Yang, Cheems Wang, and Guangquan Cheng

        Accepted at **CVPR 2026** · [Official poster page](https://cvpr.thecvf.com/virtual/2026/poster/38353) · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Ding_Neural_Mixture_Density_Processes_CVPR_2026_paper.html)
    design:
      columns: '1'

  - block: markdown
    content:
      title: 'Research'
      subtitle: 'AI infrastructure for generative recommendation serving'
      text: |-
        I work on the systems layer that turns a recommendation model into a
        served product. In **InferMatrix Team** we build
        [vLLM-GR](https://github.com/vllm-project/vllm-gr) — an extension of
        [vLLM](https://github.com/vllm-project/vllm) that brings generative
        recommendation models to production.

        - **One submission for the whole beam search.** The frontend submits the
          request once; the engine drives prefill and every decode step, then
          returns ranked candidates and their scores in a single response.
        - **Beam attention and KV-cache reuse.** All beams attend to the same
          cached prompt, each step carries the selected parent's suffix forward,
          and the prefix cache skips repeated prefill across requests.
        - **On-device beam postprocessing.** Device kernels apply catalog
          constraints and select the best valid continuations, avoiding a host
          round trip per beam decision.
        - **One config, several entry points.** The same `gr` configuration
          drives offline Python inference, OpenAI-compatible HTTP completions,
          and gRPC serving, on CUDA GPUs and Ascend NPUs.

        vLLM-GR was released by the vLLM community in November 2026.
    design:
      columns: '1'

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
