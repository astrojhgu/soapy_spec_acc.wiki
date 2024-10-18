```bash
cargo run --bin channelize --release -- -f 1420.0e6 --lna 5 --mix 10 --vga 5 -k 0.99 -a 200 -t 4 -y128 -n 4096
```

To save data:
```bash
cargo run --bin channelize --release -- -f 1420.0e6 --lna 5 --mix 10 --vga 5 -k 0.99 -a 200 -t 4 -y128 -n 4096 -o a.bin
```

```python
import numpy as np,matplotlib.pylab as plt
data=np.fromfile('./a.bin', dtype=np.float32).reshape([-1,4096])
plt.imshow(np.log10(np.abs(data)**2)*10,aspect='auto')
plt.show
```
