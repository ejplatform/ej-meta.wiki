# Especificação de Requisitos para a Primeira Entrega

O presente documento descreve o mapeamento de requisitos para a primeira entrega do projeto **Plataforma Virtual de Participação Adolescente (PVPA)** de acordo com as técnicas e especificações definidas no _Scaled Agile Framework_.

## Metas Estratégicas

Metas estratégicas são afirmações do contexto de negócio que devem ser satisfeitas nos produtos do projeto. Para o contexto da primeira entrega, as metas estratégicas são:

* **ME-1**: Suportar as deliberações do CPA e a gestão do conhecimento e seu diálogo com SNDCA e CONANDA;
* **ME-2**: Estimular e suportar a articulação do CPA com adolescentes engajados e interessados em pautas temáticas, aprofundando debates, constituindo comunidades permanentes e mais duradouras de diálogo;
* **ME-3**: Estimular o protagonismo da maior quantidade e da maior diversidade de crianças e adolescentes que é possível com a preocupação clara de incluir as crianças e adolescentes sem perfil de engajamento político, já que os espaços institucionais geralmente só conseguem estimular a participação de quem já está engajado e atua em movimentos e entidades.

## Épicas

Épicas são definições dos produtos identificados para desenvolvimento no projeto. Para o contexto da primeira entrega, as épicas são:

### E-1: Plataforma de Participação Social

|                          |                                   |
|-------------------------:|:----------------------------------|
| **Para**                 | SNDCA                             |
| **que realizam**         | projetos de participação política para crianças e adolescentes |
| **o produto**            | Plataforma de Participação Social |
| **é uma**                | rede social de pesquisas de opinião |
| **que**                  | estimula a comunicação entre diferentes perfis de opinião |
| **onde satisfaz as MEs** | 2, 3                              |

### E-2: Plataforma de Comunicação

|                          |                                   |
|-------------------------:|:----------------------------------|
| **Para**                 | SNDCA                             |
| **que realizam**         | projetos de participação política para crianças e adolescentes |
| **o produto**            | Plataforma de Comunicação         |
| **é uma**                | ferramenta de comunicação para grupos de trabalho |
| **que**                  | facilita o trabalho colaborativo virtual e a deliberação de grupos |
| **onde satisfaz as MEs** | 1, 2, 3                           |

## Funcionalidades

Funcionalidades são descrições de serviços contidos em uma épica que satisfazem determinadas necessidades de negócio. Para o contexto da primeira entrega, as funcionalidades são:

### E1F-1: Gerenciamento de Páginas Estáticas

|                                |                             |
|-------------------------------:|:----------------------------|
| **Funcionalidade da**          | Plataforma de Participação Social |
| **o**                          | Gerenciamento de Páginas Estáticas |
| **é um serviço que**           | permite visualizar e modificar as páginas estáticas da PVPA |
| **com principal benefício de** | apresentar as informações de relevância da PVPA |
| **que deve ser capaz de (1)**  | apresentar páginas em endereços pré-determinados |
| **(2)**                        | disponibilizar painel administrativo para modificação do conteúdo das páginas |
| **(3)**                        | com a identidade visual definida para a PVPA |

### E1F-2: Gerenciamento de Contas

|                                |                             |
|-------------------------------:|:----------------------------|
| **Funcionalidade da**          | Plataforma de Participação Social |
| **o**                          | Gerenciamento de Contas     |
| **é um serviço que**           | permite o cadastro e acesso de funcionalidades restritas da PVPA |
| **com principal benefício de** | restringir o uso de funcionalidades para diferentes perfis de usuário |
| **que deve ser capaz de (1)**  | disponibilizar gerenciamento de conta pessoal |
| **(2)**                        | disponibilizar gerenciamento de contas em um painel administrativo |
| **(3)**                        | com a identidade visual definida para a PVPA |

### E1F-3: Gerenciamento de Conversas

|                                |                             |
|-------------------------------:|:----------------------------|
| **Funcionalidade da**          | Plataforma de Participação Social |
| **o**                          | Gerenciamento de Conversas  |
| **é um serviço que**           | permite a criação, modificação e uso de painéis de conversas |
| **com principal benefício de** | disponibilizar um ambiente de conversação política para crianças e adolescentes  |
| **que deve ser capaz de (1)**  | permitir a criação de conversas tematizadas |
| **(2)**                        | permitir a criação de comentários de conversas |
| **(3)**                        | permitir a votação em comentários |
| **(4)**                        | com a identidade visual definida para a PVPA |

### E2F-1: Canais de Comunicação

|                                |                             |
|-------------------------------:|:----------------------------|
| **Funcionalidade da**          | Plataforma de Comunicação   |
| **o**                          | Canais de Comunicação       |
| **é um serviço que**           | permite a criação, modificação e uso de canais de comunicação |
| **com principal benefício de** | disponibilizar um ambiente para colaboração virtual |
| **que deve ser capaz de (1)**  | associar canais de conversação para grupos e papéis |
| **e (2)**                      | permitir o controle de arquivos do canal |
| **e (3)**                      | com a identidade visual definida para a PVPA |

<!-- ### EmF-n: `<nome do serviço>`

|                                |                             |
|-------------------------------:|:----------------------------|
| **Funcionalidade da**          | `<épica>`                   |
| **o**                          | `<nome do serviço>`         |
| **é um serviço que**           | `<descrição do serviço>`    |
| **com principal benefício de** | `<hipótese de benefício>`   |
| **que deve ser capaz de (1)**  | `<critério de aceitação 1>` |
| **e (2)**                      | `<critério de aceitação 2>` |
| **e (n)**                      | `<critério de aceitação n>` | -->

## Histórias de Usuário

Histórias de usuário são descrições atômicas de uma determinada funcionalidade esperada pelo usuário do sistema. Para o contexto da primeira entrega, as histórias de usuário são:

### E1F1H-1: Visualizar Página Inicial

|                 |                             |
|----------------:|:----------------------------|
| **Utiizando o** | Gerenciamento de Páginas Estáticas |
| **eu, como**    | Visitante                   |
| **desejo**      | Acessar a Página Inicial    |
| **para**        | compreender o processo de participação |

**Critérios de Aceitação**:

1. Deve descrever as 3 dimensões de participação;
1. Deve possuir um _link_ destacado para o Ambiente de Gestão;

<!-- ### E1F1H-2: `<título da história>`

|                 |                             |
|----------------:|:----------------------------|
| **Utiizando o** | `<nome do serviço>`         |
| **eu, como**    | `<papel>`                   |
| **desejo**      | `<nome do serviço>`         |
| **para que**    | `<descrição do serviço>`    |

**Critérios de Aceitação**:

1. `<critério 1>`
1. `<critério 2>`
1. `<critério n>`

### EmFoH-n: `<título da história>`

|                 |                             |
|----------------:|:----------------------------|
| **Utiizando o** | `<nome do serviço>`         |
| **eu, como**    | `<papel>`                   |
| **desejo**      | `<nome do serviço>`         |
| **para que**    | `<descrição do serviço>`    |

**Critérios de Aceitação**:

1. `<critério 1>`
1. `<critério 2>`
1. `<critério n>` -->
