---
title: "Lista de edificações"
layout: "layouts/archive.njk"
excerpt: >
  Todas as edificações cadastradas neste projeto de pesquisa.
header:
  overlay_image : "https://i.pinimg.com/originals/f8/3e/fb/f83efb2810cb7ae3e05ca3a47afbf7ee.jpg"
  teaser        : "https://tradicional.arq.br/media/an-teaser.jpg"
  overlay_filter: 0.7
  caption       : "Antiga sede do Arquivo Nacional à praça da República, 1905"
  actions:
    - href: '#initial-scroll'
      label: "Ir para lista"
      btn_class: "btn-outline-primary btn-lg px-5 py-3 mt-5 mx-2"
    - href: '/mapa/'
      label: "Ver no mapa"
      btn_class: "btn-outline-primary btn-lg px-5 py-3 mt-5 mx-2"
    - href: '/cronologia/'
      label: "Linha do tempo"
      btn_class: "btn-outline-primary btn-lg px-5 py-3 mt-5 mx-2"
pagination:
  data: collections.w
  reverse: true
  size: 20
  alias: posts
templateEngineOverride: njk
toc: false
eleventyExcludeFromCollections: true
---

<p class="text-center fs-1 lining-nums">
  {{ collections.w | length }} edificações cadastradas e
  {{ desenhos | length }} desenhos técnicos realizados.
</p>

