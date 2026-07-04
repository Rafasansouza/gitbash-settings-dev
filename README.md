# Configuração Profissional do Git Bash no Windows

Neste guia vou ensinar como configurar o **Git Bash no Windows** com uma experiência mais produtiva para desenvolvimento, incluindo:

- Prompt visual com **Oh My Posh**
- Autocomplete e sugestões com **ble.sh**
- Busca avançada no histórico com **fzf**
- Navegação inteligente entre pastas com **zoxide**
- Autocomplete para comandos Git
- Integração com **Windows Terminal**
- Integração com **VS Code**

---

## 1. Objetivo da configuração

A stack final será:

```text
Git Bash
├── Oh My Posh     → estética, tema e informações do terminal
├── ble.sh         → autocomplete, autosuggestion e syntax highlighting
├── fzf            → busca rápida no histórico, arquivos e diretórios
├── zoxide         → navegação inteligente entre projetos
└── git-completion → autocomplete para comandos, branches e opções do Git
```

---

## 2. Pré-requisitos

Antes de começar, instale:

- Git for Windows
- Windows Terminal
- Oh My Posh
- Uma Nerd Font

### Instalar Git

Baixe e instale:

```text
https://git-scm.com/download/win
```

Durante a instalação, pode manter as opções padrão.

---

### Instalar Windows Terminal

Abra o PowerShell como administrador e execute:

```powershell
winget install Microsoft.WindowsTerminal
```

---

### Instalar Oh My Posh

Caso ainda não tenha instalado:

```powershell
winget install JanDeDobbeleer.OhMyPosh
```

Verifique:

```bash
oh-my-posh version
```

---

### Instalar uma Nerd Font

Execute:

```powershell
oh-my-posh font install
```

Recomendação:

```text
Meslo
```

Depois, no Windows Terminal, configure a fonte do perfil como:

```text
MesloLGM Nerd Font
```

---

## 3. Instalar ferramentas de produtividade

Abra o PowerShell e execute:

```powershell
winget install fzf
winget install ajeetdsouza.zoxide
```

Verifique no Git Bash:

```bash
fzf --version
zoxide --version
```

---

## 4. Instalar ble.sh

Abra o Git Bash e execute:

```bash
cd ~
curl -L https://github.com/akinomyoga/ble.sh/releases/download/nightly/ble-nightly.tar.xz | tar xJf -
bash ble-nightly/ble.sh --install ~/.local/share
rm -rf ble-nightly
```

O `ble.sh` será instalado em:

```text
~/.local/share/blesh/ble.sh
```

---

## 5. Fazer backup das configurações atuais

Antes de alterar os arquivos do Bash, faça backup:

```bash
cp ~/.bashrc ~/.bashrc.backup.$(date +%Y%m%d_%H%M%S) 2>/dev/null || true
cp ~/.bash_profile ~/.bash_profile.backup.$(date +%Y%m%d_%H%M%S) 2>/dev/null || true
```

---

## 6. Configurar o `.bash_profile`

O `.bash_profile` é carregado quando o Bash abre como login shell.

Abra o arquivo:

```bash
nano ~/.bash_profile
```

Cole o conteúdo abaixo:

```bash
# ============================================================
# Git Bash Profile
# ============================================================

# Corrige variável USER no Git Bash/Windows
export USER="${USER:-${USERNAME:-$(id -un 2>/dev/null)}}"
export LOGNAME="${LOGNAME:-$USER}"

# Carrega ~/.bashrc
if [ -f ~/.bashrc ]; then
  source ~/.bashrc
fi
```

Salve:

```text
Ctrl + O
Enter
Ctrl + X
```

---

## 7. Configurar o `.bashrc`

O `.bashrc` contém as configurações principais do terminal.

Abra:

```bash
nano ~/.bashrc
```

Cole o conteúdo abaixo:

```bash
# ============================================================
# Git Bash Developer Setup
# Oh My Posh + fzf + zoxide + ble.sh
# ============================================================

# Corrige variável USER no Git Bash/Windows
export USER="${USER:-${USERNAME:-$(id -un 2>/dev/null)}}"
export LOGNAME="${LOGNAME:-$USER}"

# Só executa em shell interativo
case $- in
  *i*) ;;
    *) return;;
esac

# ============================================================
# Histórico do Bash
# ============================================================
export HISTSIZE=100000
export HISTFILESIZE=200000
export HISTCONTROL=ignoreboth:erasedups
shopt -s histappend

# Sincroniza histórico sem quebrar PROMPT_COMMAND de outras ferramentas
__prompt_history_sync() {
  history -a
  history -n
}

case ";${PROMPT_COMMAND:-};" in
  *";__prompt_history_sync;"*) ;;
  *)
    if [ -n "${PROMPT_COMMAND:-}" ]; then
      PROMPT_COMMAND="__prompt_history_sync; ${PROMPT_COMMAND}"
    else
      PROMPT_COMMAND="__prompt_history_sync"
    fi
    ;;
esac

# ============================================================
# Aliases úteis para desenvolvimento
# ============================================================
alias ll='ls -lah'
alias cls='clear'

# Git aliases
alias gs='git status'
alias ga='git add'
alias gc='git commit'
alias gp='git pull'
alias gpush='git push'
alias gco='git checkout'
alias gb='git branch'
alias gst='git stash'

# Navegação rápida
alias ..='cd ..'
alias ...='cd ../..'

# ============================================================
# Git autocomplete
# ============================================================
if [ -f /mingw64/share/git/completion/git-completion.bash ]; then
  source /mingw64/share/git/completion/git-completion.bash
fi

# ============================================================
# fzf - busca fuzzy no histórico, arquivos e diretórios
#
# Atalhos:
# Ctrl + R = buscar comandos antigos
# Ctrl + T = buscar arquivos
# Alt + C  = navegar entre diretórios
# ============================================================
if command -v fzf >/dev/null 2>&1; then
  eval "$(fzf --bash)"
fi

# ============================================================
# zoxide - cd inteligente
#
# Exemplo:
# z nome-da-pasta
# z cs-monitor
# z api
# ============================================================
if command -v zoxide >/dev/null 2>&1; then
  eval "$(zoxide init bash)"
fi

# ============================================================
# Oh My Posh - prompt visual
#
# Para trocar o tema, altere o arquivo abaixo.
# Exemplo:
# jandedobbeleer.omp.json
# atomic.omp.json
# powerlevel10k_rainbow.omp.json
# ============================================================
if command -v oh-my-posh >/dev/null 2>&1; then
  eval "$(oh-my-posh init bash --config "$POSH_THEMES_PATH/jandedobbeleer.omp.json")"
fi

# ============================================================
# ble.sh - autocomplete, autosuggestion e syntax highlighting
#
# Deve ficar no final do arquivo.
# ============================================================
if [ -f ~/.local/share/blesh/ble.sh ]; then
  source -- ~/.local/share/blesh/ble.sh
fi
```

Salve:

```text
Ctrl + O
Enter
Ctrl + X
```

Depois recarregue:

```bash
source ~/.bashrc
```

---

## 8. Configurar Git Bash no Windows Terminal

Caso o Git Bash não apareça automaticamente no Windows Terminal, adicione manualmente.

Abra:

```text
Windows Terminal > Settings > Add a new profile > New empty profile
```

Configure:

### Name

```text
Git Bash
```

### Command line

```text
C:\Program Files\Git\bin\bash.exe --login -i
```

### Starting directory

```text
%USERPROFILE%
```

### Icon

```text
C:\Program Files\Git\mingw64\share\git\git-for-windows.ico
```

### Font face

```text
MesloLGM Nerd Font
```

Depois clique em **Save**.

---

## 9. Definir Git Bash como terminal padrão

No Windows Terminal:

```text
Settings > Startup > Default profile > Git Bash > Save
```

Agora, sempre que abrir o Windows Terminal, ele abrirá diretamente no Git Bash.

---

## 10. Configurar Git Bash no VS Code

Abra o VS Code.

Vá em:

```text
Ctrl + Shift + P
Preferences: Open User Settings (JSON)
```

Adicione ou ajuste:

```json
{
  "terminal.integrated.profiles.windows": {
    "Git Bash": {
      "path": "C:\\Program Files\\Git\\bin\\bash.exe",
      "args": ["--login", "-i"],
      "icon": "terminal-bash"
    }
  },
  "terminal.integrated.defaultProfile.windows": "Git Bash",
  "terminal.integrated.fontFamily": "MesloLGM Nerd Font"
}
```

Agora o terminal integrado do VS Code também abrirá com Git Bash e carregará as mesmas configurações.

---

## 11. Testes finais

Feche todos os terminais e abra novamente o Windows Terminal.

Execute:

```bash
echo $USER
echo $LOGNAME
echo $SHELL
oh-my-posh version
fzf --version
zoxide --version
```

Resultado esperado:

```text
O usuário deve aparecer corretamente
Oh My Posh deve retornar a versão
fzf deve retornar a versão
zoxide deve retornar a versão
O prompt deve aparecer estilizado
```

---

## 12. Testar recursos principais

### Testar autocomplete Git

Digite:

```bash
git chec
```

Pressione:

```text
TAB
```

Deve completar ou sugerir:

```bash
git checkout
```

---

### Testar busca no histórico

Pressione:

```text
Ctrl + R
```

Deve abrir uma busca interativa no histórico.

---

### Testar navegação com zoxide

Acesse alguns projetos normalmente:

```bash
cd ~/Documents
cd ~/Documents/workspaces
cd ~/Documents/workspaces/meu-projeto
```

Depois volte para home:

```bash
cd ~
```

Agora tente:

```bash
z meu-projeto
```

O zoxide deve levar direto para a pasta aprendida.

---

### Testar ble.sh

Digite comandos que você já usou anteriormente.

O terminal deve apresentar:

- Sugestões automáticas
- Highlight de sintaxe
- Melhor autocomplete com `TAB`
- Melhor experiência de edição de linha

---

## 13. Como trocar o tema do Oh My Posh

Liste os temas disponíveis:

```bash
ls "$POSH_THEMES_PATH"
```

Exemplo de temas:

```text
jandedobbeleer.omp.json
atomic.omp.json
powerlevel10k_rainbow.omp.json
clean-detailed.omp.json
```

Edite o `.bashrc`:

```bash
nano ~/.bashrc
```

Troque esta linha:

```bash
eval "$(oh-my-posh init bash --config "$POSH_THEMES_PATH/jandedobbeleer.omp.json")"
```

Por exemplo:

```bash
eval "$(oh-my-posh init bash --config "$POSH_THEMES_PATH/atomic.omp.json")"
```

Recarregue:

```bash
source ~/.bashrc
```

---

## 14. Solução de problemas

### Erro: `$USER is empty`

Se aparecer:

```text
ble.sh: insane environment: $USER is empty
```

Verifique se o topo do `.bash_profile` e do `.bashrc` contém:

```bash
export USER="${USER:-${USERNAME:-$(id -un 2>/dev/null)}}"
export LOGNAME="${LOGNAME:-$USER}"
```

O bloco deve aparecer antes de carregar o `.bashrc` e antes de carregar o `ble.sh`.

---

### Erro no `PROMPT_COMMAND`

Se aparecer erro como:

```text
syntax error near unexpected token `;;'
history -a; history -n;;__zoxide_hook
```

Remova qualquer linha parecida com:

```bash
export PROMPT_COMMAND="history -a; history -n; ${PROMPT_COMMAND}"
```

Use o bloco seguro:

```bash
__prompt_history_sync() {
  history -a
  history -n
}

case ";${PROMPT_COMMAND:-};" in
  *";__prompt_history_sync;"*) ;;
  *)
    if [ -n "${PROMPT_COMMAND:-}" ]; then
      PROMPT_COMMAND="__prompt_history_sync; ${PROMPT_COMMAND}"
    else
      PROMPT_COMMAND="__prompt_history_sync"
    fi
    ;;
esac
```

---

### Ícones quebrados no terminal

Se aparecerem quadrados ou símbolos estranhos, configure uma Nerd Font no Windows Terminal.

Recomendado:

```text
MesloLGM Nerd Font
```

No Windows Terminal:

```text
Settings > Git Bash > Appearance > Font face
```

---

### Oh My Posh não carrega

Verifique:

```bash
oh-my-posh version
echo $POSH_THEMES_PATH
```

Se o comando não existir, instale novamente:

```powershell
winget install JanDeDobbeleer.OhMyPosh
```

---

### fzf não funciona

Verifique:

```bash
fzf --version
```

Se não existir:

```powershell
winget install fzf
```

Depois recarregue:

```bash
source ~/.bashrc
```

---

### zoxide não funciona

Verifique:

```bash
zoxide --version
```

Se não existir:

```powershell
winget install ajeetdsouza.zoxide
```

Depois recarregue:

```bash
source ~/.bashrc
```

---

## 15. Backup da configuração funcionando

Depois que tudo estiver funcionando, faça um backup:

```bash
cp ~/.bashrc ~/.bashrc.ok
cp ~/.bash_profile ~/.bash_profile.ok
```

Se algo quebrar no futuro, restaure:

```bash
cp ~/.bashrc.ok ~/.bashrc
cp ~/.bash_profile.ok ~/.bash_profile
source ~/.bashrc
```

---

## 16. Como desativar temporariamente o ble.sh

Se o terminal ficar lento ou apresentar conflito, edite:

```bash
nano ~/.bashrc
```

Comente este bloco:

```bash
#if [ -f ~/.local/share/blesh/ble.sh ]; then
#  source -- ~/.local/share/blesh/ble.sh
#fi
```

Depois:

```bash
source ~/.bashrc
```

---

## 17. Como desativar temporariamente o Oh My Posh

Comente este bloco:

```bash
#if command -v oh-my-posh >/dev/null 2>&1; then
#  eval "$(oh-my-posh init bash --config "$POSH_THEMES_PATH/jandedobbeleer.omp.json")"
#fi
```

Depois:

```bash
source ~/.bashrc
```

---

## 18. Atalhos principais

```text
Ctrl + R     Buscar comandos antigos
Ctrl + T     Buscar arquivos
Alt + C      Navegar entre diretórios
TAB          Autocomplete
z nome       Ir para diretório aprendido pelo zoxide
gs           git status
ga           git add
gc           git commit
gp           git pull
gpush        git push
gst          git stash
ll           ls -lah
cls          clear
```

---

## 19. Resultado esperado

Depois da configuração, o terminal deve ter:

- Prompt visual moderno
- Informações de branch Git
- Status do repositório
- Sugestões de comando
- Autocomplete melhorado
- Histórico pesquisável
- Navegação rápida entre projetos
- Terminal padronizado no Windows Terminal e VS Code

---

## 20. Stack final

```text
Oh My Posh  → estética e organização visual
ble.sh      → autocomplete e sugestões
fzf         → busca rápida
zoxide      → navegação inteligente
Git Bash    → shell principal no Windows
VS Code     → terminal integrado configurado
```

Essa configuração é indicada para desenvolvedores que usam Git Bash no Windows e querem uma experiência mais produtiva, organizada e próxima de um ambiente Linux moderno.
