# pesquisa-de-mercado

> Skill para agentes de IA (Claude Code, Codex, Antigravity e outros que leem `SKILL.md`) · grupo **Marketing e vendas**
> Autor: **Dionatha Rodrigues - Club Martech** · licença MIT

Roteiro de pesquisa de mercado — tamanho, público, concorrência, oportunidades, riscos — que orquestra as skills instaladas em vez de refazê-las, exige fonte e data em cada número, separa estimativa de medição, usa o acervo próprio e fontes do país do recorte. Modos completo e rápido.

**Quando usar.** Use para "pesquisa de mercado", "estudo de mercado", "vale a pena entrar nesse nicho", "esse mercado tem tamanho", "como está a concorrência desse mercado", "valida essa ideia", "tem demanda".

**Quando não usar.** NÃO use para uma peça só (`market-sizing`, `competitor-profiling`, `user-personas`), para delegar a pesquisa como trabalho isolado (agente `pesquisador-de-mercado`) nem para gargalo de operação (`varredura-de-gargalos`).

Funciona para qualquer empresa, nicho, mercado e país: o que é do seu negócio vem da configuração abaixo,
não do texto da skill.

## Como usar

1. Diga o mercado (país, segmento) e a decisão que a pesquisa deve apoiar.
2. Peça pesquisa completa ou rápida; cada número volta com fonte e data.
3. Confira a camada de fontes usada: oficial, setorial, plataformas, tráfego próprio.
4. A decisão final é sua: a skill reduz incerteza, não decide.

## Exemplo

**Pedido ao agente:**

> Quero abrir uma escola de inglês online para adultos em Portugal. Faz a pesquisa de mercado.

**O que você recebe:**

Tamanho em faixa (TAM, SAM, SOM) com a conta de cada passo à vista.
Público por segmento, concorrentes diretos e indiretos com preço e posicionamento.
Oportunidades e riscos com o que precisaria ser verdade e como verificar, mais a tabela de fontes com data.

## O que vem no repositório

```
SKILL.md
references/
  contexto-do-projeto.md
  fontes-de-dados.md
  formato-do-relatorio.md
  interface.md
```

## Configuração

## Contexto do projeto

A skill se adapta ao seu negócio, mercado e país pelo arquivo `CONTEXTO-DO-PROJETO.md` na raiz do projeto
(ou o caminho em `CONTEXTO_PROJETO`). O modelo completo vem neste repositório
(`CONTEXTO-DO-PROJETO.modelo.md`); a skill lê só os campos abaixo. Se faltar algum, o agente pergunta só o que
a tarefa precisa e oferece gravar — nunca inventa.

| Campo | O que é / exemplo |
| --- | --- |
| `mercado.paises` | ex.: Brasil; Portugal; México; Estados Unidos |
| `mercado.idioma` | ex.: pt-BR, pt-PT, es-MX, en-US |
| `mercado.moeda` | ex.: BRL, EUR, MXN, USD |
| `mercado.segmento` | ex.: educação, SaaS B2B, varejo, saúde |
| `mercado.modelo` | B2B, B2C ou B2B2C |
| `publico.principal` | quem compra/usa, em uma frase |
| `oferta.produtos` | lista curta com nome e para quem |
| `oferta.preco_e_modelo` | assinatura, venda única, serviço, freemium… |
| `dados.analytics` | ex.: GA4, Matomo, Plausible |
| `pesquisa.acervo_proprio` | ver `references/contexto-do-projeto.md` da skill |
| `pesquisa.relatorios_coletados` | ver `references/contexto-do-projeto.md` da skill |
| `pesquisa.fontes_publicas_do_pais` | ver `references/contexto-do-projeto.md` da skill |
| `pesquisa.estado_da_pesquisa` | ver `references/contexto-do-projeto.md` da skill |

Detalhes, exemplos e o que acontece sem cada campo: `references/contexto-do-projeto.md` dentro da skill.

### Variáveis de ambiente

Esta skill **não lê variável de ambiente**.

## Requisitos

Nenhum programa extra: a skill é método em Markdown que o agente lê e aplica.

## Instalação

```bash
gh repo clone clubmartech/skill-pesquisa-de-mercado
cd skill-pesquisa-de-mercado
./instalar.sh                                  # Claude Code, para você (~/.claude/skills)
./instalar.sh claude --projeto ~/meu-projeto   # só num projeto (recomendado: já prepara o contexto)
```

Outros agentes: `./instalar.sh codex` (`~/.agents/skills`), `./instalar.sh antigravity`
(`~/.antigravity/skills`) ou `./instalar.sh todos`. Qualquer agente que leia `SKILL.md` com frontmatter
`name` + `description` funciona: copie a pasta da skill para onde ele procura skills.

Versão já instalada é guardada ao lado como `.<nome>.antes-<data>`; nada é apagado.

Com `--projeto`, o instalador também cria no projeto o `CONTEXTO-DO-PROJETO.md` (a partir do modelo) e o
`marca.json` (a partir do exemplo), **só se ainda não existirem**. Preencha os dois com os dados do seu negócio.

Depois, abra uma sessão nova do agente.

## Como conferir

1. Abra uma sessão nova e peça algo que case com "Quando usar".
2. O agente deve carregar a skill `pesquisa-de-mercado` (no Claude Code, `/skills` lista as instaladas).


## Skills relacionadas

Da mesma suíte (cada uma tem repositório próprio e todas estão em [`Skills`](https://github.com/clubmartech/Skills)). Sem elas, esta skill funciona e só não encaminha:

- [`arquitetura-de-receita`](https://github.com/clubmartech/skill-arquitetura-de-receita)
- [`exigencia-de-evidencia`](https://github.com/clubmartech/skill-exigencia-de-evidencia)
- [`roteador-de-skills`](https://github.com/clubmartech/skill-roteador-de-skills)
- [`simulacao-de-consequencia`](https://github.com/clubmartech/skill-simulacao-de-consequencia)
- [`sintese-de-pesquisa`](https://github.com/clubmartech/skill-sintese-de-pesquisa)
- [`varredura-de-gargalos`](https://github.com/clubmartech/skill-varredura-de-gargalos)

---

**Autor:** Dionatha Rodrigues - Club Martech · [clubmartech.com.br](https://clubmartech.com.br) · Licença [MIT](LICENSE): use, adapte e redistribua mantendo o aviso de copyright.
