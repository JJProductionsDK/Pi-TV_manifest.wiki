# This is a list over ways to fix build errors.

`FAILED: /bin/bash -c "prebuilts/misc/linux-x86/flex/flex-2.5.39"`
<BR>
It's a problem encountered by glibc when `setlocale` is called.
<BR>
Do `export LC_ALL=C` before step 5