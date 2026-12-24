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

## Doi chieu dang song (W=16, a=3, b=0x8001)

- Chay `make trace A=3 B=0x8001 W=16` -> `p = 98307 (0x00018003)`.
- Kiem tra tren GTKWave (`sim/dump.vcd`), phep nhan thu 6 (`a = 0003`, `b = 8001`):
  - `cnt = B` (`~1035-1045 ns`): `mplier = 0010`, `mcand = 00001800`, `acc = 00000003`.
  - `cnt = C` (`~1045-1055 ns`): `mplier = 0008`, `mcand = 00003000`, `acc = 00000003`.
  - `cnt = D` (`~1055-1065 ns`): `mplier = 0004`, `mcand = 00006000`, `acc = 00000003`.
  - `cnt = E` (`~1065-1075 ns`): `mplier = 0002`, `mcand = 0000C000`, `acc = 00000003`.
  - `cnt = F` (`~1075-1085 ns`): `mplier = 0001`, `mcand = 00018000`, `acc = 00000003`.
  - Canh len `clk` sau `cnt = F` (`~1085 ns`): `mplier[0] = 1` nen `acc` va `p` nhay len `00018003` (`98307`); `mcand = 00030000`, `mplier = 0000`, `cnt = 0`.
- Ket luan: khop voi mo hinh Python (`make trace`).
