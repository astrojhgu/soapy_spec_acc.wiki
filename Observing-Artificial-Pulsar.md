# Data acquisition
Run command 
```bash
cargo run --bin channelize --release -- -f 1420e6 --lna 5 --mix 10 --vga 5 -k 0.99 -a 40 -t 4 -y128 -n 4096 -o raw_data.bin
```
for a while and then close the window to stop the data acquisition.

Run command 
```bash
cargo run --bin raw2fb --release -- --freq 1420e6 --nch 4096 --in raw_data.bin -o a.fil -a 40
```
to convert it to a `FILTERBANK` type file i.e., `a.fil`.

Then, use the `presto` or some other tool to folder it.
