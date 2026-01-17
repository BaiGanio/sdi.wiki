- [[« Home|Home]] 

## YouTube‑like Video Platform
Assume 100 million daily active users. 
- Each watches 10 videos/day on average. 
- Average video size is 50 MB. Retention: 3 years.

QPS (video views):  
100M × 10 ÷ 86,400 ≈ 11,500 views/sec  
Peak ≈ 23,000 views/sec

Storage:  
Daily storage = 100M × 10 × 50 MB = 50 PB/day  
Three‑year retention ≈ 50 PB × 365 × 3 ≈ 54,000 PB (~54 EB)

---

## WhatsApp‑like Messaging System
Assume 1 billion users, 60% daily active. 
- Each active user sends 20 messages/day.  
- Average message size: 200 bytes. Retention: 1 year.

QPS (messages sent):  
600M × 20 ÷ 86,400 ≈ 140,000 messages/sec  
Peak ≈ 280,000 messages/sec

Storage:  
Daily storage = 600M × 20 × 200 B ≈ 2.4 TB/day  
One‑year retention ≈ 2.4 TB × 365 ≈ 876 TB (~0.9 PB)

---

## TODO: Netflix, Uber, Dropbox, Reddit