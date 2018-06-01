## Epilogue

To duplicate the return value and pass it into the logger:

```wasm
tee_local $my_local
get_local $my_local
call $insert_return_value_into_ringbuffer
```

```
1:07 PM <slim> Sarah Lim for the epilogue proof of concept, the return value (if one exists) is going to be on the stack at the end of the function, right?
1:08 PM <fitzgen> Nick Fitzgerald correct
1:08 PM <slim> Sarah Lim for now could we just duplicate that value and make the `call` as the last 2 instructions before the `end`?
1:09 PM <fitzgen> Nick Fitzgerald exactly
1:11 PM <slim> Sarah Lim ok great -- what instruction should we actually be using to duplicate the value? I don't have a great model yet for translating between S-exps and the stack machine format
1:12 PM oh would we need to use `get_local`and also add a new local to the locals section?
1:12 PM <fitzgen> Nick Fitzgerald if you had your own local, you could use `tee_local $my_local` to copy the top of the stack into your local
1:12 PM I feel like there is a better instruction for duplicating the top of the stack though
1:12 PM let me check
1:15 PM hm, I think that is the only way
1:17 PM <slim> Sarah Lim ok, thanks!
1:23 PM <fitzgen> Nick Fitzgerald so I guess the whole sequence would be `tee_local $my_local; get_local $my_local; call $insert_return_value_into_ringbuffer`
```