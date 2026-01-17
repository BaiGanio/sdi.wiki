- [[« Home|Home]] 

Additional elements to include in the **initial blueprint** from Chapter III → Step 2 : Propose high level design

### 📐 1. Define system boundaries
**Clarify what the system does and does not do.**
- This prevents over‑engineering and shows you can scope realistically.

### 🔄 2. Identify core workflows
**Not just use cases — but the actual flows:**
- How data enters the system
- How it’s processed
- How it’s retrieved

This helps the interviewer see your mental model of the system.

### 🧱 3. Choose high‑level architectural style
**Briefly justify whether the system leans toward:**
- Microservices
- Monolith
- Event‑driven
- Stream‑processing
- CQRS

This shows intentionality, not guesswork.

### 🗂️ 4. Early data‑model sketch
**A lightweight outline of key entities (User, Tweet, Message, URLMapping, etc.) and their relationships.**
- Not a full schema — just enough to anchor the design.

### 🧭 5. Identify critical constraints
**Call out the constraints that will shape the architecture:**
- Consistency vs availability
- Real‑time vs eventual
- Read‑heavy vs write‑heavy
- Hot partitions or hotspots

This shows you’re thinking ahead.

### 🛡️ 6. High‑level failure strategy
**A quick note on:**
- Replication
- Redundancy
- Graceful degradation

This signals that reliability is part of your design from the start.

### 📊 7. Early scaling strategy
**Not the deep dive — just the direction:**
- Horizontal vs vertical scaling
- Stateless vs stateful components
- Caching layers

This proves your blueprint isn’t static.

---