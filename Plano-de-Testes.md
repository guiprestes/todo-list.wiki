# Plano de Testes do Projeto:

## Objetivo do Plano de Testes

O objetivo principal é validar o funcionamento correto das funcionalidades principais, garantindo que o sistema opere conforme especificado e atenda às expectativas do usuário final. Os testes incluem interações da interface, persistência de dados e comportamento da aplicação em situações específicas.

## 1. Escopo dos Testes

Os testes cobrem as seguintes funcionalidades:

- Gerenciamento de tarefas (**CRUD** - Criar, Ler, Atualizar, Deletar).
- Persistência de dados no armazenamento local.
- Exibição correta de tarefas (pendentes e concluídas).
- Comportamento da aplicação ao ser fechada e reaberta.
- Responsividade e interatividade da interface do usuário.

---

## 2. Casos de Teste

### Funcionalidade: Adicionar Tarefa
- **Descrição**: Testa se uma nova tarefa pode ser adicionada.
- **Cenário**:
  1. Usuário preenche o formulário de tarefa.
  2. Clica no botão "Adicionar".
- **Entradas**:
  - Título: "Estudar Electron".
- **Resultado Esperado**:
  - Tarefa aparece na lista de tarefas pendentes.
  - Persistência garantida no LocalStorage.

### Funcionalidade: Editar Tarefa
- **Descrição**: Testa a atualização das informações de uma tarefa.
- **Cenário**:
  1. Usuário clica no botão "Editar" de uma tarefa existente.
  2. Altera o título ou descrição.
  3. Confirma as alterações.
- **Entradas**:
  - Título atualizado: "Estudar React".
- **Resultado Esperado**:
  - Tarefa atualizada com o novo título.

### Funcionalidade: Excluir Tarefa
- **Descrição**: Testa se uma tarefa pode ser removida.
- **Cenário**:
  1. Usuário clica no botão "Excluir" de uma tarefa.
- **Entradas**: Seleção de uma tarefa para exclusão.
- **Resultado Esperado**:
  - Tarefa é removida da lista.
  - Dados persistentes são atualizados e não incluem a tarefa excluída.

### Funcionalidade: Marcar como Concluída
- **Descrição**: Testa a funcionalidade de concluir uma tarefa.
- **Cenário**:
  1. Usuário marca uma tarefa como concluída clicando no ícone.
- **Entradas**: Clicando no estado "Concluído" de uma tarefa pendente.
- **Resultado Esperado**:
  - A tarefa é movida para a seção de tarefas concluídas.

### Funcionalidade: Pausar Tarefas
- **Descrição**: Testa a funcionalidade de pausar uma tarefa.
- **Cenário**:
  1. Usuário marca uma tarefa como pausada clicando no ícone correspondente.
- **Entradas**: Clicando no estado "Pausar" de uma tarefa ativa.
- **Resultado Esperado**:
  - A tarefa é movida para a seção de tarefas pausadas.

### Funcionalidade: Persistência de Dados
- **Descrição**: Testa a persistência local das tarefas.
- **Cenário**:
  1. Usuário adiciona ou remove tarefas e fecha o aplicativo.
  2. Reabre o aplicativo.
- **Entradas**: Nenhuma (apenas reiniciar o app).
- **Resultado Esperado**:
  - Tarefas mantêm o estado salvo antes do fechamento.

---

## 3. Testes de Interface

### Funcionalidade: Responsividade
- **Descrição**: Testa a exibição em diferentes resoluções de tela.
- **Cenário**:
  1. Usuário abre o aplicativo em tamanhos de janela diferentes.
- **Entradas**: Ajustar dimensões da janela.
- **Resultado Esperado**:
  - A interface se adapta corretamente.

## 4. Ferramentas e Abordagem

### Ferramentas
- **Jest**: Testes unitários dos componentes React.
- **Spectron**: Testes de integração e funcionalidade no Electron.
- **React Testing Library**: Simulação de eventos na interface do usuário.

### Abordagem
1. **Testes Unitários**:
   - Testar funções e componentes individualmente.
   - Validar lógica de adição, edição e exclusão de tarefas.
2. **Testes de Integração**:
   - Validar interações entre módulos (e.g., React com Electron).
3. **Testes de Aceitação**:
   - Simular o uso real da aplicação e verificar o cumprimento dos requisitos.

---

## 5. Critérios de Aceitação

- Todas as funcionalidades principais (**CRUD**, persistência, filtros) funcionam corretamente.
- Interface do usuário é responsiva e intuitiva.
- Dados persistem após o fechamento e reabertura do aplicativo.
- Mensagens de feedback são claras e informativas.
