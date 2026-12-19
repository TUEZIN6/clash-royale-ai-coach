# Como compilar o APK usando somente o Galaxy A15 5G

## Você vai precisar
- Navegador do celular.
- Conta GitHub gratuita.
- O arquivo ZIP deste projeto.

## Passos
1. Abra https://github.com/ e crie uma conta ou entre.
2. Toque em `+` e escolha `New repository`.
3. Nome: `clash-royale-ai-coach`. Marque `Public` ou `Private` e crie.
4. No repositório, use `Add file` > `Upload files`.
5. Extraia o ZIP no celular usando Meus Arquivos ou outro gerenciador.
6. Envie o conteúdo da pasta do projeto para a raiz do repositório. Ative a opção para mostrar arquivos ocultos para incluir `.github/workflows/android.yml`.
7. Faça commit na branch `main`.
8. Abra a aba `Actions`. O fluxo `Build Android APK` deverá iniciar.
9. Quando terminar com sucesso, abra a execução e baixe o artefato `ClashRoyale-AI-Coach-debug`.
10. Extraia o artefato e instale `app-debug.apk`. Talvez seja necessário permitir instalação pelo navegador/gerenciador de arquivos.

## Observações
- Esta compilação é um APK de depuração, não uma versão publicada na Play Store.
- O projeto é um protótipo: a captura de tela solicita consentimento do Android, mas ainda não processa os frames nem oferece análise visual por IA.
- Não compartilhe senhas, Supercell ID ou tokens da API em arquivos públicos.
- Para manter o repositório privado, escolha `Private` ao criá-lo.

## Se o GitHub não iniciar a compilação
Abra `Actions`, selecione `Build Android APK` e toque em `Run workflow`. Se aparecer erro, copie o texto do erro para que possamos corrigir.
