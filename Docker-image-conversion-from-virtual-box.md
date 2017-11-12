RanchOS is a fast and purely Dockerized virtual box that can be good for running in Vagrantfile docker provider.  Unfortunately there is none today.  Based on article (https://stackoverflow.com/questions/31321076/how-to-convert-a-vagrant-box-to-a-docker-image) it can be done easily.

``` bash
brew install qemu
qemu-img convert -f vmdk -O raw rancherOS-disk001.vmdk ranchos.img
docker run  --rm -v "${PWD}":/data -ti curator/guestfish -a /data/ranchos.img

# in guestfish tar it out
run
list-filesystems 
mount /dev/sda1 /
tar-out / - | xz --best >>  my.xz
exit

# back outside 
cat mytry.xz | docker import - mytryimage

```