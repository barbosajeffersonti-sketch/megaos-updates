# MegaOS — repositório oficial de atualizações

Repositório público de atualizações do **MegaOS**, distribuição Linux leve
para cibersegurança baseada em Debian 12, feita para hardware modesto
(Dell Latitude E4310, 4 GB de RAM).

Público para baixar, fechado para publicar, assinado para confiar: qualquer
pessoa pode ver e baixar os pacotes, mas o MegaOS só instala o que tiver
assinatura oficial válida e SHA256 conferido.

## Como funciona

1. O programa **Atualizar o MegaOS** (`megaos-updater`), instalado no
   sistema, baixa `manifest.json` e `manifest.json.sig` deste repositório.
2. Ele verifica a assinatura OpenPGP do manifesto com a chave pública do
   MegaOS instalada no sistema. Sem assinatura válida, nada é instalado.
3. O manifesto assinado lista cada pacote `.deb` com versão, tamanho e
   SHA256. Cada pacote baixado só é instalado se o SHA256 conferir
   exatamente. Pacote adulterado ou corrompido é recusado.
4. A instalação é feita com `apt`, sem reinstalar o sistema, com log em
   `/var/log/megaos-updater.log`.

Proteções: número de sequência no manifesto (o sistema recusa manifesto
mais antigo que o último aceito), trava contra execução duplicada e estado
local em `/var/lib/megaos-updater/estado.json`.

## Estrutura

| Arquivo | O que é |
|---|---|
| `manifest.json` | Índice assinado das atualizações (pacotes, versões, SHA256) |
| `manifest.json.sig` | Assinatura OpenPGP destacada do manifesto |
| `megaos-archive-keyring.gpg` | Chave pública oficial (formato binário, p/ `gpgv`) |
| `megaos-archive-keyring.asc` | A mesma chave pública, em texto |
| `packages/*.deb` | Pacotes de atualização do MegaOS |

## Chave pública oficial

```
MegaOS Atualizacoes <megaos-updates@localhost>
Fingerprint: 7D7D 9EE1 3929 58B4 C217 71CE 1899 4C55 72BD 0F98
```

A chave **privada** de assinatura nunca fica neste repositório; ela fica
somente com o mantenedor. Quem baixar daqui não consegue falsificar uma
atualização aceita pelo MegaOS.

## Ativar num MegaOS já instalado (ex.: 1.5)

Rode uma única vez o ativador `ativar-atualizacoes-megaos` entregue pelo
mantenedor:

```bash
sudo bash ativar-atualizacoes-megaos
```

Ele instala o atualizador, a chave pública e o ícone
**Atualizar o MegaOS**. Depois disso, atualizar é abrir esse ícone ou
rodar `sudo megaos-updater atualizar`.
