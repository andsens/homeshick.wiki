# `/dev/fd/62: No such file or directory` type errors on freebsd
See [#124](https://github.com/andsens/homeshick/issues/124)
Basically, bash requires `fdescfs` to be mounted on `/dev/fd`, at least in 10.0.
`sudo mount -t fdescfs fdesc /dev/fd` will fix until reboot.