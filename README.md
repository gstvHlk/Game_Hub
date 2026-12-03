# 🎮 Game Hub

Este é o meu app de catálogo de jogos gratuitos, feito em Flutter com GetX para a atividade avaliativa de Desenvolvimento Mobile. Todos os dados vêm da API pública FreeToGame.

🔗 Acesse o app aqui: https://gstvhlk.github.io/Game_Hub/

## 👤 Identificação


| **Aluno** | Gustavo H. da S. Holek |
| **Curso** | Análise e Desenvolvimento de Sistemas — UniSENAI Chapecó/SC |
| Desenvolvimento Mobile — Flutter |
Repositório GitHub: https://github.com/gstvHlk/Game_Hub
GitHub Pages: https://gstvhlk.github.io/Game_Hub/

## ✅ Funcionalidades
Quando o app abre, ele busca a lista de jogos na API (GET /games) e mostra tudo numa grade, com a capa, o nome, o gênero e a plataforma de cada jogo. A grade se ajusta ao tamanho da tela, então funciona bem no computador e no celular.

No topo da tela tem um campo de busca. Ele filtra os jogos pelo nome enquanto você digita, sem diferenciar letras maiúsculas e minúsculas. Também dá para abrir os filtros e escolher a plataforma (Windows ou navegador), a categoria (Shooter, MMORPG, Strategy, Racing e outras) e a ordenação (popularidade, ordem alfabética ou data de lançamento). Cada escolha faz uma nova requisição para a API, e também é possível combinar os filtros. Para voltar à lista completa, é só clicar em "Limpar filtros".

Ao clicar em um jogo, o app faz uma nova requisição (GET /game?id=ID) e abre a tela de detalhes. Ela mostra a descrição completa, a desenvolvedora, a publicadora, a data de lançamento, os requisitos mínimos (quando a API informa), algumas capturas de tela e um botão para acessar o jogo.

Também é possível montar uma lista de favoritos. O mesmo jogo não entra duas vezes na lista, porque a comparação é feita pelo ID, e a lista continua salva mesmo depois de fechar o app.

Se a internet cair ou a API der erro, o app não fecha. Ele mostra uma mensagem explicando o que aconteceu e um botão para tentar de novo. Quando uma busca não encontra nada, também aparece um aviso.

Coloquei alguns extras além do que foi pedido: modo claro/escuro, puxar a lista para baixo para atualizar, favoritos salvos com GetStorage e o carrossel de capturas de tela.

## Como organizei o código

Separei o projeto em camadas, para cada parte ter sua responsabilidade:

```
lib/
  models/        game_model.dart, game_detail_model.dart
  services/      game_service.dart (GetConnect), api_exception.dart
  controllers/   game_controller.dart, favorite_controller.dart, theme_controller.dart
  screens/       game_list_page.dart, game_detail_page.dart, favorite_page.dart
  components/    game_card.dart, game_image.dart, filter_bottom_sheet.dart,
                 state_views.dart, source_attribution.dart
  utils/         constants.dart, formatters.dart, feedback.dart, link_utils.dart, json_utils.dart
  theme/         app_theme.dart
  main.dart
```

## ▶️ Como executar

Pré-requisito: Flutter 3.29 ou superior (`flutter --version`).

```bash
flutter create .          # gera as pastas de plataforma (web/, windows/...) se ainda não existirem
flutter pub get
flutter run -d chrome     # executa no navegador
```

Testes: `flutter test`

## 🌐 Publicação  no GitHub Pages pelo comando:

```bash
flutter build web --base-href "/game_hub/"
```

O repositório já possui o workflow `.github/workflows/deploy.yml`, que gera e publica o `build/web` automaticamente a cada push na branch `main` (em **Settings → Pages**, selecione **Source: GitHub Actions**).

## 📡 API utlzada

- Base: `https://www.freetogame.com/api`
- Documentação: https://www.freetogame.com/api-doc
- Dados fornecidos por [FreeToGame.com](https://www.freetogame.com)
