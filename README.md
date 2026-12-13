# Observatório da Agricultura Familiar · Maranhão

> Plataforma de dados sobre agricultura familiar, segurança alimentar e políticas públicas nos 217 municípios do Maranhão.

**Acesso:** [aluisiopereirae.github.io/caf-ma](https://aluisiopereirae.github.io/caf-ma/)

---

## Sobre

A plataforma reúne dados oficiais por município para responder a três perguntas:

1. **Onde a insegurança alimentar está diminuindo?** Compara o risco de insegurança alimentar grave das famílias do CadÚnico entre jan/2024 e jan/2025.
2. **Quem melhorou de vida?** Destaca os municípios com mais famílias pobres, agricultoras familiares, quilombolas e indígenas.
3. **O que esses municípios têm em comum?** Cruza a melhora com renda, densidade da agricultura familiar, produção agropecuária e, quando carregados, CAF, PAA e PNAE.

O objetivo é apoiar o desenho de políticas públicas a partir de casos de sucesso reais.

Nenhum valor foi estimado, completado ou interpolado. Onde a fonte não traz o dado, a plataforma mostra "sem dado".

## Principais resultados

| Indicador | Valor |
|---|---|
| Famílias em risco de insegurança alimentar grave (jan/2025) | 93.394 (9,2% das famílias do CadÚnico) |
| Famílias em risco (jan/2024) | 125.100 (13,0%) |
| Municípios onde o risco caiu | 164 de 217 |
| Casos de sucesso (queda de 5 p.p. ou mais) | 84 |
| Municípios onde o risco subiu | 53 |
| Municípios na prioridade máxima | 34 |

Em resumo: a melhora é ampla, mas desigual. Os 11 municípios com 5% ou mais de população indígena melhoraram. Já entre os 41 municípios com 10% ou mais de população quilombola, 21 pioraram, a maioria na Baixada e no litoral norte.

## Funcionalidades

**Mapa interativo** (aba inicial, em tela cheia)
- Camadas: variação e nível do risco de insegurança alimentar, risco sem Bolsa Família, renda mediana, população quilombola e indígena, estabelecimentos da agricultura familiar, produção agropecuária, grupos de prioridade e presença de projetos da Embrapa
- Fundos: sem fundo, satélite, híbrido, relevo, topográfico e ruas
- Dados do município ao passar o mouse, ficha completa ao clicar e legenda dentro do mapa
- Filtros: casos de sucesso, piora, municípios quilombolas e indígenas, grupos de prioridade e mesorregião

**Resumo executivo:** números-chave e mensagens para gestores.

**Casos de sucesso:** tabela ordenável com todos os municípios e comparação de indicadores entre quem melhorou e quem piorou.

**Grupos de prioridade:** agrupamento estatístico (k-médias) em quatro níveis, mostrado como nuvens de pontos, com a distribuição por região intermediária do IBGE.

**CAF · PAA · PNAE:** dados já embutidos. CAF por município (MDA, out/2026, com comparação jul/2024 → out/2026 quando a coluna é a mesma), PNAE por prefeitura de 2011 a 2022 (FNDE) e PAA, total do Maranhão por ano de 2011 a 2025 (MDS, VIS DATA).

**Embrapa:** projetos em execução da Embrapa Cocais e publicações sobre a agricultura familiar maranhense.

## Fontes de dados

| Dado | Fonte | Referência |
|---|---|---|
| Risco de insegurança alimentar grave | MDS/SECF · CadINSAN 2025 (anexo municipal) | CadÚnico jan/2025 |
| Risco de insegurança alimentar grave | MDS · Relatório CadINSAN (Anexo I) | CadÚnico jan/2024 |
| População, quilombolas e indígenas | IBGE · Censo Demográfico 2022 (tabelas SIDRA 9578 e 9718) | 2022 |
| Renda domiciliar per capita mediana | IBGE · Censo Demográfico 2022 (tabela 10295) | 2022 |
| Estabelecimentos da agricultura familiar | IBGE · Censo Agropecuário 2017 (tabela 6778) | 2017 |
| Valor adicionado bruto da agropecuária | IBGE · PIB dos Municípios (tabela 5938) | 2013 e 2021 |
| Mesorregiões e regiões geográficas | IBGE · API de localidades | vigente |
| Malha municipal | IBGE, via [geodata-br](https://github.com/tbrugz/geodata-br) (simplificada) | — |
| CAF por região | DCAF/MDA · Relatório do Plano de M&A do CAF | dez/2025 |
| Projetos e publicações | Embrapa · SEG, Alice e Infoteca-e | 12/12/2026 |
| Fundos de mapa | Esri (World Imagery, Shaded Relief, Topo, Reference) e OpenStreetMap | — |

### Validação

Para cada base, a soma dos 217 municípios foi conferida com o total estadual publicado pela mesma fonte:

- População: 6.776.699
- Quilombolas: 269.168
- Indígenas: 57.166
- Estabelecimentos da agricultura familiar: 187.118
- Famílias em risco em 2025: 93.394

Pequenas diferenças:

- **CadINSAN 2024:** os municípios somam 125.106 famílias em risco, contra 125.100 na tabela estadual do MDS. O total de famílias cadastradas (960.582) confere exatamente.
- **VAB da agropecuária:** a soma difere do total estadual em até 6 mil reais, por arredondamento do IBGE.

### Limites

- O CadINSAN é uma **estimativa de risco** feita por modelo estatístico. O MDS recalibrou o modelo entre as edições de 2024 e 2025, então parte da variação pode vir dessa recalibração. Use a comparação entre municípios para decidir onde investigar.
- Correlação não é causa. As diferenças entre grupos indicam hipóteses, não comprovam o efeito de uma política.
- O PAA está como total estadual: o VIS DATA não estava disponível por município. A série de extrema pobreza do CadÚnico não está embutida. O PNAE vai até 2022, último ano publicado pelo FNDE, e os dados são preliminares.

## Como usar

A plataforma é um único arquivo `index.html`, com todos os dados embutidos. Não precisa de servidor nem de instalação.

**No navegador:** abra o `index.html`. É preciso internet só para as bibliotecas (Leaflet e SheetJS), as fontes e os fundos de mapa.

**No GitHub Pages:**

1. Crie o repositório `caf-ma` e envie o `index.html`, o `observatorio_caf_maranhao.ipynb`, o `dados_municipios_maranhao.csv`, o `README.md` e o `LICENSE`.
2. Em **Settings → Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`.
3. O site fica disponível em `https://aluisiopereirae.github.io/caf-ma/`.

## Notebook do CAF (Google Colab)

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/aluisiopereirae/caf-ma/blob/main/observatorio_caf_maranhao.ipynb)

O `observatorio_caf_maranhao.ipynb` integra as planilhas mensais do CAF publicadas pelo MDA (jul/2024 a out/2026) à plataforma:

1. baixa cada link (as páginas de 2024 são lidas em busca dos arquivos ou das tabelas). Se o gov.br recusar o acesso a partir do Colab, aceita o upload manual;
2. inspeciona cada arquivo e aba, detectando o cabeçalho e as colunas de código IBGE, município e UF;
3. padroniza o Brasil inteiro em formato longo (mês × município × indicador) e reconhece o município pelo código ou pelo nome + UF;
4. confere a qualidade: municípios por UF e por mês, e a soma dos municípios contra o total da UF quando a planilha traz esse total;
5. compara as UFs pela relação CAF ÷ estabelecimentos da agricultura familiar (Censo Agro 2017, API do IBGE) e destaca o Maranhão;
6. cruza o Maranhão com `dados_municipios_maranhao.csv` (CadINSAN, grupos de prioridade, quilombolas, indígenas, renda) e lista os municípios das prioridades 1 e 2 com cobertura do CAF abaixo da mediana;
7. grava as camadas no bloco `<script id="extra">` do `index.html` e gera um `.zip` com os CSV, os gráficos e o `index.html` integrado.

Cuidados que o notebook toma com as planilhas:

- colunas com nomes parecidos ("Total" e "TOTAL") viram camadas separadas;
- códigos (IBGE, CNPJ) não viram indicador;
- quando o município tem várias linhas na mesma aba (uma por organização), as contagens são somadas e os percentuais são retirados;
- a mesma coluna em abas diferentes com valores diferentes fica separada pelo nome da aba;
- variações maiores que 10 vezes no período não são gravadas, porque indicam mudança de definição da coluna;
- o indicador principal é a coluna "Total" que confere com Rural + Urbano + Periurbano.

Nenhum valor é estimado: o que a planilha oficial não traz fica vazio.

## PNAE e PAA no notebook

- **PNAE:** o notebook baixa as 12 planilhas anuais do FNDE (2011 a 2022), fica só com as prefeituras do Maranhão, recalcula o percentual de compras da agricultura familiar e confere com o publicado. A plataforma mostra a série anual, o gráfico do mínimo legal de 30% e quantas prefeituras atingiram o mínimo em cada ano. Os dados são preliminares, segundo o FNDE, e não há planilha publicada depois de 2022.
- **PAA:** a fonte municipal oficial é a API MiSocial do MDS. O notebook tenta lê-la e, se estiver fora do ar, avisa e segue. Os dados também podem ser exportados do VIS DATA e carregados na aba da plataforma.

## Prioridade, sucesso e perfil dos municípios

- **Perfil de cada município** (ficha do mapa e cartões): 💸 pobreza, 🍽 fome, 🌾 lavoura, 🪶 terras indígenas, ⚫ quilombolas, 🏘 assentamentos, 👩‍🌾 CAF, 💰 PIB, 👥 população, 📚 alfabetização e 🍎 PNAE, com a posição do município no estado. Inclui também 📈 IDHM 2010 (PNUD, com renda, longevidade e educação), 🌳 matas naturais nos estabelecimentos agropecuários (Censo Agro 2017; 38 municípios com valor sigiloso) e 🐄 rebanho bovino (PPM 2025). O PIB foi atualizado para 2023.
- **Índice de prioridade (0 a 100):** pesos iguais para risco de insegurança alimentar, pobreza, analfabetismo, renda, CAF por estabelecimento da AF e PNAE 2020–2022. Quartis formam os grupos P1 a P4.
- **Sucesso consistente:** queda de 5 p.p. ou mais no risco (2024→2025) e PNAE com 30% ou mais em 3 dos 5 anos de 2018 a 2022 (40 municípios). **Casos críticos:** alta de 3 p.p. ou mais e PNAE 2022 abaixo de 30% (14 municípios).
- **O que distingue sucesso de piora:** teste de Mann-Whitney sobre 14 indicadores. Pobreza, renda, PIB por habitante, densidade da AF e presença quilombola diferem; PNAE e CAF por estabelecimento, não.

## Aba CAF · PAA · PNAE

- **Gráficos e comparações:** séries no tempo (CAF, PNAE de 2011 a 2022 e PAA de 2011 a 2025), todas as séries juntas em índice (primeiro período = 100), o gráfico do mínimo legal de 30% do PNAE com o número de prefeituras que o atingiram, a composição do CAF, a comparação por grupos e o ranking dos municípios.
- **Cartões:** um cartão por indicador, agrupados por tema.
- **Tabela comparativa:** os 217 municípios com CAF, PAA e PNAE lado a lado, ordenável, com barra no fundo das células.
- **Baixar planilha (.xlsx):** abas Leia-me, Resumo, Municipios, Evolucao_estado e Evolucao_municipios.
- **Tabela comparativa, ano a ano:** cada indicador do PNAE pode ser visto com um ano por coluna.

## Tecnologias

- HTML, CSS e JavaScript, sem etapa de compilação
- [Leaflet 1.9.4](https://leafletjs.com/): mapa interativo
- [SheetJS 0.18.5](https://sheetjs.com/): leitura de planilhas no navegador
- Identidade visual baseada nos tokens do Design System Embrapa (cores, tipografia Inter e componentes)

## Estrutura

```
caf-ma/
├── index.html                       # plataforma completa (dados, mapa e análises)
├── observatorio_caf_maranhao.ipynb  # notebook do CAF para o Google Colab
├── dados_municipios_maranhao.csv    # base municipal (lida pelo notebook)
├── README.md
└── LICENSE
```

## Licença

O código está sob a licença MIT (veja [LICENSE](LICENSE)). Os dados vêm de fontes públicas oficiais (IBGE, MDS, MDA, Embrapa) e seguem os termos de uso dessas instituições: cite sempre a fonte original. Os fundos de mapa seguem os termos da Esri e do OpenStreetMap.

## Créditos

Levantamento e análise de dados: Aluisio Pereira

Fontes: IBGE · MDS · MDA · Embrapa
