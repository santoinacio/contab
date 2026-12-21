# Contab

Atualizações automáticas do aplicativo Contab (versão para Windows, sem login).

Cada versão é publicada em **Releases** com o arquivo `Contab-sem-login-versao-<versão>.zip`.
O aplicativo (`Contab.vbs`) verifica esta página ao abrir e instala a versão nova sozinho,
sem mexer na pasta `data/` (onde ficam os dados das empresas).

## Como publicar uma versão nova

1. Coloque o zip em `versoes/` (nome `Contab-sem-login-versao-<versão>.zip`, com a mesma versão de `const VERSION` em `src/server.js`).
2. Troque `versao` e o nome do arquivo em `versao.json`.

Quando o Contab abre, lê `versao.json` e, se a versão for mais nova, baixa o zip e se atualiza.
