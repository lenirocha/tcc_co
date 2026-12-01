# Tratamento de dados em modelos preditivos aplicados à qualidade do ar: um estudo comparativo

Repositório do Trabalho de Conclusão de Curso de Leni Rocha (Sistemas de Informação – PUC Minas, campus Contagem), com orientação da Profa. Luciana Mara Freitas Diniz.

O trabalho analisa como estratégias de tratamento de dados ausentes e de outliers, combinadas com Regressão Linear e Random Forest, afetam o desempenho de modelos de estimação da concentração de monóxido de carbono, `CO(GT)`. A implementação foi feita no **KNIME Analytics Platform 5.12** e a apresentação dos resultados no **Power BI**.

## Estrutura do repositório

```text
.
├── dados/
│   └── AirQuality.csv                          # dataset original
├── knime/
│   ├── tcc_co_com_vazamento/
│   │   └── wf_com_vazamento.png                # print do workflow com vazamento
│   └── tcc_co_sem_vazamento/
│       └── wf_sem_vazamento.png                # print do workflow sem vazamento
├── powerbi/
│   ├── dashboards_sem_vazamento_total.pbix     # dashboards da versão sem vazamento
│   ├── dashboards_sem_vazamento_total.pdf
│   ├── dashboards_com_vazamento_total.pbix     # dashboards da versão com vazamento
│   ├── dashboards_com_vazamento_total.pdf
│   ├── dashboards_comparativo_total.pbix       # comparação entre as duas versões
│   └── dashboards_comparativo_total.pdf
├── resultados/
│   ├── resultados_tcc_sem_vazamento.csv           # semente 42 (T1–T9)
│   ├── resultados_tcc_sem_vazamento_total.csv     # todas as execuções (12 tratamentos × 2 algoritmos × 10 sementes)
│   ├── resultados_tcc_sem_vazamento_sementes.csv  # média e desvio-padrão por tratamento e algoritmo
│   ├── resultados_tcc_com_vazamento.csv
│   ├── resultados_tcc_com_vazamento_total.csv
│   └── resultados_tcc_com_vazamento_sementes.csv
└── README.md
```

Os workflows do KNIME (`tcc_co_com_vazamento.knwf` e `tcc_co_sem_vazamento.knwf`) ultrapassam o limite de 100 MB do GitHub e estão disponíveis para download na página de [Releases](https://github.com/lenirocha/tcc_co/releases/tag/v1.0).

Os arquivos `.pdf` da pasta `powerbi/` permitem ver os dashboards sem instalar o Power BI.

## Dataset

- **Fonte:** Air Quality Dataset, versão disponibilizada no Kaggle por fedesoriano: <https://www.kaggle.com/datasets/fedesoriano/air-quality-data-set>
- **Versão original:** UCI Machine Learning Repository: <https://doi.org/10.24432/C59K5F> (licença CC BY 4.0; De Vito et al., 2008).
- **Instâncias:** 9.357 médias horárias registradas entre março de 2004 e março de 2005 em uma cidade italiana.
- **Formato:** CSV delimitado por ponto e vírgula, com vírgula como separador decimal (UTF-8).
- **Valores ausentes:** codificados como `-200`, e não como célula vazia.

Uma cópia do arquivo está em `dados/AirQuality.csv`.

Decisões de preparação aplicadas antes dos tratamentos:

- Exclusão da coluna `NMHC(GT)`, com cerca de 90% de valores ausentes;
- Exclusão das colunas `Date` e `Time`;
- Remoção dos registros com `CO(GT)` ausente;
- Remoção dos registros em que todas as variáveis preditoras estão ausentes.

Após essas exclusões, restam 7.661 registros.

Os tratamentos de ausentes e de outliers são aplicados apenas às variáveis preditoras; o `CO(GT)` nunca é alterado.

## Desenho experimental

Fatorial 3 × 4 × 2, totalizando 24 combinações (12 tratamentos × 2 algoritmos).

| Tratamento | Dados ausentes | Outliers |
|---|---|---|
| T1 | Remoção | Escore Z |
| T2 | Remoção | IQR |
| T3 | Remoção | Winsorization (P1/P99) |
| T4 | Mediana | Escore Z |
| T5 | Mediana | IQR |
| T6 | Mediana | Winsorization (P1/P99) |
| T7 | KNN Imputer | Escore Z |
| T8 | KNN Imputer | IQR |
| T9 | KNN Imputer | Winsorization (P1/P99) |
| T10 | Remoção | Sem tratamento (linha de base) |
| T11 | Mediana | Sem tratamento (linha de base) |
| T12 | KNN Imputer | Sem tratamento (linha de base) |

- **Algoritmos:** Regressão Linear e Random Forest.
- **Divisão treino/teste:** 70/30, aleatória (Table Partitioner).
- **Sementes:** a divisão foi repetida com 10 sementes (42 e 1 a 9), por meio de um loop no KNIME. Só a semente da divisão varia; a do Random Forest fica fixa em 42.
- **Métricas:** RMSE, MAE e R², calculadas pelo nó Numeric Scorer e resumidas por média e desvio-padrão amostral.

## Versões do workflow

**Com vazamento:** os tratamentos são aplicados ao conjunto completo e a divisão treino/teste ocorre depois.

**Sem vazamento (resultado principal):** antes da divisão ocorrem apenas operações por linha. Os parâmetros dos tratamentos (medianas, média e desvio-padrão, quartis e limites da Winsorization) são calculados somente no treino e aplicados ao teste. No KNN Imputer, os vizinhos usados para preencher os valores ausentes, tanto no treino quanto no teste, são buscados apenas entre os registros de treino. O escore Z e o IQR removem linhas apenas do treino; a Winsorization é aplicada ao teste com os limites do treino. Na remoção de ausentes, as linhas incompletas são retiradas de treino e teste.

**Limitações:** a divisão aleatória não considera a dependência temporal entre os registros, e a premissa MAR do KNN Imputer é assumida, não verificada.

## Como reproduzir

### KNIME

**1. Baixar os arquivos do repositório**

- Na página do repositório, clique em **Code → Download ZIP**.
- Extraia o arquivo .zip em uma pasta do computador (por exemplo, `Documentos\tcc`).

**2. Instalar o KNIME**

- Acesse <https://www.knime.com/downloads> e baixe o KNIME Analytics Platform para o seu sistema operacional. O cadastro solicitado na página é opcional.
- Execute o instalador e mantenha as opções padrão.
- Ao abrir o KNIME pela primeira vez, aceite a pasta de trabalho (workspace) sugerida e clique em **Launch**.

O trabalho foi desenvolvido na versão 5.12, na interface nova (Modern UI).

**3. Instalar a extensão Python**

Os nós Python Script (KNN Imputer, escore Z e Winsorization) dependem de uma extensão que não vem instalada por padrão.

- No canto superior direito do KNIME, clique no ícone de menu (☰) e depois em **Install extensions**.
- Na caixa de busca, digite `Python Integration`.
- Marque **KNIME Python Integration**, clique em **Next**, aceite os termos e clique em **Finish**.
- Reinicie o KNIME quando solicitado.

A extensão já traz um ambiente Python próprio, sem necessidade de instalar o Python separadamente.

**4. Importar o workflow**

- Na tela inicial do KNIME, localize o painel **Space explorer** à esquerda (área **Local space**).
- Baixe os arquivos `.knwf` na página de [Releases](https://github.com/lenirocha/tcc_co/releases/tag/v1.0).
- Arraste o arquivo `.knwf` para dentro do Local space.
- Dê dois cliques no workflow importado para abri-lo.

O print de cada workflow (`.png`) está na pasta `knime/` e pode ser consultado sem o KNIME.

**5. Entender a tela do workflow**

Cada caixa na tela é um nó, que executa uma etapa do processamento. As setas indicam o caminho dos dados, da esquerda para a direita. As anotações sobre grupos de nós identificam cada etapa (leitura, preparação, caminhos de dados ausentes, tratamento de outliers, modelagem e avaliação).

O indicador abaixo de cada nó mostra o seu estado:

- Vermelho: nó não configurado (precisa de ajuste).
- Amarelo: nó configurado, mas ainda não executado.
- Verde: nó executado com sucesso.

Para navegar:

- **Zoom:** Ctrl + roda do mouse, ou os botões **-** e **+** da interface.
- **Mover a tela:** clique com o botão direito em uma área vazia e arraste.
- **Ver a configuração de um nó:** clique uma vez sobre o nó; as opções aparecem no painel à direita.
- **Ver o código dos nós Python Script:** dê dois cliques sobre o nó para abrir o editor.

**6. Ajustar o caminho do dataset**

O caminho do arquivo de dados aponta para o computador onde o projeto foi desenvolvido e precisa ser atualizado.

- Clique uma vez no nó **CSV Reader**, no início do workflow.
- No painel à direita, no campo do arquivo, clique em **Browse** e selecione `dados/AirQuality.csv` na pasta extraída no passo 1.
- Clique em **Apply**.

**7. Executar o workflow**

- Clique em **Execute all** (ícone ▶▶) na barra superior do workflow.
- Aguarde até que os indicadores dos nós fiquem verdes. Por causa do loop de 10 sementes, do KNN Imputer e do Random Forest, a execução completa pode levar vários minutos.
- Para executar só uma parte, clique com o botão direito sobre um nó e escolha **Execute**; os nós anteriores a ele também são executados.

**8. Visualizar os resultados**

- Clique uma vez sobre um nó com indicador verde; a tabela de saída aparece no painel inferior.
- As tabelas consolidadas também estão na pasta `resultados/` e podem ser abertas no Excel, sem o KNIME.

**Problemas comuns**

- **Nó vermelho com aviso de arquivo não encontrado:** o caminho do dataset não foi ajustado (passo 6).
- **Erro nos nós Python Script:** a extensão Python não foi instalada ou o KNIME não foi reiniciado (passo 3). Caso o erro mencione `sklearn`, acesse **☰ → Preferences → KNIME → Python** e confirme que a opção **Bundled** está selecionada.
- **Aviso sobre extensões ausentes ao abrir o workflow:** clique na opção oferecida pelo próprio KNIME para instalar as extensões indicadas.

### Power BI

Para apenas consultar os dashboards, abra os arquivos `.pdf` da pasta `powerbi/`. Para abrir os arquivos `.pbix`:

1. Abra o arquivo `.pbix` no Power BI Desktop.
2. Atualize o caminho dos CSVs em **Página Inicial → Transformar dados → Configurações da fonte de dados → Alterar Fonte...**, apontando para os arquivos da pasta `resultados/`.
3. Clique em **Fechar** e depois em **Atualizar** para recarregar os dados.

## Ferramentas

- KNIME Analytics Platform 5.12
- Python (pandas, scikit-learn) via KNIME Python Integration
- Power BI Desktop

## Referência do dataset

DE VITO, S. et al. On field calibration of an electronic nose for benzene estimation in an urban pollution monitoring scenario. *Sensors and Actuators B: Chemical*, v. 129, n. 2, p. 750–757, 2008.
