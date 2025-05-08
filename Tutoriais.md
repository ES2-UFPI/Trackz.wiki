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

![Instalação do Node.js e npm](https://github.com/user-attachments/assets/98215eb7-4016-4518-a6ff-cdd9a48dc9bd)
image7.png)

#### PostgreSQL

![Instalação do PostgreSQL](https://github.com/user-attachments/assets/9ba263b3-276f-420c-9688-d874ea1e12c1)
.png)

#### Instalar Prisma ORM

![Instalação do Prisma ORM](https://github.com/user-attachments/assets/d540f724-316a-44cc-b6a3-abad290c4394)


#### Instalar React (frontend)

![Instalação do React](https://github.com/user-attachments/assets/dfac9a6d-35f1-417b-92e9-7cec132a0e57)

#### Instalar Express (backend)

![Instalação do Express](https://github.com/user-attachments/assets/40444d26-54c4-4ad5-ab98-9bde742db03c)

## 2. **Exemplos**

### 2.1 **Hello World -- Backend Express**

![Exemplo de Hello World com Express](https://github.com/user-attachments/assets/5f263b63-4658-465c-a797-a5d625c53eff)

**Cmd:** `node index.js`

Acesse: [http://localhost:3000](http://localhost:3000)

### 2.2 **Exemplo de Persistência com Prisma e PostgreSQL**

- Configurar .env:

```
DATABASE_URL="postgresql://usuario:senha@localhost:5432/trackz"
```

- Definir o modelo no schema.prisma:

![Definição do modelo no schema.prisma](https://github.com/user-attachments/assets/12e28ace-ec71-41fb-bd90-5063aa761243)

- Rodar a migração:

```
npx prisma migrate dev --name init
```

- Código para salvar usuário:

![Código para salvar usuário](https://github.com/user-attachments/assets/75f758f7-998d-41be-8e75-012c5c17db74)

### 2.3 **Exemplo de Comunicação Frontend → Backend**

#### Backend

![Exemplo de código do Backend]((https://github.com/user-attachments/assets/b5d544b0-3fc7-4215-915f-a9be324bc9a3)

#### Frontend (React)

![Exemplo de código do Frontend em React](https://github.com/user-attachments/assets/178adc06-5347-4b88-8b81-a58ea19cc39f)

### 2.4 **Exemplo com API do Spotify**

- Criar app no Spotify Developer:

[https://developer.spotify.com/dashboard](https://developer.spotify.com/dashboard)

- Obter token de acesso:

![Obtendo token de acesso](https://github.com/user-attachments/assets/927f4a56-717c-49cb-b839-f892ddd89af2)

- Fazer busca de músicas:

![Exemplo de busca de músicas](https://github.com/user-attachments/assets/79bb5663-d6fd-4dd1-a6dc-e9349540d1d8)
