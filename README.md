# ⚽ Análise de Dados - Brasileirão 2025

![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data_Analysis-150458?style=for-the-badge&logo=pandas)
![Looker Studio](https://img.shields.io/badge/Looker_Studio-Dashboard-4285F4?style=for-the-badge&logo=google)
![LinkedIn](https://img.shields.io/badge/LinkedIn-Profile-0077B5?style=for-the-badge&logo=linkedin)

## 📋 Sobre o Projeto

Este projeto apresenta uma análise técnica e estatística do **Campeonato Brasileiro de 2025**. Utilizando Python para o processo de ETL (Extração, Transformação e Carga), explorei a relação entre a agressividade dos times (cartões), a eficiência ofensiva e a dependência que os clubes possuem de seus principais artilheiros.

Os dados processados foram utilizados para alimentar um dashboard interativo no **Looker Studio**, permitindo uma visualização clara da performance e risco de cada equipe.

---

## 📊 Dashboard Interativo

O dashboard permite filtrar métricas por time e visualizar correlações entre pontos conquistados e índice de agressividade.

🔗 **[Acesse o Dashboard no Looker Studio aqui](https://lookerstudio.google.com/reporting/5016e98e-12d0-4f0a-aac2-6e70d09f69a5)**

*(Dica: Adicione aqui um print do seu dashboard para visualização rápida no GitHub)*

---

## 🛠 Tecnologias e Metodologia

* **Linguagem:** Python 3.x
* **Bibliotecas:** `Pandas`, `NumPy` para manipulação; `Matplotlib` e `Seaborn` para exploração visual.
* **ETL:** Limpeza de dados brutos e criação de métricas personalizadas como o *Índice de Agressividade* e a *% de Dependência do Artilheiro*.
* **Visualização:** Google Looker Studio.

---

## 🔗 Fontes de Dados

Os dados foram extraídos e cruzados das seguintes fontes:

* **Estatísticas de Artilharia:** [ESPN - Artilharia](https://www.espn.com.br/futebol/estatisticas/_/liga/bra.1)
* **Estatísticas de Cartões:** [ESPN - Cartões](https://www.espn.com.br/futebol/estatisticas/_/liga/BRA.1/vista/cartoes)
* **Rendimento e Performance:** [ESPN - Rendimento](https://www.espn.com.br/futebol/estatisticas/_/liga/BRA.1/vista/rendimento)
* **Informações Gerais:** [Wikipédia - Brasileirão 2025](https://pt.wikipedia.org/wiki/Campeonato_Brasileiro_de_Futebol_de_2025_-_S%C3%A9rie_A)

---

## 📂 Estrutura do Repositório

* `Analise_Brasileirao_2025.ipynb`: Notebook com todo o código de tratamento dos dados.
* `dados_brasileirao_geral.csv`: Dataset com classificação, pontos e cartões.
* `dados_artilharia_dependencia.csv`: Dataset focado na performance individual e impacto nos times.
* `Dashboard_Brasileirao_2025.pdf`: Versão estática da análise visual.

---

## 🚀 Como Executar

1. Clone o repositório: `git clone https://github.com/SEU_USUARIO/brasileirao-2025-analysis.git`
2. Instale as dependências: `pip install pandas seaborn matplotlib`
3. Execute o notebook `Analise_Brasileirao_2025.ipynb` para gerar os arquivos CSV atualizados.

---

## ✒️ Autor

**Rafael Agra** 💼 **LinkedIn:** [Acesse meu perfil](https://www.linkedin.com/in/rafael-agra-201005355/)  

---
*Projeto desenvolvido para fins de estudo e portfólio em Análise de Dados.*
