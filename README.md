# Técnicas de Programação II — SIGA

Este repositório reúne atividades desenvolvidas na disciplina **Técnicas de Programação II (TP2)**, do curso de **DSM 3° SEM.** Durante o semestre, trabalhei com orientação a objetos, princípios SOLID, UML, padrões de projeto, persistência e banco de dados não relacional.

As atividades que fiz estão descritas com seus problemas e soluções, com links para os repositórios correspondentes. As que não entreguei aparecem em uma seção separada, com um breve resumo do que foi proposto.

## Atividades realizadas

### Aula 1 — Orientação a objetos: encapsulamento e herança

O projeto inicial do SIGA permitia alterar diretamente os dados de `Aluno`, inclusive atribuir médias fora do intervalo permitido. Também repetia em `Professor` informações que poderiam ser compartilhadas. A atividade revisou o encapsulamento e a validação do estado, a especialização de `Aluno` e `Professor` a partir de `Pessoa`, além das relações entre as classes do domínio.

[Consultar o repositório new-siga-inicial](https://github.com/Thaizera/new-siga-inicial)

### Aula 3 — Refatoração com princípios SOLID

No código inicial, `RelatorioAluno` formatava, salvava e enviava o relatório, enquanto `Matricula` concentrava condicionais de desconto e dependia diretamente de `GravadorMySQL`. A solução divide essas tarefas entre componentes específicos, representa cada desconto por uma implementação de `Desconto` e faz a matrícula receber uma abstração de persistência. O README também registra os problemas de projeto encontrados na versão original.

[Consultar o repositório siga-solid](https://github.com/Thaizera/siga-solid)

### Aula 5 — Simple Factory e Factory Method

`GerenciadorLogin` começava criando painéis por meio de condicionais e instanciando diretamente cada perfil. A solução delega a criação a `CriadorPainel` e a subclasses específicas, que produzem os painéis correspondentes. A inclusão do perfil Secretaria demonstra como estender o conjunto de opções sem alterar o gerenciador.

[Consultar o repositório siga-factory](https://github.com/Thaizera/siga-factory)

### Aula 6 — Abstract Factory, Builder e Singleton

A implementação organiza a criação de conexões e comandos para evitar misturar produtos de bancos diferentes. `ConsultaBuilder` permite compor consultas por etapas nomeadas, e `AcessoDados` oferece o ponto de acesso controlado previsto no exercício. A documentação inclui o diagrama da solução.

[Consultar o repositório SIGA-atividade-Criacionais](https://github.com/Thaizera/SIGA-atividade-Criacionais)

### Aula 7 — Banco de dados não relacional

A atividade prática trabalhou recursos do MongoDB: coleção limitada para manter as ações mais recentes, consultas de agregação para resumir vendas e relacionamento entre documentos por incorporação ou referência. Para comentários que podem crescer e ser atualizados separadamente, a solução escolhe armazená-los em uma coleção própria, relacionados ao disco por identificador.

### Aula 8 — CRUD e validações

O projeto implementa cadastro, consulta, listagem, atualização e exclusão usando `AlunoDAO` e armazenamento em memória. `ServicoAluno` aplica as validações, a apresentação trata as exceções e a listagem protege a coleção interna com cópias. Também foram documentadas decisões da implementação e respostas às questões de reflexão.

[Consultar o repositório tp2-aula8-crud-alunos](https://github.com/Thaizera/tp2-aula8-crud-alunos) · [Versão SIGA](https://github.com/Thaizera/siga-crud)

### Aula 9 — Data Warehouse e análise de dados

A atividade abordou conceitos de OLTP e OLAP, etapas do ETL, esquema estrela e operações de análise, além de uma proposta de Data Warehouse para integrar dados de diferentes áreas de uma rede varejista. Também foram discutidos o uso do aggregation pipeline do MongoDB e conceitos de Cassandra e Spark.

### Aula 10 — Adapter e Facade

O sistema convertia dados do serviço legado em mais de um lugar e deixava a tela coordenar várias etapas da matrícula. `AdaptadorSecretariaLegado` unifica a conversão sob o contrato `FonteDeAlunos`; `FachadaMatricula` agrupa validação, busca, desconto, gravação, reserva de vaga e notificação em uma operação. Os testes verificam os cenários esperados e a consistência entre importação e relatório.

[Consultar o repositório siga-estruturais](https://github.com/Thaizera/siga-estruturais)

### Aula 11 — Decorator e Composite

Para evitar uma subclasse de relatório para cada combinação de opções, os decoradores acrescentam cabeçalho, numeração e marca-d’água em composições diferentes. No currículo, `Disciplina` e `Modulo` implementam um contrato comum: disciplinas são folhas e módulos agrupam outros itens, permitindo percorrer e apresentar a estrutura hierárquica de forma uniforme.

[Consultar o repositório siga-estruturais-ii](https://github.com/Thaizera/siga-estruturais-ii)

### Aula 12 — Strategy e Observer

As regras de desconto estavam duplicadas entre matrícula e boleto, e uma falha ao avisar a coordenação interrompia as outras notificações. Políticas intercambiáveis de desconto passam a ser usadas pelo cálculo da matrícula e pelo boleto. Um publicador notifica observadores independentes e registra falhas de forma isolada, permitindo que as demais reações continuem.

[Consultar o repositório siga-comportamentais](https://github.com/Thaizera/siga-comportamentais)

### Aula 13 — Template Method e State

`DocumentoAcademico` fixa a sequência comum de validação, montagem e registro, deixando cada tipo de documento fornecer seu conteúdo específico. No ciclo da matrícula, objetos de estado passam a controlar as operações e transições, incluindo a conclusão, em vez de concentrar as condições em métodos da própria matrícula.

[Consultar o repositório siga-comportamentais-2](https://github.com/Thaizera/siga-comportamentais-2)

## Atividades não entregues

### Aula 4 — Modelagem UML

A proposta era desenhar o diagrama de classes do SIGA, indicando atributos, visibilidade e relações como herança e composição, com suas multiplicidades. Também pedia um diagrama de sequência para mostrar a troca de mensagens durante o cálculo da mensalidade.

### Aula 7 — Persistência com DAO no SIGA

O exercício pedia separar o SQL das regras de matrícula, criar a interface `AlunoDAO` com operações de cadastro e manutenção dos alunos, implementar uma versão em memória e injetar o DAO no serviço. A demonstração deveria mostrar que a regra de negócio poderia ser testada ou usar outra persistência sem alterações.

O repositório [aula-7](https://github.com/Thaizera/aula-7) contém o enunciado e o código inicial dessa proposta, não uma solução concluída. A atividade de banco não relacional da Aula 7 está descrita entre as realizadas acima.

## Aprendizados

Ao longo da disciplina, percebi que organizar um sistema começa por entender o problema e decidir quais responsabilidades pertencem a cada parte. No SIGA, isso apareceu desde o modelo de domínio: encapsular os dados de `Aluno` permite controlar alterações e evitar valores inválidos; usar herança para características realmente compartilhadas e composição para objetos que colaboram ajuda a representar melhor as relações entre as entidades. Os diagramas UML complementam essa análise ao tornar visíveis as classes, suas relações e a sequência das interações.

Também aprendi a observar como uma mudança simples se propaga pelo código. Quando uma classe formata, armazena e envia um relatório, ou quando uma tela coordena todas as etapas de matrícula, responsabilidades diferentes ficam concentradas e alterações se tornam mais arriscadas. Separar essas tarefas em componentes menores, como nos exercícios de SOLID e na Facade, deixa mais claro onde cada regra deve ser mantida. Depender de contratos, como `AlunoDAO` e `FonteDeAlunos`, permite trocar a origem dos dados ou testar regras sem exigir a mesma infraestrutura usada em produção.

Os padrões de projeto fizeram mais sentido quando relacionados a problemas concretos. Factory Method ajuda a acrescentar novos tipos de painel sem carregar a lógica de criação no gerenciador; Abstract Factory mantém compatíveis os objetos de uma família de banco; Builder torna explícita a montagem de consultas com opções; e Singleton controla um ponto único de acesso quando essa restrição é necessária. Nos padrões estruturais, Decorator combina recursos de relatório sem criar uma classe para cada combinação, enquanto Composite permite tratar disciplinas e módulos com uma interface comum. Nos comportamentais, Strategy concentra regras intercambiáveis de desconto, Observer distribui notificações entre interessados, Template Method padroniza etapas de emissão e State representa as transições possíveis de uma matrícula.

As atividades de persistência e de banco de dados também reforçaram que a estrutura dos dados deve acompanhar o uso esperado. No CRUD, validações, operações de armazenamento e mensagens da aplicação ficam em camadas distintas; cópias defensivas e tratamento de registros ausentes ajudam a preservar os dados e comunicar falhas. Nos exercícios de MongoDB e Data Warehouse, pratiquei agregações, referências entre documentos e formas de organizar informações para consultas e análises.

Com essas práticas, passei a avaliar uma solução não apenas pelo fato de executar, mas também pela clareza das responsabilidades, pela facilidade de testar e pelo impacto de uma futura alteração. Os padrões são úteis quando respondem a uma necessidade do sistema; aplicá-los sem um problema concreto pode acrescentar complexidade sem melhorar o projeto.
