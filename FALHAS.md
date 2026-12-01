# Changelog de falhas

| data | o que quebrou | menor correçêo | prompt \| infra |
|---|---|---|---|
| 2026-09-15 | banner do guia saiu com rodapé `https://linnoff88-dev.github.io/arckhe-newia-oct2026/arckhe-.` (script derivou o nome do repo de `--repo .`) e custou uma 2ª geraçêo no Codex | passar caminho absoluto em `--repo` (ou `realpath` dentro de `gerar-banner.sh`) | prompt |
