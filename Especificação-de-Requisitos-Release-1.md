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
| **desejo**      | visualizar a página inicial |
| **para**        | compreender o processo de participação |

**Critérios de Aceitação**:

1. Deve descrever as 4 fases de interação;
1. Deve possuir um _link_ destacado para o Ambiente de Gestão;
1. Deve seguir a identidade visual definida para a PVPA.

### E1F1H-2: Atualizar Página Inicial

|                 |                             |
|----------------:|:----------------------------|
| **Utiizando o** | Gerenciamento de Páginas Estáticas |
| **eu, como**    | Gestor CPA                  |
| **desejo**      | atualizar informações da página inicial |
| **para**        | adaptar o conteúdo textual para o contexto atual |

**Critérios de Aceitação**:

1. Deve fornecer um campo editável em síntaxe Markdown de "introdução sobre a PVPA";
1. O campo acima deve atualizar o primeiro segmento de informação da página inicial;
1. Deve fornecer um campo editável em síntaxe Markdown de "processo de participação na PVPA";
1. O campo acima deve atualizar o segundo segmento de informação da página inicial;
1. Deve fornecer um campo editável em síntaxe Markdown de "cabeçalho do painel de conversas";
1. O campo acima deve atualizar o cabeçalho do terceiro segmento de informação da página inicial;
1. Deve fornecer um campo editável em síntaxe Markdown de "rodapé da página inicial";
1. O campo acima deve atualizar o último segmento de informação da página inicial;
1. Deve fornecer um campo editável em síntaxe Markdown de "rodapé da PVPA";
1. O campo acima deve atualizar o rodapé de todas as páginas do sistema;
1. Deve ser possível visualizar os resultados das modificações da página inicial antes de salvar;
1. Deve ser possível restaurar a versão anterior da página inicial.

### E1F1H-3: Visualizar Página Sobre

|                 |                             |
|----------------:|:----------------------------|
| **Utiizando o** | Gerenciamento de Páginas Estáticas |
| **eu, como**    | Visitante                   |
| **desejo**      | visualizar a página "sobre" |
| **para**        | compreender mais sobre o projeto PVPA |

**Critérios de Aceitação**:

1. ??;
1. ??;
1. Deve seguir a identidade visual definida para a PVPA.

### E1F1H-4: Atualizar Página Sobre

|                 |                             |
|----------------:|:----------------------------|
| **Utiizando o** | Gerenciamento de Páginas Estáticas |
| **eu, como**    | Gestor CPA                  |
| **desejo**      | atualizar informações da página "sobre" |
| **para**        | adaptar o conteúdo textual para o contexto atual |

**Critérios de Aceitação**:

1. Deve fornecer um campo editável em síntaxe Markdown de "???";
1. O campo acima deve atualizar o ??????? da página "sobre";
1. ??;
1. Deve ser possível visualizar os resultados das modificações da página "sobre" antes de salvar;
1. Deve ser possível restaurar a versão anterior da página "sobre".

### E1F1H-5: Manter Perguntas Frequentes

|                 |                             |
|----------------:|:----------------------------|
| **Utiizando o** | Gerenciamento de Páginas Estáticas |
| **eu, como**    | Gestor CPA                  |
| **desejo**      | gerir as "perguntas frequentes" |
| **para**        | definir respostas de perguntas úteis sobre a PVPA |

**Critérios de Aceitação**:

1. Uma pergunta frequente deve possuir o campo "Pergunta";
1. O campo "Pergunta" não pode ser menor que 5 caracteres;
1. O campo "Pergunta" não pode ser maior que 100 caracteres;
1. O campo "Pergunta" deve ser obrigatório;
1. O campo "Pergunta" deve possuir a síntaxe Markdown;
1. Uma pergunta frequente deve possuir o campo "Resposta";
1. O campo "Resposta" não pode ser menor que 5 caracteres;
1. O campo "Resposta" deve ser obrigatório;
1. O campo "Resposta" deve possuir a síntaxe Markdown;
1. Uma pergunta frequente deve possuir o campo "Visível?";
1. O campo "Visível?" deve possuir as opções `Sim` e `Não`;
1. O campo "Visível?" deve possuir opção padrão `Sim`;
1. Deve ser possível criar pergunta frequente;
1. Deve ser possível remover uma determinada pergunta frequente;
1. Deve ser possível visualizar os valores de uma determinada pergunta frequente;
1. Deve ser possível atualizar os valores de uma determinada pergunta frequente;
1. Deve ser possível visualizar uma lista de todas as perguntas frequentes registradas;

### E1F1H-6: Visualizar Página Perguntas Frequentes

|                 |                             |
|----------------:|:----------------------------|
| **Utiizando o** | Gerenciamento de Páginas Estáticas |
| **eu, como**    | Visitante                   |
| **desejo**      | visualizar a página "perguntas frequentes" |
| **para**        | sanar dúvidas acerca da PVPA |

**Critérios de Aceitação**:

1. Deve possuir uma lista das perguntas frequentes definidas com o valor para o campo "Visível?" como `Sim`;
1. Deve possuir uma barra de pesquisa de perguntas;
1. A pesquisa de perguntas deve levar em consideração o conteúdo descrito no campo "Pergunta" das perguntas frequentes exibidas;
1. Deve seguir a identidade visual definida para a PVPA.

### E1F1H-7: Visualizar Página Termos de Uso

|                 |                             |
|----------------:|:----------------------------|
| **Utiizando o** | Gerenciamento de Páginas Estáticas |
| **eu, como**    | Visitante                   |
| **desejo**      | visualizar a página "termos de uso" |
| **para**        | avaliar quais as condições de uso da PVPA |

**Critérios de Aceitação**:

1. Deve descrever os Termos de Uso da PVPA;
1. Deve seguir a identidade visual definida para a PVPA.

### E1F1H-8: Atualizar Termos de Uso

|                 |                             |
|----------------:|:----------------------------|
| **Utiizando o** | Gerenciamento de Páginas Estáticas |
| **eu, como**    | Gestor CPA                  |
| **desejo**      | atualizar os termos de uso da PVPA |
| **para**        | adaptar o conteúdo textual para o contexto atual |

**Critérios de Aceitação**:

1. Deve fornecer um campo editável em síntaxe Markdown de "Termos de Uso";
1. O campo acima deve atualizar o segmento de informação da página "Termos de Uso";
1. Deve ser possível visualizar os resultados das modificações da página "Termos de Uso" antes de salvar;
1. Deve ser possível restaurar a versão anterior dos termos de uso.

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
