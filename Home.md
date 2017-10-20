# 说明
## (1)在 screen 模式下发生段错误

screen 模式，无法对 snack 类重新实例化导致。

## (2)项目中 `tools/install_lib.sh` 说明

执行此脚本时会检测是否有`libnewt.so.0.52` 和 `libslang.so.2` 文件，如果没有则进行拷贝，拷贝的库为 centos 6.5 系统的库文件
