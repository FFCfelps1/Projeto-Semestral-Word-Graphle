# Melhorias na Interface do WordGraphle

## 🎨 Mudanças Implementadas

### 1. **Layout Vertical Moderno**
- ✅ Layout reorganizado: Grade no topo, teclado embaixo
- ✅ Design inspirado no Wordle/Termo original
- ✅ Interface centralizada e focada na experiência principal

### 2. **Células Arredondadas (RoundedCell)**
- ✅ Componente customizado com cantos arredondados
- ✅ Células maiores (70x70 pixels) para melhor visibilidade
- ✅ Fonte maior e mais legível (Arial Bold 36pt)
- ✅ Bordas dinâmicas que mudam ao preencher
- ✅ Anti-aliasing para aparência suave

### 3. **Teclado Virtual Aprimorado**
- ✅ Layout QWERTY completo com 3 linhas
- ✅ Botões ENTER e BACKSPACE (⌫) integrados
- ✅ Offset nas linhas para imitar teclado físico
- ✅ Teclas com cores que mudam conforme o estado:
  - Cinza claro: Letra não testada
  - Cinza escuro: Letra não existe
  - Amarelo: Letra existe, posição errada
  - Verde: Letra na posição correta
- ✅ Teclas arredondadas e responsivas

### 4. **Cabeçalho Estilizado**
- ✅ Título "WORDGRAPHLE" em destaque
- ✅ Botão "Novo Jogo" no canto superior direito
- ✅ Botão com cor verde e efeito hover

### 5. **Campo de Entrada Moderno**
- ✅ Input centralizado com fundo escuro
- ✅ Texto grande e centralizado
- ✅ Botão "ENVIAR" estilizado em verde
- ✅ Bordas arredondadas e consistentes

### 6. **Menu de Ferramentas**
- ✅ Menu "Ferramentas" adicionado à barra superior
- ✅ Opções:
  - Ver Grafo (abre em diálogo separado)
  - Ver Sugestões (abre em diálogo separado)
  - Sobre (informações do app)
- ✅ Mantém interface principal limpa e focada

### 7. **Tema Escuro Consistente**
```java
// Cores principais
BG_MAIN = #121213          // Fundo principal
BG_CELL_EMPTY = #121213    // Célula vazia
BORDER_CELL_EMPTY = #3A3A3C // Borda célula vazia
BORDER_CELL_FILLED = #565758 // Borda célula preenchida

// Cores do teclado
BG_KEYBOARD = #121213      // Fundo do teclado
KEY_UNKNOWN = #818384      // Tecla não testada
KEY_GRAY = #3A3A3C        // Letra descartada
KEY_YELLOW = #B59F3B      // Letra mal posicionada
KEY_GREEN = #538D4E       // Letra correta
```

### 8. **Dimensões Otimizadas**
- ✅ Janela: 650 x 900 pixels (proporção vertical)
- ✅ Células da grade: 70 x 70 pixels
- ✅ Espaçamento entre células: 8 pixels
- ✅ Teclas do teclado: 44 x 58 pixels
- ✅ Espaçamentos consistentes em todo o layout

## 📱 Comparação Antes/Depois

### Antes:
- Layout horizontal com abas laterais
- Células quadradas sem arredondamento
- Teclado em aba separada
- Interface fragmentada
- Tamanho da janela: 1200 x 600

### Depois:
- Layout vertical centralizado
- Células arredondadas e maiores
- Teclado sempre visível
- Interface unificada e focada
- Tamanho da janela: 650 x 900
- Menu discreto para funções avançadas

## 🚀 Como Usar

1. **Compilar:**
```powershell
cd d:\ProjetoSemestral\wordgraphle
javac -encoding UTF-8 -d . WordGraphleApp.java ui/*.java model/*.java engine/*.java graph/*.java solver/*.java
```

2. **Executar:**
```powershell
java wordgraphle.WordGraphleApp
```

3. **Jogar:**
   - Digite uma palavra de 5 letras no campo de entrada
   - Pressione ENTER ou clique em "ENVIAR"
   - Observe as cores:
     - 🟩 Verde: Letra correta na posição correta
     - 🟨 Amarelo: Letra existe mas está na posição errada
     - ⬜ Cinza: Letra não existe na palavra
   - Use o teclado virtual para ver o estado de cada letra
   - Máximo de 6 tentativas

4. **Recursos Avançados:**
   - Menu "Ferramentas" > "Ver Grafo" - Visualização do grafo de palavras
   - Menu "Ferramentas" > "Ver Sugestões" - Top 30 palavras sugeridas
   - Botão "Novo Jogo" - Reinicia com nova palavra

## 🎯 Melhorias Técnicas

1. **Componente RoundedCell**
   - Renderização customizada com Graphics2D
   - Anti-aliasing habilitado
   - Bordas e fundos arredondados

2. **KeyboardPanel Aprimorado**
   - Layout QWERTY autêntico
   - Botões especiais (ENTER, BACKSPACE)
   - Sistema de estados para cores

3. **Código Limpo**
   - Constantes para cores centralizadas
   - Métodos bem organizados
   - Comentários descritivos

## 📝 Arquivos Modificados

- `ui/WordGraphleFrame.java` - Reestruturado completamente
  - Novo layout vertical
  - Classe interna RoundedCell
  - KeyboardPanel aprimorado
  - Menu de ferramentas
  - Diálogos para recursos avançados

## 🎨 Inspiração

Interface inspirada nos jogos:
- Wordle (original por Josh Wardle)
- Termo (versão brasileira)

Design focado em:
- Simplicidade
- Usabilidade
- Estética moderna
- Feedback visual claro

---

**Desenvolvido com ❤️ para melhor experiência do usuário**
