These are sources for test data for evaluating **lrzip-next** and other compression programs.

Evaluating compression benchmarks is incredibly subjective. Real world data compression uses are the best benchmarks. Some programs can be _tuned_ to be better at text or binary or code. Others are generally good. Some are fast, slow, etc.

It comes down to time vs compression. And are the benefits of a few percent better compression worth the extra time? Today's systems have vast resources at cheap prices. Do a few megabytes of space savings justify hours of extra compression time? It's all up to the use case.

In the [README I wrote on Benchmarks](https://github.com/pete4abw/lrzip-next/blob/lzma-21.06/doc/README.NEW.BENCHMARK.ALGO.md), I discuss a way to compare.

Here then are some sources for test data. Personally, any kernel tar is good and a compiled kernel is better because it mixes text and binary.

[Data Compression.info](http://www.data-compression.info/). Contains links to a variety of sources including below.\
[The Squash Corpus](https://github.com/nemequ/squash-corpus) Maintained by @nemequ right here on github.\
[Large Text Data Compression](http://mattmahoney.net/dc/textdata.html) by Matt Mahoney the creator of ZPAQ.\
[The Silesia Corpus](http://sun.aei.polsl.pl/~sdeor/index.php?page=silesia) (2003)\
[The Canterbury Corpus](http://corpus.canterbury.ac.nz/descriptions/#cantrbry) (1997)\
[The Calgary Corpus](http://corpus.canterbury.ac.nz/descriptions/#calgary) (1987)