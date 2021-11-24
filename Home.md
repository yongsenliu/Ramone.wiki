
# **Welcome to the Ramone wiki!** 

**How to run libSocketCan(vcan) module:**


~/Ramone/TestCluster/ICSim-master and run ./setup_vcan.sh

**How to build Emulator module:**

g++ main.cpp src/emulator.cpp ../libSocketCan/src/socketcan.cpp -lpthread


**How to run InputHandler module:** 


g++ main.cpp src/InputHandler.cpp ../libSocketCan/src/socketcan.cpp -Linclude -L../libSocketCan/include -lncurses && ./a.out




**To be able to use the G-test please follow the instruction on this link:**
https://www.eriksmistad.no/getting-started-with-google-test-on-ubuntu/

Just remember before generate .a files in lib dir go there, with "cd lib"  and then run the rest of the commands.

