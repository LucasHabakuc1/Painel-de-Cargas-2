# Painel de Cargas (MOV370)

Painel para acompanhar as cargas do MOV370 por etapa, turno e grupo de separação. Carrega o TXT do sistema e mostra na hora o que falta separar, conferir e carregar.

- Etapas: falta separar, em separação, falta conferir, em conferência, carga pronta e em viagem
- Filtros por data, turno e um ou mais grupos de separação
- Matriz etapa × turno e peso bruto por grupo
- Peso das ondas: total informado, pronto e o que falta terminar
- Troca de placa, exclusão de grupo ou placa (com restaurar) e alteração em lote
- Aceita vários TXT de uma vez

## Abrir online

https://lucashabakuc1.github.io/Painel-de-Cargas-2/

## Como usar no computador

1. Baixe em **Code → Download ZIP** e extraia.
2. Abra o `index.html` no navegador.
3. Clique em **Carregar TXT** e escolha o arquivo do MOV370.

O TXT é lido no próprio navegador. As marcações (etapa, turno, ondas) ficam salvas só no navegador de quem usa; nesta versão elas não são compartilhadas entre pessoas. Os dados de exemplo são fictícios.
O `.gitignore` bloqueia TXT, PDF e planilhas, para nenhum arquivo da empresa entrar aqui por engano.
