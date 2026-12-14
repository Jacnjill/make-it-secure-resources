---
title: "Course series #110: Understanding Modern Evasion So Your Telemetry Never Goes Blind"
---

# Course series #110: Understanding Modern Evasion So Your Telemetry Never Goes Blind

*LinkedIn course series · Sunday 17 December 2028*

The learning resources linked from this post in Raja Ali's "5 best sites" course series, with credit to each publisher.

## Sources and further reading

1. **[Design Issues of Modern EDRs: Bypassing ETW-Based Solutions](https://www.binarly.io/blog/design-issues-modern-edrs-bypassing-etw)**  
   Publisher: binarly.io  
   Why read it: Binarly's research examines how Event Tracing for Windows (ETW) blind spots arise, helping defenders architect layered telemetry that does not hinge on a single userland feed.

2. **[x86 Instruction Reference: RET — Return From Procedure](https://www.felixcloutier.com/x86/ret)**  
   Publisher: felixcloutier.com  
   Why read it: A crisp assembly reference explaining the `RET` (`0xC3`) instruction—essential context when analysing why attackers attempt single-byte function patches against logging APIs like `EtwEventWrite`.

3. **[Process Injection Detection with Sysmon](https://letsdefend.io/blog/process-injection-detection-with-sysmon)**  
   Publisher: letsdefend.io  
   Why read it: A hands-on blue-team tutorial mapping concrete Sysmon Event IDs (such as Event ID 8 and Event ID 10) to actionable alerts you can test in your own lab today.

4. **[Evasive Phishing Campaign Using Cloudflare R2 and Turnstile](https://threatlabs.netskope.com/blog/2023/08/evasive-phishing-campaign-steals-cloud-credentials-using-cloudflare-r2-and-turnstile)**  
   Publisher: threatlabs.netskope.com  
   Why read it: Netskope Threat Labs dissects how attackers abuse legitimate cloud storage and human-verification gates to hide credential-harvesting pages from automated URL scanners.

5. **[Process Mockingjay: Echoing RWX in Userland](https://www.securityjoes.com/blog/process-mockingjay-echoing-rwx-in-userland-to-achieve-code-execution-imported)**  
   Publisher: securityjoes.com  
   Why read it: The original Security Joes research paper detailing how legitimate vulnerable DLLs can be abused for userland code execution, giving blue teams the root-cause understanding needed to hunt it reliably.

---

[Raja Ali on LinkedIn](https://www.linkedin.com/in/rajaali/) · [Cyber Toolkits on Payhip](https://payhip.com/JCyberForceToolkits) · [All resources](https://jacnjill.github.io/make-it-secure-resources/)
