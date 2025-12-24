| Topic | Your Mistake | 🧠 The Memory Hook |
| :--- | :--- | :--- |
| **1. Scanning Fragile (IoT/OT) Networks** | You focused on "Evasion" (fragmentation) instead of Safety. Sending any packet to legacy ports can crash them. | "Listen (Sniff) before you Talk (Scan)." |
| **2. Time-Based SQL Injection** | You forgot the logic. It's not just "it sleeps"; it's comparing Response Times. | "The Stopwatch Test: 0.5s vs 5.5s" |
| **3. Stored XSS (Proof of Concept)** | You suggested `alert()` boxes or visible HTML. This effectively "defaces" the app and panics the client. | "Invisible Evidence: `Console.log()` or Burp Collaborator" |
| **4. Linux SUID vs. Sudo** | You confused User Permission (`sudo`) with File Permission (SUID). You don't need sudo if the file has the power. | "The Badge Swap: The FILE holds the Root power, not you." |
| **5. Lateral Movement (PsExec)** | You didn't know the mechanism. It's not magic; it uses SMB (Port 445) to create a Windows Service. | "SMB -> Upload -> Service -> Run" |
| **6. Critical Findings (Friday 5 PM)** | (Implied) Risk of leaving or emailing. You must Call and Stay until acknowledged. | "If it's Critical, you don't go home." |