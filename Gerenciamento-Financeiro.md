## Objetivo do Projeto

O projeto de **Gerenciamento Financeiro** é um sistema para controle de receitas e despesas do usuário. O sistema permite adicionar transações financeiras e calcula automaticamente os totais de receitas, despesas e saldo disponível. A implementação utiliza interface gráfica com a biblioteca Swing em Java e armazena os dados em arquivos CSV.

## Como Funciona o Sistema

1. **Início**:
    - O sistema inicia na TelaPrincipal, carregando os totais de receitas, despesas e saldo do arquivo CSV.
2. **Adicionar Receita/Despesa**:
    - O usuário adiciona transações através dos botões correspondentes, que abrem as telas TelaAdicionarReceita ou TelaAdicionarDespesa.
3. **Salvar Dados**:
    - Após o preenchimento dos campos, os dados são salvos no arquivo CSV.
4. **Atualização dos Totais**:
    - A TelaPrincipal atualiza automaticamente os totais após cada registro.

## Estrutura do Sistema

O sistema está organizado em classes específicas, cada uma com sua responsabilidade:

1. **Interface Gráfica (GUI)** - Responsável pela apresentação das informações ao usuário.
2. **Gerenciamento de Receitas** - Controla o armazenamento e manipulação das receitas.
3. **Gerenciamento de Despesas** - Controla o armazenamento e manipulação das despesas.
4. **Persistência de Dados em Arquivos CSV** - Gerencia o salvamento e leitura dos dados.
5. **Cálculos de Totais** - Processa os cálculos de receitas, despesas e saldo.