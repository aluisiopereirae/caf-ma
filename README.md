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

**CAF · PAA · PNAE:** carregamento de planilhas oficiais (.xlsx, .xls, .csv). A plataforma reconhece o município pelo código IBGE ou pelo nome, filtra o Maranhão, cria camadas no mapa e, para séries com ano, calcula a variação entre o primeiro e o último ano. Tudo é processado no navegador, sem envio de dados.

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
- Os dados municipais de CAF, PAA, PNAE e da série de extrema pobreza do CadÚnico não estão embutidos. O site do MDA bloqueia acesso automatizado, o serviço de dados do MDS estava fora do ar em dez/2026 e o FNDE publica o PNAE só num painel Power BI. Esses dados entram pelo carregamento de planilhas na plataforma.

## Como usar

A plataforma é um único arquivo `index.html`, com todos os dados embutidos. Não precisa de servidor nem de instalação.

**No navegador:** abra o `index.html`. É preciso internet só para as bibliotecas (Leaflet e SheetJS), as fontes e os fundos de mapa.

**No GitHub Pages:**

1. Crie o repositório `caf-ma` e envie o `index.html`, o `README.md` e o `LICENSE`.
2. Em **Settings → Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`.
3. O site fica disponível em `https://aluisiopereirae.github.io/caf-ma/`.

## Tecnologias

- HTML, CSS e JavaScript, sem etapa de compilação
- [Leaflet 1.9.4](https://leafletjs.com/): mapa interativo
- [SheetJS 0.18.5](https://sheetjs.com/): leitura de planilhas no navegador
- Identidade visual baseada nos tokens do Design System Embrapa (cores, tipografia Inter e componentes)

## Estrutura

```
caf-ma/
├── index.html   # plataforma completa (dados, mapa e análises)
├── README.md
└── LICENSE
```

## Licença

O código está sob a licença MIT (veja [LICENSE](LICENSE)). Os dados vêm de fontes públicas oficiais (IBGE, MDS, MDA, Embrapa) e seguem os termos de uso dessas instituições: cite sempre a fonte original. Os fundos de mapa seguem os termos da Esri e do OpenStreetMap.

## Créditos

Levantamento e análise de dados: Aluisio Pereira

Fontes: IBGE · MDS · MDA · Embrapa
