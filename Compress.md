### Compress random binary and compare archive size

```
openssl rand 1073741824 > /tmp/random-1Gb.bin
time pbzip2 -fk /tmp/random-1Gb.bin

pbzip2 -k /tmp/random-1Gb.bin  102.74s user 1.51s system 945% cpu 11.027 total

stat -f "%z %N" /tmp/random-1Gb.bin*

1073741824 /tmp/random-1Gb.bin
1078552795 /tmp/random-1Gb.bin.bz2
```

shows size is increasing by compression

