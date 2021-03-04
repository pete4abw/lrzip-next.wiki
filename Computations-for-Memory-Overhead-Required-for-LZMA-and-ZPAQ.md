# Memory Overhead Computation

An important change in **lrzip-next** was the revision of the way that block sizes for threads was computed. lrzip favored maximizing number of threads but at the expense of block sizes to be compressed. With the addition of being able to set Dictionary sizes, I wanted to be able to maximize dictionary size and block size even if it meant fewer threads. I discovered that the lzma backend can and will use multiple threads on its own, regardless of lrzip's setting. Also, as in the `open_stream_out()` function, overhead never needs to be recomputed even for multiple chunks.

from `util.c`
```
115 void setup_overhead(rzip_control *control)
116 {
117         /* Work out the compression overhead per compression thread for the
118          * compression back-ends that need a lot of ram
119          * and set Dictionary size */
120         if (LZMA_COMPRESS) {
121                 if (control->dictSize == 0) {
122                         switch (control->compression_level) {
123                         case 1:
124                         case 2:
125                         case 3:
126                         case 4:
127                         case 5: control->dictSize = (1 << (control->compression_level * 2 + 14));
128                                 break; // 65KB to 16MB
129                         case 6:
130                         case 7: control->dictSize = (1 << 25);
131                                 break; // 32MB
132                         case 8: control->dictSize = (1 << 26);
133                                 break; // 64MB
134                         case 9: control->dictSize = (1 << 27);
135                                 break; // 128MB -- this is maximum for 32 bits
136                         default: control->dictSize = (1 << 24);
137                                 break; // 16MB -- should never reach here
138                         }
139                 }
140                 /* LZMA spec shows memory requirements as 6MB, not 4MB and state size
141                  * where default is 16KB */
142                 control->overhead = (control->dictSize * 23 / 2) + (6 * 1024 * 1024) + 16384;
143         } else if (ZPAQ_COMPRESS) {
144                 if (control->zpaq_bs == 0) {
145                         control->zpaq_level = control->compression_level /4 + 3;        /* only use levels 3,4 and 5 */
146                         switch (control->compression_level) {
147                         case 1:
148                         case 2:
149                         case 3:
150                         case 4: control->zpaq_bs = 6;
151                                 break;  //64MB
152                         case 6: control->zpaq_bs = 7;
153                                 break;  //128MB
154                         case 7: control->zpaq_bs = 9;
155                                 break;  //512MB
156                         case 8: control->zpaq_bs = 10;
157                                 break;  //1GB
158                         case 9: control->zpaq_bs = 11;
159                                 break;  //2GB
160                         default: control->zpaq_bs = 6;
161                                 break;  // should never reach here
162                         }
163                 }
164                 control->overhead = (i64) (1 << control->zpaq_bs) * 1024 * 1024;        // times 8 or 16. Out for now
165         }
166
167         /* no need for zpaq computation here. do in open_stream_out() */
168 }
```