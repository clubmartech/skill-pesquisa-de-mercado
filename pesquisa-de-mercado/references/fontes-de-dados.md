# Fontes de dados de mercado — a ordem que evita o erro caro

A ordem importa mais que a lista: **acervo próprio → fontes públicas do país do recorte → fontes internacionais pagas**, nesta sequência.

## 1. O acervo próprio, antes de tudo

É primário, é grátis e descreve exatamente o público de quem pergunta. Os caminhos reais do seu projeto vêm de `pesquisa.acervo_proprio` ([`contexto-do-projeto.md`](contexto-do-projeto.md)).

| Fonte | O que responde |
| --- | --- |
| Mapa de palavras-chave com volume de busca | **demanda declarada real**: quantas pessoas procuram aquilo por mês, no idioma e no país certos. É o melhor sinal de demanda disponível sem comprar nada |
| Base de fornecedores/concorrentes da categoria | mapa de concorrência e de subcategorias |
| Relatórios e estudos de setor já coletados | panorama comprado ou baixado — leia antes de sair procurando |
| Search Console e web analytics do próprio site | o que o público real já busca e consome |
| Registro de público e de decisões do negócio | o que já se sabe, com data |

## 2. Fontes públicas do país do recorte

Troque o bloco pelo equivalente do mercado que você está dimensionando (`mercado.paises`, `pesquisa.fontes_publicas_do_pais`). Camadas que existem na maioria dos países: **instituto oficial de estatística** (população, renda, ocupação, empresas por porte e setor: a base de qualquer SAM), **registro de empresas**, **banco central** (juros, inflação, crédito: o que muda a disposição a gastar), **associação setorial** e **pesquisa de comportamento digital**.

| Camada | Brasil (exemplo) | Portugal / UE | México | EUA | Reino Unido |
| --- | --- | --- | --- | --- | --- |
| Estatística oficial | IBGE (PNAD Contínua, POF, Censo, Cadastro Central de Empresas) | INE (Portugal), Eurostat | INEGI | US Census Bureau (inclui estatísticas de empresas por setor e condado), BLS | ONS |
| Empresas por porte e setor | Receita Federal (dados abertos de CNPJ por CNAE), Sebrae/DataSebrae | IES/Informa D&B, Eurostat (estatísticas estruturais de empresas) | DENUE (INEGI) | Census (County Business Patterns), SBA | Companies House, ONS |
| Banco central e macro | Banco Central, IPEA | Banco de Portugal, BCE | Banxico | Federal Reserve, BEA | Bank of England |
| Mídia e audiência digital | IAB Brasil, Kantar Ibope Media, Comscore | IAB Europe, Marktest (Portugal), Comscore | IAB México, Comscore | IAB, Pew Research, Comscore | IAB UK, Ofcom |
| Comportamento digital do consumidor | Opinion Box, Panorama Mobile Time | Eurostat (uso de internet e e-commerce), Obercom | AMVO, INEGI (uso de TIC) | Pew Research, Census (e-commerce trimestral) | Ofcom |
| E-commerce | Ebit/NIQ, E-commerce Brasil, ABComm | Ecommerce Europe, ACEPI (Portugal) | AMVO | Census (e-commerce trimestral) | IMRG |

Fontes transversais em qualquer país: **Google Trends** e planejador de palavras-chave (interesse ao longo do tempo e sazonalidade); **bibliotecas de anúncios das plataformas** (o que o concorrente anuncia agora, com criativo e data à vista); ferramentas de inteligência de tráfego (Semrush, Similarweb); **organismos multilaterais** (Banco Mundial, OCDE, ITU/UIT para acesso à internet, ONU) para países sem estatística setorial boa; relatórios anuais de panorama digital por país.

País com pouca estatística pública é um achado, não um beco sem saída: use proxies (volume de busca, anúncios ativos, preço praticado, número de concorrentes em marketplace) e **rotule como proxy**.

## 3. Só então as internacionais pagas

Statista, IBISWorld, Grand View, Gartner, Forrester, McKinsey.

**O erro clássico é começar por elas:** dado global, em dólar, atrás de paywall, com recorte que não descreve o mercado que se está dimensionando. Servem para tendência e ordem de grandeza mundial. Quando usar, **diga que o número é global e de que ano é**.

## Regras que valem para qualquer fonte

- **Número sem ano e sem recorte geográfico não é número.**
- **Projeção não é medição.** CAGR é a projeção de alguém, com premissa que quase nunca aparece. Diga de quem é.
- **Duas fontes independentes ou um número só.** Divergiram: preserve a divergência e baixe a confiança.
- **Dado com mais de 2 anos entra marcado.** Se só existe dado velho, isso é um achado: o mercado é pouco medido.
