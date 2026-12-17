# Cocho Campo 1.4.0

## Android

[Baixar CochoCampo-1.4.0.apk](https://raw.githubusercontent.com/reprogenagenda-rgb/reprogen-sal-cocho-campo/main/downloads/CochoCampo-1.4.0.apk) · [Ver SHA-256](downloads/CochoCampo-1.4.0.apk.sha256)

Android 8 ou mais recente, com WebView atualizado. Abra o APK baixado e confirme a instalação. Entre com internet no primeiro acesso e permita a localização durante o uso. A versão Android possui armazenamento separado da versão web. Envie os lançamentos pendentes no navegador antes de mudar de versão.

Para recompilar no Windows, use JDK 21 no PATH e Python 3. Defina BUILD_TOOLS com o diretório do Android Build Tools 35, ANDROID_JAR com o caminho de platforms/android-35/android.jar, COCHO_STORE com o caminho do PKCS12 (alias cocho) e COCHO_PASSWORD com o caminho de um arquivo de senha privado. Execute python android/build.py. Mantenha a chave fora do repositório e incremente versionCode antes de distribuir uma atualização.

[Abra o Campo](https://reprogenagenda-rgb.github.io/reprogen-sal-cocho-campo/).

1. Conectado à internet, abra Login e informe chave da fazenda, usuário e PIN. O app baixa a base ao entrar.
2. Confira a base. Registre os lançamentos mesmo sem sinal.
3. Em Registros, use Enviar pendentes quando houver internet. Se a sessão expirar, entre com o mesmo usuário.
4. Após a confirmação de cochos na Central, atualize a base.

Não apague os dados do navegador com lançamentos pendentes. A fila fica no aparelho e pode ser exportada. Sair limpa a base e mantém a fila. Use um aparelho protegido.

O envio usa cocho_enviar no Supabase. As migrações e testes ficam no repositório da Central. O SDK supabase-js 2.89.0 está incluído em vendor.
Na tela Lançar, escolha o cocho, o produto e o peso. Use Salvar com GPS. O app tenta enviar ao recuperar a conexão e a cada minuto com o app aberto. Em Registros, confira a fila e use Enviar pendentes para tentar manualmente.
