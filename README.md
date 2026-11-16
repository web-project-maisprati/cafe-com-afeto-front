# Café Com Afeto
Aplicação web desenvolvida para facilitar a organização de doações e a divulgação de ações sociais da ONG Café Com Afeto.


## Sobre o projeto

O Café Com Afeto é um projeto desenvolvido durante a formação da +PraTi, com o objetivo de colocar em prática e consolidar os conhecimentos adquiridos ao longo do curso, por meio do desenvolvimento de uma aplicação web em equipe. Embora tenha surgido como um projeto acadêmico, a solução foi idealizada considerando as necessidades reais de uma ONG, que enfrentava dificuldades na organização das doações e na divulgação de suas ações sociais.

Atualmente, esses processos eram realizados principalmente por meio de conversas no WhatsApp e registros em papel. Diante desse cenário, o Café Com Afeto foi pensado para centralizar as informações, facilitar o gerenciamento das doações e contribuir para uma comunicação mais organizada entre a ONG e a comunidade.

<img width="1888" height="857" alt="image" src="https://github.com/user-attachments/assets/fad230a7-27eb-4b58-b6fe-67a6c502b3b0" />


## Tecnologias utilizadas

- React
- Vite
- JavaScript
- CSS
- Fetch API
- Algumas libs do React

## Pré-requisitos

Antes de começar, você precisará ter instalado:

- [Node.js](https://nodejs.org/)
- npm
- [Git](https://git-scm.com/)

## Como executar o projeto

### 1. Clone o repositório

```bash
git clone URL_DO_REPOSITORIO
```

### 2. Acesse a pasta do projeto

```bash
cd NOME_DA_PASTA
```

### 3. Instale as dependências

```bash
npm install
```

### 4. Configure as variáveis de ambiente

Crie um arquivo `.env` na raiz do projeto e configure a URL do back-end:

```env
VITE_API_URL=http://localhost:8080
```
Importante: substitua a URL pelo endereço em que sua API está sendo executada.
Para executar o projeto localmente, certifique-se de que o back-end também esteja em execução.
Em ambiente de produção, a variável VITE_API_URL deve ser configurada nas variáveis de ambiente da plataforma de hospedagem.

### 5. Execute a aplicação

```bash
npm run dev
```

A aplicação estará disponível no endereço informado pelo Vite, por padrão geralmente:

http://localhost:5173

## Build de produção

Para gerar os arquivos otimizados para produção:

```bash
npm run build
```

Para visualizar a versão de produção localmente:

```bash
npm run preview
```

## Aplicação publicada

Acesse a aplicação:

<p>
  <a href="https://cafe-com-afeto-front.vercel.app/" target="_blank">
    <img src="https://img.shields.io/badge/Acessar%20Café%20Com%20Afeto-8B5E3C?style=for-the-badge&logo=vercel&logoColor=white" alt="Acessar aplicação" />
  </a>
</p>


<h2>Time do Projeto +PraTi</h2>

<table>
  <tr>
    <td>
      <a href="https://github.com/CarolineVitoriaDev">
        <img src="https://github.com/web-project-maisprati/cafe-com-afeto-imagens/blob/main/imagem-perfil/Caroline.png?raw=true" width="100px;" alt="Nome 1"/>
        <br />
        <sub><b>Caroline Vitória</b></sub>
      </a>
    </td>
    <td>
      <a href="https://github.com/kauaamelo">
        <img src="https://github.com/web-project-maisprati/cafe-com-afeto-imagens/blob/main/imagem-perfil/Kaua.png?raw=true" width="100px;" alt="Nome 2"/>
        <br />
        <sub><b>Kauã Melo</b></sub>
      </a>
    </td>
    <td>
      <a href="https://github.com/Welinton7s">
        <img src="https://github.com/web-project-maisprati/cafe-com-afeto-imagens/blob/main/imagem-perfil/Wel.png?raw=true" width="100px;" alt="Nome 3"/>
        <br />
        <sub><b>Welinton Araújo</b></sub>
      </a>
    </td>
    <td>
      <a href="LINK_GITHUB_4">
        <img src="https://github.com/web-project-maisprati/cafe-com-afeto-imagens/blob/main/imagem-perfil/Daniela.png?raw=true" width="100px;" alt="Nome 4"/>
        <br />
        <sub><b>Daniela Sampaio</b></sub>
      </a>
    </td>
    <td>
      <a href="https://github.com/andrewnascimento09-debug">
        <img src="https://github.com/web-project-maisprati/cafe-com-afeto-imagens/blob/main/imagem-perfil/Andrew.png?raw=true" width="100px;" alt="Nome 5"/>
        <br />
        <sub><b>Antonio Andrew</b></sub>
      </a>
    </td>
  </tr>
</table>
