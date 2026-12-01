# MiraFriends Server 5.0.1

Backend compartilhado do MiraFriends e MiraDM. Node.js 20+, Express, Socket.IO e PostgreSQL. Todos os arquivos operacionais ficam na raiz do ZIP.

## Implantação no Render existente

- **Build Command:** `npm install`
- **Start Command:** `npm start`
- **Root Directory:** raiz do repositório do serviço (deixe vazio se os arquivos do ZIP forem enviados diretamente para a raiz).
- Use o mesmo serviço Render e a mesma instância PostgreSQL da versão anterior.

### Variáveis

Obrigatórias e já existentes no serviço: `DATABASE_URL` e `JWT_SECRET`. **Preserve os valores atuais** para manter a conexão com os dados e a validade das sessões existentes. O Render fornece `PORT`. `NODE_ENV=production` é recomendado.

Opcionais: `CORS_ORIGINS`, `PG_POOL_MAX`, `TRUST_PROXY`, `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, `VAPID_SUBJECT`, `TURN_SERVERS_JSON`, `PUBLIC_BASE_URL`, `FFMPEG_PATH`. Não há Firebase nem OneSignal obrigatório.

## Atualizações 5.0.1

- CORS agora usa lista explícita e nega origens de navegador quando a lista está vazia.
- Kwamis podem usar API compatível com Chat Completions por variáveis privadas do Render.
- Resposta local permanece disponível como fallback, com limite de uso por conta.
- API anuncia `5.0.1`; não exige migração nova de banco.

## Atualizações 5.0.0

- API anuncia `5.0.0`.
- Solicitações de amizade com aceite/recusa, listagem de amigos e remoção de amizade.
- Novas conversas, mensagens e interações de Kwami em conversa exigem amizade aceita; o backend aplica a regra, não apenas a interface.
- Na inicialização, conversas antigas e follows mútuos são convertidos em amizades iniciais, mantendo o histórico de mensagens. A associação é aditiva e idempotente.
- Perfis, busca, sugestões, publicações e MiraDM recebem estado de amizade para apresentar o botão correto.
- Contas oficiais continuam controladas pelas rotas administrativas e são marcadas com `✦ Conta oficial` nos cartões e perfis.
- Notificações são sempre persistidas em `mf_notifications` e emitidas por Socket.IO. Web Push funciona quando VAPID e inscrição/permissão do dispositivo estão configurados.

## Migração e preservação de dados

1. Faça snapshot/backup do PostgreSQL antes de publicar.
2. Atualize os arquivos do serviço sem alterar `DATABASE_URL`, `JWT_SECRET` nem trocar o banco.
3. O `schema.sql` cria `mf_friend_requests` e `mf_friendships` com `IF NOT EXISTS` e preenche amizades iniciais com base em conversas existentes e follows mútuos. Não contém `DROP`, `TRUNCATE` ou exclusão de mensagens.
4. A migration independente está em `Database_Migrations_006_friendships.sql`; normalmente o servidor aplica o schema na inicialização, então não é necessário executá-la à parte. Não execute a mesma migração manualmente sem conferir o estado do banco.
5. Após o deploy, confira `GET /health` e `GET /api/version`; a resposta esperada informa `5.0.1` e conexão com o banco.

## Notificações sem OnePush/OneSignal

Não há dependência de OnePush/OneSignal: notificações sociais ficam salvas no PostgreSQL, chegam em tempo real por Socket.IO e têm consulta periódica no cliente. Para notificação do sistema operacional com o app em segundo plano/fechado, navegador/WebView precisa oferecer Web Push, o usuário precisa conceder permissão e o servidor precisa de `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY` e `VAPID_SUBJECT`, além de uma inscrição válida. Nenhum site pode contornar a permissão do sistema ou garantir push com o aparelho offline. Sem VAPID, a notificação continua disponível na caixa do app e enquanto a conexão do cliente estiver ativa.

## Testes

`npm run check` verifica sintaxe JavaScript. `npm test` executa as verificações estáticas e testes do pipeline de mídia. Eles não substituem testes HTTP com PostgreSQL de homologação, nem testam a instância de produção. Nenhum deploy ou alteração no banco de produção foi feito durante esta preparação.

## Recursos ainda não implementados nesta entrega

MiraGroups, MiraPages, MiraArchive, MiraProfile Studio completo, MiraWiki, MiraBoard, transmissão broadcast com mídia de servidor e reformulação funcional completa dos minijogos não foram construídos nesta revisão. O MiraLive existente ainda é sinalização para chamadas WebRTC diretas (não é uma plataforma de transmissão de um para muitos) e o MiraGames existente foi preservado, não substituído por um sistema de progressão 2.0. Esses itens exigem módulos, interface e/ou infraestrutura adicional; não são apresentados como concluídos.
