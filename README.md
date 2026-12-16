# 🏋️ Academia Milho Verde

> Sistema de gerenciamento para uma academia no distrito de Milho Verde (MG): diárias, mensalidades, agenda de aulas, lojinha, lanchonete, catraca e finanças, tudo em um só lugar.

---

## 📖 A história

Milho Verde é um pequeno distrito na Serra do Espinhaço que recebe muitos turistas ao longo do ano. A ideia deste projeto nasceu de um cenário simples: alguém que, ao se aposentar, quer abrir ali uma academia com **quatro salas** (spinning, musculação, fit dance e pilates), uma **lanchonete** e uma **lojinha** de artigos esportivos.

Como o público é formado em boa parte por visitantes de passagem, o foco está nas **diárias**, sem deixar de lado as **mensalidades** de quem mora na região. O cliente liga, o funcionário confere a agenda e faz uma reserva preliminar. Se o cliente confirmar a tempo, a cobrança é feita no cartão. Se desistir com antecedência, recebe metade do valor de volta.

A dona da academia também quer saber **quem entrou, quem saiu e quantas pessoas estão lá dentro** a qualquer momento, por meio de uma catraca, lançar as despesas do mês e fechar um balanço de receitas e despesas.

Este repositório é a implementação desse sistema em Java, desenvolvida como projeto da disciplina de **Programação Orientada a Objetos** do curso de Sistemas de Informação da **UFVJM**, dando sequência à modelagem feita no Trabalho Prático I.

---

## ✨ Funcionalidades

| Área | O que o sistema faz | Quem acessa |
|---|---|---|
| 👤 **Clientes** | Cadastrar, editar, remover (exclusão lógica), reativar, buscar por ID ou nome, listar e emitir a conta com os extratos | Funcionário logado |
| 📅 **Agenda** | Cadastrar aulas, ver a agenda da semana, verificar vagas, agendar, confirmar, cancelar, cancelar vencidos e buscar o próximo agendamento do cliente | Funcionário logado |
| 🛒 **Lojinha** | Cadastrar e remover produtos, consultar e repor estoque, registrar vendas | Funcionário logado |
| 🥪 **Lanchonete** | Cardápio, reposição de estoque e vendas | Funcionário logado |
| 📊 **Relatórios** | Vendas e pagamentos de agendamentos do dia e do mês; catraca do dia, do mês e do ano; dados dos clientes | Funcionário logado |
| 💰 **Financeiro** | Lançar, remover e listar despesas; balanço mensal | Administrador |
| 🧑‍💼 **Funcionários** | Cadastrar colaboradores e administradores, editar, remover e alterar senha | Administrador |
| 🚪 **Catraca** | Registra entrada ou saída pelo ID do cliente e mostra quantas pessoas estão na academia | Terminal sem login |
| 💾 **Persistência** | Salva e recupera todos os dados em arquivos JSON | Automático |

---

## 📏 Regras de negócio

**Salas e agenda**
- As quatro salas são fixas e ficam num vetor estático da classe `Sistema`:

  | Sala | Vagas | Diária | Mensalidade |
  |---|---|---|---|
  | Spinning | 20 | R$ 30 | R$ 150 |
  | Musculação | 40 | R$ 25 | R$ 120 |
  | Fit Dance | 25 | R$ 25 | R$ 130 |
  | Pilates | 15 | R$ 35 | R$ 180 |

- Cada sala tem uma agenda por semana: uma matriz de **18 horários** (aulas de uma hora, começando das 5h às 22h) por **6 dias** (segunda a sábado). Domingo, hora quebrada e horário já ocupado são recusados.

**Agendamento**
1. Nasce **preliminar**, sem pagamento, e só é aceito se houver vaga e se o prazo de confirmação ainda não tiver passado.
2. Deve ser **confirmado até 5 dias úteis** antes da primeira aula. Ao confirmar, o sistema gera o pagamento e o extrato do cliente.
3. A confirmação fora do prazo cancela o agendamento. Os preliminares vencidos são cancelados pela opção **Cancelar vencidos**.
4. O cancelamento devolve **50%** só se o agendamento estiver confirmado e faltarem **3 dias ou mais** para a primeira aula. A devolução entra no extrato com valor negativo.

**Clientes, funcionários e vendas**
- O login é por e-mail e senha. No primeiro acesso, quando ainda não há funcionários, o sistema cria um administrador inicial.
- Ninguém remove o próprio usuário nem o último administrador.
- Uma venda só sai se houver estoque. Com estoque insuficiente, o funcionário escolhe vender o que há ou retirar o item.

---

## 🧱 Arquitetura

O projeto segue o padrão **MVC (Model–View–Controller)**:

- **View** (`ConsoleView`): lê o que o usuário digita e mostra os resultados. Não tem regra de negócio.
- **Controller** (`AcademiaController`): monta os menus, chama o Model e salva os dados depois de cada operação.
- **Model**: dados e regras de negócio. Não sabe nada sobre telas: quando algo dá errado, lança uma exceção.

Dentro do Model, a classe `Sistema` funciona como **fachada**: cuida do login, das permissões, das 4 salas e da catraca, e coordena **cinco classes de gestão**:

| Classe | Assunto |
|---|---|
| `GestaoClientes` | Cadastro de clientes, conta e extratos |
| `GestaoFuncionarios` | Colaboradores e administradores |
| `GestaoAgendamentos` | Aulas, agenda semanal e agendamentos |
| `GestaoVendas` | Lojinha, lanchonete, estoque e vendas |
| `GestaoFinanceiro` | Despesas, relatórios e balanço mensal |

As gestões guardam os objetos por meio de um **DAO genérico** (`DAO<T extends Identificavel>`):

- `DAOMemoria<T>` guarda os objetos numa lista em memória.
- `ClienteDAOJson` guarda os clientes e grava o `clientes.json` a cada alteração.
- `RepositorioJson` grava e lê o restante dos dados no `academia.json`, usando um arquivo temporário para não corromper o original se algo falhar.

### Hierarquias de herança

```
Pessoa «abstrata»                (id, nome, e-mail, situação)
├── Cliente                      (endereço, telefone, CPF pseudonimizado, extratos)
└── Funcionario «abstrata»       (senha)
    ├── Colaborador              (não acessa o financeiro)
    └── Administrador            (acessa o financeiro)

Venda «abstrata»                 (cliente, data e hora)
├── VendaProdutos                (itens da lojinha e da lanchonete)
└── VendaAgendamento             (pagamento de diária ou mensalidade)
```

### Estrutura de pastas

```
src/main/java/com/mycompany/academia/milho/verde/
├── AcademiaMilhoVerde.java   → classe principal (tela inicial)
├── TestesSistema.java        → testes de cada questão do enunciado
├── controller/               → AcademiaController
├── view/                     → ConsoleView
├── dao/                      → DAO, DAOMemoria, ClienteDAOJson, DaoException
└── model/                    → domínio, gestões, Sistema e RepositorioJson
```

---

## 🧩 Conceitos de POO aplicados

| Conceito | Onde aparece |
|---|---|
| Herança e classe abstrata | `Pessoa`, `Funcionario` e `Venda` |
| Polimorfismo e sobrescrita | `calcularTotal()` e `descrever()` das vendas; `toString()` em todas as classes; `podeAcessarFinanceiro()` |
| Interface | `Identificavel` e `DAO<T>` |
| Genéricos | `DAO<T>`, `DAOMemoria<T>` e `IteradorLista<T>` |
| Comparator | `ComparadorCliente` (CPF ou nome) e `ComparadorAgendamento` (primeira aula) |
| Iterator | `IteradorLista<T>`, que implementa `Iterator<T>` |
| Composição e associação | `Catraca` e seus registros; `VendaProdutos` e seus itens; `VendaAgendamento` e o agendamento pago |
| Membros static | Vetor de salas, contadores de clientes e produtos, `Sistema.obterTotalInstancias()` |
| Exceções | Validações com `IllegalArgumentException`, persistência com `DaoException`, `try/finally` nos arquivos |
| Matriz | `AgendaSemanal`, com `Aula[18][6]` |

---

## 🛠️ Tecnologias

- **Java 21**
- **Maven** para build e dependências
- **[org.json](https://github.com/stleary/JSON-java)** (versão 20260522) para ler e gravar JSON
- **Apache NetBeans** como IDE
- **JavaDoc** para a documentação do código
- **LaTeX** com **tikz-uml** para a documentação de modelagem (casos de uso, cenários, diagramas de sequência e de classes)

---

## ▶️ Como executar

**Pré-requisitos:** JDK 21 e Maven (ou o NetBeans, que já traz o Maven).

```bash
git clone https://github.com/AlineferreiraP/academia-milho-verde.git
cd academia-milho-verde
mvn clean package
mvn exec:java
```

No NetBeans: abra a pasta do projeto, use **Clean and Build** (Shift+F11) e depois **Run** (F6).

A classe principal, `AcademiaMilhoVerde`, aceita um argumento opcional:

| Argumento | O que abre |
|---|---|
| nenhum | Tela inicial: abrir o sistema, testes do sistema ou fechar |
| `menu` | O sistema direto |
| `testes` | Os testes direto |

Pelo terminal: `mvn exec:java -Dexec.args="menu"`.

### Arquivos de dados

| Arquivo | O que guarda |
|---|---|
| `clientes.json` | Clientes e seus extratos |
| `academia.json` | Funcionários, aulas, agendamentos, pagamentos, produtos, vendas, despesas, relatórios e catraca |
| `teste-clientes.json` e `teste-academia.json` | Dados gerados pelos testes, separados dos dados reais |

Os arquivos são criados na pasta do projeto na primeira execução. O `academia.json` não é versionado, pois contém apenas dados de uso.

---

## 🧪 Testes

A classe `TestesSistema` tem um bloco `// Questao N` para cada questão do enunciado. Os testes cobrem, entre outros:

- ordenação com `Collections.sort` e os dois critérios do `ComparadorCliente`;
- comparação entre a busca do sistema (`encontrar`) e o `Collections.binarySearch`;
- um cenário com **10 clientes**, cada um seguindo um caminho diferente: diária, mensalidade, devolução de 50%, prazo vencido, estoque insuficiente, CPF repetido e cancelamento da matrícula.

---

## 📚 Gerar a documentação

No NetBeans: botão direito no projeto → **Generate Javadoc**. Pelo terminal:

```bash
mvn javadoc:javadoc
```

O resultado fica em `target/reports/apidocs/index.html`.

---

## 🔒 Cuidados com os dados

- O **CPF** é pseudonimizado antes de ser armazenado; o número original nunca é salvo.
- A **senha** não tem getter público e nunca aparece em impressões nem em mensagens de erro; o login só confere se a senha informada está certa. No arquivo ela é gravada como texto, porque criptografia está fora do escopo da disciplina.
- O **cartão de crédito** tem o débito simulado e aparece sempre mascarado (só os 4 últimos dígitos).
- Remover um **cliente** desativa o cadastro em vez de apagá-lo, para não perder o histórico de extratos. Remover um **funcionário** apaga o cadastro.

---

## 👩‍💻 Autoria

Desenvolvido por **Aline Ferreira Pena** e **Diego de Souza Lima**, sob orientação do professor **Eduardo Pelli**.

Bacharelado em Sistemas de Informação, Universidade Federal dos Vales do Jequitinhonha e Mucuri (UFVJM), Diamantina, 2026.
