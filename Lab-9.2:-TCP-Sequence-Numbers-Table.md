# Lab 9-2: TCP Sequence Numbers Table

| --- | SRC IP | DST IP | SRC Port | DST Port | SEQ # | ACK # | Data Length | 
| --- | ------ | ------ | -------- | -------- | ----- | ----- | ----------- | 
| SYN | 216.93.147.23 | 66.211.183.135 | 4181 | 80 | 330 | - | 0 | 
| SYN/ACK | 66.211.183.135 | 216.93.147.23 | 80 | 4181 | 1200 | 331 | 0 | 
| ACK | 216.93.147.23 | 66.211.183.135 | 4181 | 80 | 331 | `1201` | 0 | 
| Browser GET | 216.93.147.23 | 66.211.183.135 | `4181` | `80` | 331 | 1201 | 428 | 
| Web Server ACK | 66.211.183.135 | 216.93.147.23 | 80 | 4181 | 1201 | `759` | 0 | 
| Web Response 1 | 66.211.183.135 | 216.93.147.23 | 80 | 4181 | 1201 | `759` | 1460 | 
| Browser ACK | 216.93.147.23 | 66.211.183.135 | 4181 | 80 | 759 | 2661 | 0 | 
| Web Response 2 | 66.211.183.135 | 216.93.147.23 | `80` | `4181` | `2661` | `759` | 1460 | 
| Browser ACK | 216.93.147.23 | 66.211.183.135 | 4181 | 80 | `759` | `4121` | 0 | 
> BE CAREFUL! Notice the patterns, see which sequence we are in dependent on which data load is being discussed and acknowledged. The first attempt I wrote 760 instead of 759 for the third and second to last boxes. 
