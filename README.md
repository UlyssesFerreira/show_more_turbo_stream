# Show More

Pequeno projeto de exemplo para aprender e documentar como usar Turbo Streams em Rails para carregar “mais” itens (posts) dinamicamente.

Objetivo
- Demonstrar um fluxo simples de carregamento incremental usando Turbo Streams.
- Servir como referência rápida quando for reutilizar esse padrão em outros projetos.

Como rodar localmente (rápido)
1. Instale dependências e prepare o banco:
   - `bin/setup` (este script chama `bundle install` e `bin/rails db:prepare`)
2. Inicie o servidor de desenvolvimento:
   - `bin/dev` ou `bin/rails server`
3. Abra http://localhost:3000 e teste o botão "Show more" na index de posts.

Arquivos úteis para consultar
- [`PostsController#show_more`](app/controllers/posts_controller.rb)
- [app/views/posts/show_more.turbo_stream.erb](app/views/posts/show_more.turbo_stream.erb)
- [app/views/posts/index.html.erb](app/views/posts/index.html.erb)

Descrição rápida do fluxo
1. A página inicial carrega os primeiros posts (`index`).
2. O link "Show more" aponta para a rota `show_more` com `data: { turbo_stream: true }`.
3. A ação [`PostsController#show_more`](app/controllers/posts_controller.rb) busca a próxima página e responde com [app/views/posts/show_more.turbo_stream.erb](app/views/posts/show_more.turbo_stream.erb), que usa `turbo_stream.append` / `turbo_stream.update` para inserir os novos posts na página sem reload.

Este repositório é propositalmente simples — ideal para consulta rápida quando precisar reaplicar o padrão de carregamento incremental com Turbo Streams.
