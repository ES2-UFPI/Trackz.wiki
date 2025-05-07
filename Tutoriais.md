# Tutorial das Tecnologias Utilizadas no Projeto *TrackZ*

## **Tecnologias Selecionadas**

- **Frontend:** React.js (Web)
- **Backend:** Node.js com Express
- **Banco de Dados:** PostgreSQL
- **API de músicas:** Spotify Web API
- **ORM:** Prisma
- **Gerenciador de Pacotes:** npm
- **Biblioteca de Requisições:** Axios

## 1. **Preparação do Ambiente de Trabalho**

### 1.1 **Instalações Iniciais**

#### Node.js e npm

![Instalação do Node.js e npm](Trackz.wiki\imagens\image7.png)

#### PostgreSQL

![Instalação do PostgreSQL](Trackz.wiki\imagens\image6.png)

#### Instalar Prisma ORM

![Instalação do Prisma ORM](Trackz.wiki\imagens\image12.png)

#### Instalar React (frontend)

![Instalação do React](Trackz.wiki\imagens\image2.png)

#### Instalar Express (backend)

![Instalação do Express](Trackz.wiki\imagens\image1.png)

## 2. **Exemplos**

### 2.1 **Hello World -- Backend Express**

![Exemplo de Hello World com Express](Trackz.wiki\imagens\image9.png)

**Cmd:** `node index.js`

Acesse: [http://localhost:3000](http://localhost:3000)

### 2.2 **Exemplo de Persistência com Prisma e PostgreSQL**

- Configurar .env:

```
DATABASE_URL="postgresql://usuario:senha@localhost:5432/trackz"
```

- Definir o modelo no schema.prisma:

![Definição do modelo no schema.prisma](Trackz.wiki\imagens\image10.png)

- Rodar a migração:

```
npx prisma migrate dev --name init
```

- Código para salvar usuário:

![Código para salvar usuário](Trackz.wiki\imagens\image3.png)

### 2.3 **Exemplo de Comunicação Frontend → Backend**

#### Backend

![Exemplo de código do Backend](Trackz.wiki\imagens\image11.png)

#### Frontend (React)

![Exemplo de código do Frontend em React](Trackz.wiki\imagens\image4.png)

### 2.4 **Exemplo com API do Spotify**

- Criar app no Spotify Developer:

[https://developer.spotify.com/dashboard](https://developer.spotify.com/dashboard)

- Obter token de acesso:

![Obtendo token de acesso](Trackz.wiki\imagens\image5.png)

- Fazer busca de músicas:

![Exemplo de busca de músicas](Trackz.wiki\imagens\image8.png)
