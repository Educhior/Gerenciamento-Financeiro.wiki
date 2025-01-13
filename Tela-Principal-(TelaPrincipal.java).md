Esta é a implementação de uma tela principal de um sistema de gerenciamento financeiro usando o Swing, biblioteca gráfica do Java.

### 1. **Importações e Herança**

```java
public class TelaPrincipal extends JFrame {
```

- **`TelaPrincipal extends JFrame`**: A classe `TelaPrincipal` herda de `JFrame`, a classe base do Swing para janelas. Isso transforma `TelaPrincipal` em uma janela na interface gráfica (GUI) do programa.

### 2. **Declaração de Componentes**

```java
private JLabel labelTotalReceitas, labelTotalDespesas, labelCaixaDisponivel;
private JButton botaoAdicionarReceita, botaoAdicionarDespesa, botaoSair;
```

- **`JLabel`**: Exibe textos na tela. Temos três rótulos (`labelTotalReceitas`, `labelTotalDespesas` e `labelCaixaDisponivel`) para mostrar valores de receitas, despesas e saldo disponível.
- **`JButton`**: Botões clicáveis na interface. São três botões:
    - `botaoAdicionarReceita`: Adiciona nova receita
    - `botaoAdicionarDespesa`: Adiciona nova despesa
    - `botaoSair`: Fecha o programa

### 3. **Construtor da Classe (TelaPrincipal)**

```java
public TelaPrincipal() {
```

O construtor `TelaPrincipal()` é executado na criação da janela principal, configurando aparência e comportamento da interface.

### a. **Configuração da Janela**

```java
setTitle("Gerenciador Financeiro");
setSize(400, 300);
setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
setLocationRelativeTo(null);  // Centraliza a janela
```

- **`setTitle("Gerenciador Financeiro")`**: Define o título na barra da janela
- **`setSize(400, 300)`**: Define largura de 400 pixels e altura de 300 pixels
- **`setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE)`**: Encerra o programa ao fechar a janela
- **`setLocationRelativeTo(null)`**: Centraliza a janela na tela do usuário

### b. **Inicialização dos Componentes**

```java
labelTotalReceitas = new JLabel("Total de Receitas: R$ 0.00");
labelTotalDespesas = new JLabel("Total de Despesas: R$ 0.00");
labelCaixaDisponivel = new JLabel("Caixa Disponível: R$ 0.00");

botaoAdicionarReceita = new JButton("Adicionar Receita");
botaoAdicionarDespesa = new JButton("Adicionar Despesa");
botaoSair = new JButton("Sair");
```

Aqui inicializamos os componentes:

- **`JLabel`**: Configurados com valores iniciais (exemplo: "Total de Receitas: R$ 0.00"). Estes rótulos serão atualizados conforme o usuário interage com o sistema.
- **`JButton`**: Criação dos três botões com seus respectivos textos descritivos.

### c. **Configuração do Layout**

```java
setLayout(new GridLayout(4, 1, 10, 10));
```

- **`setLayout(new GridLayout(4, 1, 10, 10))`**: Define o layout em **grade** com 4 linhas e 1 coluna, espaçamento de 10 pixels entre componentes:
    - Primeira linha: rótulo de receitas
    - Segunda linha: rótulo de despesas
    - Terceira linha: rótulo de caixa disponível
    - Quarta linha: botões

### d. **Adicionando Componentes à Janela**

```java
add(labelTotalReceitas);
add(labelTotalDespesas);
add(labelCaixaDisponivel);
add(botaoAdicionarReceita);
add(botaoAdicionarDespesa);
add(botaoSair);
```

Cada `add()` insere um componente na tela, seguindo a ordem definida pelo layout.

### e. **Ações dos Botões**

```java
botaoAdicionarReceita.addActionListener(e -> abrirTelaAdicionarReceita());
botaoAdicionarDespesa.addActionListener(e -> abrirTelaAdicionarDespesa());
botaoSair.addActionListener(e -> System.exit(0));
```

- **`botaoAdicionarReceita.addActionListener(...)`**: Ao clicar, chama `abrirTelaAdicionarReceita()` para incluir nova receita
- **`botaoAdicionarDespesa.addActionListener(...)`**: Ao clicar, chama `abrirTelaAdicionarDespesa()`
- **`botaoSair.addActionListener(...)`**: Ao clicar, executa `System.exit(0)` para encerrar o programa

### f. **Atualização Inicial dos Valores**

```java
atualizarValores();  // Inicializa os valores na tela
```

Este método exibe os valores iniciais ao carregar a janela.

### 4. **Método `atualizarValores()`**

```java
private void atualizarValores() {
    double totalReceitas = GerenciadorCSV.obterValorTotal("receitas");
    double totalDespesas = GerenciadorCSV.obterValorTotal("despesas");
    double caixa = totalReceitas - totalDespesas;

    labelTotalReceitas.setText("Total de Receitas: R$ " + totalReceitas);
    labelTotalDespesas.setText("Total de Despesas: R$ " + totalDespesas);
    labelCaixaDisponivel.setText("Caixa Disponível: R$ " + caixa);
}
```

- **Objetivo do Método**: Atualiza valores na tela
- **`GerenciadorCSV.obterValorTotal("receitas")`**: Busca total das receitas no arquivo
- **`GerenciadorCSV.obterValorTotal("despesas")`**: Busca total das despesas
- **Cálculo do Caixa**: Subtrai despesas das receitas
- **Atualização dos Rótulos**: Usa `setText()` para mostrar novos valores

### 5. **Resumo do Fluxo de Execução**

1. **Inicialização**:
    - O construtor configura janela, componentes e layout
2. **Exibição dos Valores Iniciais**:
    - Carrega valores iniciais do arquivo
3. **Interação com o Usuário**:
    - Permite adicionar receitas, despesas ou encerrar o programa