Faced an issue where Tomcat crashes with 15 min of the application being up and put on performance test. As an initial analysis, we have looked at the Tomcat logs and found nothing. But at this point of time I know that, if it is a Docker instance, and if there is no RAM memory available, the instance which is demanding the memory will get killed. But the instance which we were testing is a VM. With the help of the tools to run the performance testing, came to know that the Heap and the Memory are not utilized to the fullest, which means, neither the Heap nor the Memory are the issue because of which Tomcat is getting killed.

To enable further debugging, we have added the below JVM arguments, to dump core files on Error:  
``-XX:ErrorFile=/var/log/java/java_error%p.log``  
``-XX:OnError="gcore %p; dbx - %p"``

Actaully 'OnError' parameter didn't work, as we have a custom Tomcat.sh script, where the JVM arguments are defined separately within "". So to make it working added the 'OnError' parameter separately to the command which starts the Tomcat.

So after adding the above JVM arguments, we have triggered the test and as expected, the Tomcat instance has crashed.

To debug the issue, looke for ****/var/log/java/java_error%p.log**** the file and it was not there. Then started to search for ****hs_err*.pid**** file, which was not there under Tomcat/logs folder.  
``find / -name "hs_err"``  

Also failed to find the core file as well.  
``#find / -name "core" -ls``  
``#ls -l /dev/core``  
``#ls -l /var/lib/systemd/coredump/``

Used the below command to get the core file pattern, which did not help much.  
``cat /proc/sys/kernel/core_pattern``

Then while searching over internet for similar issues, came across the below command,   
``cat /var/log/messages``  
which I have piped to a file.  
``cat /var/log/messages > messages.txt``


Below extract from the above file, gave information about the OOM and the killing the Tomcat PID (process) ==>

`Apr 10 12:10:00 devplab5ap1 kernel: java invoked oom-killer: gfp_mask=0x201da, order=0, oom_score_adj=0`
`Apr 10 12:10:00 devplab5ap1 kernel: java cpuset=/ mems_allowed=0`
`Apr 10 12:10:00 devplab5ap1 kernel: CPU: 3 PID: 22647 Comm: java Not tainted 3.10.0-123.el7.x86_64 #1`
`Apr 10 12:10:00 devplab5ap1 kernel: Hardware name: VMware, Inc. VMware Virtual Platform/440BX Desktop Reference Platform, BIOS 6.00 09/17/2015`
`Apr 10 12:10:00 devplab5ap1 kernel: ffff88006113ad80 00000000c8fdf4c5 ffff8801f09c3950 ffffffff815e19ba`
`Apr 10 12:10:00 devplab5ap1 kernel: ffff8801f09c39e0 ffffffff815dd02d ffffffff810b68f8 ffff88032dccdec0`
`Apr 10 12:10:00 devplab5ap1 kernel: 0000000000000206 ffff88006113ad80 ffff8801f09c39c8 ffffffff81102eff`
`Apr 10 12:10:00 devplab5ap1 kernel: Call Trace:`
`Apr 10 12:10:00 devplab5ap1 kernel: [<ffffffff815e19ba>] dump_stack+0x19/0x1b`
`Apr 10 12:10:00 devplab5ap1 kernel: [<ffffffff815dd02d>] dump_header+0x8e/0x214`
`Apr 10 12:10:00 devplab5ap1 kernel: [<ffffffff810b68f8>] ? ktime_get_ts+0x48/0xe0`
`Apr 10 12:10:00 devplab5ap1 kernel: [<ffffffff81102eff>] ? delayacct_end+0x8f/0xb0`
`Apr 10 12:10:00 devplab5ap1 kernel: [<ffffffff8114520e>] oom_kill_process+0x24e/0x3b0`
`Apr 10 12:10:00 devplab5ap1 kernel: [<ffffffff81144d76>] ? find_lock_task_mm+0x56/0xc0`
`Apr 10 12:10:00 devplab5ap1 kernel: [<ffffffff8106af3e>] ? has_capability_noaudit+0x1e/0x30`
`Apr 10 12:10:00 devplab5ap1 kernel: [<ffffffff81145a36>] out_of_memory+0x4b6/0x4f0`
`Apr 10 12:10:00 devplab5ap1 kernel: [<ffffffff8114b579>] __alloc_pages_nodemask+0xa09/0xb10`
`Apr 10 12:10:00 devplab5ap1 kernel: [<ffffffff81188779>] alloc_pages_current+0xa9/0x170`
`Apr 10 12:10:00 devplab5ap1 kernel: [<ffffffff811419f7>] __page_cache_alloc+0x87/0xb0`
`Apr 10 12:10:00 devplab5ap1 kernel: [<ffffffff81143d48>] filemap_fault+0x188/0x430`
`Apr 10 12:10:00 devplab5ap1 kernel: [<ffffffff811682ce>] __do_fault+0x7e/0x520`
`Apr 10 12:10:00 devplab5ap1 kernel: [<ffffffff8116c615>] handle_mm_fault+0x3e5/0xd90`
`Apr 10 12:10:00 devplab5ap1 kernel: [<ffffffff8108a0e4>] ? hrtimer_start_range_ns+0x14/0x20`
`Apr 10 12:10:00 devplab5ap1 kernel: [<ffffffff810bfc38>] ? get_futex_key+0x1c8/0x2a0`
`Apr 10 12:10:00 devplab5ap1 kernel: [<ffffffff815ed186>] __do_page_fault+0x156/0x540`
`Apr 10 12:10:00 devplab5ap1 kernel: [<ffffffff810c29a2>] ? do_futex+0x122/0x5e0`
`Apr 10 12:10:00 devplab5ap1 kernel: [<ffffffff815ed58a>] do_page_fault+0x1a/0x70`
`Apr 10 12:10:00 devplab5ap1 kernel: [<ffffffff815e97c8>] page_fault+0x28/0x30`
`Apr 10 12:10:00 devplab5ap1 kernel: Mem-Info:`
`Apr 10 12:10:00 devplab5ap1 kernel: Node 0 DMA per-cpu:`
`Apr 10 12:10:00 devplab5ap1 kernel: CPU    0: hi:    0, btch:   1 usd:   0`
`Apr 10 12:10:00 devplab5ap1 kernel: CPU    1: hi:    0, btch:   1 usd:   0`
`Apr 10 12:10:00 devplab5ap1 kernel: CPU    2: hi:    0, btch:   1 usd:   0`
`Apr 10 12:10:00 devplab5ap1 kernel: CPU    3: hi:    0, btch:   1 usd:   0`
`Apr 10 12:10:00 devplab5ap1 kernel: Node 0 DMA32 per-cpu:`
`Apr 10 12:10:00 devplab5ap1 kernel: CPU    0: hi:  186, btch:  31 usd:  52`
`Apr 10 12:10:00 devplab5ap1 kernel: CPU    1: hi:  186, btch:  31 usd: 136`
`Apr 10 12:10:00 devplab5ap1 kernel: CPU    2: hi:  186, btch:  31 usd: 166`
`Apr 10 12:10:00 devplab5ap1 kernel: CPU    3: hi:  186, btch:  31 usd:  51`
`Apr 10 12:10:00 devplab5ap1 kernel: Node 0 Normal per-cpu:`
`Apr 10 12:10:00 devplab5ap1 kernel: CPU    0: hi:  186, btch:  31 usd:  49`
`Apr 10 12:10:00 devplab5ap1 kernel: CPU    1: hi:  186, btch:  31 usd:  35`
`Apr 10 12:10:00 devplab5ap1 kernel: CPU    2: hi:  186, btch:  31 usd: 155`
`Apr 10 12:10:00 devplab5ap1 kernel: CPU    3: hi:  186, btch:  31 usd: 124`
`Apr 10 12:10:00 devplab5ap1 kernel: active_anon:2530012 inactive_anon:388779 isolated_anon:0`
 `active_file:52 inactive_file:0 isolated_file:75`
 `unevictable:0 dirty:3 writeback:11 unstable:0`
 `free:29849 slab_reclaimable:9911 slab_unreclaimable:9129`
 `mapped:945 shmem:1140 pagetables:12888 bounce:0`
 `free_cma:0`
`Apr 10 12:10:00 devplab5ap1 kernel: Node 0 DMA free:15868kB min:88kB low:108kB high:132kB active_anon:0kB inactive_anon:0kB active_file:0kB inactive_file:0kB unevictable:0kB isolated(anon):0kB isolated(file):0kB present:15992kB managed:15908kB mlocked:0kB dirty:0kB writeback:0kB mapped:0kB shmem:0kB slab_reclaimable:0kB slab_unreclaimable:8kB kernel_stack:0kB pagetables:0kB unstable:0kB bounce:0kB free_cma:0kB writeback_tmp:0kB pages_scanned:0 all_unreclaimable? yes`
`Apr 10 12:10:00 devplab5ap1 kernel: lowmem_reserve[]: 0 2799 11822 11822`
`Apr 10 12:10:00 devplab5ap1 kernel: Node 0 DMA32 free:52036kB min:15984kB low:19980kB high:23976kB active_anon:2207212kB inactive_anon:566116kB active_file:304kB inactive_file:0kB unevictable:0kB isolated(anon):128kB isolated(file):136kB present:3129280kB managed:2866928kB mlocked:0kB dirty:4kB writeback:44kB mapped:2276kB shmem:2316kB slab_reclaimable:9568kB slab_unreclaimable:8184kB kernel_stack:3296kB pagetables:13652kB unstable:0kB bounce:0kB free_cma:0kB writeback_tmp:0kB pages_scanned:955 all_unreclaimable? yes`
`Apr 10 12:10:00 devplab5ap1 kernel: lowmem_reserve[]: 0 0 9022 9022`
`Apr 10 12:10:00 devplab5ap1 kernel: Node 0 Normal free:51492kB min:51508kB low:64384kB high:77260kB active_anon:7912836kB inactive_anon:989000kB active_file:0kB inactive_file:0kB unevictable:0kB isolated(anon):0kB isolated(file):164kB present:9437184kB managed:9239180kB mlocked:0kB dirty:8kB writeback:0kB mapped:1504kB shmem:2244kB slab_reclaimable:30076kB slab_unreclaimable:28324kB kernel_stack:8536kB pagetables:37900kB unstable:0kB bounce:0kB free_cma:0kB writeback_tmp:0kB pages_scanned:243 all_unreclaimable? yes`
`Apr 10 12:10:00 devplab5ap1 kernel: lowmem_reserve[]: 0 0 0 0`
`Apr 10 12:10:00 devplab5ap1 kernel: Node 0 DMA: 1*4kB (U) 1*8kB (U) 1*16kB (U) 1*32kB (U) 1*64kB (U) 1*128kB (U) 1*256kB (U) 0*512kB 1*1024kB (U) 1*2048kB (R) 3*4096kB (M) = 15868kB`
`Apr 10 12:10:00 devplab5ap1 kernel: Node 0 DMA32: 165*4kB (UEM) 124*8kB (UE) 254*16kB (UEM) 207*32kB (UEM) 102*64kB (UEM) 56*128kB (UEM) 62*256kB (UEM) 20*512kB (UEM) 0*1024kB 0*2048kB 0*4096kB = 52148kB`
`Apr 10 12:10:00 devplab5ap1 kernel: Node 0 Normal: 362*4kB (UEM) 209*8kB (UE) 401*16kB (UEM) 258*32kB (UEM) 142*64kB (UE) 97*128kB (UEM) 36*256kB (UEM) 4*512kB (EM) 1*1024kB (E) 0*2048kB 0*4096kB = 51584kB`
`Apr 10 12:10:00 devplab5ap1 kernel: Node 0 hugepages_total=0 hugepages_free=0 hugepages_surp=0 hugepages_size=2048kB`
`Apr 10 12:10:00 devplab5ap1 kernel: 13739 total pagecache pages`
`Apr 10 12:10:00 devplab5ap1 kernel: 12503 pages in swap cache`
`Apr 10 12:10:00 devplab5ap1 kernel: Swap cache stats: add 3816379, delete 3803876, find 4463489/4616833`
`Apr 10 12:10:00 devplab5ap1 kernel: _**Free swap  = 0kB**_`
`Apr 10 12:10:00 devplab5ap1 kernel: _**Total swap = 2097148kB**_`
`Apr 10 12:10:00 devplab5ap1 kernel: 3145727 pages RAM`
`Apr 10 12:10:00 devplab5ap1 kernel: 110524 pages reserved`
`Apr 10 12:10:00 devplab5ap1 kernel: 1065218 pages shared`
`Apr 10 12:10:00 devplab5ap1 kernel: 2999085 pages non-shared`
`Apr 10 12:10:00 devplab5ap1 kernel: [ pid ]   uid  tgid total_vm      rss nr_ptes swapents oom_score_adj name`
`Apr 10 12:10:00 devplab5ap1 kernel: [  537]     0   537    10748      882      24       49             0 systemd-journal`
`Apr 10 12:10:00 devplab5ap1 kernel: [  555]     0   555    81412        0      27      621             0 lvmetad`
`Apr 10 12:10:00 devplab5ap1 kernel: [  576]     0   576    10769        2      23      343         -1000 systemd-udevd`
`Apr 10 12:10:00 devplab5ap1 kernel: [  779]     0   779    29168       34      25       85         -1000 auditd`
`Apr 10 12:10:00 devplab5ap1 kernel: [  801]     0   801    20055       32       9       50             0 audispd`
`Apr 10 12:10:00 devplab5ap1 kernel: [  803]     0   803     6547       15      18       37             0 sedispatch`
`Apr 10 12:10:00 devplab5ap1 kernel: [  806]     0   806     4187        5      14       42             0 alsactl`
`Apr 10 12:10:00 devplab5ap1 kernel: [  811]     0   811   137501      128      87     3003             0 tuned`
`Apr 10 12:10:00 devplab5ap1 kernel: [  820]    70   820     7540       51      20       42             0 avahi-daemon`
`Apr 10 12:10:00 devplab5ap1 kernel: [  822]     0   822    61774      287      42      106             0 rsyslogd`
`Apr 10 12:10:00 devplab5ap1 kernel: [  823]     0   823    81601        0      63      274             0 ModemManager`
`Apr 10 12:10:00 devplab5ap1 kernel: [  825]     0   825    53064      134      54      298             0 abrtd`
`Apr 10 12:10:00 devplab5ap1 kernel: [  826]     0   826    52445        2      56      326             0 abrt-watch-log`
`Apr 10 12:10:00 devplab5ap1 kernel: [  835]     0   835    66789       83      43      127             0 vmtoolsd`
`Apr 10 12:10:00 devplab5ap1 kernel: [  837]   995   837     5667       28      15       38             0 chronyd`
`Apr 10 12:10:00 devplab5ap1 kernel: [  838]     0   838    32512        6      20      128             0 smartd`
`Apr 10 12:10:00 devplab5ap1 kernel: [  841]     0   841    52445       15      55      312             0 abrt-watch-log`
`Apr 10 12:10:00 devplab5ap1 kernel: [  844]   998   844     1084        8       7       21             0 lsmd`
`Apr 10 12:10:00 devplab5ap1 kernel: [  847]     0   847     8671       43      21       52             0 systemd-logind`
`Apr 10 12:10:00 devplab5ap1 kernel: [  848]     0   848   108068    12700      65     2907             0 accounts-daemon`
`Apr 10 12:10:00 devplab5ap1 kernel: [  849]   172   849    41155        5      17       48             0 rtkit-daemon`
`Apr 10 12:10:00 devplab5ap1 kernel: [  850]    81   850     7709      197      22      442          -900 dbus-daemon`
`Apr 10 12:10:00 devplab5ap1 kernel: [  864]    70   864     7507        6      19       52             0 avahi-daemon`
`Apr 10 12:10:00 devplab5ap1 kernel: [  865]     0   865     6482        4      16       47             0 atd`
`Apr 10 12:10:00 devplab5ap1 kernel: [  867]     0   867    28868      113      11       24             0 ksmtuned`
`Apr 10 12:10:00 devplab5ap1 kernel: [  869]     0   869    31575       25      20      129             0 crond`
`Apr 10 12:10:00 devplab5ap1 kernel: [  871]     0   871    74759        0      34      157             0 gdm`
`Apr 10 12:10:00 devplab5ap1 kernel: [  873]     0   873    95076      218      71      317             0 NetworkManager`
`Apr 10 12:10:00 devplab5ap1 kernel: [  888]     0   888     1621        1       9       28             0 iprupdate`
`Apr 10 12:10:00 devplab5ap1 kernel: [  890]     0   890     1621        1       9       28             0 iprinit`
`Apr 10 12:10:00 devplab5ap1 kernel: [  901]     0   901     9781        0       8       22             0 iprdump`
`Apr 10 12:10:00 devplab5ap1 kernel: [  932]     0   932    95634       87      42      128             0 gdm-simple-slav`
`Apr 10 12:10:00 devplab5ap1 kernel: [  943]     0   943    48065      133      86     2096             0 Xorg`
`Apr 10 12:10:00 devplab5ap1 kernel: [ 1169]     0  1169   121341        1     126     1122             0 libvirtd`
`Apr 10 12:10:00 devplab5ap1 kernel: [ 1176]     0  1176    20739       26      44      184         -1000 sshd`
`Apr 10 12:10:00 devplab5ap1 kernel: [ 1181]     0  1181    28320       18      11       24             0 rhsmcertd`
`Apr 10 12:10:00 devplab5ap1 kernel: [ 1232]    32  1232     9975       16      21       93             0 rpcbind`
`Apr 10 12:10:00 devplab5ap1 kernel: [ 1306]    29  1306    11639        1      27      209             0 rpc.statd`
`Apr 10 12:10:00 devplab5ap1 kernel: [ 2167]     0  2167    23446       20      43      239             0 master`
`Apr 10 12:10:00 devplab5ap1 kernel: [ 2199]    89  2199    23516       18      45      247             0 qmgr`
`Apr 10 12:10:00 devplab5ap1 kernel: [ 2212]     0  2212   106575     6938     100    12137             0 gdm-session-wor`
`Apr 10 12:10:00 devplab5ap1 kernel: [ 2274]    42  2274   175807      168     127     1305             0 gnome-session`
`Apr 10 12:10:00 devplab5ap1 kernel: [ 2277]    42  2277     3486        0      10       47             0 dbus-launch`
`Apr 10 12:10:00 devplab5ap1 kernel: [ 2286]    42  2286     7218        1      18      137             0 dbus-daemon`
`Apr 10 12:10:00 devplab5ap1 kernel: [ 2302]    42  2302    84958        0      35      160             0 at-spi-bus-laun`
`Apr 10 12:10:00 devplab5ap1 kernel: [ 2328]    42  2328     7127        0      18       84             0 dbus-daemon`
`Apr 10 12:10:00 devplab5ap1 kernel: [ 2331]    99  2331     3881       10      12       37             0 dnsmasq`
`Apr 10 12:10:00 devplab5ap1 kernel: [ 2333]    42  2333    32379        0      33      169             0 at-spi2-registr`
`Apr 10 12:10:00 devplab5ap1 kernel: [ 2343]    42  2343   234820      242     176     1622             0 gnome-settings-`
`Apr 10 12:10:00 devplab5ap1 kernel: [ 2352]     0  2352    59195       46      47      712             0 upowerd`
`Apr 10 12:10:00 devplab5ap1 kernel: [ 2402]    42  2402   380265    44576     374    10139             0 gnome-shell`
`Apr 10 12:10:00 devplab5ap1 kernel: [ 2403]   994  2403    83179        0      50      312             0 colord`
`Apr 10 12:10:00 devplab5ap1 kernel: [ 2406]     0  2406    42351        6      18       76             0 pcscd`
`Apr 10 12:10:00 devplab5ap1 kernel: [ 2412]    42  2412    93223        0      72      265             0 pulseaudio`
`Apr 10 12:10:00 devplab5ap1 kernel: [ 2420]    42  2420    45125        0      25      114             0 dconf-service`
`Apr 10 12:10:00 devplab5ap1 kernel: [ 2434]    42  2434   115290       78      44      457             0 ibus-daemon`
`Apr 10 12:10:00 devplab5ap1 kernel: [ 2439]    42  2439    77608        0      40      188             0 ibus-dconf`
`Apr 10 12:10:00 devplab5ap1 kernel: [ 2443]    42  2443    93196        0     101      513             0 ibus-x11`
`Apr 10 12:10:00 devplab5ap1 kernel: [ 2454]    42  2454    59162        0      36      182             0 ibus-engine-sim`
`Apr 10 12:10:00 devplab5ap1 kernel: [ 2941]    42  2941    80483      125      57      994             0 mission-control`
`Apr 10 12:10:00 devplab5ap1 kernel: [ 2947]    42  2947   137870      151     148     8000             0 goa-daemon`
`Apr 10 12:10:00 devplab5ap1 kernel: [22138]  1001 22138  1173816    33989     272    47429             0 java`
`Apr 10 12:10:00 devplab5ap1 kernel: [22159]  1001 22159    24077      178      53      526             0 httpd`
`Apr 10 12:10:00 devplab5ap1 kernel: [22161]  1001 22161     6045        8      17       43             0 rotatelogs`
`Apr 10 12:10:00 devplab5ap1 kernel: [22162]  1001 22162     6045        9      17       43             0 rotatelogs`
`Apr 10 12:10:00 devplab5ap1 kernel: [22163]  1001 22163     6045       10      17       42             0 rotatelogs`
`Apr 10 12:10:00 devplab5ap1 kernel: [22164]  1001 22164   505918     1606     107     1451             0 httpd`
`Apr 10 12:10:00 devplab5ap1 kernel: [22165]  1001 22165   505918     1199     106     1280             0 httpd`
`Apr 10 12:10:00 devplab5ap1 kernel: [22167]  1001 22167   505918     1147     106     1563             0 httpd`
`Apr 10 12:10:00 devplab5ap1 kernel: [22305]  1001 22305  1184447    93455     365    34465             0 java`
`Apr 10 12:10:00 devplab5ap1 kernel: [22456]  1001 22456  2093736   976531    2460   190295             0 java`
`Apr 10 12:10:00 devplab5ap1 kernel: [22507]  1001 22507  1179903    28233     250    39136             0 java`
`Apr 10 12:10:00 devplab5ap1 kernel: [22589]  1001 22589   505918     1817     107     1889             0 httpd`
`Apr 10 12:10:00 devplab5ap1 kernel: [17906]     0 17906    33920      170      66      128             0 sshd`
`Apr 10 12:10:00 devplab5ap1 kernel: [17916]  1001 17916    33953      155      65      145             0 sshd`
`Apr 10 12:10:00 devplab5ap1 kernel: [17917]  1001 17917    13840      104      31       41             0 sftp-server`
`Apr 10 12:10:00 devplab5ap1 kernel: [17946]     0 17946    33920       99      69      200             0 sshd`
`Apr 10 12:10:00 devplab5ap1 kernel: [17949]  1001 17949    33920       90      67      209             0 sshd`
`Apr 10 12:10:00 devplab5ap1 kernel: [17950]  1001 17950    13319       31      30      109             0 sftp-server`
`Apr 10 12:10:00 devplab5ap1 kernel: [ 1108]     0  1108    33920      245      68       54             0 sshd`
`Apr 10 12:10:00 devplab5ap1 kernel: [ 1110]  1001  1110    33920      238      68       60             0 sshd`
`Apr 10 12:10:00 devplab5ap1 kernel: [ 1111]  1001  1111    29199      396      15       63             0 bash`
`Apr 10 12:10:00 devplab5ap1 kernel: [ 3233]     0  3233    33920      126      68      174             0 sshd`
`Apr 10 12:10:00 devplab5ap1 kernel: [ 3235]  1001  3235    33956      131      66      169             0 sshd`
`Apr 10 12:10:00 devplab5ap1 kernel: [ 3236]  1001  3236    13840      146      30        0             0 sftp-server`
`Apr 10 12:10:00 devplab5ap1 kernel: [ 5433]    89  5433    23472       14      45      237             0 pickup`
`Apr 10 12:10:00 devplab5ap1 kernel: [14502]  1001 14502  1176456    53926     243     6934             0 java`
`Apr 10 12:10:00 devplab5ap1 kernel: [14523]  1001 14523    24075      659      52       57             0 httpd`
`Apr 10 12:10:00 devplab5ap1 kernel: [14525]  1001 14525     6045       51      18        0             0 rotatelogs`
`Apr 10 12:10:00 devplab5ap1 kernel: [14526]  1001 14526     6045       51      18        3             0 rotatelogs`
`Apr 10 12:10:00 devplab5ap1 kernel: [14527]  1001 14527     6045       50      17        2             0 rotatelogs`
`Apr 10 12:10:00 devplab5ap1 kernel: [14528]  1001 14528   505916     3084     107      304             0 httpd`
`Apr 10 12:10:00 devplab5ap1 kernel: [14529]  1001 14529   505916     3050     107      128             0 httpd`
`Apr 10 12:10:00 devplab5ap1 kernel: [14532]  1001 14532   505916     3400     107      244             0 httpd`
`Apr 10 12:10:00 devplab5ap1 kernel: [14668]  1001 14668  1193181   101013     366    20838             0 java`
`Apr 10 12:10:00 devplab5ap1 kernel: [14829]  1001 14829  3712960  1509022    3465   115939             0 java`
`Apr 10 12:10:00 devplab5ap1 kernel: [15649]     0 15649    33920      304      69        0             0 sshd`
`Apr 10 12:10:00 devplab5ap1 kernel: [15653]     0 15653    33920      301      69        0             0 sshd`
`Apr 10 12:10:00 devplab5ap1 kernel: [15678]     0 15678    28039       34      13        0             0 vmstat`
`Apr 10 12:10:00 devplab5ap1 kernel: [15679]     0 15679    33920      298      66        4             0 sshd`
`Apr 10 12:10:00 devplab5ap1 kernel: [15750]     0 15750    26984       33      11        0             0 iostat`
`Apr 10 12:10:00 devplab5ap1 kernel: [28173]  1001 28173   505916     3423     107       51             0 httpd`
`Apr 10 12:10:00 devplab5ap1 kernel: [28664]  1001 28664   505916     3401     107       49             0 httpd`
`Apr 10 12:10:00 devplab5ap1 kernel: [28986]  1001 28986   505916     3314     107       49             0 httpd`
`Apr 10 12:10:00 devplab5ap1 kernel: [29014]  1001 29014   505916     3707     107       49             0 httpd`
`Apr 10 12:10:00 devplab5ap1 kernel: [30073]  1001 30073   505916     2871     107       49             0 httpd`
`Apr 10 12:10:00 devplab5ap1 kernel: [30223]     0 30223    26973       22      10        0             0 sleep`
`Apr 10 12:10:00 devplab5ap1 kernel: [30231]  1001 30231   505916     1832     107       49             0 httpd`
`Apr 10 12:10:00 devplab5ap1 kernel: [30322]     0 30322    28279       64      13        0             0 bash`
`Apr 10 12:10:00 devplab5ap1 kernel: [30347]     0 30347    28279       64      11        0             0 bash`
`Apr 10 12:10:00 devplab5ap1 kernel:** Out of memory: Kill process 14829 (java) score 457 or sacrifice child**`
`Apr 10 12:10:00 devplab5ap1 kernel: Killed process 14829 (java) total-vm:14851840kB, anon-rss:6036088kB, file-rss:0kB`


After looking at the different parameters, found the the available SWAP memory was 2 Gb and the available was 0K, which I felt could be the root cause of the issue. The SWAP is 5 times less than the Memory.

But before that to confirm myself, also checked in other VM instances, and found that in those instance the SWAP was more than the Memory and it is set to Memory + 2 Gb.
