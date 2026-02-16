### Step 1. Understand the problem
To design a such system few key point should be clarified
 - The traffic volume (could be around 100 million URLs/day)
 - Allowed characters (0-9, a-z, A-Z)
 - How short should be (100 B)
 - Should be able to be updated or deleted
 - How long should be stored (10 years)

#### Back of the envelope estimation
- Writes per second: 100 million / 24 hours / 3600 seconds = 1160
- Reads per second: 1160 * 10 = 11600 (ratio read:write ↔ 10:1)
- Total records for 10-year period: 100 million * 365 days * 10 years = 365 billion records
- Total storage for 10-year period: 365 billion * 100 bytes * 10 years = 365 TB

### Propose high-level design