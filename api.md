## API

| Function | Description |
| -------- | ----------- |
| `plug#begin(path)` | Start vim-plug block |
| `plug#end()` | End block, update &rtp, and load plugins when not `vim_starting` |
| `plug#helptags()` | Regenerate help tags for all plugins |
| `plug#load(names...)` | Load the plugins immediately |