#  Análise Estatística de Acidentes de Trânsito da PRF (2018–2025)

Projeto desenvolvido para a disciplina de **Estatística Aplicada à Computação** do curso de **Engenharia da Computação** no **IFPB**. O trabalho consiste na coleta, limpeza, tratamento, classificação estatística e análise exploratória de dados abertos da **Polícia Rodoviária Federal (PRF)** referentes a acidentes agrupados por pessoa entre os anos de **2018 e 2025**.

---

##  Objetivos e Etapas Desenvolvidas

O notebook foi dividido em 8 tarefas principais e uma seção extra de visualização de dados:

1. **Carregamento e Verificação de Esquema:** Leitura dos arquivos `.csv` anuais (`acidentes2018.csv` a `acidentes2025.csv`) e validação da consistência das 35 colunas entre os diferentes anos.
2. **Consolidação da Base de Dados:** Unificação de todos os DataFrames anuais em uma única estrutura multi-índice (`df_acidentes`), totalizando mais de **1,42 milhão de registros**.
3. **Limpeza e Tipagem de Dados:**
   * Mapeamento de valores ausentes (`NaN`) nas colunas (como `tipo_veiculo`, `tipo_envolvido`, `estado_fisico` e `sexo`).
   * Padronização de separadores decimais (`,` para `.`) e conversão de colunas para seus tipos adequados (`numeric`, `datetime`, `time` e `category`).
4. **Exportação de Dados Tratados:** Geração de um arquivo `.csv` consolidado e padronizado com codificação `UTF-8`.
5. **Classificação Estatística das Variáveis:** Categorização teórica fundamentada de todas as variáveis do dataset em:
   * *Qualitativa Nominal* (ex: `uf`, `causa_acidente`, `sexo`, `tipo_veiculo`).
   * *Qualitativa Ordinal* (ex: `dia_semana`, `classificacao_acidente`, `fase_dia`, `estado_fisico`).
   * *Quantitativa Discreta* (ex: `idade`, `ano_fabricacao_veiculo`).
   * *Quantitativa Contínua* (ex: `km`, `horario`, `latitude`, `longitude`).
6. **Codificação Ordinal (`Label Encoding` Manual):** Mapeamento da variável `fase_dia` com base na progressão natural de luminosidade (`Plena Noite: 0`, `Amanhecer: 1`, `Anoitecer: 2`, `Pleno dia: 3`).
7. **Discretização de Variáveis (`Binning`):** Criação da coluna `faixa_etaria` a partir da variável `idade`, segmentando os envolvidos em *Menores de idade*, *Jovens*, *Adultos* e *Idosos*.
8. **Tabela de Distribuição de Frequências:** Cálculo de frequência absoluta ($f_i$), frequência relativa ($f_r\%$), frequência acumulada ($F_i$) e frequência relativa acumulada ($F_r\%$) por faixa etária.
9. **Extra (Visualização de Dados):** Geração de gráficos com `Matplotlib` para análise visual dos casos por faixa etária, fase do dia e distribuição por Unidade Federativa (`uf`).

---

##  Principais Resultados Obtidos

A análise da tabela de distribuição de frequências por faixa etária (totalizando **1.428.298** registros válidos) revelou insights importantes para políticas de prevenção:

| Faixas Etárias | Frequência Absoluta ($f_i$) | Frequência Relativa ($f_r\%$) | Frequência Acumulada ($F_i$) | Frequência Relativa Acumulada ($F_r\%$) |
| :--- | :---: | :---: | :---: | :---: |
| **Menores de idade** (0–17) | 309.573 | 21,67% | 309.573 | 21,67% |
| **Jovens** (18–29) | 298.631 | 20,91% | 608.204 | 42,58% |
| **Adultos** (30–59) | 701.628 | 49,12% | 1.309.832 | 91,71% |
| **Idosos** (60+) | 118.466 | 8,29% | 1.428.298 | 100,00% |
| **Total** | **1.428.298** | **100,00%** | — | — |

* **Grupo de Maior Risco:** Os **Adultos** representam quase metade de todas as ocorrências (**49,12%**).
* **Concentração Etária:** **91,71%** dos envolvidos em acidentes nas rodovias federais têm menos de 60 anos.
* **Incidência por Luminosidade:** A maior parte dos registros ocorre durante o **Pleno Dia**, seguido pela **Plena Noite**.

---

##  Tecnologias Utilizadas

* **Linguagem:** Python 3
* **Ambiente:** Jupyter Notebook
* **Bibliotecas:**
  * `Pandas` (manipulação, limpeza, concatenação e tabelas de frequência)
  * `NumPy` (operações numéricas e escalas de eixos)
  * `Matplotlib` (construção de gráficos de barras e setores)

---

##  Como Executar o Projeto

1. Clone este repositório:
   ```bash
   git clone https://github.com/antonio-neto0/projeto-1-estatistica-.git
   ```
2. Acesse a pasta do projeto:
   ```bash
   cd projeto-1-estatistica
   ```
3. Baixe os conjuntos de dados abertos de *Acidentes por Pessoa (2018 a 2025)* diretamente no portal de [Dados Abertos da PRF](https://www.gov.br) e salve os arquivos `.csv` na raiz do projeto.
4. Instale as dependências necessárias:
   ```bash
   pip install pandas numpy matplotlib jupyter
   ```
5. Inicie o Jupyter Notebook e execute as células do arquivo `.ipynb`:
   ```bash
   jupyter notebook
   ```

---

##  Autor

Desenvolvido por **Antonio João da Silva Neto**  
Estudante de Engenharia da Computação — IFPB  
[LinkedIn](https://www.linkedin.com/in/antonio-neto0/) | [GitHub](https://github.com/antonio-neto0)