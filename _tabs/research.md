---
layout: page
title: Research
icon: fas fa-microscope
order: 3
permalink: /research/
categories: [research]
shell: false
---

<div class="container research-page">
  <header class="page-head research-page-head">
    <p class="eyebrow">ACADEMIC WORK</p>
    <h1>Research</h1>
    <p>Current thesis and paper work exploring post-quantum security and digital forensics.</p>
  </header>

  <div class="grid research-list">
    <article class="card research-card">
      <p class="card-meta"><span class="chip chip-accent">Master’s Thesis</span><span class="chip">In progress</span></p>
      <h2>Post-Quantum Cryptography Migration in Secure Network Communication: Technical Challenges, Security Implications, and the Role of AI-Based Monitoring</h2>
      <details class="research-details">
        <summary>Read thesis proposal</summary>
        <div class="research-proposal">
          <section>
            <h3>1. Background and Motivation</h3>
            <p>The development of quantum computing presents a significant challenge to the cryptographic mechanisms that currently protect digital communication and information systems. Many widely used public-key cryptographic algorithms rely on mathematical problems that could become vulnerable to sufficiently powerful quantum computers. This creates an increasing need for organizations to prepare for the transition from classical cryptography to Post-Quantum Cryptography (PQC).</p>
            <p>However, migrating to post-quantum cryptography is not simply a matter of replacing existing algorithms with new ones. It introduces several technical, security, and operational challenges that need to be understood before large-scale deployment.</p>
            <p>The adoption of PQC may affect the performance of existing systems due to larger cryptographic keys, signatures, and ciphertexts, resulting in increased bandwidth consumption, processing time, memory requirements, and network latency. These changes may also create compatibility and interoperability problems across existing communication protocols, network infrastructure, security appliances, and resource-constrained devices.</p>
            <p>Another important concern is the complexity of managing the migration itself. Organizations may not have complete visibility into where cryptographic algorithms are used across their systems, making it difficult to identify dependencies, plan replacements, and manage the transition securely. Other concerns include hybrid cryptographic approaches, downgrade attacks, key management, cryptographic agility, and the security of existing implementations.</p>
            <p>Furthermore, the migration to PQC may have implications for existing security monitoring systems. Machine learning-based traffic classification, intrusion detection, and network monitoring technologies rely on characteristics of network traffic to identify suspicious activities and potential threats. Changes introduced by PQC may affect these characteristics, potentially requiring existing monitoring systems to be reassessed or retrained.</p>
            <p>These challenges motivate the need for a broader investigation into the implications of PQC migration, particularly regarding security, performance, compatibility, migration readiness, and the future of AI-based network monitoring.</p>
          </section>

          <section>
            <h3>2. Problem Statement</h3>
            <p>Although post-quantum cryptographic standards and implementations are becoming available, their adoption across existing digital infrastructure presents challenges that extend beyond the cryptographic algorithms themselves.</p>
            <p>Organizations need to understand how PQC affects their existing systems, how to maintain security and interoperability during the transition, and how to manage the additional computational and communication requirements.</p>
            <p>There are also concerns about the security of hybrid implementations, cryptographic dependencies, implementation vulnerabilities, and the readiness of existing infrastructure. At the same time, the potential impact of PQC adoption on AI-based network monitoring and intrusion detection systems raises additional questions about the reliability of existing security mechanisms.</p>
            <p>Despite ongoing standardization and research, further investigation is needed to understand how these challenges interact in practical deployment environments and to identify areas where existing solutions and approaches remain insufficient.</p>
          </section>

          <section>
            <h3>3. Research Aim</h3>
            <p>The main aim of this research is to investigate the technical and security challenges associated with migrating existing systems from classical cryptography to post-quantum cryptography, with particular attention to performance, compatibility, migration approaches, and the implications for AI-based network monitoring systems.</p>
            <p>The research will also seek to identify existing limitations and potential research gaps that could contribute to more secure and practical PQC migration strategies.</p>
          </section>

          <section>
            <h3>4. Research Objectives</h3>
            <p>The research will focus on the following objectives:</p>
            <ol>
              <li><strong>Security implications:</strong> Investigate the security challenges associated with PQC migration, including hybrid cryptography, downgrade attacks, implementation vulnerabilities, and uncertainty surrounding long-term security.</li>
              <li><strong>Performance:</strong> Examine the performance implications of PQC, including computational overhead, handshake latency, bandwidth consumption, memory requirements, and power consumption.</li>
              <li><strong>Compatibility and interoperability:</strong> Investigate the potential impact of PQC on existing communication protocols, network infrastructure, cryptographic libraries, and hardware components.</li>
              <li><strong>Migration challenges:</strong> Explore cryptographic discovery, dependency management, key management, cryptographic agility, and the challenges organizations face when planning and implementing PQC migration.</li>
              <li><strong>AI-based network monitoring:</strong> Investigate how the adoption of PQC may affect existing machine learning-based traffic classification, intrusion detection, and network monitoring systems, particularly regarding detection accuracy, visibility, and the need for model adaptation.</li>
              <li><strong>Research gap identification:</strong> Review existing research and practical approaches to identify limitations, unresolved challenges, and opportunities for further investigation.</li>
            </ol>
          </section>

          <section>
            <h3>5. Research Questions</h3>
            <p>The research will initially be guided by the following questions:</p>
            <ul>
              <li>What are the main technical and security challenges involved in migrating existing systems to post-quantum cryptography?</li>
              <li>How does the adoption of PQC affect system performance and network communication?</li>
              <li>What compatibility and interoperability challenges may arise when integrating PQC into existing protocols and infrastructure?</li>
              <li>What are the main difficulties in discovering cryptographic dependencies and managing the migration process?</li>
              <li>How might PQC migration affect existing AI-based network monitoring, traffic classification, and intrusion detection systems?</li>
              <li>What limitations exist in current migration approaches, and where are further research and practical improvements needed?</li>
            </ul>
            <p>These questions may be refined as the literature review progresses and a more specific research gap is identified.</p>
          </section>

          <section>
            <h3>6. Proposed Research Methodology</h3>
            <p>The research will initially follow a literature-based and exploratory approach to develop a comprehensive understanding of the current PQC migration landscape.</p>
            <p>First, a review of academic literature, technical standards, existing implementations, and recent research will be conducted to understand the current state of post-quantum cryptography migration. Particular attention will be given to security, performance, compatibility, migration strategies, and AI-based network monitoring.</p>
            <p>Second, the identified challenges will be analyzed to understand which areas have already been sufficiently investigated and which remain insufficiently addressed.</p>
            <p>Based on the findings, the research scope will be narrowed to one or more specific problems that can be investigated within the available time and resources.</p>
            <p>Depending on the identified research gap, the practical component may involve experimental evaluation, benchmarking, implementation testing, or the assessment of existing network monitoring approaches.</p>
          </section>

          <section>
            <h3>7. Expected Outcomes and Contributions</h3>
            <p>The expected outcome of this research is a structured understanding of the challenges associated with transitioning existing systems to post-quantum cryptography.</p>
            <p>The research aims to:</p>
            <ul>
              <li>Identify important security, performance, compatibility, and migration challenges.</li>
              <li>Understand the practical implications of integrating PQC into existing digital infrastructure.</li>
              <li>Examine potential consequences for existing AI-based network monitoring and intrusion detection systems.</li>
              <li>Identify limitations in current research and migration approaches.</li>
              <li>Propose practical recommendations or an experimental approach addressing a specific research gap identified during the investigation.</li>
            </ul>
            <p>Ultimately, the research aims to contribute to achieving secure, reliable, and practical post-quantum cryptography migration.</p>
          </section>
        </div>
      </details>
    </article>

    <article class="card research-card">
      <p class="card-meta"><span class="chip chip-accent">Research Proposal</span><span class="chip">In progress</span></p>
      <h2>From RAM to C2: Reconstructing Malware Behaviour Through Memory Forensics</h2>
      <p class="research-subtitle">A study of suspicious process execution, memory artefacts and network activity</p>
      <details class="research-details">
        <summary>Read research proposal</summary>
        <div class="research-proposal">
          <section>
            <h3>1. Background and Motivation</h3>
            <p>When malware is investigated, the files left on a computer do not always explain everything that happened. Some activity takes place only while the system is running. For example, a malicious program may:</p>
            <ul>
              <li>execute code inside another process;</li>
              <li>load unusual components into memory; or</li>
              <li>communicate with a remote server.</li>
            </ul>
            <p>If these actions are not recorded clearly on disk, important details may be missed. This research will look at how memory forensics can help uncover these activities and connect them to form a clearer picture of an incident.</p>
          </section>

          <section>
            <h3>2. Aim and Research Questions</h3>
            <p>The main aim is to examine how memory artefacts can be used to reconstruct suspicious process activity and associate it with network communication on a Windows system.</p>
            <p>The study will address three questions:</p>
            <ol>
              <li>What memory indicators can help identify suspicious process behaviour, including possible process injection?</li>
              <li>Can network artefacts in a memory image be linked to the process responsible for the communication?</li>
              <li>How reliable are these findings, and what information may be missing or misleading?</li>
            </ol>
          </section>

          <section>
            <h3>3. Proposed Methodology</h3>
            <p>I plan to use an isolated Windows virtual machine and compare a clean baseline with controlled test scenarios. I will:</p>
            <ol>
              <li>Capture memory from the clean system.</li>
              <li>Run selected benign simulations that generate observable process and network activity.</li>
              <li>Capture memory again and compare the results.</li>
              <li>Analyse the memory images, focusing on:
                <ul>
                  <li>process lists and relationships;</li>
                  <li>loaded modules;</li>
                  <li>unusual memory regions; and</li>
                  <li>network connection artefacts.</li>
                </ul>
              </li>
              <li>Where possible, compare these findings with packet captures and system event logs.</li>
              <li>Build a timeline showing which activities can be linked and how strong the supporting evidence is.</li>
            </ol>
          </section>

          <section>
            <h3>4. Tools and Expected Outcome</h3>
            <p>The main tools, all freely available, will be:</p>
            <ul>
              <li>Volatility 3 for analysing memory images;</li>
              <li>WinPmem for acquiring memory;</li>
              <li>Wireshark for examining network traffic;</li>
              <li>Sysmon for collecting additional process and network events; and</li>
              <li>YARA (possibly) for searching extracted memory regions for known patterns.</li>
            </ul>
            <p>The expected outcome is:</p>
            <ul>
              <li>a repeatable workflow;</li>
              <li>a timeline of the observed activity; and</li>
              <li>a visual link between processes, memory findings and network connections.</li>
            </ul>
            <p>I will also record false positives and limitations, since an unusual memory artefact on its own should not be treated as proof of malware.</p>
          </section>

          <section>
            <h3>5. Scope, Safety and Next Steps</h3>
            <ul>
              <li>The initial work will use benign simulations in a virtual machine with restricted networking and snapshots.</li>
              <li>Real malware will only be considered if it is necessary, approved by the supervisor, and can be handled safely in a properly isolated environment.</li>
              <li>After reviewing relevant literature and discussing the proposal, I will:
                <ul>
                  <li>narrow down the test scenarios; and</li>
                  <li>decide which artefacts are most useful to evaluate.</li>
                </ul>
              </li>
            </ul>
            <p class="research-note">Proposed topic for academic discussion.</p>
          </section>
        </div>
      </details>
    </article>
  </div>
</div>
