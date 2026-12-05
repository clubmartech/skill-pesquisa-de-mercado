# Contexto do projeto — campos usados por `pesquisa-de-mercado`

Lidos de `CONTEXTO-DO-PROJETO.md` (ou do caminho em `CONTEXTO_PROJETO`). Modelo completo em `_contrato/CONTEXTO-DO-PROJETO.modelo.md`. Campo ausente: pergunte só o que a tarefa atual exige e ofereça gravar.

| Campo | Para que serve aqui | Exemplo neutro | Obrigatório? |
| --- | --- | --- | --- |
| `mercado.paises` | define o recorte geográfico e as fontes públicas | Portugal; México | **sim** |
| `mercado.idioma`, `mercado.moeda` | idioma das buscas de demanda e moeda de TAM/SAM/SOM | pt-PT; EUR | sim |
| `mercado.segmento`, `mercado.modelo` | nicho e B2B/B2C (muda a conta do SAM) | clínicas odontológicas; B2B | sim |
| `publico.principal` | ponto de partida da fase 2 | "gestoras de clínica" | recomendado |
| `oferta.produtos`, `oferta.preco_e_modelo` | o que está sendo validado; ticket para o SOM | "software por assinatura" | recomendado |
| `dados.analytics` | o que o público real já busca e consome no site | GA4 + Search Console | opcional |
| `pesquisa.acervo_proprio` | caminhos do que o projeto já tem: mapa de palavras-chave com volume, base de concorrentes, relatórios, analytics | `dados/palavras-chave.csv` | recomendado |
| `pesquisa.relatorios_coletados` | relatórios e estudos de setor já reunidos (com ano e recorte) | pasta `referencias/relatorios/` | opcional |
| `pesquisa.fontes_publicas_do_pais` | fontes oficiais do país do recorte já identificadas | INE, associação setorial X | opcional |
| `pesquisa.estado_da_pesquisa` | o que já foi pesquisado, quando, e o que está pendente (concorrência, preço) | "concorrência pendente" | recomendado |

## Sem o campo

- Sem `mercado.paises`: **pergunte o país do recorte** antes de qualquer número; não use dado global como local.
- Sem `pesquisa.acervo_proprio`: comece pelo analytics e pelo Search Console do próprio site (primário e grátis) e pergunte se há mapa de palavras-chave ou base de concorrentes.
- Sem `pesquisa.estado_da_pesquisa`: assuma que nenhuma pesquisa foi registrada; um levantamento rápido anterior que não entrou na documentação não conta como fonte: confira de novo na fonte.
- Concorrente e preço só entram na ficha do produto com nova conferência na fonte, datada.

## Acervo próprio: a camada 1, com caminho (preencha)

| Fonte genérica | Caminho no projeto | Cuidado |
| --- | --- | --- |
| Mapa de palavras-chave com volume | | o volume é **estimado** pela ferramenta; marque como estimativa e anote ferramenta e data |
| Base de fornecedores ou concorrentes da categoria | | pode ser mapa de vendors de tecnologia, não de concorrentes do produto |
| Relatórios e estudos de setor coletados | | a maioria é internacional: diga o recorte e o ano |
| Search Console e web analytics | | confira se há evento de conversão com histórico |
| Público (personas) e decisões do negócio | | cruze com as personas existentes; não crie novas sem motivo |

## Onde as skills das fases estão instaladas

| Skills | Onde costumam estar | Cuidado |
| --- | --- | --- |
| dimensionamento de mercado, segmentos, personas, segmentação de usuários, jornada, análise de concorrentes | plugin de pesquisa de mercado de PM (por exemplo `pm-market-research`) | o código do plugin fica no perfil de **cada máquina**: em máquina sem o plugin, a fase roda inline |
| PESTLE, cinco forças, SWOT, Ansoff, proposta de valor, precificação, monetização | plugin de estratégia de produto (por exemplo `pm-product-strategy`) | idem |
| perfil de concorrente, página de comparação, ofertas, priorização | skills da suíte (cópias locais) | a skill de comparação faz página de "alternativa a", não pesquisa de concorrente |

## Skill × agente

O agente `pesquisador-de-mercado` executa este mesmo roteiro como trabalho isolado e devolve o relatório. Use o agente quando o pedido for delegar a pesquisa e receber o resultado pronto; use a skill inline quando a pesquisa fizer parte de uma decisão em curso na conversa.
