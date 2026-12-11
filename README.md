[README.md](https://github.com/user-attachments/files/36230062/README.md)
# para-desistalar-programas-do-linux# Programas Linux

Uma aplicação gráfica para consultar e organizar pacotes Linux. O **Programas Linux** reúne os itens encontrados pelos gerenciadores de pacotes compatíveis, permite pesquisar e separar os resultados por categoria, mostra o espaço da partição pessoal e oferece ações de remoção e limpeza temporária com confirmação.

![Captura de tela do Programas Linux mostrando filtros, pesquisa, armazenamento e lista de pacotes](imagens/programas-linux.jpg)<img width="1014" height="731" alt="Captura de tela de 2026-12-11 12-43-19" src="https://github.com/user-attachments/assets/d7b440a5-df21-4a52-af5b-92d51fd031b0" />


*Na imagem: filtros de programas do sistema, instalados pelo usuário e arquivos temporários; campo de pesquisa; painel de armazenamento; e lista com nome, grupo, gerenciador, identificador e versão.*

> **Projeto em desenvolvimento.** A integração com um gerenciador não significa que todas as distribuições ou versões foram testadas. Teste na sua distribuição antes de confiar em operações de remoção.

## O que o programa pode fazer

- Consultar pacotes registrados em **APT/dpkg, RPM, Pacman, Snap e Flatpak**.
- Exibir filtros para **Todos**, **Programas do sistema**, **Instalados pelo usuário** e **Arquivos temporários**.
- Pesquisar por nome, identificador do pacote ou versão.
- Mostrar ícones associados a aplicativos quando consegue encontrá-los; itens sem ícone usam um símbolo genérico.
- Mostrar o espaço usado, livre e total no sistema de arquivos que contém a pasta pessoal.
- Tentar desinstalar um pacote selecionado, após confirmação, usando o gerenciador correspondente.
- Localizar alguns arquivos temporários antigos do usuário e, depois de uma confirmação, tentar apagá-los.

## Como funciona “Instalados pelo usuário”

Essa categoria usa os metadados do gerenciador para identificar pacotes marcados como instalados manualmente. Isso inclui pacotes instalados pelo terminal e, quando os metadados permitem identificar, por ferramentas gráficas. **Não significa que sejam exclusivos da conta pessoal:** pacotes manuais podem estar instalados para todo o sistema.

- **APT/dpkg:** usa os pacotes indicados por `apt-mark showmanual`.
- **Pacman:** usa os pacotes explícitos indicados por `pacman -Qe`.
- **RPM:** tenta usar `dnf repoquery --userinstalled`; sem essa informação, a separação pode ficar incompleta.
- **Flatpak:** distingue instalações por usuário das instalações do sistema.
- **Snap:** os pacotes detectados são listados como instalados no sistema.

Atalhos locais sem um pacote reconhecido não são tratados como programas desinstaláveis. Pacotes essenciais identificados pelo APT permanecem protegidos. A remoção de pacotes compartilhados pode afetar outros programas; confira sempre a confirmação e a operação que o gerenciador do Linux apresentar.

## Sistemas e gerenciadores

O alvo é **Linux de desktop com ambiente gráfico**, Python 3 e Tkinter. O código reconhece os seguintes gerenciadores:

| Família / exemplos | Integração de pacotes |
|---|---|
| Debian, Ubuntu, Linux Mint e derivadas | APT/dpkg |
| Fedora e sistemas com RPM | RPM; a classificação manual depende da disponibilidade do DNF |
| Arch Linux, Manjaro e derivadas | Pacman |
| Distribuições com Snap instalado | Snap |
| Distribuições com Flatpak instalado | Flatpak |

A lista descreve integrações previstas no código, não uma certificação de todas as distribuições e versões. Não há suporte específico implementado para gerenciadores como Nix, Guix, apk, xbps ou Portage. Sistemas sem sessão gráfica não são o alvo.

## Requisitos

- Linux com sessão gráfica funcional.
- **Python 3.9 ou mais recente** e **Tkinter** instalado para esse mesmo Python.
- Um dos gerenciadores compatíveis para listar ou remover pacotes.
- Para remover pacotes do sistema, um agente de autorização gráfica, normalmente `pkexec`, e as permissões exigidas pela distribuição.

O aplicativo **não é um binário independente**: depende do Python, do Tkinter e dos gerenciadores presentes no computador. Não o execute com `sudo`; abra-o na sessão do seu usuário.

## Instalação e execução

### 1. Instale Python 3 e Tkinter

Se já estiverem instalados, pule esta etapa. No terminal, use o comando correspondente:

**Debian, Ubuntu, Linux Mint e derivadas:**

```sh
sudo apt update
sudo apt install python3 python3-tk
```

**Fedora:**

```sh
sudo dnf install python3 python3-tkinter
```

**Arch Linux e derivadas:**

```sh
sudo pacman -S python tk
```

**openSUSE:**

```sh
sudo zypper install python3 python3-tk
```

Em outra distribuição, instale Python 3 e o pacote Tkinter usando os repositórios oficiais. Para verificar se o Tkinter está disponível:

```sh
python3 -c 'import tkinter; print("Tkinter OK")'
```

### 2. Baixe e extraia os arquivos

Baixe o ZIP de lançamento ou o ZIP do repositório e extraia-o. Abra um terminal **na pasta que contém `Instalar-e-Abrir.sh` e `programas_linux.py`**.

### 3. Instale e abra

Execute o instalador:

```sh
sh Instalar-e-Abrir.sh
```

O script copia o aplicativo para `~/.local/opt/ProgramasLinux`, cria um atalho no menu do usuário e abre o programa. Se o Tkinter estiver ausente, pode oferecer a instalação automática em sistemas que usam APT, DNF, Pacman ou Zypper. Leia o pedido de senha e confirme apenas se quiser instalar o pacote indicado.

Depois, abra **Programas Linux** pelo menu de aplicativos. Para iniciá-lo pelo terminal após a instalação:

```sh
~/.local/opt/ProgramasLinux/Iniciar.sh
```

### Execução direta sem instalar

Se Python 3 e Tkinter já estiverem instalados, entre na pasta do projeto e execute:

```sh
python3 programas_linux.py
```

O programa deve ser aberto numa sessão gráfica normal, sem `sudo`. A autenticação de administrador só poderá ser solicitada pelo sistema durante a remoção de um pacote que exija privilégios.

### Atualizar ou remover o aplicativo

Para atualizar, extraia a nova versão e rode novamente `sh Instalar-e-Abrir.sh`; depois feche e abra o programa.

Para remover apenas os arquivos e o atalho do Programas Linux do perfil atual:

```sh
rm -rf "$HOME/.local/opt/ProgramasLinux"
rm -f "$HOME/.local/share/applications/programas-linux.desktop"
```

Isso **não** desinstala pacotes Linux gerenciados pelo APT, DNF/RPM, Pacman, Snap ou Flatpak.

## Armazenamento

O painel mostra o espaço usado, livre e total do sistema de arquivos onde está a pasta pessoal. Ele não é uma análise de todos os discos e partições conectados ao computador.

## Arquivos temporários

A limpeza é limitada a arquivos antigos que pertençam ao usuário atual nos locais verificados: `/tmp` (mais de 7 dias), `/var/tmp` (mais de 30 dias), miniaturas antigas em `~/.cache/thumbnails` (mais de 30 dias) e `TMPDIR`, se estiver dentro da pasta pessoal.

A limpeza pede confirmação e tenta apagar apenas arquivos regulares elegíveis. Não varre todo o disco, não remove pastas inteiras, não deve seguir links simbólicos nem apagar arquivos recentes ou pertencentes a outros usuários. Alguns itens podem não ser encontrados, estar em uso ou não poder ser removidos por falta de permissão.

## O que o programa não faz

- Não garante compatibilidade com todas as distribuições, versões, ambientes gráficos ou arquiteturas.
- Não lista necessariamente programas portáteis, instalações manuais fora dos gerenciadores, ambientes Python/Node isolados ou aplicativos sem registro no gerenciador reconhecido.
- Não consegue garantir uma classificação perfeita entre “sistema” e “usuário”; depende dos metadados que o gerenciador fornece.
- Não garante um ícone ou nome amigável para cada pacote.
- Não mostra o armazenamento de todos os discos.
- Não apaga todos os temporários do computador nem substitui as ferramentas de manutenção da distribuição.
- Não faz backup, não restaura pacotes e não pode ignorar proteções, permissões ou dependências impostas pelo sistema.
- Não garante que uma remoção será concluída: o gerenciador pode recusar a operação ou solicitar autenticação.

## Solução de problemas

- **`python3` não encontrado:** instale Python 3 pelos repositórios da distribuição.
- **`No module named tkinter`, `_tkinter` ou biblioteca Tk ausente:** instale o pacote Tkinter correspondente e repita o teste acima.
- **A lista parece incompleta:** confirme se o programa foi instalado por um gerenciador compatível; aplicativos portáteis ou copiados manualmente podem não aparecer.
- **A remoção não inicia:** use uma sessão gráfica com agente de autenticação configurado. O gerenciador pode bloquear a operação por permissões, dependências ou políticas do sistema.
- **O atalho não aparece:** tente abrir pelo terminal usando `~/.local/opt/ProgramasLinux/Iniciar.sh` para consultar possíveis mensagens.

## Testes

Antes de considerar uma distribuição compatível, teste nela a instalação, a abertura da janela, a leitura dos pacotes, a apresentação do armazenamento e o fluxo de confirmação. A remoção e a limpeza também precisam ser validadas no sistema de destino; não assuma que passaram por teste só porque o gerenciador correspondente aparece nesta documentação.

## Licença

Adicione um arquivo de licença ao repositório antes de distribuir o projeto. Este README não declara uma licença que ainda não tenha sido escolhida.
