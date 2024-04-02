Welcome to the Xray_astronomy_2024 wiki!

Following are some issues you might encounter and their solutions. 

### eSASS Installation
**1. ERROR at the step of autoreconf.**

"Can't exec "libtoolize": No such file or library" in Ubuntu system.

--> <u>Solution: install libtool on your Ubuntu system by sudo apt-get -y install libtool.<u>
<br><br><br>

**2. eSASS4DR1 installation error:libape not found (should be part of headas)**

![截屏2024-04-02 下午3 21 50](https://github.com/Hedapang/Xray_astronomy_2024/assets/128575488/7a4aeb6c-26ba-4ffd-b027-1c3f3a657f97)

--> <u>Solution: There could be some trouble when trying to compile eSASS4DR1 on an Apple M1 , with heasoft 6.30.1 , depending on how you installed heasoft (heasoft installation X86_64 or arm64).The easiest way would be to upgrade heasoft to 6.31 or even 6.32 and be sure that you install it in full arm64 mode.<u>
