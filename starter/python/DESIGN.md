# PA2 Design — ETP-T

## 1. Architecture

_The segment codec is in the etpt.py, and the transport is in transport_etpt.py, etpt_send.py sends the application to the transport.py, which sends it to transport_etpt.py, and then to etpt.py. If we're talking about receiving, the etpt_recv.py calls the transport.py, then transport_etpt.py, then etpt.py. The loop that waits is in process_events() in transport_etpt.py. A connection keeps: window, send_base, next_seq, srtt, unacked, rttvar, rto, timer_started, retries, and fin_acked for sending. A connection keeps: expected_seq, recv_buffer, peer_fin, and last_received for receiving._

## 2. Segments and the checksum

_In etpt.py, encode() creates a 16 byte header (VERSION, flags, etc) and it checks for the payload being too big, sets the checksum to 0, then calculates the checksum, and remakes the original into a header with the calculated checksum. Everytime a segment is received it recalculates the checksum. Specification §6.1 happens in decode() in etpt.py. It validates if the datagram is 16 bytes, if the checksum = 0, version is 1, reserved = 0, there are no unsupported flag bits, if the payload length is too big, and finally with the length of the header is longer than the payload. I mostly checked the checksum through the unit tests in etpt_selfcheck.py (specifically R03 and R07), Claude also assisted with some checksum verification.

## 3. The sender: window, timer, Go-Back-N

_The sending window is primarily in send_all(), queue_seg(), and handle_ack(). The size of the window is configured in set_window() (default is 8 segments), and send_all() divides its data into payloads of 1024 bytes. The timer starts when the first outstanding segment is sent, it restarts after the sender receives information that SOME of the outstanding segments have been acknowledged, but not all of them it also restarts when a retransmission timeout happens. The timer stops when all outstanding segments have been acknowledged. On a timeout all of the outstanding segments are retransmitted after increasing the timeout counter and changing the boolean for retransmittion T/F to True on each segment. Old/repeated acknowledgements are ignored in handle_ack(), while corrupted acknowledgements are rejected in decode_seg() and etpt.decode()._

## 4. The retransmission timeout

_In update_rto() it uses the RFC 6298 estimation approach when dealing with SRTT, RTTVAR, and RTO. When queue_seg() sends a segment it records it transmission time and the retransmitted status is initially false, when its retransmitted through handle_tout() its set to true. So if no segments have been retransmitted the most recently queued segment is used to calculate RTT, if any segment acknowledged has eben retransmitted the acknowledgement is excluded from the RTT. We used exponential backoff for the RTO, so after hitting its inital timeout of 500ms, it increases the maximum time to 1000ms up to a hard limit of 2000ms._

## 5. The receiver

_In handle_seg() it compares sequence numbers against the expected sequence numbers so that the delivery is in order. After a valid data/FIN segment the receiver sends out a cumulative acknowledgement with the expected sequence number. If the sequence number is less than the expected sequence number we discard the duplicate, if the opposite we discard the out of order segment. For our project we do not buffer out of order segments and discard them._

## 6. Opening and closing

_In listen() it creates a UDP socket, the accept() waits for a valid SYN while connect() starts the process. Once the sender transmits the SYN with sequence #0, acknowledgement #0, and no payload the receiver validates it and records the adrress, sets sequence # to 1, and sends acknowledgment #1. Once the sender gets the acknowledgement it knows the connection is established now. The close() function waits until everythings acknowledged then transmits the FIN with the acknowledged flag enabled and waits for FIN to be acknowledged. After both FIN conditions have been fulfilled, the connection lingers for 2 seconds then closes the UDP socket. When a SYN is lost connect() retransmits the SYN after the time runs out, if a SYN acknowledgement is lost the sender retransmits the SYN and handle_seg() will know that the SYN was repeated. If a FIN is lost it remains in conn.unacked and is retransmitted through handle_tout(). If the final ACK is lost the linger period gives it a window to transmit another final ACK before the socket is closed. Starting at segment 0 makes the following sequence numbers predictable, which could let an attacker reuse segments or forge their own._

## 7. Toward the project

_The Connection class and event handler are both bidirectional. We would still have to change and test if the error handling will be compatible, whether the server can handle simultaneous clients, or whether HELLO, LIST, GET, PUT, and BYE from PA1 would work with what we have in PA2. PA1 relys on TCP for sequence numbers, acknowledgements, and duplicates but UDP you have to do all of that work manually. _

## 8. Testing

_For the README.md we had to run a 64 KiB file with a window size of 16 (results are there) through the relay to test the window size, rto, latency, etc affects the performance.  _
