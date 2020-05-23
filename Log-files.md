*Note:* For the purposes of this design, the "client" is the DOS machine that is transmitting the data, and the "server" is the Windows/Linux machine that receives it and manages the operation.

[GNU `ddrescue`](https://www.gnu.org/software/ddrescue/) uses a fairly easily understood log file to track the progress of a transfer.  Here's an example of one of those files.

```
# Mapfile. Created by GNU ddrescue version 1.25
# Command line: ddrescue -r 100 /dev/sdc sdc.img sdc.log
# Start time:   2020-04-21 20:02:53
# Current time: 2020-04-21 20:13:13
# Retrying bad sectors... Retry 2 (forwards)
# current_pos  current_status  current_pass
0x14F585800     -               3
#      pos        size  status
0x00000000  0x14F585000  +
0x14F585000  0x00001000  -
0x14F586000  0x16B8A000  +
```

We could do something similar for this project, but include some additional information beyond what the `status` field has (such as the specific error code).  We'd continue to use LBA positions, but we'd record the CHS geometry in the log.  When the client connects to the server, it will need to send the geometry data at the beginning.  If the server is already expecting to continue a transfer, the geometry *must* match what it's expecting.
