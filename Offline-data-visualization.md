= Data acquisition 
```bash
cargo run --bin channelize --release -- -f 100.0e6 --lna 5 --mix 10 --vga 5 -k 0.999 -a 200 -t 4 -y128 -n 4096 -o sample_data_100MHz.bin
```
to acquire data.

= Offline data procession

== Import necessary python packages
```python
import numpy as np
import matplotlib.pylab as plt
```

== Set data acquisition parameters
```
nch=4096 #number of channels
fc=100   #central frequency
bandwidth=6 #bandwidth 6 MHz
```

== Load data
```
data=data=np.fromfile('./sample_data_100MHz.bin', dtype=np.float32).reshape([-1,nch])
```

== Data visualization
```
plt.imshow(np.log10(data)*10, aspect='auto',extent=(fc-bandwidth/2,fc+bandwidth/2,0,-data.shape[0]))
plt.xlabel("Frequency (MHz)")
plt.ylabel("time points")
```
and following result is obtained:
![waterfall](https://github.com/user-attachments/assets/68ef811a-a2a8-403c-b28b-cbb69a85b95c)
