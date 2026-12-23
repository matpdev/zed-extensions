# zed-extensions

Repositório pessoal de extensões do **Zed** com build automático via GitHub Actions e atualização automática na IDE (sem precisar instalar em modo dev).

## Extensões incluídas

| ID | Descrição | Repositório |
| :--- | :--- | :--- |
| `flutter` | Debugger Flutter (`flutter debug_adapter`), seletor de device, Hot Reload/Restart, reload ao salvar e DevTools | [`matpdev/zed-flutter`](https://github.com/matpdev/zed-flutter) |
| `dart-data-class` | Code actions (`Ctrl+.`) para data classes e extensions em Dart via `dart_data_class_lsp` | [`matpdev/zed-dart-data-class`](https://github.com/matpdev/zed-dart-data-class) |

## Como funciona

1. Ao adicionar ou atualizar uma extensão em [`extensions.toml`](extensions.toml) (ou via `workflow_dispatch` / schedule diário), o workflow [`.github/workflows/build.yml`](.github/workflows/build.yml) compila cada extensão para `wasm32-wasip2`.
2. Os pacotes `.tar.gz` são publicados na release `extensions` deste repositório e o arquivo [`index.json`](index.json) é atualizado na branch `main`.
3. O fork [`matpdev/zed`](https://github.com/matpdev/zed) (branch `custom`) lê `custom_extension_registries` (já configurado por padrão para este `index.json`), exibe as extensões na aba **Extensions** e verifica atualizações automaticamente.

## Como adicionar uma nova extensão

Adicione uma nova entrada em `extensions.toml`:

```toml
[minha-extensao]
repository = "https://github.com/matpdev/minha-extensao"
branch = "main"
```

E faça push na `main` (ou dispare o workflow manualmente na aba **Actions** do GitHub).
