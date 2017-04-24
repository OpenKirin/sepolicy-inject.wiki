./sepolicy-inject -s init -t rootfs -c file -p setattr -P sepolicy  
./sepolicy-inject -s init -t init -c capability -p sys_module -P sepolicy