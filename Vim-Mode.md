PicoVim supports some simple vim commands - just enough for a vim user to get around the editor without the frustration of having to use a modeless editor.  Since PicoVim is designed to be used inside an ImGui layer primarily, it is useful for a game developer who wants to use Vim commands in their in-game editor.

# Supported Commands
// Command counts
// hjkl Motions   
// . dot command
// TAB
// w,W,e,E,ge,gE,b,B Word motions
// u,CTRL+r  Undo, Redo
// i,I,a,A Insert mode (pending undo/redo fix)
// DELETE/BACKSPACE in insert and normal mode; match vim
// Command status bar
// Arrow keys
// '$'
// 'jk' to insert mode 
// gg Jump to end
// G Jump to beginning
// 'J' join
// D
// dd,d$,x  Delete line, to end of line, chars
// 'v' + 'x'/'d'
// 'y'
// 'p'/'P'
// a-z&a-Z, 0->9, _ " registers
// '$'
// 'yy'
// cc
// c$  Change to end of line
// C
// S
// 0
// ^
// 'O', 'o'
// 'V' (linewise v)
// Y, D, linewise yank/paste

// VIM TODO:

// d[a]<count>w/e  Delete words
// di})]"'
// c[a]<count>w/e  Change word
// ci})]"'

// % Jump
// f (find) / next, previous
// /Searching

// 'R'/'r' overstrike, replace
// s substitute

// Standardize buffer format (remove \r\n, use just \n)
// Standard Mode

