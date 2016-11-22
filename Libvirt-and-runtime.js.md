###Manage runtimejs instances with Libvirt

There are currently three libvirt specific commands giving you the option to boot runtime.js unikernels using libvirt and QEMU, `deploy` `ps` and `destroy`. None of these are game ready but it's fun to play with them.


####Initial Setup

to get started you need to have the following dependencies on your host machine:
```
https://github.com/aafrey/runtime-cli   (use the libvirt branch)
libvirt
QEMU
```

*libvirt (libvirtd) and QEMU should also be on your remote machine if deploying to a remotely.

Use `runtime pack` to create your initrd and store it and the runtimejs kernel in the following directory:
`/var/lib/libvirt/images/`

I also had to set `security_driver = "none"` in the `/etc/libvirt/qemu.conf` file and restart libvirtd to get this to work. Not sure if this is a good long term solution or if it will be necessary to do that across the board, but it got me up and running.

####Sample domain XML config file
You will also need to define a libvirt "domain" using xml. Below is a sample
```
<domain type='qemu'>
  <name>{{name}}</name>
  <memory unit='KiB'>524288</memory>
  <currentMemory unit='KiB'>524288</currentMemory>
  <vcpu placement='static'>1</vcpu>
  <os>
    <type arch='x86_64' machine='ubuntu'>hvm</type>
    <kernel>/var/lib/libvirt/images/runtime.2062</kernel>
    <initrd>/var/lib/libvirt/images/.initrd</initrd>
    <cmdline>80</cmdline>
  </os>
  <features>
    <acpi/>
  </features>
  <clock offset='utc'/>
  <on_poweroff>destroy</on_poweroff>
  <on_reboot>restart</on_reboot>
  <on_crash>destroy</on_crash>
  <devices>
    <emulator>/usr/bin/qemu-system-x86_64</emulator>
    <controller type='usb' index='0'/>
    <controller type='pci' index='0' model='pci-root'/>
    <interface type='network'>
      <source network="default" />
      <model type='virtio'/>
    </interface>
    <serial type='stdio'>
      <target port='0'/>
    </serial>
    <console type='stdio'>
      <target type='serial' port='0'/>
    </console>
    <input type='mouse' bus='ps2'/>
    <input type='keyboard' bus='ps2'/>
    <video>
      <model type='cirrus' vram='16384' heads='1'/>
    </video>
    <memballoon model='none'/>
  </devices>
</domain>
```

You can find more info about libvirt domain xml here: [libvirt](https://libvirt.org/formatdomain.html)
####Deploying your runtimejs unikernel
It's important to note that while the kernel and initrd files need to be on the remote machine, the XML domain config does not and can live on you local machine.

Before beginning you will need to add a connection URI to an environmental variable name `RUNTIME_REMOTE`
On local Linux machine...
`export RUNTIME_REMOTE=qemu:///system`

For remote Linux machine using ssh"
`export RUNTIME_REMOTE=qemu+ssh://root@1**.1**.1**.1**/system?known_hosts=/home/user/.ssh/known_hosts`

*you can find out more about remote URI's here: [Libvirt Remote URI's](https://libvirt.org/remote.html)
####Using `runtime deploy`
To deploy a runtimejs VM, navigate to the directory housing your libvirt xml file:
`cd ~/Projects/runtime/runtimejs.xml`

When issuing the `deploy` command you will need to specify a domain xml file and the name of your VM:
`runtime deploy --domain runtime.xml --name happyVM`

You can also launch a number of VM's all at once with the `--scale` flag. The following will launch three VM's using the same configuration. It will also append a unique 7 character tag to the end of the supplied name i.e. happyVM-1d3fh74.
`runtime deploy --domain runtime.xml --scale 3 --name happyVM` 

####Using `runtime destroy`
To shutdown and remove a VM jsut issue the destroy command followed by the name of the VM to destroy.
`runtime destroy happyVM-1d3fh74`

####Using `runtime ps`
To return a list of all running VM's us the `ps` command
`runtime ps`

####Notes
If you need to grab the IP of your new guest you may use Virsh which is packaged with libvirt. Depending on the version it can be as simple as the following:
`# virsh domifaddr happyVM`

If `domifaddr` is not available use:
`# virsh domiflist happyVM` to obtain the MAC address and then
`# apr -e` which will print IP next to MAC







