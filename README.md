# Espírito de Procura

Jogo independente de conhecimento e reflexão sobre a filosofia budista de Nichiren Daishonin. Interface em português, salas para até 12 pessoas, cinco perguntas, cronômetro, explicações, efeitos sonoros, avatares, ranking online e opção de revanche.

## Rodar localmente

Requer Node.js 20 ou superior. Execute `npm start` e abra `http://localhost:3000`.

## Publicar no Render

Crie um serviço Web com runtime Node, comando de build `npm install` e comando de início `npm start`. O servidor usa a variável `PORT` do Render. Nenhuma dependência de terceiros é necessária.

As salas e o ranking online são compartilhados pelas pessoas conectadas à instância do servidor. Para manter o ranking após reinicializações e atualizações do serviço, será necessário conectar um banco de dados persistente.
