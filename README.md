# Clash Royale AI Coach — Android MVP 0.1

Primeira base do aplicativo Android, em Kotlin + Jetpack Compose.

## O que já existe
- Interface inicial com painel, decks e treino.
- Navegação entre telas.
- Solicitação explícita do Android para compartilhar a tela.
- Serviço em primeiro plano para manter a sessão de captura autorizada.
- Interface preparada para receber status, coleção e relatórios.

## O que ainda NÃO existe
- Reconhecimento automático das cartas ou do estado da arena.
- Análise por IA em tempo real.
- Integração com a API oficial da Supercell.
- Cadastro persistente da coleção e histórico.
- APK compilado.

Esta versão não controla o Clash Royale, não toca na tela, não joga partidas e não automatiza ações. A captura é iniciada somente após consentimento do usuário no diálogo do Android.

## Como abrir
1. Instale o Android Studio (versão recente).
2. Abra a pasta `ClashRoyaleAICoach`.
3. Aguarde a sincronização do Gradle.
4. Conecte um Android ou use um emulador.
5. Execute o app pelo botão Run.

## Próximos marcos
1. Implementar captura de frames com `VirtualDisplay` + `ImageReader`.
2. Adicionar processamento local para detectar arena, cartas e elixir.
3. Criar backend seguro para análise multimodal (sem colocar chaves secretas no APK).
4. Adicionar cadastro de cartas, decks e histórico.
5. Consultar a API oficial da Supercell quando houver token e acesso configurados.

## Segurança e privacidade
- Não solicite nem armazene senha ou Supercell ID.
- Não envie frames para servidor sem consentimento claro.
- Não implemente automação de toques, scripts ou controle do jogo.
