vimrc

```
set nocompatible
set nobackup
set number
set expandtab
set shiftwidth=4
set tabstop=4
set smarttab
set syntax=on
set ruler
set hlsearch
set autoindent
set noswapfile
set fencs=utf-8,gb2312,gbk
"set termencoding=gbk
"set termencoding=utf-8
"set encoding=utf-8
set foldenable
set foldmethod=manual
nnoremap <space> @=((foldclosed(line('.')) < 0) ? 'zc' : 'zo')<CR>
set listchars=tab:>-,trail:_
set list

set t_Co=256
colorscheme iris
set guifont=Menlo:h20:cANSI

func GetPWD()
    return substitute(getcwd(), "", "", "g")
endf
set ch=1
set stl=\ [File]\ %F%m%r%h%y[%{&fileformat},%{&fileencoding}]\ %w\ \ [PWD]\ %r%{GetPWD()}%h\ %=\ [Line]\ %l,%c\ %=\ %P
set ls=2 " 始终显示状态行

syntax on
filetype on
filetype plugin on
filetype indent on


set mouse=a
":h iminsert
":h imsearch
":h imd

"chinese input method
set iminsert=0
set imsearch=0
se imd
au InsertEnter * se noimd
au InsertLeave * se imd
au FocusGained * se imd
```
