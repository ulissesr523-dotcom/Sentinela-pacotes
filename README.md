# Sentinela (beta)

> **Em desenvolvimento.** Esta é uma versão **beta**: pode ter falhas e mudar sem aviso. Não recomendada ainda para uso em produção.

Plataforma de videomonitoramento e segurança: câmeras, controle de acesso, rastreamento de veículos e monitoramento de rede.

## Instalar (Ubuntu 24.04 ou mais novo, 64 bits)

Cadastre o endereço, uma vez só:

```bash
sudo curl -fsSL -o /etc/apt/sources.list.d/sentinela.sources https://github.com/ulissesr523-dotcom/Sentinela-pacotes/releases/latest/download/sentinela.sources
```

Instale:

```bash
sudo apt update && sudo apt install sentinela
```

Só o programa de computador: `sudo apt install sentinela-desktop`.

## Atualizar

```bash
sudo apt update && sudo apt upgrade
```

O código-fonte não faz parte deste repositório.
