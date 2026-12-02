# RoteCheck

**Aplicativo de gestão de coletas e rotas para agências dos Correios.**

O RoteCheck troca os pedidos de coleta feitos por WhatsApp e ligação por um fluxo organizado dentro de um app só. O cliente pede a coleta, a equipe aprova e acompanha, e o coletor registra o trajeto e a coleta com foto.

**App no ar:** [rotecheck.netlify.app](https://rotecheck.netlify.app/)

> Projeto criado por [Felipe Segantin](https://github.com/FelipeSegantin), analista na Agência Franqueada dos Correios (AGF) Rio Branco, em Bauru/SP, a partir de problemas reais da operação de coletas da agência.

---

## Telas

<!-- Coloque aqui os prints do app. Exemplo:
![Tela do cliente](./prints/cliente.png)
![Painel do gerente](./prints/gerente.png)
![Tela do coletor](./prints/coletor.png)
-->

| Cliente | Gerente | Coletor |
| :---: | :---: | :---: |
| _print aqui_ | _print aqui_ | _print aqui_ |

---

## O problema

Numa agência dos Correios, os clientes com contrato pedem coletas o tempo todo, e esses pedidos costumam chegar por mensagem ou ligação, direto para uma pessoa. O roteiro dos coletores fica numa planilha, e o que acontece na rua não fica registrado em lugar nenhum. Isso causa problemas como:

- **Pedidos perdidos ou esquecidos** no meio das conversas
- **Nenhum registro centralizado** do que foi pedido, aceito ou coletado
- **Falta de comprovante** de que a coleta foi feita
- **Pedidos fora do horário** das saídas, sem aviso de que não vão dar tempo
- **Pouca visibilidade** sobre por onde cada coletor passou durante o dia
- **Roteiro preso numa planilha**, difícil de consultar e de atualizar
- **Dependência de uma pessoa só** para receber e repassar os pedidos

## Como o RoteCheck ajuda na logística

| Antes | Com o RoteCheck |
| --- | --- |
| Pedido por mensagem, sem padrão | Pedido no app com endereço, observação e foto opcional |
| Ninguém sabe se o pedido foi aceito | Gerente ou despachante aprova ou recusa, e o cliente recebe notificação com o motivo |
| Pedido que chega depois da saída do coletor | O app calcula até que horas dá para pedir, com base nas saídas do roteiro de cada coletor |
| Repasse manual para o coletor | O sistema identifica qual coletor atende aquele cliente pelo roteiro |
| Roteiro só na planilha | Planilha do roteiro importada direto no app, com paradas fixas por dia da semana e edição a qualquer momento |
| Sem prova da coleta | Foto da coleta salva como comprovante |
| Sem visibilidade do trajeto | GPS do coletor registrado durante o dia e exibido no mapa, ajustado às ruas reais |
| Histórico espalhado em conversas | Histórico de coletas e indicadores por dia, semana, mês ou ano |
| Conversas em vários lugares | Chat dentro do app, por coleta e por coletor |
| Controle da frota de cabeça | Cadastro de veículos com placa, tipo e status (disponível ou em manutenção) |

**Na prática:** menos retrabalho para quem atende, menos pedidos esquecidos ou atrasados, mais controle para o gerente sobre coletas, rotas e frota, e mais transparência para o cliente.

---

## Perfis de usuário

| Perfil | O que faz |
| --- | --- |
| **Cliente** | Pede coletas, recebe aviso quando são aceitas ou recusadas, conversa com a equipe e vê o seu plano (Bronze, Prata, Ouro ou Platinum) |
| **Gerente** | Aprova coletas e cadastros, gerencia roteiro, rotas, mapa, indicadores, usuários, convites e veículos |
| **Despachante** | Acompanha as coletas, o roteiro e o chat com clientes e coletores |
| **Coletor** | Inicia e encerra o dia de trabalho, segue o roteiro, registra a foto da coleta e tem o trajeto gravado pelo GPS |

Cliente e coletor se cadastram pelo app e aguardam aprovação. Despachante e gerente só entram por convite. Não existe chat direto entre cliente e coletor: o cliente fala com a equipe, e o coletor também.

## Funcionalidades

**Coletas**
- Pedido de coleta com endereço pré-preenchido, observação e foto opcional
- Prazo de pedido calculado pelas saídas do roteiro do coletor que atende o cliente
- Aprovação ou recusa, com motivo enviado ao cliente
- Foto da coleta como comprovante

**Roteiro e rotas**
- Importação da planilha de roteiro da agência direto pelo navegador
- Roteiro fixo da semana por coletor: saídas, horários, veículo e ordem das paradas
- Ordem das coletas do dia ajustável manualmente
- Rastreamento por GPS durante o dia de trabalho do coletor
- Mapa do trajeto ajustado às ruas reais (map matching com OSRM)
- Imagem do trajeto do dia gerada automaticamente e guardada por 15 dias

**Gestão**
- Indicadores de coletas filtrados por dia, semana, mês ou ano
- Histórico de coletas
- Cadastro da frota com placa, tipo e status
- Gestão de usuários, aprovação de cadastros e convites para a equipe

**Comunicação e acesso**
- Chat por coleta (cliente com a equipe) e por coletor (coletor com a equipe)
- Notificações push para nova coleta, coleta aceita ou recusada e mensagem nova
- Cadastro com busca automática de endereço pelo CEP
- Recuperação de senha e de usuário
- PWA instalável no celular e no computador, responsivo e com tema escuro

## Tecnologias

- **Front-end:** React 18, React Router, Vite
- **Back-end:** Supabase (PostgreSQL, autenticação, Storage, Row Level Security e Edge Functions)
- **Mapas:** Leaflet, React Leaflet e OSRM
- **Notificações:** Web Push (VAPID) com Edge Function no Supabase
- **Planilhas:** SheetJS (xlsx)
- **Hospedagem:** Netlify, como PWA

---

## Rodando localmente

```bash
npm install
cp .env.example .env   # preencha com as credenciais do seu projeto Supabase
npm run dev
```

## Banco de dados

1. Crie um projeto no Supabase.
2. Rode `supabase/schema.sql` no SQL editor (cria tabelas, RLS e os
   gatilhos de push).
3. Crie três buckets no Storage: `fotos-coletas`, `fotos-perfil` e
   `prints-rotas` (públicos para leitura). Os prints de rota mais antigos
   que 15 dias são apagados sozinhos (ver `rotecheck_limpar_prints_antigos`
   em `schema.sql` — ative a extensão `pg_cron` pra isso rodar todo dia
   automaticamente, senão a limpeza só acontece quando um gerente abre a
   aba Mapa).
4. Configure a URL da Edge Function e a service role key como settings do
   banco (instruções no fim do `schema.sql`).

## Push notifications

Os gatilhos já estão ligados nesta versão:

- **Nova coleta** → avisa todo gerente e despachante.
- **Coleta aceita** → avisa o cliente (com o nome do coletor, se já
  definido).
- **Coleta recusada** → avisa o cliente, com o motivo.
- **Mensagem nova no chat** → se foi o cliente que mandou, avisa todo
  gerente e despachante; se foi despachante/gerente, avisa o cliente dono
  da coleta.

Para funcionar de ponta a ponta:

1. Gere as chaves VAPID:
   ```bash
   npx web-push generate-vapid-keys
   ```
2. Coloque a chave pública em `VITE_VAPID_PUBLIC_KEY` (frontend) e em
   `VAPID_PUBLIC_KEY` como secret da função `send-push`.
3. Coloque a chave privada **só** como secret da função (nunca no
   frontend):
   ```bash
   supabase secrets set VAPID_PRIVATE_KEY=... VAPID_PUBLIC_KEY=... VAPID_SUBJECT=mailto:voce@dominio.com
   ```
4. Faça o deploy da função:
   ```bash
   supabase functions deploy send-push
   ```
5. No banco, aponte os triggers para a função (ver comentário final do
   `schema.sql`).

Depois disso, qualquer INSERT/UPDATE relevante nas tabelas `coletas` e
`mensagens` já dispara o push automaticamente — não precisa chamar nada
manualmente do frontend.

## Build de produção

```bash
npm run build
```

Gera a pasta `dist/`, pronta para publicar no Netlify (ou qualquer
hospedagem estática).

---

Desenvolvido por **Felipe Segantin** · [LinkedIn](https://linkedin.com/in/felipe-segantin-8b5599410) · [GitHub](https://github.com/FelipeSegantin)
