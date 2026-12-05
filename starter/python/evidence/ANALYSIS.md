# PA2 Analysis

_Your evidence is `evidence/measurements.csv` and `evidence/throughput.svg` (from
`make measure`) and `evidence/pa2-capture.pcap`. Every number below comes from
those files and from your own profile. Formulas and their symbols are in the
PA2 brief, Section 4.3._

## Our profile and how we measured

_Paste the output of `python3 ~/csc4200-course/project/pa2/etpt_relay.py
--show-profile OWNER` (the repository owner's username), the commit `make measure` recorded, and anything
unusual about your runs._

```
profile for jmgreenlee63: one-way delay 25 ms, bottleneck rate 3000 kbit/s, queue 100 datagrams, seed 2613005664
```

Measured with `make measure` at commit `5a617fde50c4904fa9068cde516f72d9ccf65ed2` (2026-12-03), 3 runs per setting, 256 KiB file.

Some of the changes weren't commited when I ran measurements. 

## Facts

_Fill in every value. Use your profile for the first five and your
measurements.csv for the last three. Decimal numbers to at least two decimal
places; units as named. Do not change the key names or the `etpt-facts` label:
a script reads this block._

```etpt-facts
profile_delay_ms:          # one-way delay d from your profile, ms
profile_rate_kbps:         # bottleneck rate R from your profile, kbit/s
d_trans_ms:                # transmission delay of one full segment, L/R, ms
sw_predicted_kbps:         # predicted stop-and-wait goodput, kbit/s
w_fill_segments:           # window that just fills the link, segments
sw_measured_kbps:          # median goodput at W = 1, loss 0, from your CSV
plateau_kbps:              # highest median goodput at loss 0, from your CSV
plateau_window:            # the W at which it occurred (on a tie, the smaller W)
```

```etpt-facts
profile_delay_ms: 25.00
profile_rate_kbps: 3000.00
d_trans_ms: 2.77
sw_predicted_kbps: 155.23
w_fill_segments: 19.03
sw_measured_kbps: 147.70
plateau_kbps: 2748.60
plateau_window: 64
```


## Q1. Your segments on the wire

_From your capture, decode the header of the SYN, of the ACK that answers it,
and of the first data segment, field by field (give the frame numbers). Then
verify the first data segment's checksum: show the one's-complement sum of the
eight 16-bit header words with CHECKSUM taken as zero, and combine it with the
payload's sum (your own code may compute that part; say so). Finally: UDP
already has a checksum, so why does ETP-T need its own? (Think about where the
relay sits.)_

| Field | Frame 1 (SYN) | Frame 2 (ACK) | Frame 3 (Data) |
|---|---|---|---|
| VERSION | 0x01 (1) | 0x01 (1) | 0x01 (1) |
| FLAGS | 0x01 (1) | 0x02 (2) | 0x02 (2) |
| RESERVED | 0x0000 (0) | 0x0000 (0) | 0x0000 (0) |
| SEQ | 0x00000000 (0) | 0x00000001 (1) | 0x00000001 (1) |
| ACK | 0x00000000 (0) | 0x00000001 (1) | 0x00000001 (1) |
| LENGTH | 0x0000 (0) | 0x0000 (0) | 0x0400 (1024) |
| CHECKSUM | 0xFEFE (65278) | 0xFEFB (65275) | 0xE690 (59024) |

The packet capture was preformed using a 20,000 byte file with a window size of 4 over the loopback interface capturing full packets btween the sender and relay on UDP port 7000. The first three frames show how the connection is established and how data transmission begins over the network. The SYN starts with a secquence number of 0 and the reply ackknowledges sequence number 1. This is indicated that the receiver is ready for another segment. The first data segment is then using a sequence number 1. The first eight bytes of the payload contain the original fize size of 20,000 bytes. The checksum is then calculated y adding the 16 bit words of the header with the checksum field set to zero and the payload using one's compliment arithmetic.

ETP-T needs its own checksum because the relay is receiving a UDP packet and sends another UDP packet with a newly calculated sum. If the data get interupted or coruppted in some way inside the relay then the UDP checksum may not be able to detect the corruption. The ETP-T checsum allows the sender and reciver to verify that the data made it from end to end.

## Q2. The window and the bandwidth-delay product

_Describe your loss-0 curve. Compare it, window by window, with
min(W x stop-and-wait goodput, bottleneck capacity for file data). Where does it
stop growing, and how does that compare with w_fill_segments? Your plateau is
what fraction of the capacity line, and where does the rest go?_

Window (W)	Predicted (kbps)	Measured (kbps)	Ratio
1			   155.2           147.7            95.17%
2			   310.4           294.6            94.91%
4			   620.8           589.9            95.02%
8			   1241.6          1170.5           94.27%
16			   2483.2          2289.2           92.19%
32			   2953.8          2748.3           93.04%
64			   2953.8          2748.6           93.05%
128			   2953.8          1016.4           34.41%

The measured goodput looks like it approximately doubles as the windowsize increases from 1-16 then sizes 32 and 64 remains around 2750 kbps because the network reached its effective capacity. 

The goodput stops increasing significantly between window sizes 16 and 32. This matches the predicted window size of around 19 segments needed to fill the link. At W = 64, the measured goodput of 2748.6 kbps is around 93.1% of the theoretical capacity of 2953.8 kbps. The ideal transmission time was around 0.710 seconds compared to the measured time of 0.763 seconds. The additional time can be explained largely by filling the transmission pipeline and waiting for the final acknowledgments. At W = 128, the goodput decreases significantly because the relay queue becomes overloaded.


## Q3. Stop-and-wait

_Compare sw_measured_kbps with sw_predicted_kbps. Account for the difference:
what does the formula leave out that your real system does?_

With a window size of 1, the measured mediam goodput was 147.7 kbps compared to the predicted 155.2. This is around 4.8% lower than what was expected. The effective time per full sized data segment was around 55.4 ms compared to the predicted 52.8 ms. The median srtt_ms value of 54.90 ms shows that some of this additional delay occurs during each round trip.


However, it should be noted that the formula does not account for addtional processing time in the sender and reciver relay programs. It also does not fully account for ACK transmission times and delays cause by operating system scheduling. These additional delays can contribute to lower measured goodput.

## Q4. Loss, Go-Back-N and the queue

_How do 1% and 5% loss change goodput at small and large windows? Why does
Go-Back-N suffer more at large windows? Look at W = 128: what happened even at
loss 0? Use the fwd_dropped_queue and retransmissions columns, and say what a
sender would need to do to avoid it._

Window	0% loss	1% loss	5% loss
1	    147.7	141.1	127.7
2	    294.6	288.0	218.9
4	    589.9	550.9	426.3
8	    1170.5	897.7	452.9
16	    2289.2	1954.8	313.6
32	    2748.3	1404.7	247.4
64	    2748.6	1929.2	73.9
128	    1016.4	564.1	61.1

Smaller window sizes are less affected by packet loss than the larger ones are. At a window size of 1 the median goodput was 147.7, 141.1, and 127.7 kbps at packet loss rates of 0%, 1%, and 5%. However, at a window sizes of 64 the median goodput was 2748.6, 1929.2, and 73.9 kbps.

The significant decrease occurs because Go-Back-N retransmits multiple outstanding segments is lost. However, at a window size of 64 and a packet loss rate of 5% the fwd_dropped_loss cloumn shows between 42 and 64 forward packet loss. This contributed around 649 and 889 retransmissions.

At a window size of 128, the fwd_dropped_queue column shows between 47 and 49 dropped segments despite having a random pack loss rate of 0. This occurs because the window size exceeds the combined capacity of the bandiwdth delay products and relay queue which should be 119 segments. 

## Q5. The timer

_Using the srtt_ms and rto_ms columns, explain how your RTO relates to your round
trip at small windows and at W = 64, and why it changed. What does Karn's rule
protect against? What would happen in your profile with a fixed RTO of 20 ms,
and with a fixed RTO of 2 s?_

The formula used is : RTO = SRTT + 4 * RTTV AR

The original RTO is 500ms and the calculated RTO is restricted to 100ms and 2 seconds. Whenever a timeout occurs the RTO doubles without exceeding its max limit of 2 seconds. 

At W being 1 the median srtt_ms was 54.90 ms and the RTO remained at the minimum of 100ms. At W = 64 the SRTT increased to 161.46 ms and the RTO increased to 289.93 ms because of the queue delay and increasing the variation in RTT. 

Karn's rule prevents RTT samples from being collected from retransmitted segments because it is unclear which transmission the acknowledgment belongs to. Without this rule, the sender could calculate an inaccurate RTO.

A completely fixed RTO of 20 ms would cause an early retransmission because of the base RTT being around 50 ms. A fixed RTO of 2 seconds would avoid early retransmissions under normal working conditions but would really increase the time required to recover from packet loss.

At W = 1 and 5% loss, the median number of timeouts was 20. Assuming the same number of timeouts with a fixed 2-second RTO, approximately 40 seconds would be spent waiting for retransmission timers to expire.