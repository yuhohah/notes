# 🗝️ Atalhos Básicos do Neovim

## 🔄 Modos

- `Esc` → sair de modos como Insert / Visual / Terminal, voltar ao modo Normal  
- `i` → entrar no modo Insert, inserindo antes do cursor  
- `I` → Insert no início da linha  
- `a` → Insert depois do cursor  
- `A` → Insert no final da linha  
- `o` → abrir nova linha abaixo e entrar em Insert  
- `O` → abrir nova linha acima e entrar em Insert  
- `v` → entrar em Visual (seleção de caracteres)  
- `V` → Visual por linha inteira  
- `Ctrl-v` → Visual block  

## 📍 Movimentação de cursor (modo Normal)

| Comando | Ação |
|---|---|
| `h` | mover cursor um caractere para a esquerda |
| `j` | mover cursor uma linha para baixo |
| `k` | mover cursor uma linha para cima |
| `l` | mover cursor um caractere para a direita |
| `w` | próxima palavra |
| `b` | palavra anterior |
| `e` | final da palavra |
| `0` | início da linha |
| `^` | primeiro caractere não em branco da linha |
| `$` | final da linha |
| `gg` | ir para início do arquivo |
| `G` | ir para final do arquivo |

## 📃 Rolagem / Paginação

- `Ctrl-d` → rolar meia página para baixo  
- `Ctrl-u` → rolar meia página para cima  
- `Ctrl-f` → rolar página inteira para baixo  
- `Ctrl-b` → rolar página inteira para cima  

## 📝 Edição / Deleção / Inserção de texto

| Comando | Ação |
|---|---|
| `x` | deletar caractere sob o cursor |
| `dd` | deletar linha atual |
| `D` | deletar do cursor até o fim da linha |
| `cc` | mudar (change) a linha inteira (apaga + entra em Insert) |
| `cw` | mudar palavra (até o fim da palavra) |
| `c$` | mudar do cursor até o fim da linha |
| `p` | colar após o cursor |
| `P` | colar antes do cursor |
| `u` | desfazer (undo) |
| `Ctrl-r` | refazer (redo) |
| `r<char>` | substituir um caractere sob o cursor por `<char>` |

## 🔧 Manipulação de seleção

- `v` / `V` para entrar em Visual, depois uso de movimentos pra expandir seleção  
- `y` → yank (copiar) a seleção / linha  
- `d` → cortar (delete) a seleção / parte selecionada  
- `>` / `<` → aumentar / diminuir indentação da seleção  
- `~` → inverter maiúsculas/minúsculas do caractere sob o cursor  

## 🔍 Busca / Substituição

- `/pattern` → buscar `pattern` para frente  
- `?pattern` → buscar `pattern` para trás  
- `n` → próxima ocorrência da busca  
- `N` → ocorrência anterior da busca  
- `:%s/antigo/novo/g` → substituir `antigo` por `novo` em todo o arquivo  
- `:s/antigo/novo/g` → substituir na linha atual  

## 📁 Janelas, Tabs e Buffers

| Comando | Ação |
|---|---|
| `:e filename` | abrir (edit) arquivo novo ou existente |
| `:w` | salvar (write) |
| `:q` | fechar janela / sair (quit) |
| `:wq` ou `ZZ` | salvar e sair |
| `:q!` | sair descartando alterações |
| `:split` ou `:sp` | dividir janela horizontalmente |
| `:vsplit` ou `:vsp` | dividir janela verticalmente |
| `Ctrl-w h` / `Ctrl-w j` / `Ctrl-w k` / `Ctrl-w l` | mover entre janelas divididas |
| `:tabnew filename` | abrir novo tab com um arquivo |
| `:tabnext` / `:tabn` | próximo tab |
| `:tabprev` / `:tabp` | tab anterior |
| `:buffers` / `:ls` | listar buffers abertos |
| `:bnext` / `:bn` | próximo buffer |
| `:bprev` / `:bp` | buffer anterior |
| `:bd` | deletar buffer atual |

## ⚙️ Outros Úteis

- `.` → repetir último comando de edição  
- `~` → trocar maiúsculas/minúsculas (modo Normal)  
- `J` → unir (join) linha atual com a próxima  
- `>>` / `<<` → deslocar indentação da linha ou seleção  

---

Se quiser, posso montar uma lista **completa + customizada** com os atalhos que você realmente usa ou com os plugins que estão no seu Neovim — assim fica mais útil pra seu fluxo. Quer fazer isso?
::contentReference[oaicite:0]{index=0}
