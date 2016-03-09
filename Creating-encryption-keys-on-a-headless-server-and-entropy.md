### Why is it taking so long to create my keys?
GnuPG utilizes entropy to create keys for the users. This entropy is created by taking items from the OS and inputs to create randomness. The OS takes inputs from I/O devices which is taken from keyboard and mouse also it makes entropy from processes of the server. With this being a headless server entropy can be at a premium. 
 
cat /proc/sys/kernel/random/entropy_avail