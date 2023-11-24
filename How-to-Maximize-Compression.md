Normally, using **level 9** compression will yield the best results regardless of compression method. Sometimes, with text files, results may differ among levels, but that cannot be anticipated. **ZPAQ** while slow, will notmally provide the best compression at level 9, but will be slow. With binary files, using one of the binary filters -- x86, arm, etc. which use Branch Call Jump analysis to improve compression, will improve results

However, one setting above all can really improve results. That is **-p1** which will inhibit multi-threading and allow the largest possible block size to be compressed. Using **-p1** for decompression is not beneficial and will only slow things down.

Here are some results.

Target file: enwik8 100,000,000 bytes
Level: 9
File type: Text

Method | Compressed Size | Time to Compress | p1 Compressed Size | p1 Time to Compress | p1 Compress % | p1 Time %
:---: | ---: | :---: | ---: | :---: | :---: | :---: 
bzip2 | 28,796,694 | 5.230 | 28,738,621 | 10.100 | 0.202% | -93.117%
bzip3 | 22,417,476 | 7.130 | 21,107,931 | 14.000 | 5.842% | -96.353%
gzip | 35,723,370 |4.910 | 35,714,597 | 9.210 | 0.025% | -87.576%
lzo | 39,797,973 | 5.710 | 39,785,060 | 14.160 | 0.032% | -147.986%
lzma | 25,118,871 | 53.450 | 25,118,871 | 53.870 | 0.000% | -0.786%
zpaq | 20,332,905 | 129.080 | 19,563,012 | 190.590 | 3.786% | -47.653%
zstd | 27,794,089 | 15.730 | 25,663,122 | 68.320 | 7.667% | -334.329%

**zpaq** had the best compression overall, followed by **bzip3**. **zstd** had the greatest compression benefit using **-p1**, but it also paid the greatest time penalty in percent, **334%** more than 4x longer! **bzip3** had the next best benefit, followed by **zpaq**. For thie file, **bzip3** and **zstd** had the fastest and best compression combination.