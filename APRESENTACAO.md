# WordGraphle - Apresentação
## Jogo de Palavras com Estrutura de Grafos

---

## 📋 SLIDE 1: Título e Introdução
### WordGraphle
**Jogo de palavras inspirado no Wordle/Termo com análise de grafos**

- Projeto desenvolvido em Java com Swing
- Combina entretenimento com estruturas de dados avançadas
- Interface moderna e intuitiva

---

## 🎯 SLIDE 2: O que é o WordGraphle?
### Conceito do Jogo

- Adivinhar uma palavra de 5 letras em até 6 tentativas
- Sistema de feedback colorido após cada tentativa:
  - 🟩 **Verde**: Letra correta na posição correta
  - 🟨 **Amarelo**: Letra existe, mas na posição errada
  - ⬜ **Cinza**: Letra não existe na palavra
- Dicionário com palavras em português (PT-BR)

---

## 🏗️ SLIDE 3: Arquitetura do Projeto
### Estrutura de Pacotes

```
wordgraphle/
├── model/          # Modelos de dados (Dictionary, Feedback, Constraints)
├── engine/         # Motor do jogo (GameEngine)
├── graph/          # Modelo de grafo (GraphModel)
├── solver/         # Algoritmos de sugestão (Solver)
├── ui/             # Interface gráfica (WordGraphleFrame, GraphPanel)
└── WordGraphleApp  # Classe principal
```

**Padrão MVC**: Separação clara entre lógica, dados e apresentação

---

## 📊 SLIDE 4: Estrutura de Dados - Grafo
### Por que usar Grafos?

**Modelagem de relações entre palavras:**
- Cada palavra é um **vértice** no grafo
- Palavras conectadas por **arestas** quando diferem em apenas uma letra
- Permite análise de vizinhança e conectividade

**Aplicações:**
- Sugestões inteligentes baseadas em proximidade
- Análise de palavras candidatas
- Otimização de estratégias de jogo

---

## 🔧 SLIDE 5: Componentes Principais
### Classes e Responsabilidades

1. **Dictionary**: Carrega e normaliza palavras (remove acentos)
2. **GameEngine**: Gerencia estado do jogo e gera feedback
3. **Constraints**: Armazena restrições (letras corretas, erradas, posições)
4. **GraphModel**: Implementa grafo de palavras com BFS/DFS
5. **Solver**: Algoritmos para filtrar candidatos e sugerir palavras
6. **WordGraphleFrame**: Interface gráfica moderna

---

## 🎨 SLIDE 6: Interface do Usuário
### Design Moderno e Intuitivo

**Elementos da interface:**
- ✅ Grade 6x5 com células arredondadas
- ✅ Campo de entrada destacado (borda azul)
- ✅ Teclado virtual com estado das letras
- ✅ Tema escuro inspirado no design do Wordle
- ✅ Ícone personalizado

**Recursos adicionais:**
- Menu "Ferramentas" com visualização do grafo
- Sistema de sugestões inteligentes
- Feedback visual imediato

---

## 🧠 SLIDE 7: Algoritmos e Lógica
### Sistema de Sugestões Inteligentes

**Filtragem de Candidatos:**
- Elimina palavras que violam as restrições conhecidas
- Aplica regras de posição e existência de letras

**Sugestões Baseadas em Grafo:**
```java
suggestTopUsingGraph(candidates, L, graph, K)
```
- Calcula centralidade das palavras no grafo
- Prioriza palavras com maior conectividade
- Sugere top-K palavras mais prováveis

**Complexidade:** O(n) para filtragem, O(n²) para análise de grafo

---

## 🎮 SLIDE 8: Demonstração ao Vivo
### Funcionalidades em Ação

**Fluxo do jogo:**
1. Sistema escolhe palavra secreta aleatoriamente
2. Jogador digita palpite (5 letras)
3. Sistema valida e fornece feedback colorido
4. Teclado atualiza estado das letras
5. Repetir até acertar ou esgotar tentativas

**Recursos extras:**
- Visualizar grafo de palavras candidatas
- Ver sugestões ordenadas por probabilidade
- Iniciar novo jogo a qualquer momento

---

## 📦 SLIDE 9: Distribuição e Tecnologias
### Empacotamento e Execução

**Tecnologias Utilizadas:**
- ☕ Java (JDK 17+)
- 🖼️ Swing para interface gráfica
- 📊 Estruturas de dados: Grafo, HashMap, ArrayList

**Distribuição:**
- Arquivo JAR executável (`WordGraphle.jar`)
- Dicionário embarcado (palavras.txt)
- Ícone personalizado incluído
- **Execução:** `java -jar WordGraphle.jar`

**Tamanho:** ~200KB compactado

---

## 🎓 SLIDE 10: Conclusões e Aprendizados
### Resultados do Projeto

**Objetivos Alcançados:**
- ✅ Implementação completa de estrutura de grafo
- ✅ Aplicação prática de algoritmos de busca
- ✅ Interface gráfica profissional
- ✅ Sistema de sugestões inteligentes

**Aprendizados:**
- Modelagem de problemas reais com grafos
- Otimização de algoritmos para performance
- Integração de estruturas de dados complexas
- Design de interfaces de usuário

**Possíveis Extensões:**
- Modo multiplayer
- Diferentes tamanhos de palavras
- Estatísticas de desempenho
- Níveis de dificuldade

---

## 🙏 Obrigado!
### Perguntas?

**Contato e Demonstração**
- 🎮 Demonstração interativa disponível
- 💻 Código-fonte documentado
- 📊 Análise de complexidade detalhada

**GitHub:** [Link do repositório]
