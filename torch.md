# tips to run lua scripts

`CUDA_VISIBLE_DEVICES=0 th`

# DEBUGGING
https://github.com/Atcold/torch-Developer-Guide/blob/master/MobDebug/README.md

add to the code (I have it commented out at top):

`require('mobdebug').start()`

And then need two terminals.

terminal a -> `th -e "require('mobdebug').listen()"`

terminal b -> run the code