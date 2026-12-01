# Robô Cobranças de Clientes

Robô que busca os títulos em aberto no sistema da empresa, calcula o valor atualizado de cada um e envia a mensagem de cobrança certa para cada cliente, todos os dias.

## O problema

No contas a receber, a cobrança costuma ser feita à mão: alguém exporta os títulos vencidos do sistema, calcula atraso, multa e juros numa planilha e manda e-mail cliente por cliente.

Esse processo é lento e sujeito a erros. Um cliente é cobrado duas vezes, outro nunca é cobrado, e ninguém sabe ao certo quem já recebeu qual aviso.

## A solução

O robô segue uma **régua de cobrança**: uma sequência de mensagens enviadas conforme os dias de atraso.

| Etapa | Quando | Mensagem |
|---|---|---|
| Lembrete | 3 dias antes do vencimento | Aviso de que o boleto vence em breve |
| Cobrança 1 | 1 dia após o vencimento | Aviso amigável, com o valor atualizado |
| Cobrança 2 | 7 dias após | Aviso firme |
| Cobrança 3 | 15 dias após | Proposta de negociação |
| Aviso final | 30 dias após | Último aviso antes do jurídico |

- **Valor atualizado:** multa de 2% (teto do Código de Defesa do Consumidor) mais juros de 1% ao mês, proporcionais aos dias de atraso.
- **Sem cobrança repetida:** o robô guarda o histórico de envios, e o mesmo título nunca recebe a mesma etapa duas vezes.

## Status

🚧 Em desenvolvimento.

A próxima versão (v0.1.0) faz o login no sistema e exporta os títulos em aberto.
