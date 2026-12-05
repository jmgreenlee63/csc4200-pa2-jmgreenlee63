# PA2 — ETP-T: a Reliable Transport over UDP

**Team:** _each member's full name, GitHub username and course (CSC 4200 or 5200), one per line; a student working alone lists one_
**Language:** _Python_
**Our profile:** _one-way delay 15 ms, bottleneck rate 6000 kbit/s, queue 100 datagrams, seed 3003191491_
**Submitted commit:** _the SHA you paste into Canvas_

## Build and run

```
make build
./etpt-recv --port 7001 --out scratch/copy.bin                     # terminal 1
python3 ~/csc4200-course/project/pa2/etpt_relay.py --listen 7000 \
        --to 127.0.0.1:7001 --profile OWNER                        # terminal 2
./etpt-send --host 127.0.0.1 --port 7000 --file scratch/small.bin --window 16   # terminal 3
```

## Results from Build and Run

ETPT-SEND bytes=65536 seconds=0.2713 goodput_kbps=1932.5 window=16 segments_sent=68 retransmissions=0 timeouts=0 rtt_samples=67 srtt_ms=54.54486400596631 rto_ms=100.0 checksum_failures=0

## What works and what does not

_Be specific and honest. Paste the `Execution: N / 30 points` and `Build and
repository: N / 10` lines from `make check`. List any test that fails and what
you believe the cause is. Known limitations go here, not in a footnote. An
honest "S10 fails because ..." earns more than silence._

Sender tests (your etpt-send; a scripted receiver)
  S01  PASS   2 pt  64 KiB through the relay; stats line; ACKs the receiver's FIN
  S02  PASS   2 pt  256 KiB with 5% loss each way
  S03  PASS   2 pt  reordering, jitter and duplicates
  S04  PASS   2 pt  5% corruption each way: corrupted ACKs ignored
  S05  PASS   2 pt  window: reaches exactly W outstanding, never more (W = 4, 32)
  S06  PASS   2 pt  Go-Back-N timeout: resends all outstanding; RTO from samples; backoff
  S07  PASS   1 pt  every segment sent has a valid header and checksum
  S08  PASS   1 pt  empty file
  S09  PASS   1 pt  no receiver: 9 SYNs, then exit 2
  S10  PASS   2 pt  600 ms round trip: RTO adapts (RFC 6298, Karn)
  S11  PASS   1 pt  srtt_ms and rto_ms reflect the real round trip

Receiver tests (your etpt-recv; a scripted stop-and-wait sender)
  R01  PASS   2 pt  64 KiB through the relay; stats line; sends its own FIN
  R02  PASS   2 pt  5% loss and 5% duplicates each way
  R03  PASS   2 pt  10% corruption: every corrupted segment counted, none delivered
  R04  PASS   2 pt  out-of-order and repeated segments: cumulative ACKs
  R05  PASS   1 pt  repeated SYN acknowledged
  R06  PASS   1 pt  FIN retransmitted until ACKed; repeated FIN re-ACKed in linger
  R07  PASS   1 pt  malformed datagrams counted and ignored
  E01  PASS   1 pt  your sender to your receiver: 2% loss, reordering, 4 Mbit/s

Repository (scored by the same rules at grading)
  build 3/3  (assumed: --no-build)
  required files 2/2
  commit history 3/3  (15 commits on 4 day(s))
  transport seam 2/2
  Build and repository: 10 / 10

Evidence and documents
  - measurements.csv: measured with uncommitted changes (allowed, but commit first next time)
  - measurements.csv: full sweep for jmgreenlee63 (72 runs), all intact
  - capture has 26 ETP-T segments but is missing data
  - ANALYSIS.md: etpt-facts still empty: profile_delay_ms, profile_rate_kbps, d_trans_ms, sw_predicted_kbps, w_fill_segments, sw_measured_kbps, plateau_kbps, plateau_window

Execution: 30 / 30 points
Evidence, design and documentation are scored by people, using the bands in the PA2 brief.

## Who did what

_One short paragraph or table per member: what each of you designed, wrote, tested
and measured. Commit under your own name, so the history agrees with this. Every
member must still be able to explain every part._

Alec Szczechowicz: Fixed (what the etpt.py bug was) in etpt.py and (what was fixed) in transport_etpt.py. Ran the self-check (Execution 30/30, Build and repository 10/10). Ran the full measurement sweep for our profile. Recorded and decoded the loopback capture, including verifying the first data segment's checksum by hand. Wrote the analysis in evidence/ANALYSIS.md. Also fixed the Windows line endings on the launchers so they run on Linux.

John Greenlee: Did most of the coding for etpt.py and transport_etpt.py, and got the code to the position where it passed each unit test. 

## Files

| File | What it is |
|---|---|
| `src/...` | |
| `DESIGN.md` | design document |
| `AI_USE.md` | AI-use disclosure and log |
| `evidence/pa2-capture.pcap` | loopback capture of one transfer through the relay |
| `evidence/measurements.csv` | the full measurement sweep for our profile |
| `evidence/throughput.svg` | the plot the sweep produced |
| `evidence/ANALYSIS.md` | our analysis |

---

## Authorship statement

Each of us who signs below is an author of this submission. Except where this
README or `AI_USE.md` says otherwise, we wrote, or rewrote and understand, every
part of it — code, documents and evidence — and each of us can explain any line of
it to the instructor or GTA. Each of us is responsible for its correctness,
including any part a generative AI tool helped us produce. Our use of AI tools is
disclosed in full in `AI_USE.md`. The capture and measurements in `evidence/` come
from our own programs, run by us. _Every member signs on a line of their own;
add a line for each member._

**Signed:** _John Greenlee and _  **Date:** _12/4/2026_
**Signed:** _Alec Szczechowicz and _  **Date:** _12/4/2026_