# 12 Novas IAs â€” Outubro 2026

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

[![12 Novas IAs â€” Outubro 2026](guia/assets/banner.jpg)](https://inematds.github.io/newia-oct2026/guia/)

DossiÃª de pesquisa sobre as **12 IAs anunciadas (como rumor) para outubro de 2026** â€” GPT Bel, GPT-6 Sol,
Claude Fable 5.2, Claude Opus 5.1, Grok 4.7, DeepSeek V4.1 Pro, GLM-5.5, Kimi K3.1, Qwen 4.0, Gemini 4.0,
Muse Spark 1.4 e Xiaomi MiMo-V3 â€” cada um comparado com a **versÃ£o atual verificada** da sua linhagem
(preÃ§o, contexto, benchmarks, linha do tempo), com fontes, grÃ¡ficos e leitura de utilidade prÃ¡tica.

Estado da pesquisa: **2026-09-15**. Rumor e fato ficam separados: todo nÃºmero tem URL-fonte; sem URL vira
`nÃ£o verificado`.

## ðŸ“– PÃ¡gina do projeto

Landing + dossiÃª completo, com grÃ¡ficos: **https://inematds.github.io/newia-oct2026/guia/**

## Estrutura

| Caminho | O que Ã© |
|---|---|
| `modelos/<slug>.md` | Um dossiÃª por modelo (linhagem, versÃ£o atual verificada, linha do tempo, rumor, o que muda, utilidade, fontes, JSON estruturado). |
| `data/modelos.json` | Dados estruturados extraÃ­dos dos 12 dossiÃªs (gerado). |
| `guia/index.html` | PÃ¡gina Ãºnica, self-contained, com grÃ¡ficos SVG (gerada). |
| `scripts/extrai-dados.mjs` | LÃª os blocos JSON dos markdowns e grava `data/modelos.json`. |
| `scripts/gera-pagina.mjs` | Renderiza `guia/index.html` a partir dos markdowns + JSON. |
| `capa/capa.png` | Capa oficial INEMA (catÃ¡logo). |

## Atualizar quando outubro chegar

1. Edite o dossiÃª do modelo em `modelos/<slug>.md` (texto e o bloco JSON no fim â€” mude `status` para `anunciado` ou `lancado`).
2. Regenere e publique:

```bash
node scripts/extrai-dados.mjs && node scripts/gera-pagina.mjs
git add -A && git commit -m "dossiÃª: <modelo> atualizado" && git push
```

## Os 12 dossiÃªs

| Rumor | DossiÃª |
|---|---|
| GPT Bel | [modelos/gpt-bel.md](modelos/gpt-bel.md) |
| GPT-6 Sol | [modelos/gpt-6-sol.md](modelos/gpt-6-sol.md) |
| Claude Fable 5.2 | [modelos/claude-fable-5-2.md](modelos/claude-fable-5-2.md) |
| Claude Opus 5.1 | [modelos/claude-opus-5-1.md](modelos/claude-opus-5-1.md) |
| Grok 4.7 | [modelos/grok-4-7.md](modelos/grok-4-7.md) |
| DeepSeek V4.1 Pro | [modelos/deepseek-v4-1-pro.md](modelos/deepseek-v4-1-pro.md) |
| GLM-5.5 (Z.AI) | [modelos/glm-5-5.md](modelos/glm-5-5.md) |
| Kimi K3.1 | [modelos/kimi-k3-1.md](modelos/kimi-k3-1.md) |
| Qwen 4.0 | [modelos/qwen-4.md](modelos/qwen-4.md) |
| Gemini 4.0 | [modelos/gemini-4.md](modelos/gemini-4.md) |
| Muse Spark 1.4 | [modelos/muse-spark-1-4.md](modelos/muse-spark-1-4.md) |
| Xiaomi MiMo-V3-Pro / Flash | [modelos/xiaomi-mimo-v3.md](modelos/xiaomi-mimo-v3.md) |

---

Projeto da comunidade **[INEMA.CLUB](https://inema.club)** Â· rumores nÃ£o verificados independentemente.

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>