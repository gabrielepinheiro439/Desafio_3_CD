# Desafio 03 — Festival Ilha do Som \| Ciência de Dados

&nbsp;

## Sobre o projeto

Análise de vendas e feedbacks do Festival Ilha do Som, evento fictício para fins educacionais, realizado em São Luís/MA nos dias 14 e 15 de novembro de 2026\.

Site do evento: [https\://ilha-do-som.lovable.app](https://ilha-do-som.lovable.app)  
Página de feedbacks consultada: [https\://ilha-do-som.lovable.app/feedback](https://ilha-do-som.lovable.app/feedback)&nbsp;&nbsp;

Planilha Feedbacks: https\://docs.google.com/spreadsheets/d/1tD9R6xlNsuyCNdn15ft92bNSKBmo2zIU\_Ek8pQ4ozag/edit?usp=drivesdk.&nbsp;

O site apresenta quatro palcos, dez atrações e gastronomia maranhense. Para a análise comercial, foram considerados os quatro pontos de venda presentes na base: Bar Central, Bar Lagoa, Bar Palco Principal e Praça de Alimentação.

## Fontes e observações importantes

- `dados/vendas_original.xlsx`: planilha original de vendas enviada.  
- `dados/feedback_planilha_original_vazia.xlsx`: arquivo de feedback enviado; contém cabeçalhos, mas nenhuma linha de dados.  
- `dados/relatos_site.csv`: 49 feedbacks transcritos da página pública do evento. A página informa que recebeu 49 mensagens.  
- `dados/vendas_exportacao_original.csv`: exportação CSV da base original de vendas.  
- **Não foram criados feedbacks fictícios.** Os relatos usados são os publicados na página de feedbacks do site.  
- Os dados referem-se ao cenário do evento educacional; não representam um evento comercial real.

## Squad

- Integrante 1 — Natanael Christian Nunes Damasceno&nbsp;&nbsp;&nbsp;  
- Integrante 2 — Sara Gabrielle Pinheiro Sanches&nbsp;  
- Integrante 3 — Leomar Natividade Mendes Junior&nbsp;  
- Integrante 4 — João Vitor Costa Santos&nbsp;  
- Integrante 5 — Itawan dos Santos Costa&nbsp;

Substituir pelos nomes e trilhas reais dos integrantes.

## Ferramentas

Python, Pandas, Matplotlib e Seaborn.

## Tratamento dos dados

1. Padronização dos nomes dos setores (por exemplo, `Bar Principal` para `Bar Palco Principal`; `Praca de Alimentacao` para `Praça de Alimentação`).  
2. Padronização das faixas horárias a partir do horário de cada registro, pois a coluna original contém grafias diferentes.  
3. Conversão de `valor_vendido` de texto monetário para número.  
4. Remoção de duplicatas pela combinação data \+ setor padronizado \+ horário. Foram encontradas 6 linhas duplicadas; a base passou de 134 para 128 registros.  
5. Preservação dos valores ausentes de `qtd_vendas` (6 registros após deduplicação); não foram imputados valores sem evidência.  
6. Integração dos feedbacks da página pública com as vendas, por setor e faixa horária.

## Resultados principais

### 1\. Em qual horário e setor houve mais reclamação?

A maior concentração de reclamações operacionais ocorreu na **Praça de Alimentação, entre 20h e 22h**, com **10 relatos** (Fila, Estoque ou Pagamento).

### 2\. Qual foi o principal motivo das reclamações nesse local e horário?

**Estoque** foi a categoria mais frequente no ponto crítico, com 4 dos 10 relatos (40%). Também houve 3 relatos de fila e 3 de pagamento.

### 3\. Onde e quando as reclamações coincidem com a queda nas vendas?

Na **Praça de Alimentação, entre 18h–20h e 20h–22h**, o faturamento caiu de **R$33,803.26**para**R$ 27,538.66**, variação de **\-18.5%**. No mesmo intervalo de 20h–22h, foram registradas **58 transações recusadas** e **8 intervalos de 30 minutos com estoque zerado** (de 8 registros disponíveis).

## Indicadores gerais da base

- Feedbacks publicados na página: 49\.  
- Feedbacks classificados como problemas (Fila, Estoque e Pagamento): 39 (79.6%).  
- Faturamento registrado na planilha de vendas: R\$ 225,993.47.  
- Transações recusadas registradas: 339\.  
- Registros de meia hora com estoque zerado: 30\.  
- Registros com `qtd_vendas` ausente após deduplicação: 6\.

## Mapas de calor e gráficos

![Mapa de faturamento](imagens/mapa_vendas.png)

![Mapa de relatos](imagens/mapa_relatos.png)

![Faturamento por horário](imagens/faturamento_por_horario.png)

![Transações recusadas na Praça de Alimentação](imagens/recusas_praca_alimentacao.png)

## Diagnóstico e interpretação

O conjunto de evidências aponta a **ruptura de estoque na Praça de Alimentação no pico de 20h a 22h** como o problema operacional mais consistente com a queda de faturamento: o site reúne relatos de indisponibilidade de pratos típicos, a planilha marca estoque zerado nos oito registros de meia hora desse setor/faixa, há 58 transações recusadas e o faturamento recua 18,5% em relação à faixa anterior.

A queda de receita não pode ser atribuída exclusivamente ao estoque com certeza causal. Também aparecem reclamações de fila e pagamento, e a base não contém controle de público, demanda potencial, custos, metas de faturamento ou vendas perdidas estimadas.

**Atenção sobre o prejuízo de 25% do enunciado:** a planilha recebida registra faturamento, quantidade de vendas, caixas, transações recusadas e estoque zerado, mas não apresenta custos, lucro, orçamento ou meta financeira. Portanto, não é possível confirmar matematicamente um prejuízo líquido de 25% com esses arquivos. A análise mede faturamento e queda entre faixas horárias, não lucro/prejuízo contábil.

## Recomendações à diretoria

1. Melhorar previsão de demanda e reposição antes do pico, usando vendas por produto e histórico de consumo.  
2. Criar estoque de segurança e alerta de ruptura a cada 30 minutos, com transferência rápida de itens entre barracas quando possível.  
3. Reforçar caixas/terminais e separar fila de pedido e retirada; acompanhar transações recusadas e tempo de espera durante 20h–22h.

## Contrato de saída — aba Resumo

O arquivo `resumo_saida.csv` contém os cinco campos exigidos:

- `ponto_critico`  
- `principal_motivo`  
- `qtd_relatos_ponto_critico`  
- `variacao_vendas`  
- `recomendacoes`

## Como executar

```sh
pip install -r analise/requirements.txt
jupyter notebook analise/analise.ipynb
```

## Limitações

- Os relatos foram transcritos da página pública do evento; o arquivo Excel de feedback enviado estava vazio.  
- A análise de vendas considera registros de meia hora e soma faturamento registrado.  
- Não há dados de custo, meta, margem, fluxo de público, estoque por produto ou tempo real de fila.  
- Correlação temporal e relatos do público ajudam a localizar o problema, mas não comprovam causalidade isoladamente.