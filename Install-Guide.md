# Install Into A VM
## Virtualbox / VMware
the stages are the same so they lumped together
Can also be found at: [https://albasoftware.netlify.app/albaosdocs](https://albasoftware.netlify.app/albaosdocs)
- Download and extract from [Github](https://github.com/CamH04/AlbaOS)
- Set ISO file (albaos.iso) as the ISO image / boot device inside of VirtualBox or Vmware
- the type can be set to unknown
- allocate resources to the vm , 1 CPU core and a few mb of ram will be enough
- create a virtual hard disk (not much space will be needed at all)
- after that it should be alright

![VMWARE](https://github.com/user-attachments/assets/4c7994c5-4db0-49eb-ac83-2b0dffce2997)

If you see an issue not noted in these docs, you can open an issue on [Github](https://github.com/CamH04/AlbaOS)

## Qemu 
- Download and extract from [Github](https://github.com/CamH04/AlbaOS)
- run cd AlbaOS-master
- run make run