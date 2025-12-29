cd buildroot
make BR2_EXTERNAL=../buildroot-ext-somlabs somlabs_visionsom_6ull_defconfig
make -j $(nproc)
