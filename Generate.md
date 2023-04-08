## Image

```
mx=320;my=256;head -c "$((3*mx*my))" /dev/urandom | convert -depth 8 -size "${mx}x${my}" RGB:- random.png
```

![random](https://user-images.githubusercontent.com/59230/230708202-16db4e7b-c344-4beb-b799-d279b8e63c17.png)
