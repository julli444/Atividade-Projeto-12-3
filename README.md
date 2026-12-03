# OrçaFácil — Painel de Despesas

Aplicação web para controle pessoal de despesas, desenvolvida com Vite, TypeScript, HTML, CSS e API REST em Express.

## Funcionalidades solicitadas
- Cadastro e login com validação de dados e senha protegida por hash.
- Sessão autenticada e rotas de despesas protegidas por token.
- Cadastro, listagem, edição e exclusão de despesas por usuário.
- Relatório por categoria e intervalo de datas, com quantidade, total e tabela.
- Persistência local em arquivo JSON.

## Melhorias adicionais desta versão
1. **Paginação da lista:** exibe cinco despesas por página para facilitar a navegação em listas maiores.
2. **Filtro por faixa de valor:** permite definir valor mínimo e máximo no relatório; quantidade, soma, tabela e gráfico acompanham o filtro.

## Executar
1. Instale Node.js 22 ou versão LTS recente.
2. Execute `npm install`.
3. Copie `.env.example` para `.env` e configure a chave JWT.
4. Execute `npm run dev`.
5. Para validar a compilação, execute `npm run build`.

## Estrutura
- `src/`: interface, validações e chamadas à API.
- `server/`: API Express, autenticação e persistência JSON.

Não inclua `node_modules`, `dist` ou dados locais de usuários na entrega.
