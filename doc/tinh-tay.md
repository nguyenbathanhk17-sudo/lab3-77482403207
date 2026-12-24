# Tinh tay 13x11, W=4

| cnt | mplier | mplier[0] | mcand     | acc truoc | acc sau   |
|-----|--------|-----------|-----------|-----------|-----------|
| 0   | 1011   | 1         | 0000 1101 | 0000 0000 | 0000 1101 |
| 1   | 0101   | 1         | 0001 1010 | 0000 1101 | 0010 0111 |
| 2   | 0010   | 0         | 0011 0100 | 0010 0111 | 0010 0111 |
| 3   | 0001   | 1         | 0110 1000 | 0010 0111 | 1000 1111 |

Ket qua p = 1000 1111 (0x8f = 143)

- Vi sao mcand phai rong 2W=8 bit chu khong phai 4 bit? Vi sau 3 lan dich trai (o cnt=3), mcand = 0110 1000 can toi 7 bit (tong quat 2W-1 bit, dat 2W=8 bit de khop do rong voi acc khi cong); neu chi co 4 bit thi cac bit cao se bi day ra ngoai va mat.
- cnt chay tu 0 den 3 can bao nhieu bit? Voi W=16 can bao nhieu bit? Tu 0 den 3 co 4 gia tri (00..11) nen can 2 bit; voi W=16 (cnt tu 0 den 15, gom 16 gia tri 0000..1111) can 4 bit (CW = $clog2(W)).
