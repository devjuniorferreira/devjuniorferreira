# Oi, eu sou o Junior 👋

Desenvolvedor Front-End Júnior com React, TypeScript e JavaScript. Hoje sou freelancer na [Bucard Code](https://www.linkedin.com/company/bucard-code/), na manutenção de sistemas de clientes. Antes disso, passei 8 anos no Exército, de soldado a sargento, tive uma franquia de sorveteria e trabalhei como corretor de imóveis, que foi onde comecei a programar.

Crio sistemas para problemas que conheço de perto: as finanças de uma agência, a rotina de uma família e o atendimento a clientes de corretagem.

📍 Niterói, RJ · Presencial, híbrido ou remoto · [LinkedIn](https://www.linkedin.com/in/devjuniorferreira)

## Projetos

### Overflow Finance

Sistema web de gestão financeira usado no dia a dia pelas sócias de uma agência: contratos, lançamentos, fluxo de caixa, DRE, tarefas em kanban e agenda. Funciona no computador e no celular.

- React, TypeScript, Vite e Tailwind, com TanStack Query, React Router e gráficos com Recharts.
- Supabase com PostgreSQL, login por convite, regras de acesso (RLS) e atualização em tempo real.
- Cálculos em centavos inteiros, cobertos por 35 testes com Vitest.
- Checagem de tipos, testes e build antes de cada deploy automático na Cloudflare.

Código privado. As imagens abaixo usam dados inventados.

<p>
  <img src="imagens/overflow-dashboard.png" alt="Dashboard do Overflow Finance com entradas, gastos, saldo, receita recorrente e limite do MEI" width="49%">
  <img src="imagens/overflow-fluxo-de-caixa.png" alt="Gráficos do Overflow Finance: entradas e saídas por mês, fluxo de caixa projetado e entradas por marca" width="49%">
  <img src="imagens/overflow-lancamentos.png" alt="Tela de lançamentos a receber do Overflow Finance, com status atrasado, vence hoje e a vencer" width="49%">
  <img src="imagens/overflow-dre.png" alt="Demonstrativo de resultado (DRE) do Overflow Finance" width="49%">
  <img src="imagens/overflow-kanban.png" alt="Quadro kanban de tarefas do Overflow Finance" width="49%">
  <img src="imagens/overflow-celular.png" alt="Quadro de tarefas do Overflow Finance aberto no celular, com a barra de navegação embaixo" width="17%">
</p>

### MeuTEA

App Android para famílias de crianças autistas, usado todos os dias por uma família desde outubro de 2026: remédios com lembretes, diário, consultas, vacinas e cartão de emergência.

- React Native, Expo e TypeScript.
- Funciona sem internet, transcreve notas de voz e separa os dados de cada família no Supabase (RLS).
- 40 pull requests e cerca de 90 testes manuais no celular, seguindo um roteiro escrito.

Código privado. As imagens abaixo usam dados inventados e foram tiradas da versão web do app, no tamanho de tela de um celular. A foto da criança foi gerada por IA.

<p>
  <img src="imagens/meutea-hoje.png" alt="Tela inicial do MeuTEA com a foto da criança, o botão de nota de voz, o próximo compromisso e os remédios do dia" width="32%">
  <img src="imagens/meutea-remedios.png" alt="Tela de remédios do MeuTEA com os horários do dia, quem deu cada dose e o aviso de estoque acabando" width="32%">
  <img src="imagens/meutea-diario.png" alt="Diário do MeuTEA com categorias como humor, sono e alimentação e as anotações do dia" width="32%">
  <img src="imagens/meutea-agenda.png" alt="Agenda do MeuTEA com as terapias semanais dos próximos 30 dias" width="32%">
  <img src="imagens/meutea-consulta.png" alt="Tela da consulta do MeuTEA com as perguntas para a fonoaudióloga, uma gravação e o resumo do diário" width="32%">
  <img src="imagens/meutea-emergencia.png" alt="Cartão de emergência do MeuTEA com foto, forma de comunicação, carteirinha do plano e alergias" width="32%">
</p>

### Juramento de Ferro

RPG 3D para navegador, em desenvolvimento. Um guerreiro sobrevive a um naufrágio e recomeça a vida numa ilha de pescadores: corta madeira, vende no mercado, conserta a cabana e contrata trabalhadores. Funciona no computador e no celular.

- JavaScript puro com Three.js, com sombras, dia e noite e um cenário otimizado para rodar no celular.
- Pode ser instalado como app e abre sem internet (PWA). A partida fica salva no navegador.
- 26 testes de ponta a ponta com Playwright, que jogam no navegador e conferem o resultado.

[Jogar](https://rpg-medieval.malaquias-bira.workers.dev/3d/) · Código privado

<p>
  <img src="imagens/juramento-vila.png" alt="Vila de pescadores do Juramento de Ferro em 3D, com casas de madeira, vendedores e o guerreiro no meio da rua" width="49%">
  <img src="imagens/juramento-noite.png" alt="A mesma vila à noite, com as janelas acesas e a luz da lamparina em volta do guerreiro" width="49%">
  <img src="imagens/juramento-mercado.png" alt="Janela do mercado com o retrato do mercador, os preços da madeira e um gráfico pequeno de cada preço" width="49%">
  <img src="imagens/juramento-celular.png" alt="O jogo num celular em pé, com o joystick embaixo à esquerda e o botão de interagir" width="13%">
</p>

### Site da NLC Assessoria de Comunicação

Site institucional de uma agência de comunicação e marketing, no ar com domínio próprio: apresentação da equipe, soluções, planos com preço, serviços avulsos, dúvidas frequentes e contato pelo WhatsApp.

- HTML, CSS e JavaScript puro, sem framework. Responsivo, com menu próprio para o celular e animações de entrada e de rolagem.
- Fotos em WebP, dados estruturados para o Google, sitemap e imagem de compartilhamento para as redes sociais.
- Ao imprimir ou salvar em PDF, a página vira uma proposta em folha A4.
- Publicado na Cloudflare, com 13 pull requests de melhorias.

[Site](https://nlccomunicacao.com.br/) · [Código](https://github.com/devjuniorferreira/nlc)

<p>
  <img src="imagens/nlc-computador.png" alt="Página inicial do site da NLC no computador, com o título, o botão de contato e as fotos das duas sócias" width="49%">
  <img src="imagens/nlc-celular.png" alt="A mesma página inicial no celular, com o botão do menu no canto de cima" width="15%">
  <img src="imagens/nlc-celular-menu.png" alt="Menu do site aberto no celular, com as seções e os botões de WhatsApp de cada sócia" width="15%">
</p>

### Apocalipse

Jogo de navegador em pixel art com 10 fases, feito em JavaScript puro, para computador e celular (teclado e toque). A lógica do jogo fica separada do desenho na tela e é testada sem navegador, com 31 testes no test runner do Node.

[Jogar](https://devjuniorferreira.github.io/apocalipse/) · [Código](https://github.com/devjuniorferreira/apocalipse)

### Caixa do Motorista

App web que criei para amigos que são motoristas de Uber controlarem ganhos, gastos e lucro: lançamentos por categoria, resumo do período, lucro por hora, por quilômetro e por litro, metas e lembretes de manutenção. Funciona no navegador do celular e pode ser instalado na tela inicial.

- HTML, CSS e JavaScript puro, sem framework. Instala como app e abre sem internet (PWA).
- Os dados ficam só no celular de quem usa, sem conta e sem servidor, com backup em arquivo e lembrete semanal para fazer o backup.

[Usar](https://devjuniorferreira.github.io/caixa-do-motorista/) · [Código](https://github.com/devjuniorferreira/caixa-do-motorista)

### Zoniar

CRM web para corretores de imóveis, com funil de vendas e acompanhamento de contatos. Feito em Python, Django e PostgreSQL na época em que eu trabalhava como corretor.

[Site](https://zoniar.onrender.com/) · Código privado

## Tecnologias

- **Linguagens:** JavaScript, TypeScript, HTML e CSS
- **Front-end:** React, React Native, Expo, Tailwind CSS, TanStack Query, React Router e Next.js (básico)
- **Back-end e dados:** Supabase, PostgreSQL, APIs REST e Node.js (básico)
- **Testes e ferramentas:** Vitest, Git e GitHub, Vite e Cloudflare
- **Metodologias ágeis:** Kanban, com Trello, Jira, Linear e Monday
- **Ferramentas de IA para desenvolvimento:** Claude Code e Cursor

## Como eu trabalho

Planejo as funcionalidades antes de implementar e uso branches e pull requests para revisar as mudanças. Testo as aplicações no celular e uso dados fictícios nas demonstrações públicas.
