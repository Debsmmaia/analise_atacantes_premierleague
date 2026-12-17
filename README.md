# ⚽ Análise de Atacantes da Premier League (2026/27)

Estudo exploratório em **Python** focado no desempenho, eficiência de finalização, pontaria e dependência ofensiva dos atacantes (`FW`) da **Premier League**, utilizando dados públicos do **FBref**.

---

## 🎯 Perguntas a serem respondidas:

- **Qual é o jogador mais letal em campo?** 
- **Qual jogador acerta mais gols em relação a quantidade de chutes?** 
- **Qual atacante tem a melhor pontaria?**
- **Quanto cada time depende do seu atacante?** 

---

## 🛠️ Tecnologias Utilizadas

* **Python 3**
* **Pandas** — limpeza, filtragem, junção (`merge`) e criação de métricas
* **Matplotlib & Seaborn** — visualização de dados
* **Jupyter Notebook / VS Code**

---

## 📊 Fonte e Tratamento dos Dados

* **Fonte:** [FBref — Premier League Stats (Shooting)](https://fbref.com/en/comps/9/shooting/Premier-League-Stats)
* **Arquivos utilizados:** Tabelas de estatísticas de finalização de **jogadores** e de **clubes** (`.csv`).
* **Filtros aplicados:**
  * Apenas atacantes puros (`Posicao == "FW"`).
  * Corte mínimo de **5 jogos completos** equivalentes (`Qtd_Jogos_Completos >= 5.0`, ou 450 minutos).

### Métricas Criadas

| Métrica | Fórmula | O que mede |
| :--- | :--- | :--- |
| **`Gols_Por_90`** | `Gols_Jogador / Qtd_Jogos_Completos` | Frequência de gols por partida completa |
| **`Gols_Sem_Penalti`** | `Gols_Jogador - Gols_Penalti` | Capacidade de marcar com bola rolando (sem pênaltis) |
| **`Taxa_Conversao_%`** | `(Gols_Jogador / Total_chutes) * 100` | Eficiência: percentual de chutes que viram gol |
| **`Precisao_chute_%`** | `(Chutes_Alvo / Total_chutes) * 100` | Qualidade da mira (chutes no alvo) |
| **`Dependencia_time`** | `(Gols_Jogador / Gols_Clube) * 100` | Grau de dependência do clube em relação ao atacante |

---

## 💡 Principais Insights

* **Erling Haaland (Manchester City)** é o atacante mais letal da liga (**0.87 gols/90 min** e **12 gols sem pênalti** em 54 chutes), mas aparece apenas em **4º lugar em pontaria (48.1%)**.
* **João Pedro (Chelsea)** é o grande destaque brasileiro em eficiência: ocupa o **2º lugar em gols por 90 minutos (0.86)**, empata em **1º lugar em pontaria (50.0%)** e marcou **5 gols sem pênalti em apenas 16 chutes**.
* **Jørgen Strand Larsen (Crystal Palace)** divide o topo da pontaria (**50.0%**) mesmo com uma amostragem menor (**7.9 jogos completos**), indicando bom potencial de destaque na temporada.
* **Chelsea (30.0%)** e **Manchester City (29.0%)** são os clubes com maior dependência ofensiva de seus principais atacantes, seguidos por **Brentford** e **Aston Villa** (**27.0%** cada).

