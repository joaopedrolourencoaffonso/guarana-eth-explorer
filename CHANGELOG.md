# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## 1.0.0 - 21-11-2026

### Added

- Versão básica com UI amigável e funções principais.

## 1.0.1 - 01-12-2026

### Added

- Corrige tamanho do título na página de detalhes de transação
- Adiciona links para os blocos no número dos blocos na página principal da aplicação.
- [`transactions.ejs`](./views/transactions.ejs) atualizado para que a página de transações atualiza as transações mais recentes automaticamente. Isso é feito chamando o nó a cada 1 segundo para conferir o novo bloco, resolvendo a [issue 1](https://github.com/joaopedrolourencoaffonso/guarana-eth-explorer/issues/1). Importante notar que isso não escala bem na mainnet, com centenas de transações por bloco, mas funciona em devnet. Talvez valha adicionar uma variável de ambiente que controle esse comportamento).

## 1.0.2 - 28-12-2026

### Added

- Adiciona variável de ambiente que controla o ritmo de atualização da página txs.

## 1.0.3 - 29-12-2026

### Added

- Adiciona página para verificar logs de um contrato inteligente.

## 2.0.0 - 31-12-2026

### Added

- Adiciona mensagem de "carregando" na página principal para evitar campos vazios que podem confundir o usuário.
- Começando a trabalhar em testes
