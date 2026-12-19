**Date:** 2026-12-08
**Subject:** [[Blogs]]  [[Cybersecurity]]
<u><b>Summary</b></u> 

As you may know Doordash has disclosed a breach and it's in the news right now. What hasn't been widely reported is that this is the SECOND confirmed breach that has happened in just over a year. The first incident was detected on October 25, 2025 and was a social engineering attack on a doordash employee, with users notified in November of that year. This current breach is separate. In their December 3rd disclosure, Doordash said attackers spent from October 22nd to November 25th probing their systems for weaknesses and used automated AI tools to exploit a vulnerability. This vulnerability exposed a vector for not only customer data but also contractor data(dashers).

Doordash hasn't named the exact tools or the endpoint that was hit, so anything beyond that comes down to piecing together how an attack like this could have happened.

# Severity 
In terms of severity for a company like Doordash this is a severe breach of data and lands at a 7+ in terms of severity for this attack. Doordash hasn't released an official victim count, but on December 4th a group calling themselves "The Cabal" claimed responsibility and said they took over 300 million consumer records. Have I Been Pwned has since verified a set of 273.9 million unique email addresses tied to the breach. Not every record had the same data in it (for most users it was just an email), and passwords, payment cards, and bank info weren't touched. Even so, this potentially hits hundreds of millions of current and past users.

# What Data Was Affected 
- email (the only thing exposed for most users)
- name
- phone numbers
- addresses(residential and drop off addresses)
- limited dasher stats for a small subset of drivers (delivery counts, first delivery date, referral bonus amounts)

What hasn't been confirmed is whether precise geographic locations, delivery instructions, or user IP addresses were part of this leak. Passwords, payment details, and government IDs were not accessed.

# Vectors of Attack(Speculative)
This was most likely done using an exposed endpoint like the Drive Developer API and custom AI tools (something like artex paired with llm agents) to automate the retrieval of customer data over time.

The reason the Drive API is a strong candidate in my mind goes back to a write-up from June 2026 by a researcher named j4eva. They found two unauthenticated bugs in Doordash's Drive tracking flow. One handed out Sendbird chat credentials to anyone who asked, letting you enumerate sequential customer IDs at roughly 25,000 names an hour. The other was a basic sequential IDOR on an order status endpoint where incrementing a tracking number returned customer names, home addresses, exact GPS coordinates, and dasher phone numbers. Doordash had accepted that report nine months earlier and still hadn't fixed it.

If a similar gap existed on the consumer side, an AI agent could probe for it, spot the missing auth check, and write a script to walk sequential IDs for weeks without tripping any alarms until the data was already gone.

# What you can do to defend yourself 📟
The biggest problem that comes out of a breach like this isn't someone logging into your account, it's scammers using your real name, phone number, and address to make their messages look legitimate.

- Watch out for unexpected texts, emails, or calls about a delivery issue, a refund, or "verifying your account." AI makes these scams clean and convincing, so good grammar isn't proof it's real.
- Never share your password or sign-in code. Doordash says they will never ask you for either.
- Check Have I Been Pwned (haveibeenpwned.com/Breach/DoorDash2026) to see if your email was in the leak.
- You don't need to reset your Doordash password since it wasn't taken, but if you reused that password anywhere else, change it on those sites and turn on MFA or passkeys.
- If you have questions, Doordash set up a dedicated line at +1-833-918-5951 (US/Canada) or +1-214-393-3323 (international). Have engagement number B177701 ready when you call.

<u><b>Links</b></u>
https://help.doordash.com/en-us/consumers/article/november-2026-security-incident
https://www.bleepingcomputer.com/news/security/doordash-discloses-data-breach-caused-by-ai-powered-cyberattack/
https://www.bleepingcomputer.com/news/security/doordash-hack-allegedly-exposed-274-million-email-addresses/
https://www.securityweek.com/doordash-user-information-compromised-in-ai-assisted-attack/
https://haveibeenpwned.com/Breach/DoorDash2026
https://j4eva.io/blog/doordash-sendbird-pii
https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/