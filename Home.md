# Arquitetura: Detalhamento dos Módulos - TrackZ
## Visão Geral
O sistema TrackZ é uma plataforma de interação social focada em músicas. Sua arquitetura é baseada no padrão MVC (Model-View-Controller), permitindo uma separação clara entre a camada de visualização, lógica de negócio e acesso a dados. A comunicação entre as camadas do sistema e entre módulos é realizada através de APIs REST, utilizando o formato JSON para a troca de informações.

A aplicação é organizada em diferentes módulos, entre eles: Autenticação, Perfil e Conexões, Exploração de Músicas, Publicações e Comentários, Moderação, e Integração com API de Músicas. Cada módulo é responsável por uma parte específica da funcionalidade do sistema, garantindo modularidade e escalabilidade. A comunicação com serviços externos, como a API do Spotify, é feita de maneira desacoplada, utilizando padrões de projeto adequados para facilitar a manutenção e o desenvolvimento futuro.

## Detalhamento dos Módulos

O módulo de Autenticação é responsável pela criação de contas de usuários, autenticação de credenciais e gerenciamento de sessões de login. Utiliza-se o padrão de projeto Singleton para garantir que haja apenas uma instância responsável pelo controle de sessões no backend. A autenticação é baseada em tokens JWT, permitindo a validação segura e escalável das sessões de usuário.

O módulo de Perfil e Conexões permite a visualização e edição de perfis de usuários, bem como a criação de conexões sociais entre eles, através de funcionalidades de seguir e deixar de seguir. As informações de perfil incluem foto, biografia e preferências musicais. As ações de seguir e deixar de seguir são implementadas através de serviços que gerenciam listas de seguidores e seguidos para cada usuário.

No módulo de Exploração de Músicas, o sistema possibilita aos usuários realizar buscas por músicas ou álbuns. Essa funcionalidade é viabilizada pela integração com APIs externas, como a do Spotify. Para simplificar essa comunicação, foi aplicado o padrão de projeto Facade, encapsulando toda a complexidade das chamadas à API externa e oferecendo uma interface simples para o restante do sistema.

O módulo de Publicações e Comentários gerencia as interações dos usuários na plataforma. É possível criar publicações relacionadas a músicas, curtir publicações de outros usuários e comentar tanto em músicas quanto em posts. As interações sociais são essenciais para fortalecer o engajamento dos usuários na plataforma.

O módulo de Moderação é responsável por garantir a integridade da comunidade, permitindo que usuários denunciem conteúdos inadequados e perfis abusivos. As denúncias são analisadas por moderadores que podem aplicar medidas corretivas, como advertências ou banimentos. Este módulo é crucial para assegurar um ambiente seguro e amigável para os usuários.

Por fim, o módulo de Integração com API de Músicas gerencia todas as comunicações externas relacionadas à busca e recuperação de informações sobre músicas e álbuns. Ele também é responsável por autenticar o sistema TrackZ junto à API externa quando necessário e por manter a sincronização dos dados musicais.

A seguir, apresentamos o diagrama de classes que ilustra a estrutura das principais entidades do sistema TrackZ.
![Captura de tela 2025-04-28 190443](https://github.com/user-attachments/assets/8389703a-9a41-4074-8f4c-374d1acbb24a)

### Fluxo de Interação: Buscar e Comentar Músicas
O diagrama de sequência a seguir demonstra como ocorre o processo de busca de uma música na plataforma TrackZ e a realização de um comentário pelo usuário.

![Diagrama de Sequencia Buscar música e comentar](https://github.com/user-attachments/assets/f1a8cf42-94ea-45b6-8494-7fb9bc7eb1a0)


## Definição Tecnológica

O frontend do TrackZ será desenvolvido utilizando React.js para a versão web e React Native para a versão mobile, aproveitando a possibilidade de compartilhamento de componentes e lógica de negócio entre ambas as plataformas. O backend será construído utilizando Node.js e o framework Express, devido à sua leveza, escalabilidade e capacidade de lidar com requisições assíncronas de maneira eficiente.

O banco de dados utilizado será o PostgreSQL, um sistema robusto e confiável para gerenciar dados relacionais, enquanto a manipulação dos dados será facilitada pelo uso do Prisma ORM. A autenticação dos usuários será realizada através de JSON Web Tokens (JWT), garantindo sessões seguras. A comunicação com o serviço externo de músicas será feita através da Spotify Web API, escolhida pela sua popularidade e riqueza de dados disponíveis. Para o monitoramento de erros e performance, serão utilizadas ferramentas como Sentry ou LogRocket.

Foram aplicados dois padrões principais de projeto no sistema. O primeiro é o Singleton, utilizado no serviço de autenticação para garantir que a gestão de sessões de usuários seja feita de forma centralizada e consistente em toda a aplicação. O segundo é o padrão Facade, aplicado no serviço de integração com a API de músicas, visando encapsular a complexidade das chamadas externas e oferecer uma interface única e simples para os demais módulos do sistema. Esses padrões contribuem para a clareza, organização e manutenção facilitada do projeto.

### Diagrama de Implantação
O diagrama de implantação a seguir representa a estrutura física do sistema, detalhando a interação entre dispositivos, servidores e sistemas externos no TrackZ.

![Diagrama de Implantacao](https://github.com/user-attachments/assets/e383c0e2-0552-4555-a90c-cbca71461d9e)


