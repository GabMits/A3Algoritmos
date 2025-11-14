# RELATÓRIO TÉCNICO – ANÁLISE DE ALGORITMOS DE BUSCA

## 1. Introdução

Análise comparativa entre diferentes algoritmos de busca aplicados em um grafo simples, incluindo: **A\*** (com heurísticas Euclidiana e Manhattan), **BFS**, **DFS**, **Dijkstra** e **Greedy Best-First Search** (ambas heurísticas). A avaliação é baseada em métricas obtidas experimentalmente: caminho encontrado, custo, número de nós expandidos, nós visitados e tempo de execução.

O objetivo deste relatório é responder aos seguintes pontos:

- **a)** A heurística foi determinante para os resultados?
- **b)** Algum dos algoritmos apresentou melhor performance?
- **c)** O tamanho do grafo impacta a performance? De que forma?

---

## 2. Resultados Observados

A tabela a seguir resume os valores obtidos nas execuções:

| Algoritmo                 | Custo | Nós Expandidos | Tempo (ms) |
|---------------------------|-------|----------------|-------------|
| A\* (Euclidiana)          | 7     | 9              | 0,06        |
| A\* (Manhattan)           | 7     | 9              | 0,31        |
| BFS                       | 12    | 9              | 3,34        |
| DFS                       | 12    | 5              | 1,46        |
| Dijkstra                  | 7     | 9              | 6,11        |
| Greedy (Euclidiana)       | 12    | 6              | 0,32        |
| Greedy (Manhattan)        | 13    | 7              | 4,16        |

---

## 3. Discussão dos Resultados

### 3.1 Influência das heurísticas

A heurística teve impacto variado dependendo do algoritmo analisado.

### **A\***
As heurísticas Euclidiana e Manhattan produziram resultados idênticos em:
- custo total (7),
- caminho encontrado,
- número de nós expandidos (9).

A única diferença observada foi no **tempo de execução**:
- Euclidiana: 0,06 ms  
- Manhattan: 0,31 ms  

A heurística **não alterou o caminho**, mas afetou o desempenho temporal.

### **Greedy Best-First Search**
O impacto da heurística foi **muito maior**, pois o algoritmo depende exclusivamente dela para decidir o próximo nó.

Resultados comparativos:

- **Euclidiana**: custo 12, 6 nós expandidos, tempo 0,32 ms  
- **Manhattan**: custo 13, 7 nós expandidos, tempo 4,16 ms  

Conclusão: Greedy é **altamente sensível** à qualidade da heurística.

### **Conclusão da seção**
- A heurística foi moderadamente relevante no A\*.
- Foi essencial para o Greedy.
- Não impacta BFS, DFS ou Dijkstra.

---

## 3.2 Comparação de performance entre os algoritmos

A análise de performance varia conforme o critério:

### **Melhor tempo de execução**
- **A\* (Euclidiana)**: 0,06 ms → *mais rápido do teste*  
- Seguidos por: A\* Manhattan (0,31 ms) e Greedy Euclidiana (0,32 ms)

### **Melhor custo**
Os algoritmos que encontraram o **caminho ótimo** (custo 7) foram:
- A\* Euclidiana  
- A\* Manhattan  
- Dijkstra  

### **Menor quantidade de nós expandidos**
- **DFS** expandiu apenas **5 nós**, porém comprometeu o custo (12).  
- Greedy Euclidiana também foi eficiente (6 nós), mas com custo maior.

### **Conclusão da seção**
O algoritmo com melhor desempenho geral é:
### **➡ A\* com heurística Euclidiana**
pois apresenta equilíbrio ideal entre custo, tempo e eficiência.

---

## 3.3 Impacto do tamanho do grafo na performance

Mesmo com testes realizados em grafo pequeno (3×3), é possível inferir tendências:

### **Algoritmos que escalam mal:**
- **BFS:** expansão em largura cresce exponencialmente.  
- **DFS:** pode explorar caminhos extremamentes longos.  
- **Dijkstra:** visita muitos nós, sendo computacionalmente pesado.

### **Algoritmos que escalam bem com heurísticas:**
- **A\***  
- **Greedy Best-First**

Esses algoritmos se beneficiam da heurística, reduzindo drasticamente:
- nós expandidos,
- custo computacional,
- tempo de execução.

Quanto maior o grafo, maior a vantagem de algoritmos heurísticos.

### **Conclusão da seção**
O tamanho do grafo afeta muito mais os algoritmos **sem heurística**, tornando A\* significativamente melhor em grafos maiores.

---

### Grafico de Comparação de Algoritmos

![Gráfico Comparativo](GRAFICO.jpg)

## 4. Conclusão Final

Com base na análise realizada:

1. **A heurística foi determinante** para o Greedy e teve impacto moderado no A\*.  
2. O algoritmo de **melhor desempenho geral** foi o **A\* com heurística Euclidiana**, com o menor tempo e caminho ótimo.  
3. O tamanho do grafo afeta fortemente BFS, DFS e Dijkstra, enquanto algoritmos como A\* ganham vantagem conforme o grafo aumenta.

---

