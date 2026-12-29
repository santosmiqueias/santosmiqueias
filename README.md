# Olá, eu sou o Miqueias 👋

Desenvolvedor de Teresina, Piauí. Sou **Técnico em Informática pelo IFMA** e estudo **Análise e Desenvolvimento de Sistemas na UNINASSAU**. Gosto de construir sistemas que resolvem problemas reais de quem está do meu lado: evento acadêmico, campeonato esportivo, dados públicos do meu estado.

- 🔭 Desenvolvo para **web, mobile e dados**: React, React Native, TypeScript, JavaScript, Python (Flask e FastAPI) e Supabase
- 🚀 Sistemas feitos para demandas reais: evento acadêmico, campeonato universitário e transparência de dados públicos
- 💻 Busco oportunidades em **desenvolvimento de software**: web, mobile e sistemas
- 🏫 Já atuei como técnico em informática na Secretaria de Educação de Coelho Neto (MA)
- 🎵 Também já fui professor de música

## 🛠️ Tecnologias

**Front-end e mobile**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![React Native](https://img.shields.io/badge/React_Native-20232A?logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-000020?logo=expo&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?logo=bootstrap&logoColor=white)
![Leaflet](https://img.shields.io/badge/Leaflet-199900?logo=leaflet&logoColor=white)

**Back-end, dados e nuvem**

![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?logo=sqlalchemy&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-FF4438?logo=redis&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?logo=apachekafka&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?logo=vercel&logoColor=white)

**Qualidade e automação**

![Jest](https://img.shields.io/badge/Jest-C21325?logo=jest&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?logo=pytest&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)

## 🚀 Projetos em destaque

### [Análise de Crédito](https://github.com/santosmiqueias/analise-credito)
API em Python que simula a análise de um pedido de crédito: valida o CPF, calcula a parcela pela Tabela Price, consulta o histórico do cliente num birô fictício e decide se o crédito é aprovado, reprovado ou fica em análise. As análises ficam no PostgreSQL, o Redis guarda o cache do birô e limita os pedidos por IP, e cada análise vira um evento no Kafka, lido por um serviço notificador separado. O sistema inteiro (API, notificador, PostgreSQL, Redis e Kafka) sobe com um único `docker compose up`, com healthchecks e volume para os dados. São 61 testes com pytest que rodam sem Docker no GitHub Actions, usando SQLite em memória, fakeredis e um publicador de teste no lugar do Kafka.
`Python` `FastAPI` `Pydantic` `PostgreSQL` `SQLAlchemy` `Redis` `Kafka` `Docker` `pytest` `GitHub Actions`

### [Finanças: dashboard financeiro](https://github.com/santosmiqueias/financas)
Dashboard financeiro pessoal em Node.js: receitas e despesas por categoria, lista por mês, cards com o resumo do mês e gráficos de despesas por categoria e dos últimos 6 meses. Os valores ficam guardados em centavos inteiros, os relatórios usam `SUM`, `GROUP BY` e `COALESCE` direto no SQLite, e toda consulta filtra pelo usuário, o que impede o acesso a dados de outra pessoa (IDOR). A proteção contra IDOR foi comprovada com teste de mutação. Tem 31 testes automatizados, de unidade e de integração, rodando no GitHub Actions.
`Node.js` `Express` `SQLite` `Chart.js` `EJS` `node:test` `GitHub Actions`

### [Sistema de login](https://github.com/santosmiqueias/sistema-login)
Autenticação completa feita do zero: cadastro, login, sessões guardadas no banco, logout que invalida a sessão no servidor e recuperação de senha por e-mail com link de uso único. As senhas são guardadas com hash scrypt. Tem proteção contra CSRF, XSS e SQL Injection, limite de tentativas de login e cabeçalhos de segurança com Helmet. 12 testes de integração rodam no GitHub Actions.
`Node.js` `Express` `SQLite` `EJS` `Nodemailer` `Helmet` `node:test`

### [Clima por CEP](https://github.com/santosmiqueias/clima-cep)
App em Python que recebe um CEP e mostra a previsão do tempo dos próximos 7 dias. Encadeia três APIs públicas (BrasilAPI, geocoding e previsão da Open-Meteo) e filtra a cidade pelo estado certo, porque existe Teresina no Piauí e Teresina de Goiás. Mostra o dia em destaque e um gráfico de máxima, mínima e chance de chuva. Cada falha tem a sua mensagem: CEP inválido, CEP inexistente ou API fora do ar, e o endereço continua na tela se só a previsão falhar. Tem cache com prazos diferentes para cada dado: 1 dia para o CEP, 7 dias para as coordenadas e 30 minutos para a previsão. São 29 testes com pytest e mocks, que rodam sem internet no GitHub Actions e cobrem os erros, a proteção contra XSS e a expiração do cache.
`Python` `Flask` `requests` `Chart.js` `pytest` `GitHub Actions`

### [Foca — app de estudos](https://github.com/santosmiqueias/foca-app) · [testar no navegador](https://santosmiqueias.github.io/foca-app/)
App mobile (Android e iPhone) para estudantes organizarem provas, trabalhos e tarefas. Cria tarefas a partir de uma frase ("prova de cálculo sexta às 14h"), agenda lembretes, monta um plano de revisão antes das provas (D-7, D-4, D-2 e D-1) e tem modo foco (Pomodoro). Funciona offline com fila de sincronização, tem login com Google ou código por e-mail, turmas com prazos compartilhados, exportação de dados (LGPD) e segurança por usuário no banco (RLS). Testes automatizados, teste de ponta a ponta e CI no GitHub Actions.
`React Native` `Expo` `TypeScript` `Supabase` `PostgreSQL` `Jest` `GitHub Actions`

### [Obras Federais no Piauí](https://github.com/santosmiqueias/obras-teresina) · [ver painel](https://santosmiqueias.github.io/obras-teresina/)
Painel de transparência que coleta e organiza os dados públicos das obras com recursos federais nos **224 municípios do Piauí** (começou por Teresina). Tem mapa do estado colorido por município, ranking com exportação em CSV, uma página para cada cidade e para cada obra, "o que mudou na semana" e a comparação entre execução física e dinheiro pago. Atualiza sozinho toda segunda-feira com GitHub Actions, valida os dados antes de publicar e abre uma issue se algo falhar.
`Python` `pytest` `GitHub Actions` `JavaScript` `Leaflet` `API Obrasgov.br` `Portal da Transparência`

### [S.G.J.A — Jornada Acadêmica UNINASSAU](https://github.com/santosmiqueias/sgja-jornada-academica) · [ver online](https://santosmiqueias.github.io/sgja-jornada-academica/)
Site oficial da VI Jornada Acadêmica da UNINASSAU Teresina (9 e 10 de dezembro de 2026). Junta **inscrição, submissão de trabalhos, check-in por QR Code e certificado** num sistema só, no lugar de Google Forms e listas de papel. Tem login com Google, painel da organização, validação pública de certificado, auditoria de segurança e testes automatizados das regras de negócio.
`HTML` `CSS` `JavaScript` `Bootstrap 5` `Node (testes)`

### [Torneio de Vôlei 2026 — UNINASSAU](https://github.com/santosmiqueias/tornei-volei-uninassau) · [ver online](https://santosmiqueias.github.io/tornei-volei-uninassau/)
Site do campeonato de vôlei da Semana Acadêmica. Cobre o fluxo do atleta em uma página: inscrição com validação de CPF e QR Code, check-in por sessão, retirada de kit com comprovante em PDF e certificado liberado com 75% de frequência. Tem painel com exportação para CSV e é acessível por teclado e leitor de tela.
`HTML` `CSS` `JavaScript` `jsPDF` `QR Code`

### [StudyTask](https://github.com/santosmiqueias/studytask-trabalho-final) · [ver online](https://santosmiqueias.github.io/studytask-trabalho-final/)
Gerenciador de tarefas acadêmicas: prazos, progresso, tema claro/escuro e próximos feriados pela BrasilAPI. 12 componentes, 5 páginas, hooks próprios e deploy automático com GitHub Actions.
`React` `TypeScript` `Vite` `React Router`

### [Pokédex](https://github.com/santosmiqueias/Projeto-Pokedex) · [ver online](https://santosmiqueias.github.io/Projeto-Pokedex/)
Busca de Pokémon por nome ou número consumindo a PokéAPI, com cores por tipo e tratamento de erro.
`HTML` `CSS` `JavaScript` `API REST`

## 📫 Contato

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/miqueias-santos-a8a92bb5/)
[![E-mail](https://img.shields.io/badge/E--mail-D14836?logo=gmail&logoColor=white)](mailto:miqueiassds15@gmail.com)
