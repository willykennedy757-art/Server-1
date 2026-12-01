# Atualização MiraServer 5.0.0 no Render existente

1. Faça backup/snapshot do PostgreSQL e mantenha uma cópia do deploy atual.
2. Atualize os arquivos deste pacote na raiz do repositório já ligado ao serviço Render.
3. Preserve sem alterações as variáveis existentes `DATABASE_URL` e `JWT_SECRET`. Não crie outro banco e não regenere o segredo.
4. Configure **Build Command** `npm install` e **Start Command** `npm start`. A versão exige Node.js 20 ou superior.
5. Preserve as demais variáveis existentes. Para Web Push nativo, configure VAPID; OnePush/OneSignal não é obrigatório. Para chamadas WebRTC em redes restritivas, configure TURN em `TURN_SERVERS_JSON`.
6. Execute `npm run check` e `npm test` localmente antes do commit.
7. Faça deploy no mesmo serviço. Após publicar, valide `GET /health`, `GET /api/version` e conexão real com o banco.

## Banco

Na inicialização, `schema.sql` cria as tabelas de amizade e converte relações antigas de conversa e follows mútuos em amizades aceitas. A migração preserva mensagens e demais registros. Ela é idempotente e não contém `DROP`/`TRUNCATE`. Faça backup antes do deploy. Se for executar `Database_Migrations_006_friendships.sql` manualmente, verifique antes se o servidor não aplicou a mesma estrutura.

## Compatibilidade web

Depois que o MiraServer 5.0.0 estiver saudável, publique os arquivos das partes 1 e 2 do MiraFriends 5.0 juntas, extraindo ambas na raiz da hospedagem. Não deixe as partes em subpastas. O `mf-cloud-config.js` continua apontando para a API central existente.

## Limites de notificação

Socket.IO e polling entregam notificações quando o cliente consegue manter/retomar conexão. Push do sistema em background precisa VAPID, inscrição do dispositivo e permissão concedida. O app não pode forçar permissão do Android/navegador, nem garantir entrega quando o aparelho está offline.

## Validação não executada

Nenhum deploy Render, acesso à instância PostgreSQL, teste real com contas, ou teste em aparelho Android/WebView foi executado neste ambiente.
