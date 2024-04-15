# Installing TIM
install tim using these commands:
```bash
git clone https://github.com/CobbCoding1/tim/
make setup
make
```
# running TIM
You can run tim by copying tire and tasm from the build dir into whichever directory you are using for your project, make sure to also copy stddefs.tash from the tests directory.  
Then you can write tasm code, here is a basic hello world script:
```
@imp "stddefs.tash"

push_str "Hello, world!\n"
get_str 0 ; Index of the string on the data stack
push STDOUT
write ; length is inferred because the string is null-terminated
```