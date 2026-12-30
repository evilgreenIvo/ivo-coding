# Créditos e licenças

O IVO CODING usa partes feitas por outras pessoas. Cada uma continua com a sua própria licença, e os direitos são dos seus autores. O texto das licenças está em [terceiros/licencas](terceiros/licencas), e o código-fonte das partes GPL e LGPL está em [terceiros/fontes](terceiros/fontes).

## Linux e terminal

| Parte | Para que serve | Licença | Código-fonte |
|---|---|---|---|
| [PRoot](https://github.com/termux/proot) 5.1.107.102, da STMicroelectronics e do Termux | Rodar o Linux sem root | [GPL-2.0](terceiros/licencas/GPL-2.0.txt) | [proot-5.1.107.102.zip](terceiros/fontes/proot-5.1.107.102.zip) |
| [talloc](https://talloc.samba.org) 2.5.0, de Andrew Tridgell, Stefan Metzmacher e equipe do Samba | Memória do PRoot | [LGPL-3.0](terceiros/licencas/LGPL-3.0.txt) ou mais nova (complementa a [GPL-3.0](terceiros/licencas/GPL-3.0.txt)) | [talloc-2.5.0.tar.gz](terceiros/fontes/talloc-2.5.0.tar.gz) |
| [libandroid-shmem](https://github.com/termux/libandroid-shmem) 0.7, de Sergii Pylypenko e do Termux | Memória compartilhada do PRoot | [BSD 3-Clause](terceiros/licencas/BSD-3-libandroid-shmem.txt) | [libandroid-shmem-0.7.tar.gz](terceiros/fontes/libandroid-shmem-0.7.tar.gz) |
| [terminal-view e terminal-emulator](https://github.com/termux/termux-app/tree/v0.118.2) 0.118.2, do Termux, com base no Terminal Emulator for Android | A tela do terminal | [Apache 2.0](terceiros/licencas/Apache-2.0.txt) | [termux-app v0.118.2](https://github.com/termux/termux-app/tree/v0.118.2) |

Os programas do PRoot, a talloc e a libandroid-shmem são os arquivos dos pacotes oficiais do Termux para aarch64, sem nenhuma alteração no conteúdo. No app eles só mudam de nome: `bin/proot` vira `libproot.so` e `libexec/proot/loader` vira `libproot_loader.so`. As [receitas de compilação do Termux](terceiros/fontes/receitas-termux) vão junto com o código-fonte.

A `libtermux.so`, do terminal-emulator, foi recompilada a partir do código do Termux com alinhamento de 16 KB. O código não foi alterado.

O Ubuntu não vem dentro do app: ele é baixado de `cdimage.ubuntu.com` quando você toca em Instalar, e cada programa dele tem a sua própria licença. Ubuntu é marca da Canonical. O IVO CODING não tem ligação com a Canonical nem com o Termux.

O OpenCode (licença MIT, github.com/anomalyco/opencode) também não vem dentro do app: só é baixado, do GitHub oficial, se você ligar ele em Config. O IVO CODING não é feito pelo OpenCode nem tem ligação com ele.

A Godot (licença MIT, godotengine.org) também não vem dentro do app: só é baixada, do GitHub oficial, quando você usa um projeto dela. Os jogos que você gerar levam a Godot dentro. O IVO CODING não é feito pela Godot Foundation nem tem ligação com ela.

Para compilar projetos com Gradle, o app baixa, só quando precisa: o Android SDK, do Google, com os termos que você aceita na tela (developer.android.com/studio/terms); o aapt2, o aidl e o zipalign para aarch64, do projeto android-sdk-tools de lzhiyong (Apache-2.0); e as bibliotecas do Android NDK, do projeto termux-ndk de lzhiyong. Nada disso vem dentro do app. Android é marca do Google. O IVO CODING não tem ligação com o Google.

## Editor de código

| Parte | Para que serve | Licença | Código-fonte |
|---|---|---|---|
| [Sora Editor](https://github.com/Rosemoe/sora-editor) 0.24.4 (editor e language-textmate), de Rosemoe | O editor de código | [LGPL-2.1](terceiros/licencas/LGPL-2.1.txt) | [sora-editor-0.24.4-fonte.zip](terceiros/fontes/sora-editor-0.24.4-fonte.zip) (os módulos usados; o projeto completo está no [GitHub](https://github.com/Rosemoe/sora-editor/tree/0.24.4)) |
| [TM4E](https://github.com/eclipse-tm4e/tm4e), da Eclipse, dentro do language-textmate | Cores de código | [EPL-2.0](terceiros/licencas/EPL-2.0.txt) | vai junto com o Sora Editor |
| [JDT annotation](https://github.com/eclipse-jdt/eclipse.jdt.core) 2.4.100, da Eclipse | Usado pelo TM4E | [EPL-2.0](terceiros/licencas/EPL-2.0.txt) | [GitHub](https://github.com/eclipse-jdt/eclipse.jdt.core) |
| [Joni](https://github.com/jruby/joni) 2.2.6, do JRuby | Expressões regulares | [MIT](terceiros/licencas/MIT-joni.txt) | [GitHub](https://github.com/jruby/joni) |
| [JCodings](https://github.com/jruby/jcodings) 1.0.63, do JRuby | Codificações de texto | [MIT](terceiros/licencas/MIT-jcodings.txt) | [GitHub](https://github.com/jruby/jcodings) |
| Gramáticas do [VS Code](https://github.com/microsoft/vscode), da Microsoft | Cores por linguagem | [MIT](terceiros/licencas/LICENSE-vscode-grammars.txt) | [GitHub](https://github.com/microsoft/vscode) |
| Gramáticas do [godot-vscode-plugin](https://github.com/godotengine/godot-vscode-plugin) 2.7.1, da comunidade da Godot, com uma regra do GDScript reescrita para o Sora Editor | Cores do código da Godot | [MIT](terceiros/licencas/LICENSE-godot-vscode-plugin.txt) | [GitHub](https://github.com/godotengine/godot-vscode-plugin) |

## Bibliotecas

| Parte | Licença |
|---|---|
| [AndroidX e Jetpack Compose](https://developer.android.com/jetpack/androidx), do Google | [Apache 2.0](terceiros/licencas/Apache-2.0.txt) |
| [Kotlin e kotlinx.coroutines](https://github.com/JetBrains/kotlin), da JetBrains | [Apache 2.0](terceiros/licencas/Apache-2.0.txt) |
| [OkHttp e Okio](https://github.com/square/okhttp), da Square | [Apache 2.0](terceiros/licencas/Apache-2.0.txt) |
| [Commons Compress, Codec, IO e Lang](https://commons.apache.org), da Apache Software Foundation | [Apache 2.0](terceiros/licencas/Apache-2.0.txt) |
| [Gson](https://github.com/google/gson) e [Error Prone annotations](https://github.com/google/error-prone), do Google | [Apache 2.0](terceiros/licencas/Apache-2.0.txt) |
| [SnakeYAML Engine](https://bitbucket.org/snakeyaml/snakeyaml-engine) | [Apache 2.0](terceiros/licencas/Apache-2.0.txt) |
| [desugar_jdk_libs](https://github.com/google/desugar_jdk_libs) 2.1.5, do Google e do OpenJDK | [GPL-2.0 com Classpath Exception](terceiros/licencas/GPL-2.0-com-Classpath-Exception.txt) |

## Fontes e ícones

| Parte | Licença |
|---|---|
| [Barlow](https://github.com/jpt/barlow), do Barlow Project | [SIL Open Font License 1.1](terceiros/licencas/LICENSE-Barlow.txt) |
| [JetBrains Mono](https://github.com/JetBrains/JetBrainsMono), da JetBrains | [SIL Open Font License 1.1](terceiros/licencas/LICENSE-JetBrainsMono.txt) |
| [Material Icons](https://github.com/google/material-design-icons), do Google | [Apache 2.0](terceiros/licencas/LICENSE-Fonts-Apache.txt) |

## Serviços de IA

O app conversa com serviços de terceiros, como OpenRouter, NVIDIA, Google Gemini, Groq, Cerebras, Mistral e Kilo. Os nomes e as marcas são dos seus donos, e o uso segue os termos de cada um. O IVO CODING não tem ligação com eles.

Este arquivo fala só das partes de terceiros. Se você é autor de alguma delas e notou algo errado ou faltando, abra uma [issue](../../issues).
