|mode | key | action | description |
|-|-|-|-|
| `ESC/`| `v`|mode | selection mode| 
| `ESC/`| `V`| mode |selection mode LINE| 
| `ESC/`| `:set nu`| view |set the lines number| 
| `ESC/`| `gg`| move |beginning of text| 
| `ESC/`| `GG`| move |end of text| 
| `ESC/`| `w`| move |word forward| 
| `ESC/`| `b`| move | word backward| 
| `ESC/`|`0`|move | to beginning of the current line
| `ESC/`|`$`|move |to end of line
| `ESC/`|`H`|move |to the top of the current window (high)
| `ESC/`|`M`|move |to the middle of the current window (middle)
| `ESC/`|`L`|move |to the bottom line of the current window (low)
| `ESC/`|`1G`|move |to the first line of the file
| `ESC/`|`20G`|move |to the 20th line of the file
| `ESC/`|`G`|move | to the last line of the file
| `ESC/`|`O`|insert | blank line before current
| `ESC/`|`o`|insert | blank line after current
| `ESC v/`| `d`|  CUT| 
| `ESC v/`| `y`|  COPY| 
| `ESC v/`| `p`|  PASTE | after cursor| 
| `ESC v/`| `P`|  PASTE | before cursor| 
| `ESC v/`| `yyp`|  EDIT | Duplicate Line
| `ESC v/`| `dd`|  DEL |  Delete Line


for nvim just create a file `~/.config/nvim/init.vim`, nvim will load it at teh start you can check by typing `:scriptnames` in nvim.
In that file you can redirect to you own vimrc file `source ~/.vimrc`.
So that you can now use that same file in visual studio code by going into settings then in extensions vim, look for vimrc and then you can set the right path and enable the vimrc option.

remember this shortcuts
```
source /usr/share/nvim/runtime/mswin.vim
behave mswin
```
