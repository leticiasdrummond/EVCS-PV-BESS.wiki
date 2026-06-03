Bem vind@ ao EVCS-PV-BESS - registre o que quiser compartilhar! 🖥️📹📚📪✏️📝📎🗃️!

**Questões sobre o código e projeto respondidas**
> Quais são os possíveis cenários simulados? Especificar cada alteração especifica e como elas funcionam em conjunto entre si

GitHub Copilot: Read [](fOneDrive/FAPESP%20PROJETO/4-%20Vers%C3%A3o%20Guilherme/EVSC%20git%20hub)

Read [](file:///c%3A/Users/letic/OneDrive/FAPESP%20PROJETO/4-%20Vers%C3%A3o%20Guilherme/EVSC%20git%20hub/main.py#1-1), lines 1 to 200

Read [](file:///c%3A/Users/letic/OneDrive/FAPESP%20PROJETO/4-%20Vers%C3%A3o%20Guilherme/EVSC%20git%20hub/main.py#200-200), lines 200 to 632

Read []([dados_exemplo.dat](https://github.com/leticiasdrummond/EVCS-PV-BESS/blob/0a365b167aa8b9593a95365ca2c3f99388756054/main.py))

Hoje o script simula **um unico cenario por execucao**, definido pelos parametros do arquivo dados_exemplo.dat. Nao existe um loop de cenarios; voce cria novos cenarios alterando esses parametros (o modelo e as regras estao em main.py).

**Cenario atual (configurado em dados_exemplo.dat)**
- `use_article_like_objective = 1`: usa objetivo “artigo-like” (CAPEX anualizado + O&M).
- `allow_grid_export = 0`: **exportacao para rede bloqueada**.
- `export_price_factor = 0.70`: fator de remuneracao (sem efeito se exportacao bloqueada).
- Perfis e custos (tarifa, irradiancia, demanda, CAPEX, limites) conforme o arquivo.

**Possiveis cenarios (alteracoes e como interagem)**
- **Exportacao para rede** (`allow_grid_export`):  
  - `0` zera exportacao na restricao de limite do transformador; `P_grid_export` fica forcada a 0, entao nao ha receita de exportacao.  
  - `1` libera exportacao; a receita de exportacao entra no objetivo, **multiplicada por** `export_price_factor` e `grid_price`.  
  - Interacao: so faz diferenca se `allow_grid_export = 1`, e o incentivo depende de `export_price_factor` e do perfil de `grid_price`.  
- **Forma do objetivo** (`use_article_like_objective`):  
  - `0` usa **lucro operacional anualizado − CAPEX unico**.  
  - `1` usa **lucro operacional anualizado − CAPEX anualizado (CRF) − O&M**.  
  - Interacao: com `1`, os parametros `crf_*` e `om_*` passam a pesar no dimensionamento; com `0`, eles nao afetam o objetivo.  
- **Remuneracao e tarifas** (`export_price_factor`, `grid_price`, `tariff_ev`):  
  - Ajustam o “spread” economico; em conjunto com `allow_grid_export` determinam se a exportacao vale a pena e quando importar.  
- **Recursos, limites e custos tecnicos** (`irradiance_cf`, `P_ev_load_kw`, `capex_*`, `E_bess_cap_max`, `P_pv_cap_max`, `P_trafo_cap_max`, `c_rate_*`, `soc_*`):  
  - Mudam o **espaco viavel** e o custo de investir, afetando o tamanho otimo de PV/BESS/trafo e o despacho.  
  - Interacao: perfis de demanda e irradiancia + limites tecnicos determinam a necessidade de importacao e a atratividade do armazenamento.

As altertativas de execução tambem permitem:
1) montar uma tabela com os 4 cenarios “principais” combinando `allow_grid_export` (0/1) e `use_article_like_objective` (0/1);  
2) sugerir conjuntos de parametros para cenarios “otimista”, “base” e “conservador”.
