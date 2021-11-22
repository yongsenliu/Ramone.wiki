
# **Welcome to the Ramone wiki!** 

**How to run libSocketCan(vcan) module:**


~/projects/groupProject/Ramone/TestCluster/ICSim-master$ and run ./out.setup_vcan.sh

**How to build Emulator module: **

g++ main.cpp src/emulator.cpp ../libSocketCan/src/socketcan.cpp -lpthread


**How to run InputHandler module:** 

g++ main.cpp src/InputHandler.cpp ../libSocketCan/src/socketcan.cpp -Linclude -L../libSocketCan/include -lncurses && ./a.out

