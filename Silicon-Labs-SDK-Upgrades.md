See [The general updates page](https://github.com/CU-ECEN-5823/ecen5823-assignments/wiki/Silicon-Labs-SDK-Upgrades) for the same strategy used to upgrade this repo and companion private repo.  The main differences are:

1. When creating the new project, select Bluetooth Mesh SDK and SOC - BT Mesh Empty project.
2. Use project name ecen5823-btmesh-node
3. For the step "Checkout the files specific to ECEN5823 from the current master branch" use this instead of the one provided:
```
git checkout master -- src README.md gecko_main.c soc-btmesh.isc
```
4. You need to hand merge the main.c file into gecko_main.c, refactoring the main() function into a gecko_init() function and removing the while(1) loop.  
5. You also need to setup the gecko_bgapi_classes_init_server_friend() and gecko_bgapi_classes_init_client_lpn() model initialization in gecko_main.c based on any differences in the stack initialization since the previous version.