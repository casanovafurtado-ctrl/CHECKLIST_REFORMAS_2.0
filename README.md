# Checklist de Reformas — DURAR

Projeto estático pronto para deploy no Vercel.

## Como publicar no Vercel

1. Acesse vercel.com e clique em Add New Project.
2. Envie esta pasta ou suba os arquivos para um repositório no GitHub.
3. Configure como projeto estático. Não precisa de build command.
4. O arquivo principal precisa permanecer com o nome `index.html`.

## Privacidade dos dados

Este app salva os checklists no `localStorage` do navegador. Ou seja:
- cada usuário vê apenas os dados salvos no próprio celular/computador;
- os dados não ficam disponíveis para todos;
- os dados não ficam salvos em banco de dados externo;
- se o usuário limpar o navegador, trocar de aparelho ou usar aba anônima, pode perder os dados.

Para login, sincronização entre aparelhos ou painel administrativo, será necessário adicionar backend/banco de dados.
