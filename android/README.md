# Nexo para Android

Este projeto empacota o Nexo publicado em um aplicativo Android WebView. O login, os dados e a sincronização continuam usando o serviço online do Nexo; é necessária conexão com a internet.

## Gerar o APK

O workflow `.github/workflows/android-apk.yml` monta um APK de teste e publica o arquivo em uma release do GitHub. O APK é assinado automaticamente com a chave de depuração do Android. Para instalar uma atualização assinada por outra chave, será necessário desinstalar a versão anterior.

O app permite abrir links externos (por exemplo, WhatsApp), selecionar arquivos e navegar para trás dentro do Nexo.
