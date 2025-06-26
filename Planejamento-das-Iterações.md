# Histórico de revisões deste documento

| data| versão | descição| Ator|
|------------|-------|--------------|-------|
| 13/05/2025| 0.1| Sprint 1: Planejamento | [Gabriel Leonardo](https://github.com/gabLCS)

# Planejamento do Sprint - Iteração I
## Informações do Sprint

|descrição|Valor|
|-------|------|
|Data de Inicio|13/05/2025|
|Data de Término|24/05/2025|
|total de pontos|43|
|duração|14 dias|
|líder|Gabriel Leonardo|

## papéis

|papel | nome |
|------|------|
|Desenvolvedor e Revisor| Gabriel Leonardo|
|Desenvolvedor e Revisor| Antonio Anderson|
|Desenvolvedor e Revisor| Marcos Vinicius|



## História Planejada do Sprint

| **Backlog Item**                        | **Atividade**                                                | **Issues** | **Pontos** | **Responsável**                           | **Finalizada** |
|----------------------------------------|---------------------------------------------------------------|------------|------------|--------------------------------------------|----------------|
| 1 - Ambiente de Desenvolvimento         | Criar estrutura base de diretórios e pastas (frontend/backend) |   #3       | 3          | Gabriel Leonardo                             |sim              |
| 2 - CI/CD                               | Criar workflow de CI para build/test do backend               |     #4    | 4          | Gabriel Leonardo                               |sim             |
| 2 - CI/CD                               | Criar workflow de CI para build do frontend                   |     #5     | 3          | Gabriel Leonardo                               |sim             |
| 3 - Documentação Inicial                | Criar README com instruções para rodar o projeto              |      #6    | 2          | Gabriel Leonardo                               |sim              |
| 4 - Testes de Autenticação              | Criar testes automatizados para login e registro              |     #7     | 5          | Gabriel Leonardo  (Infra/Testes)                       |sim             |
| 5 - Backend Base                        | Criar estrutura básica com Express + Prisma ORM               |          | 5          | Marcos Vinicios                            |não              |
| 6 - Banco de Dados                      | Configurar PostgreSQL + modelo User                           |          | 4          | Marcos Vinicios                            |não              |
| 7 - Autenticação                        | Implementar autenticação JWT                                  |          | 5          | Marcos Vinicios                            |não             |
| 8 - Frontend - Login                    | Implementar tela de login                                     |    #2     | 4          | Antonio Anderson                           |sim              |
| 9 - Frontend - Cadastro                 | Implementar tela de cadastro                                  |     #9   | 4          | Antonio Anderson                           |sim              |
| 10 - Integração Login                   | Conectar login/cadastro com backend                           |         | 4          | Antonio Anderson + Marcos Vinicios        | não              |

**Total de Pontos:** 43

Avaliação da Equipe – Sprint 1

| Integrante           | Atividades desenvolvidas                                                                                                        | Pontuação |
|----------------------|----------------------------------------------------------------------------------------------------------------------------------|-----------|
| Marcos Vinicius (Backend)      | Não entregou as tarefas atribuídas (rotas de login/cadastro, estrutura do backend, integração com Prisma e JWT).                | 0.6       |
| Antonio Anderson (Frontend)     | Concluiu com êxito as telas de login e cadastro, integração com API simulada e responsividade.                                  | 1.2       |
| Gabriel Leonardo (Infra/Testes) | Concluiu a configuração do repositório, CI/CD, testes automatizados (mockados), documentação no README e organização do projeto.| 1.2       |

Total de pontos distribuídos: 3.0 (1 ponto por integrante)

# Planejamento do Sprint - Iteração II

* **Histórico de Revisão:**
    | data | versão | descição | Ator |
    | :--- | :--- | :--- | :--- |
    | 12/06/2025 | 1.0 | Sprint 2: Planejamento | Antonio Anderson |

## 1. Informações do Sprint

| descrição | Valor |
| :--- | :--- |
| **Data de Início** | **12/06/2025** |
| **Data de Término** | **26/06/2025** |
| Duração | 14 dias |
| **Líder do Sprint** | **Antonio Anderson** |

## 2. Papéis

| papel | nome |
| :--- | :--- |
| Desenvolvedor (Backend) | Gabriel Leonardo |
| Desenvolvedor (Frontend) | Antonio Anderson |
| Infraestrutura e Testes | Marcos Vinicius |

## 3. Objetivo do Sprint

O principal objetivo desta iteração é **finalizar e integrar o sistema de autenticação real** (backend + frontend) e **implementar a funcionalidade central de busca e visualização de músicas**, entregando o primeiro ciclo de valor completo para o usuário final.

## 4. Histórias Planejadas para o Sprint

A seguir estão os itens do backlog selecionados e sua quebra em atividades para este sprint.
*Observação: Os pontos são estimativas iniciais para facilitar a discussão do Planning Poker. A equipe deve definir os valores finais em conjunto.*

| **Backlog Item** | **Atividade** | **Issues (Novo)** | **Pontos (Est.)** | **Responsável** |
| :--- | :--- | :--- | :--- | :--- |
| **Finalização Backend Auth (Sprint I)** | **Atividade 1:** Configurar backend com Prisma ORM e conectar ao PostgreSQL. Criar o modelo de `User`. | #31 | 8 | Antonio Anderson  |
| **Finalização Backend Auth (Sprint I)** | **Atividade 2:** Implementar rotas reais de `POST /auth/register` (cadastro) e `POST /auth/login` (login com JWT) conectadas ao banco de dados. | #33 | 5 | Antonio Anderson |
| **Integração Login/Cadastro (Sprint I)** | **Atividade 3:** Conectar as telas de Login e Cadastro do frontend com os novos endpoints reais do backend. | #35 | 5 | Antonio Anderson |
| **Testes de Autenticação Real** | **Atividade 4:** Criar testes e2e para o fluxo completo de cadastro e login (UI -> API -> BD). | #14 | 5 | Gabriel Leonardo |
| **Integração com API do Spotify** | **Atividade 5:** **Backend:** Criar serviço e endpoints (ex: `/api/spotify/search`, `/api/spotify/album/:id`) para se comunicar com a API do Spotify. | #15 | 8 | Marcos Vinicius |
| **Explorar Músicas e Detalhes** | **Atividade 6:** **Frontend:** Implementar a página `/explorar` com a UI de busca e a exibição da lista de resultados. | #28 | 8 | Antonio Anderson |
| **Explorar Músicas e Detalhes** | **Atividade 7:** **Frontend:** Implementar a página de detalhes da música/álbum (rota dinâmica) que exibe as informações vindas do backend. | #30 | 5 | Antonio Anderson |
| **Testes da Nova Feature** | **Atividade 8:** Criar testes unitários (backend) e de componente (frontend) para a funcionalidade de busca e visualização. | #18 | 5 | Gabriel Leonardo |
| **(Stretch Goal) Criar Publicação** | **Atividade 9:** **Backend:** Criar a rota `POST /posts` e o modelo `Post` no banco de dados. | #19 | 5 | Marcos Vinicius |
| **(Stretch Goal) Criar Publicação** | **Atividade 10:** **Frontend:** Criar a UI para fazer uma nova publicação na página de detalhes de uma música. | #20 | 5 | Antonio Anderson |
| **Total de Pontos Estimados** | | | **59** | |

Avaliação da Equipe – Sprint 2

| Integrante           | Atividades desenvolvidas                                                                                                        | Pontuação |
|----------------------|----------------------------------------------------------------------------------------------------------------------------------|-----------|
| Marcos Vinicius (Infra/Testes)      | Não entregou as tarefas atribuídas (testes e implementação CI/CD).                | 0.4      |
| Antonio Anderson (Frontend)     | Concluiu com êxito as telas de explorar, configurações, album/musica, perfil do usuário.                                  | 1.3      |
| Gabriel Leonardo (Backend) | Concluiu a configuração da api no backend implementando endpoints para explorar, album, top tracks.| 1.3       |

Total de pontos distribuídos: 3.0 (1 ponto por integrante)

