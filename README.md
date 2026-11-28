<p align="center">
  <img src="public/assets/imgs/banner-readme.webp" alt="Banner do SafePoint" width="100%">
</p>

<h1 align="center">💜 SafePoint</h1>

<p align="center">
  <strong>Seu save point em comunidades online</strong>
  <br>
  Um espaço para encontrar comunidades mais seguras, acolhedoras e respeitosas para mulheres.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-6b4fd8?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-c3b1f5?style=for-the-badge&logo=css3&logoColor=150d26" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-ff4fa8?style=for-the-badge&logo=javascript&logoColor=150d26" alt="JavaScript">
  <img src="https://img.shields.io/badge/Node.js-6b4fd8?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/MySQL-c3b1f5?style=for-the-badge&logo=mysql&logoColor=150d26" alt="MySQL">
  <img src="https://img.shields.io/badge/Chart.js-ff4fa8?style=for-the-badge&logo=chartdotjs&logoColor=150d26" alt="Chart.js">
</p>

---

## 🌙 Sobre o projeto

Muitos servidores de jogos, artesanato e leitura acabam se tornando ambientes tóxicos para mulheres, o que dificulta encontrar pessoas para jogar, conversar, ler e compartilhar interesses com segurança. Hoje não existe um lugar centralizado para consultar a experiência de outras usuárias antes de entrar em um servidor.

O **SafePoint** resolve isso: as usuárias se cadastram, indicam servidores e os avaliam com notas e comentários em critérios como segurança, moderação, acolhimento e atividade. Esses dados alimentam uma dashboard com rankings, gráficos e indicadores, mostrando quais servidores são os mais seguros e como está o cenário geral desses espaços.

## 🎮 Para quem é

Mulheres que se encaixam em um ou mais destes nichos e buscam comunidades acolhedoras:

| Nicho | Abrangência |
|---|---|
| 🎮 Games | Todo tipo de jogo. |
| 🧶 Artesanato | Todo tipo de artesanato. |
| 📚 Leitura | Todo tipo de leitura. |

A proposta é reunir esses três nichos em um único espaço, incentivando o compartilhamento de experiências e a construção de comunidades mais acolhedoras.

## ✨ Funcionalidades

| Tela | O que faz |
|---|---|
| Home | Apresenta o projeto e mostra os números da comunidade (servidores, avaliações e usuárias). |
| Cadastro e login | A usuária cria a conta, escolhe seus interesses e entra no site. |
| Indicar servidor | A usuária indica um servidor do Discord, com nome, descrição, link e temas. |
| Moderação | A moderadora aprova ou recusa os servidores indicados e pode remover um servidor. |
| Servidores | Lista os servidores aprovados por ordem de segurança, com filtro por tema, notas e mini gráfico dos critérios. |
| Avaliar servidor | A usuária dá notas de 1 a 5 em segurança, moderação, acolhimento e atividade, informa se presenciou toxicidade e deixa um comentário. |
| Comentários | Mostra os comentários das usuárias sobre cada servidor. |
| Dashboard | Indicadores, ranking dos mais seguros e gráficos de toxicidade, temas e faixa etária. |
| Minha área | Dados da usuária, servidores que ela indicou e avaliações que ela fez, com opção de editar ou excluir. |
| Sobre | Conta a história e o propósito do SafePoint. |

## 📏 Regras de negócio

- Todo servidor indicado começa como **pendente** e só aparece nas listas e na dashboard depois de **aprovado** por uma moderadora.
- Cada usuária pode avaliar cada servidor **uma única vez** (depois, pode editar a avaliação).
- As notas vão de **1 a 5**, e os dados são validados no site e de novo na API.
- Nenhuma página pública mostra o e-mail ou outros dados pessoais das usuárias.
- Só moderadoras podem aprovar, recusar ou remover servidores, e a API confere isso no banco.

## 🌍 ODS da ONU

| ODS | Como o SafePoint apoia |
|---|---|
| 5 · Igualdade de gênero (principal) | Combate o assédio contra mulheres no espaço digital. |
| 10 · Redução das desigualdades | Inclui mulheres em comunidades de games, artesanato e leitura. |
| 16 · Paz, justiça e instituições eficazes | Dá destaque a comunidades pacíficas e bem moderadas. |

## 🛠️ Tecnologias

As tecnologias utilizadas no desenvolvimento do SafePoint são:

| Tecnologia | Utilização |
|---|---|
| HTML5 | Estrutura das páginas. |
| CSS3 | Estilização e identidade visual. |
| JavaScript puro | Interações e lógica do front-end, sem frameworks. |
| Chart.js | Criação dos gráficos da dashboard. |
| Node.js e Express | Back-end: rotas da API e entrega das páginas da pasta `public`. |
| web-data-viz | Base do projeto, com a API em Node.js fornecida pela faculdade. |
| MySQL | Armazenamento dos dados, em uma máquina virtual Linux. |
| MySQL Workbench | Criação do DER e gerenciamento do banco de dados. |
| VS Code | Edição do código. |
| Git e GitHub | Versionamento e hospedagem do código-fonte. |
| Trello | Organização do backlog e das sprints. |
| opencode e Claude | Apoio com IA para tirar dúvidas, revisar código e documentar, seguindo as regras do `AGENTS.md`. |

## 📁 Estrutura de pastas

```
SafePoint/
├── app.js                  # inicia a API e entrega as páginas da pasta public
├── public/                 # front-end
│   ├── *.html              # uma página para cada tela
│   ├── css/                # estilos
│   ├── js/                 # um JS para cada página (o único que conversa com a API)
│   └── assets/imgs/        # imagens
└── src/                    # back-end
    ├── routes/             # endereços da API (usuarios, servidores, avaliacoes)
    ├── controllers/        # validam os dados e decidem a resposta
    ├── models/             # instruções SQL
    └── database/           # conexão com o banco e script das tabelas
```

## 🚀 Como executar

1. Clone o repositório e instale as dependências:
   ```bash
   npm i
   ```
2. No MySQL, rode o script `src/database/script-tabelas.sql` para criar o banco, as tabelas e a view.
3. Crie o arquivo `.env.dev` na raiz do projeto com as variáveis abaixo, preenchidas com os dados do seu banco:
   ```
   AMBIENTE_PROCESSO=desenvolvimento
   DB_HOST=
   DB_DATABASE=
   DB_USER=
   DB_PASSWORD=
   DB_PORT=
   APP_PORT=
   APP_HOST=
   ```
4. Inicie a API:
   ```bash
   npm start
   ```
5. Abra no navegador `http://localhost:` seguido da porta definida em `APP_PORT`.

> A API precisa estar rodando para o site funcionar, porque todas as telas buscam os dados nela.

## 🗂️ Organização do projeto

- **Metodologia:** Scrum adaptado para uma pessoa, com 6 sprints semanais.
- **Backlog:** 33 requisitos estimados em pontos (Fibonacci), acompanhados no Trello e em um gráfico de burndown.
- **Resultado:** todos os 171 pontos planejados foram entregues.
- **Versionamento:** commits em português, curtos e com prefixo (`feat:`, `fix:`, `docs:`, `style:`).

## 📄 Licença

Este projeto foi construído sobre a base web-data-viz, distribuída sob a licença MIT. Veja o arquivo [LICENSE](LICENSE).

## 👩‍💻 Autoria
Projeto acadêmico desenvolvido por:
- Autora: Camily Oliveira Camargo Moreira
- Curso: Análise e Desenvolvimento de Sistemas (ADS)
- Faculdade: SPtech
- GitHub: CamilyMoreiraTech

---
 
<div align="center">
Feito com 💜
 
</div>