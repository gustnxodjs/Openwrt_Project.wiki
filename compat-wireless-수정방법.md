`compat-wirless*`에서 수정하고 싶으면: 

`/openwrt/compat-wireless` 에서 먼저 수정하고 `/build_dir/target_/linux_/compat_/`에 옴김 (copy)

그후에 `build_dir/target_/linux_/compat_/`에서 `make mrproper` 한후에 `/openwrt`에서 `make -j8 V=s`


`/openwrt/compat-wireless`에 있는 파일을 수정했을때 `/openwrt/compat-wireless` 폴더 안에서 한번 `git add . && git commit -m "something" && git push origin master` 하고 다시 `/openwrt` 폴더 안에서 `git add compat-wireless && git commit -m "Updated compat-wireless" && git push origin master` 해야 함. 

