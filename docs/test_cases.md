# Casos de Teste do Polikt

Casos para testar só o que existe hoje na API e no app. 

## Rotas conferidas

| Recurso | Rotas | Precisa de token | App usa |
| :--- | :--- | :--- | :--- |
| Raiz | `GET /` | Não | Não |
| Usuários | `GET /users`, `GET /users/{id}` | Não | Não |
| Cadastro e login | `POST /users`, `POST /users/auth` | Não | Sim |
| Perfil | `GET /users/me`, `PATCH /users/me` | Sim | Sim |
| Conta | `DELETE /users/{id}` | Sim, só a própria | Não |
| Notícias | `GET /news`, `GET /news/{id}` | Não | Sim |
| Notícias | `POST /news`, `PATCH /news/{id}`, `DELETE /news/{id}` | Sim, só o autor | Não |
| Cursos | `GET /courses`, `GET /courses/{id}` | Não | Sim |
| Cursos | `POST /courses`, `PATCH /courses/{id}`, `DELETE /courses/{id}` | Sim, só o autor | Não |
| Módulos | `GET /courses/{courseId}/modules`, `GET /courses/{courseId}/modules/{id}` | Não | Sim |
| Módulos | `POST /courses/{courseId}/modules`, `PATCH`, `DELETE` | Sim, só o autor do curso | Não |
| Conteúdo | `GET /courses/{courseId}/modules/{moduleId}/content`, `GET .../{id}` | Não | Sim |
| Conteúdo | `POST`, `PATCH`, `DELETE` no mesmo caminho | Sim, só o autor do curso | Não |
| Guias | `GET /guides`, `GET /guides/{id}` | Não | Sim |
| Guias | `POST /guides`, `PATCH /guides/{id}`, `DELETE /guides/{id}` | Sim, só o autor | Não |
| Etapas | `GET /guides/{guideId}/steps`, `GET /guides/{guideId}/steps/{id}` | Não | Sim |
| Etapas | `POST`, `PATCH`, `DELETE` no mesmo caminho | Sim, só o autor do guia | Não |
| Órgãos | `GET /agencies`, `GET /agencies/{id}` | Não | Não |
| Órgãos | `POST /agencies`, `PATCH /agencies/{id}`, `DELETE /agencies/{id}` | Sim, qualquer usuário | Não |

## Campos aceitos

| Recurso | Obrigatórios | Opcionais | O que o `PATCH` altera |
| :--- | :--- | :--- | :--- |
| Usuário | `name`, `email`, `password` | `phone` | `name`, `email`, `phone`, `password` |
| Login | `email`, `password` |  |  |
| Notícia | `title`, `content`, `summary`, `body` | `description`, `coverImage` | `title`, `description`, `coverImage`, `content`, `summary`, `body` |
| Curso | `title`, `description` | `coverImage` | `title`, `description`, `coverImage` |
| Módulo | `title`, `position` | `description`, `coverImage` | `title`, `coverImage`, `description`, `position` |
| Conteúdo | `content`, `position` | `coverImage` | `content`, `coverImage`, `position` |
| Guia | `title`, `content`, `agency` | `description`, `coverImage` | `title`, `description`, `coverImage` |
| Etapa | `position`, `content` | `image` | `position`, `image`, `content` |
| Órgão | `name`, `contact` |  | `name`, `contact` |

Observações:

- O autor de notícia, curso e guia vem do token. Não envie `user` no corpo.
- `published` e `upvotes` são somente leitura. No código e no banco, o campo aparece como `isPublished`.
- O `PATCH` de notícia não altera `published` nem `upvotes`.
- O `PATCH` de guia não altera `content` nem `agency`.
- A API não valida os campos obrigatórios antes de salvar. Se faltar algum, o banco devolve erro e a resposta costuma ser `500`.

## Dados de teste

| Nome | Dados |
| :--- | :--- |
| Usuário A | `autor.a@polikt.test` / `Senha@123` / `11911111111` |
| Usuário B | `autor.b@polikt.test` / `Senha@456` / `11922222222` |
| Usuário C | Criar na hora, sem conteúdo, para o teste de exclusão. |

## Índice

| Caso de uso | Prefixo | Casos |
| :--- | :--- | :---: |
| UC01 Cadastro e login | `CT-AUT` | 11 |
| UC02 Feed | `CT-FEED` | 3 |
| UC03 Ler notícia | `CT-NEWS` | 4 |
| UC04 Cursos | `CT-CRS` | 5 |
| UC05 Módulo e conteúdo | `CT-MOD` | 5 |
| UC06 Guias | `CT-GUI` | 6 |
| UC07 Perfil | `CT-PRF` | 8 |
| UC08 Pesquisa |  | 0 |
| UC09 Gestão de conteúdo | `CT-CNT` | 6 |
| Segurança e erros | `CT-SEC` | 3 |
| **Total** |  | **51** |

---

## UC01: Cadastro e login

| ID | Teste | Requisição | Esperado | Pri. |
| :--- | :--- | :--- | :--- | :--- |
| **CT-AUT-01** | Cadastro válido | `POST /users` com `name`, `email`, `password` e `phone`. | `201`, usuário com `ROLE_USER` e sem senha na resposta. | Alta |
| **CT-AUT-02** | Campos vazios | `POST /users` com `{}`. | `400` com mensagem clara. | Alta |
| **CT-AUT-03** | E-mail repetido | `POST /users` com o e-mail do Usuário A e um telefone novo. | `409`. | Alta |
| **CT-AUT-04** | Telefone repetido | `POST /users` com o telefone do Usuário A e um e-mail novo. | `409`. | Alta |
| **CT-AUT-05** | Senha fraca | `POST /users` com senha `123`. | `400`. Hoje a API aceita. Ver D03. | Alta |
| **CT-AUT-06** | Login válido | `POST /users/auth` com e-mail e senha do Usuário A. | `200` com `token`. | Alta |
| **CT-AUT-07** | Login inválido | `POST /users/auth` com senha errada e com e-mail inexistente. | `401` nos dois casos. | Alta |
| **CT-AUT-08** | Perfil sem token | `GET /users/me` sem `Authorization`. | `401`. | Alta |
| **CT-AUT-09** | Token inválido | `GET /users/me` com um caractere alterado no token. | `401`. | Alta |
| **CT-AUT-10** | Sessão salva | Fazer login, fechar e abrir o app. | O app abre direto na home, sem pedir login de novo. | Alta |
| **CT-AUT-11** | Segundo cadastro sem telefone | No app, criar uma conta sem telefone. Sair. Criar outra conta sem telefone. | Os dois cadastros funcionam. Hoje o segundo dá `409`. Ver D06. | Alta |

## UC02: Feed

| ID | Teste | Requisição | Esperado | Pri. |
| :--- | :--- | :--- | :--- | :--- |
| **CT-FEED-01** | Listar e ordenar | `GET /news` e abrir a aba "Início". | Notícias da mais nova para a mais antiga, com capa, título, descrição, data, curtidas e comentários. | Alta |
| **CT-FEED-02** | Erro e tentar novamente | Desligar a API, abrir a home, ligar e tocar em "Tentar novamente". | Mostrar erro e carregar a lista depois. | Média |
| **CT-FEED-03** | Notícia não publicada | `POST /news` com token de A, sem enviar `published`. Depois `GET /news`. | A notícia nasce com `published: false` e não deve aparecer no feed. Hoje aparece. Ver D01. | Alta |

## UC03: Ler notícia

| ID | Teste | Requisição | Esperado | Pri. |
| :--- | :--- | :--- | :--- | :--- |
| **CT-NEWS-01** | Abrir notícia | `GET /news/{id}` e abrir no app. | Título, capa, descrição, autor, data, resumo, introdução e corpo. | Alta |
| **CT-NEWS-02** | Notícia inexistente | `GET /news/999999` e abrir a rota. | `404` na API e mensagem no app. | Alta |
| **CT-NEWS-03** | Abrir e fechar resumo | Tocar em "Ver resumo" e depois em "Ocultar resumo". | O painel abre e fecha. | Alta |
| **CT-NEWS-04** | Corpo em Markdown | Abrir notícia com Markdown e `---` no corpo. | Texto formatado e dividido em blocos. | Média |

## UC04: Cursos

| ID | Teste | Requisição | Esperado | Pri. |
| :--- | :--- | :--- | :--- | :--- |
| **CT-CRS-01** | Listar cursos | `GET /courses` e abrir a aba "Cursos". | Cursos com capa, título, descrição e total de módulos. | Alta |
| **CT-CRS-02** | Curso inexistente | `GET /courses/999999` e abrir a rota. | `404` na API e mensagem no app. | Alta |
| **CT-CRS-03** | Ordem dos módulos | Criar módulos com `position` 2 e 1. `GET /courses/{id}/modules`. | A API devolve 1 e depois 2. | Alta |
| **CT-CRS-04** | Curso sem módulos | Abrir um curso sem módulos. | Mensagem "Este curso ainda não possui módulos cadastrados." | Média |
| **CT-CRS-05** | Curso inexistente na lista de módulos | `GET /courses/999999/modules`. | `404`. Hoje devolve `200` com lista vazia. Ver D13. | Média |

## UC05: Módulo e conteúdo

| ID | Teste | Requisição | Esperado | Pri. |
| :--- | :--- | :--- | :--- | :--- |
| **CT-MOD-01** | Abrir módulo | `GET /courses/{courseId}/modules/{moduleId}` e `GET .../content`, depois abrir no app. | Módulo com título, capa, descrição e primeiro conteúdo. | Alta |
| **CT-MOD-02** | Módulo de outro curso | Criar módulo no curso X e pedir em `/courses/{cursoY}/modules/{moduloX}`. | `404`. | Alta |
| **CT-MOD-03** | Ordem dos conteúdos | Criar conteúdos com `position` 2 e 1. `GET .../content`. | A API devolve 1 e depois 2. | Alta |
| **CT-MOD-04** | Navegar entre conteúdos | Abrir módulo com dois conteúdos e usar "Anterior" e "Próximo". | O índice e a barra de progresso mudam. | Alta |
| **CT-MOD-05** | Concluir módulo | Chegar ao último conteúdo e tocar em "Concluir". | Volta para a tela anterior. Hoje não salva conclusão. Ver D15. | Média |

## UC06: Guias

| ID | Teste | Requisição | Esperado | Pri. |
| :--- | :--- | :--- | :--- | :--- |
| **CT-GUI-01** | Listar guias | `GET /guides` e abrir a aba "Guias". | Guias com capa, título e descrição. | Alta |
| **CT-GUI-02** | Guia inexistente | `GET /guides/999999` e abrir a rota. | `404` na API e mensagem no app. | Alta |
| **CT-GUI-03** | Órgão e contato | `GET /guides/{id}`. | Nome e contato do órgão. O campo `content` também volta na API. | Alta |
| **CT-GUI-04** | Ordem das etapas | Criar etapas com `position` 2 e 1. `GET /guides/{id}/steps`. | A API devolve 1 e depois 2. | Alta |
| **CT-GUI-05** | Guia sem etapas | Abrir um guia sem etapas. | Mensagem "Este guia ainda não possui etapas cadastradas." | Média |
| **CT-GUI-06** | Guia inexistente na lista de etapas | `GET /guides/999999/steps`. | `404`. Hoje devolve `200` com lista vazia. Ver D13. | Média |

## UC07: Perfil

| ID | Teste | Requisição | Esperado | Pri. |
| :--- | :--- | :--- | :--- | :--- |
| **CT-PRF-01** | Ver perfil | `GET /users/me` com token de A. | Dados de A, sem senha. | Alta |
| **CT-PRF-02** | Perfil sem token | `GET /users/me` sem token. | `401`. | Alta |
| **CT-PRF-03** | Atualizar nome e telefone | `PATCH /users/me` com `name` e `phone` novos. No app, repetir só com o telefone. | `200` e dados salvos. | Alta |
| **CT-PRF-04** | Dados repetidos | `PATCH /users/me` com o e-mail de B. Repetir com o telefone de B. | `409` nos dois casos. | Alta |
| **CT-PRF-05** | Outro usuário | `PATCH` e `DELETE` em `/users/{idDeB}` com token de A. | `403`. | Alta |
| **CT-PRF-06** | Trocar o e-mail | `PATCH /users/me` com um e-mail novo e depois `GET /users/me` com o mesmo token. | `200` e o token continua valendo. Hoje o perfil devolve `404` porque o token aponta para o e-mail antigo. Ver D10. Depois, entrar de novo com o e-mail novo. | Média |
| **CT-PRF-07** | Excluir a conta | Logar com o Usuário C e chamar `DELETE /users/{idDeC}`. | `204`. O login de C deixa de funcionar. | Média |
| **CT-PRF-08** | Sair no app | Abrir o perfil e tocar em "Sair". | O token é apagado e o app volta para o login. | Alta |

## UC08: Pesquisa

A tela existe, mas não busca e não filtra. A API não tem endpoint de busca. Por isso não há caso de teste.

## UC09: Gestão de conteúdo

| ID | Teste | Requisição | Esperado | Pri. |
| :--- | :--- | :--- | :--- | :--- |
| **CT-CNT-01** | Criar notícia | `POST /news` com token de A e `title`, `content`, `summary`, `body`. | `201`, autor igual a A e `published: false`. | Alta |
| **CT-CNT-02** | Criar curso, módulo e conteúdo | `POST /courses`, depois `POST /courses/{id}/modules`, depois `POST /courses/{id}/modules/{moduleId}/content`. | `201` em cada etapa e vínculos corretos. | Alta |
| **CT-CNT-03** | Criar guia e etapa | `POST /agencies` com `name` e `contact`. Depois `POST /guides` com `agency: {"id": ...}`. Depois `POST /guides/{id}/steps`. | `201` nas três chamadas. | Alta |
| **CT-CNT-04** | Editar e excluir o próprio conteúdo | `PATCH` e `DELETE` em notícia, conteúdo, etapa, módulo, curso e guia criados por A. Apagar primeiro os filhos, depois os pais. | `200` e `204`. O `GET` depois do `DELETE` devolve `404`. | Alta |
| **CT-CNT-05** | Alterar conteúdo de outro autor | `PATCH` e `DELETE` com token de B em notícia, curso, módulo, conteúdo, guia e etapa de A. Também `POST` de módulo, conteúdo e etapa nos pais de A. | `403`. | Alta |
| **CT-CNT-06** | Apagar pai com filhos | Criar de novo um curso com módulo, um guia com etapa e um órgão com guia. Chamar `DELETE` em cada pai. | Cascata ou `409`. Hoje costuma dar `500`. Ver D05. | Média |

## Segurança e erros

| ID | Teste | Requisição | Esperado | Pri. |
| :--- | :--- | :--- | :--- | :--- |
| **CT-SEC-01** | Senha não volta | `GET /users` e `GET /users/{id}` sem token, e `GET /users/me` com token de A. | Nenhuma resposta com `password`. | Alta |
| **CT-SEC-02** | Dados de usuários públicos | `GET /users` e `GET /users/{id}` sem token. | Não mostrar e-mail e telefone de todos. Hoje mostra. Ver D02. | Alta |
| **CT-SEC-03** | Erro em JSON | `POST /news` só com `title`. | `400` com JSON. Hoje costuma dar `500`. Ver D04. | Média |

---

## Problemas conhecidos

| ID | Problema | Gravidade | Onde |
| :--- | :--- | :--- | :--- |
| **D01** | O feed não filtra `published` e não existe como publicar. | Alta | `NewsController`, `News` |
| **D02** | `GET /users` e `GET /users/{id}` mostram e-mail e telefone de todos. | Alta | `SecurityConfig`, `User` |
| **D03** | A API aceita senha fraca. | Média | `UserController` |
| **D04** | Campo faltando ou erro de banco vira `500`. | Alta | Controllers e entidades |
| **D05** | Apagar curso, guia, órgão ou usuário com filhos quebra. | Média | Relações JPA |
| **D06** | O segundo cadastro sem telefone dá `409`. | Alta | `register.tsx`, `UserController` |
| **D07** | O perfil mostra "Administrador" para todos. | Média | `profile.tsx` |
| **D08** | O app não tem campo para editar o nome. | Média | `profile.tsx` |
| **D09** | O campo `content` do guia não aparece no app. | Média | `guides/[id].tsx` |
| **D10** | Trocar o e-mail deixa o token apontando para o e-mail antigo. O perfil devolve `404` e o app não pede login de novo. | Média | `JwtService`, `profile.tsx` |
| **D11** | CORS aberto e segredo JWT no repositório. | Média | `CorsConfig`, `application.properties` |
| **D12** | O SQL antigo não bate com o modelo atual. | Média | `sql-schemes` |
| **D13** | Curso ou guia inexistente devolve `200` com lista vazia em vez de `404`. | Média | `ModuleController`, `GuideStepController` |
| **D14** | Qualquer usuário logado cria, edita e apaga órgãos. | Média | `AgencyController` |
| **D15** | O progresso é fixo e não é salvo. | Média | Telas de cursos e módulos |
| **D16** | Busca, filtros, curtidas, comentários e compartilhar não funcionam. | Média | Várias telas |
| **D17** | O `PATCH` de guia não altera `content` nem `agency`. | Média | `GuideController` |

## O que não tem teste

| Item | Motivo |
| :--- | :--- |
| Publicar notícia | `published` é somente leitura. |
| Curso ativo ou publicado | O modelo não tem esse campo. |
| Feed personalizado | Sem temas, localização ou preferências. |
| Notícia sem capa | Fica sem imagem e sem placeholder. |
| Tempo de leitura | Fixo em "5 min". |
| Busca e filtros | A tela existe, mas não chama a API. |
| Curtidas, comentários e compartilhar | Não existem endpoints. |
| Progresso do curso | Não é salvo. |
| Matrícula, conclusão e quiz | Não existem. |
| Desempenho do catálogo | O app faz uma chamada por curso para contar módulos. |
| Notificações, temas e recuperação de senha | Não têm função. |
| Editar o nome no app | Não existe campo. Ver D08. |
| Mostrar o `content` do guia | O app não exibe. Ver D09. |
| Papel real no perfil | O app fixa "Administrador". Ver D07. |
| Botão de excluir conta no app | Só existe na API. |
| Upload de imagem | Os campos recebem URL. |
| Validação de URL, tamanho e posição | Não existe. |

## Registros

| Data | Quem testou | Caso | Resultado | Observação |
| :--- | :--- | :--- | :--- | :--- |
|  |  |  |  |  |
|  |  |  |  |  |

Resultados possíveis: `OK`, `FALHOU`, `BLOQUEADO` ou `N/A`.
