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

## Better compression

1. `brew install lrzip`
```
time lrzip -f /tmp/random-1Gb.bin
```
output:
```
lrzip -f /tmp/random-1Gb.bin  10.19s user 1.21s system 140% cpu 8.105 total
```
result:
```
1073742121 /tmp/random-1Gb.bin.lrz
```

1. `brew install pixz`

```
time pixz -k /tmp/random-1Gb.bin
```
output:
```
pixz -k /tmp/random-1Gb.bin  404.25s user 3.03s system 881% cpu 46.192 total
```
result:
```
1073793312 /tmp/random-1Gb.bin.xz
```
2. `brew install 7zip`

```
time 7zz a -mx9 /tmp/random-1Gb /tmp/random-1Gb.bin
```
output:
```
7zz a -mx9 /tmp/random-1Gb /tmp/random-1Gb.bin  161.31s user 1.77s system 604% cpu 26.968 total
```
result:
```
1073808419 /tmp/random-1Gb.7z
```
3. `brew install zpaq`

```
time zpaq a /tmp/random-1Gb /tmp/random-1Gb.bin -m5 
```
output:
```
zpaq a /tmp/random-1Gb /tmp/random-1Gb.bin -m5  5114.49s user 64.89s system 773% cpu 11:09.77 total
```
result:
```
1074370335 /tmp/random-1Gb.zpaq
```
