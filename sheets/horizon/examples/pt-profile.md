# Modelo de profile em português: tech-news-pt

Tradução de estudo, aguardando revisão de um falante nativo.

Para que serve: o resumo que o Horizon gera sai só em inglês e chinês. Se os prompts de um profile estiverem escritos em português, a seleção, a pontuação e a redação saem em português. Este modelo adapta o profile oficial `tech-news` (pasta `profiles/tech-news/` do repositório de Thysrael/Horizon, revisada em 2026-11-05) e pode ser copiado como está.

## Passo 1: crie a pasta do profile

Crie `profiles/tech-news-pt/` com estes quatro arquivos (os mesmos nomes do profile oficial):

- `profile.json`
- `match.md`
- `analysis.md`
- `enrichment.md`

## Passo 2: profile.json

Copie isto como `profiles/tech-news-pt/profile.json`. Os campos `id`, `name`, `display_names`, `match`, `analysis` e `enrichment.blocks` (com `id`, `type`, `tools`, `primary`, `optional`) são os mesmos do `profile.json` oficial de `tech-news`; mudam só o id, o nome visível e o idioma dos blocos.

```json
{
  "id": "tech-news-pt",
  "name": "Technology News (Portugues)",
  "display_names": {
    "pt": "Noticias de tecnologia",
    "zh": "科技新闻"
  },
  "match": "match.md",
  "analysis": "analysis.md",
  "enrichment": {
    "prompt": "enrichment.md",
    "blocks": [
      { "id": "summary", "type": "section", "tools": [], "primary": true },
      { "id": "background", "type": "section", "tools": ["history_search", "web_search"] },
      { "id": "impact", "type": "section", "tools": ["web_search"], "optional": true },
      { "id": "community_discussion", "type": "section", "tools": [], "optional": true }
    ]
  }
}
```

## Passo 3: match.md (em português)

```markdown
# O que entra neste profile

Este profile cobre noticias atuais de tecnologia: lancamentos importantes,
pesquisa em software e inteligencia artificial, hardware, codigo aberto e
movimentos relevantes da industria.

Fica de fora: tutoriais passo a passo (vao para um profile de blog tecnico),
conteudo promocional sem substancia e notas de versao menores sem impacto
para o leitor.
```

## Passo 4: analysis.md (em português)

```markdown
# Objetivo da avaliacao

Avaliar a importancia das noticias de tecnologia para leitores interessados em
engenharia de software, inteligencia artificial, aprendizado de maquina,
sistemas, hardware, codigo aberto e a industria de tecnologia.

# Rubrica de pontuacao

- **9-10: Rompedor.** Avancos maiores, mudancas de paradigma, versoes principais
  de tecnologias muito usadas, resultados de pesquisa significativos ou anuncios
  que mudam a industria.
- **7-8: Valor alto.** Desenvolvimentos importantes que merecem atencao rapida:
  analises tecnicas profundas, abordagens novas, ferramentas e bibliotecas valiosas.
- **5-6: Interessante.** Melhorias incrementais, tutoriais uteis ou temas que vale
  conhecer sem urgencia.
- **3-4: Prioridade baixa.** Atualizacoes de rotina, conhecimento comum,
  tratamento superficial ou conteudo dominado por promocao.
- **0-2: Ruido.** Spam, temas fora do escopo, novidades triviais ou publicidade pura.

# Guia de avaliacao

Leve em conta a profundidade tecnica, a novidade, o impacto provavel, a qualidade
da fonte e a relevancia para a engenharia de software e os sistemas de IA. Um
debate substantivo na comunidade soma valor, mas popularidade nao equivale a
importancia tecnica. Nao premie titulos exagerados. Escreva toda a analise e as
etiquetas (de tres a cinco por item) em portugues.
```

## Passo 5: enrichment.md (em português)

```markdown
# Como escrever cada item selecionado

Escreva todo o resumo em portugues, com esta ordem de blocos:

1. **Resumo**: o que aconteceu, em duas ou tres frases diretas, sem traduzir o
   titulo palavra por palavra.
2. **Contexto**: antecedentes necessarios para entender a noticia; use busca no
   historico e na web quando trouxerem dados verificaveis.
3. **Impacto** (opcional): por que importa e quem e afetado.
4. **Discussao da comunidade** (opcional): o que esta sendo debatido, com os
   lados enfrentados se houver.

Titule cada secao do resumo diario em portugues (por exemplo: "## Noticias de
tecnologia") e conserve os links para as fontes originais.
```

## Passo 6: registre no data/config.json

O limite de pontuacao e a deduplicacao NAO vao nos arquivos do profile: vao em
`processing.profile_settings`, com a mesma forma que o `data/config.example.json`
traz para `tech-news`. Adicione seu profile la e ligue nele as fontes que quiser:

```json
{
  "processing": {
    "profile_settings": {
      "tech-news-pt": { "threshold": 7.0, "topic_dedup": true }
    }
  },
  "sources": {
    "rss": [
      { "name": "Simon Willison", "url": "https://simonwillison.net/atom/everything/", "category": "ai-tools", "profile": "tech-news-pt" }
    ]
  }
}
```

Se voce gerou seu config com o assistente (`uv run horizon-wizard`), adicione este
bloco depois sobre o arquivo gerado: e o mesmo campo, so muda o nome do profile.
Sem esse registro, o profile novo nao e usado.

## Passo 7: gere uma edicao e confira

```bash
uv run horizon
```

O resumo sai em `data/summaries/`. Confira se os titulos, a analise e as etiquetas
estao em portugues; se algum item sair em ingles, reforce a instrucao de idioma no
fim do `analysis.md` e do `enrichment.md`.
