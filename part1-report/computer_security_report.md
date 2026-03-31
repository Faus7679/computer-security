# Cover Page

**Title:** Computer Security Report  
**Course:** Computer Security  
**Topic:** Understanding Computer Security and Secure Software Development  
**Date:** March 24, 2026

# Computer Security

Computer security refers to a wide range of practices designed to protect computers, networks, programs, and data from attack, access, or unauthorized use. Computer security covers more than just defending against hackers. There are many types of computer security including policies, technical controls, secure development practices, monitoring solutions, and educated end users. Organizations require varying levels of computer security because attacks can occur at different layers such as physical computers/networks, application software, and sensitive data.

Cybersecurity measures ensure networks, devices, and data remain protected against online threats. One example of cybersecurity risk is ransomware, malware that encrypts data until payment is received. In 2017, WannaCry ransomware became prevalent worldwide after it exploited a vulnerability in Windows to infect hospitals, businesses, and government organizations. Cybersecurity also applies to critical infrastructure, such as the recent 2021 Colonial Pipeline ransomware attack that disrupted fuel supplies and impacted thousands of Americans daily.

Information or data security practices prevent sensitive information from being disclosed, modified, or accessed by unauthorized parties. Personal data like names, addresses, phone numbers, email addresses, and photos are examples of sensitive data. One prominent example of insecure data is the 2017 Equifax hack that exposed the private data of approximately 150 million customers, including Social Security numbers. Another example is the 2013 breach of major retailer Target, which exposed customer payment card data and personal information. Strong encryption, access controls, and audit monitoring can mitigate against data disclosure.

Hardware security focuses on preventing threats against physical computers, electronics, and integrated circuits. Hardware attacks can include physical theft, discovery of vulnerabilities unique to hardware, or modification to connected hardware devices. For example, recently disclosed processor vulnerabilities named Spectre and Meltdown represent hardware bugs that could allow programs to access privileged memory. Additionally, criminals have tampered with payment terminals and ATMs by attaching devices that skim card data and secretly record customers’ PIN numbers. Hardware components can become vulnerabilities themselves if they don’t receive proper attention.

Software security involves the procedures and principles used when writing programs to avoid security flaws or weaknesses. Software vulnerabilities can be exploited by hackers to gain unauthorized access or escalate privileges. One example of insecure software is Log4Shell, a recently discovered vulnerability affecting the Java Logging Library (Log4j). This vulnerability could be exploited remotely by an attacker to run malicious code within vulnerable systems. Another famous example is a supply-chain attack in which malicious code was inserted into the legitimate SWCode software updates of SolarWinds. Once installed by customers, the attackers gained access to the victim’s networks. Software is often the root cause of significant vulnerabilities.

Secure software development begins with using appropriate process models and process activities. Models include Waterfall which works in static, sequential phases, Iterative which creates incremental versions of the product, Spiral which focuses on analyzing risks, and Agile which focuses on adaptive planning. Activities include gathering requirements, system analysis and design, software implementation, testing, deployment, and software maintenance. These activities should incorporate security at each stage rather than as an afterthought.

Process improvement strategies like code review, threat modeling, security training, static analysis, dependency scanning, and continuous integration techniques will increase quality and maintainability. Assessments such as CMMI and DevSecOps along with retrospective meetings can help teams improve over time. If developers know what security controls to use, follow coding standards, and build effective defense systems into their design, applications will have a stronger security posture.

To build a secure computer program, first define the security requirements. Determine which assets need protecting, what threats are relevant, and if any compliance regulations must be considered. Next, develop a threat model and design countermeasures into the system. This can include authentication and authorization controls, input validation, encryption, and audit logging. Developers should follow best practices during implementation and use reliable libraries. After programming is complete, conduct testing such as unit tests, integration tests, static analysis, and penetration testing. Once testing is successful and the software is hardened, add proper documentation and validate with stakeholders. Finally, continue to monitor the software for suspicious behavior, apply patches, and perform incident response if necessary. Reassess the system and processes periodically to maintain security.

Computer security includes a wide range of strategies that focus on different goals. Cybersecurity protects networks and data online, information security protects data itself, hardware security secures physical computers and components, and software security reduces vulnerabilities at the code level. All of these examples have taught us valuable lessons when building more secure systems. Regardless of what development model or activities are used, teams should improve their security practices over time. By including security in each stage of the development lifecycle, software can remain secure from start to finish.

References

https://en.wikipedia.org/wiki/List_of_data-breaches

https://www.csoonline.com/article/3367857/ransomware-attacks-targeting-colonial-pipeline-leaked.html

https://en.wikipedia.org/wiki/WannaCry_ransomware_attack

https://www.bankinfosecurity.com/target-data-breach-how-many-more-aid443215

https://www.synopsys.com/blogs/software-security/spectre-and-meltdown-vulnerabilities/

https://www.acquirrion.com/blog/cyber-security/lessons-from-the-skimming-game-how-to-protect-yourself-against-atm-skimming#:~:text=ATM%20skimming%20attacks%20involve%20criminals,and%20install%20their%20device%20inside.

