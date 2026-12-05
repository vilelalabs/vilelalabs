> This page in English: [README.md](https://github.com/vilelalabs/vilelalabs/blob/main/README.md)

# Henrique Vilela

**Desenvolvedor Java · Engenharia de Agentes de IA · Automação**

Engenheiro da Computação, trabalho remotamente para uma fintech internacional. Desenvolvo conectores de dados e os sistemas de agentes de IA que pesquisam, escrevem, testam e entregam esses conectores. Minha formação mistura computação, eletrônica e música.

[hvilela.com](https://hvilela.com) · [hvilelaeng@gmail.com](mailto:hvilelaeng@gmail.com) · [LinkedIn](https://www.linkedin.com/in/henrvilela)

---

## Destaque: pipeline autônomo de ticket até PR

*Projeto do trabalho. O código é privado, por isso está descrito aqui e não tem link.*

A partir do número de um ticket do Jira, o pipeline leva o ticket até uma pull request pronta para revisão humana. Ele só me chama quando o problema é grave ou muda a solução.

- **Pré-checagem:** confere VPN, conexões e acessos antes de começar, para a execução não parar no meio.
- **Diagnóstico:** subagentes investigam dados de produção, o código, conversas do Slack e a documentação, e propõem a causa raiz e a correção.
- **Implementação:** escreve a correção numa branch própria e valida os commits.
- **Verificação:** roda a aplicação localmente e num ambiente de testes dinâmico, com prints anexados como evidência.
- **Ciclo de revisão:** abre a PR, acompanha os comentários dos revisores, resolve pedidos de alteração simples e roda os testes de novo.
- **Revisão própria:** confere a descrição da PR, os pipelines de CI e os apontamentos do SonarQube, e volta para corrigir até tudo passar.
- **Operação:** estado retomável em JSON, painel de progresso, status de hora em hora no Slack e git worktrees para trabalhar em vários tickets em paralelo.

Já rodou até quatro horas sem intervenção para resolver uma prova de conceito, e colegas de equipe começaram a usar.

Feito com Claude Code, Agent Skills, subagentes, hooks, MCP e git worktrees. Próximo passo: medir taxa de acerto, custo em tokens e tempo por etapa, e escolher o modelo de cada etapa com base nesses números.

---

## Projetos selecionados

| Projeto | Descrição | Stack |
|---|---|---|
| [webpmagix](https://github.com/vilelalabs/webpmagix) | App web que converte imagens PNG, JPEG e TIFF para WebP no servidor, com tratamento de arquivos de acordo com a LGPD. | Next.js 16 · React 19 · TypeScript |
| [kanplan](https://github.com/vilelalabs/kanplan) | App de planejamento em kanban, com interface em português e inglês. | Next.js · Prisma |
| [project-time-tracker](https://github.com/vilelalabs/project-time-tracker) | Controle de tempo por projeto, com login pelo Google. | Next.js · TypeScript · Prisma · MongoDB |
| [audio-music-divider](https://github.com/vilelalabs/audio-music-divider) | Divide gravações longas em MP3 em faixas separadas, detectando os silêncios. CLI e interface gráfica. | Python |
| [AmostradorAutomatico](https://github.com/vilelalabs/AmostradorAutomatico) | Controlador configurável para laboratório de amostragem de gases: banco de relés acionado por temperatura e ciclos temporizados. | C++ embarcado |
| [vlhome](https://github.com/vilelalabs/vlhome) | App mobile que controla os meus dispositivos de automação residencial. | React Native · Firebase · IoT |

Em andamento, fora desta conta: um pipeline em Python que transforma anúncios da Shopee em vídeos para o YouTube e atualiza um site de links via GitHub Actions, e um jogo de furtividade para Sega Master System, ambos feitos com agentes de IA.

---

## Stack

| Área | Ferramentas |
|---|---|
| Principais | Java · Python · TypeScript · JavaScript |
| IA e agentes | Claude Code · Agent Skills · subagentes · MCP · hooks · orquestração multiagente |
| Web e mobile | Next.js · React · React Native · Vue.js |
| DevOps | AWS · Terraform · Docker · Jenkins · GitHub Actions · SonarQube |
| Dados | PostgreSQL · MongoDB · Prisma · Firebase |
| Embarcados | C · C++ para Arduino · ESP32 / ESP8266 · Assembly para PIC |

---

## Formação

- **Engenharia da Computação**, Uninter, Curitiba, 2017–2022
- **Técnico em Informática Industrial**, ETE Presidente Vargas, Mogi das Cruzes, 2004–2005
- **Licenciatura em Piano**, Unincor, Três Corações, 2011–2013
- **Piano Erudito (técnico)**, Conservatório JKO, Pouso Alegre, 2010–2016

---

## Estatísticas no GitHub

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=vilelalabs&show_icons=true&hide_border=true&theme=github_dark&locale=pt-br">
  <img alt="Estatísticas no GitHub" src="https://github-readme-stats.vercel.app/api?username=vilelalabs&show_icons=true&hide_border=true&theme=default&locale=pt-br">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=vilelalabs&layout=compact&langs_count=6&hide_border=true&theme=github_dark&locale=pt-br">
  <img alt="Linguagens mais usadas" src="https://github-readme-stats.vercel.app/api/top-langs/?username=vilelalabs&layout=compact&langs_count=6&hide_border=true&theme=default&locale=pt-br">
</picture>
