Just show the waterfall and spectrum on the screen:
```bash
cargo run --bin channelize --release -- -f 1420.0e6 --lna 5 --mix 10 --vga 5 -k 0.99 -a 200 -t 4 -y128 -n 4096
```

If you also want to dump the raw data and to process it offline:
```bash
cargo run --bin channelize --release -- -f 1420.0e6 --lna 5 --mix 10 --vga 5 -k 0.99 -a 200 -t 4 -y128 -n 4096 -o a.bin
```

To visualize the raw data:
```python
import numpy as np,matplotlib.pylab as plt
nch=4096
data=np.fromfile('./a.bin', dtype=np.float32).reshape([-1,nch])
plt.imshow(np.log10(np.abs(data)**2)*10,aspect='auto')
plt.show()
```
