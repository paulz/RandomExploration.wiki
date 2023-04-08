## Image

```
mx=320;my=256;head -c "$((3*mx*my))" /dev/urandom | convert -depth 8 -size "${mx}x${my}" RGB:- random.png
```

![random](https://user-images.githubusercontent.com/59230/230708202-16db4e7b-c344-4beb-b799-d279b8e63c17.png)

## Binary file

What is a minimum size of compressible random binary file?

64 Gibibytes
0x1000000000=68719476736
https://www.flightpedia.org/convert/68719476736-bytes-to-gibibytes.html

### Generate random binary 

1 Gb = 1073741824 bytes

https://www.flightpedia.org/convert-gibibytes-to-bytes.html

#### using openSSL
```
openssl rand 1073741824 > /tmp/random-1Gb.bin
```

#### using `/dev/urandom`
```
head -c 1073741824 /dev/urandom > /tmp/random-1Gb.bin
```

#### using `/dev/random`
```
head -c 1073741824 /dev/random > /tmp/random-1Gb.bin
```