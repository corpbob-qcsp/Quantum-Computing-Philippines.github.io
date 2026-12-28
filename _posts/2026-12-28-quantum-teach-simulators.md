---
layout: post
title:  "Quantum TEACH: Interactive Quantum Computing Simulators"
date:   2026-12-28 12:00:00 +0800
author: ian
image: assets/images/2026-12-28-quantum-teach/hero.jpg
description: "Build quantum circuits in your browser with two free-to-access simulators from UP Baguio's Project QuNex, in collaboration with QCSP."
categories: Education
comments: false
---
Can you make two random bits always match? You can try it yourself, right in your web browser. **Quantum TEACH** offers two interactive quantum computing simulators that take you from fundamental quantum principles to quantum algorithms and applications, with no specialized hardware or software to install.

<style>
.teach-video {
  display: block;
  width: 100%;
  max-width: 440px;
  height: auto;
  margin: 1.5rem auto 0.5rem;
  border-radius: 8px;
}
.teach-caption {
  max-width: 440px;
  margin: 0 auto 1.5rem;
  text-align: center;
  font-style: italic;
  font-size: 0.9rem;
  color: #6c757d;
}
</style>

## What is Quantum TEACH?

The **UP Baguio Quantum Computing Nexus (Project QuNex)** is an initiative of the University of the Philippines Baguio that aims to strengthen quantum computing education, research, innovation, and capacity building in the Philippines. In collaboration with the Quantum Computing Society of the Philippines (QCSP), Project QuNex seeks to broaden access to quantum science and technology, promote quantum literacy, and nurture the next generation of Filipino quantum scientists, engineers, educators, and researchers.

**Quantum TEACH** (Quantum Technology Education, Applications, and Community Hands-on Learning) is the project's outreach program. Its two publicly accessible simulators let students, educators, researchers, and lifelong learners construct quantum circuits, visualize quantum states, investigate fundamental principles, and experiment with quantum algorithms.

## Level 1: Explore the fundamentals

The Level 1 simulator introduces the fundamental principles of quantum computing through interactive circuit construction and visualization. It is designed for beginners, who can manipulate individual qubits, observe changes in quantum states, and see how quantum gates influence measurement outcomes.

<video class="teach-video" controls playsinline preload="metadata" width="1080" height="1350" poster="{{site.baseurl}}/assets/images/2026-12-28-quantum-teach/level-1-poster.jpg">
  <source src="{{site.baseurl}}/assets/videos/2026-12-28-quantum-teach/level-1-bell-state.mp4" type="video/mp4">
  <a href="{{site.baseurl}}/assets/videos/2026-12-28-quantum-teach/level-1-bell-state.mp4">Download the Level 1 video</a>
</video>
<p class="teach-caption">Level 1: two qubits, a Hadamard gate, and a CNOT make an entangled pair.</p>

In the video, two qubits start at zero. A **Hadamard (H)** gate puts the first qubit in superposition, and a **CNOT** gate links it with the second, forming a **Bell state**. Over 1,024 trials, the result was `00` 507 times and `11` 517 times. Each result was random, yet every pair matched.

**Your turn:** can you make the two bits always differ? Add an X gate to one wire after the CNOT, then measure both qubits.

**Key features**

- Interactive one- and two-qubit quantum circuit construction
- Fundamental quantum gates, including X, Y, Z, H, and CNOT
- Interactive Bloch sphere visualization
- Step-by-step quantum state evolution
- Comparison of theoretical probabilities and simulated measurement results
- Guided exercises on superposition, interference, and entanglement
- Bell-state preparation and measurement

**Recommended for:** junior and senior high school students, undergraduate students, educators, and individuals beginning their quantum computing journey.

**Prerequisites:** basic mathematics. No prior programming or quantum mechanics experience is required.

**[Launch the Level 1 Quantum Simulator →](https://quantum-teach-upb.mindlab-upb.chatgpt.site/){:target="_blank" rel="noopener"}**

## Level 2: Apply what you know

The Level 2 simulator builds on Level 1 with multi-qubit systems, quantum algorithms, and the influence of noise on quantum computations. You can construct more sophisticated circuits, examine quantum state amplitudes and phases, investigate how quantum algorithms solve computational problems, and see how ideal quantum computations differ from simulated hardware behavior.

<video class="teach-video" controls playsinline preload="metadata" width="1080" height="1350" poster="{{site.baseurl}}/assets/images/2026-12-28-quantum-teach/level-2-poster.jpg">
  <source src="{{site.baseurl}}/assets/videos/2026-12-28-quantum-teach/level-2-ghz-state.mp4" type="video/mp4">
  <a href="{{site.baseurl}}/assets/videos/2026-12-28-quantum-teach/level-2-ghz-state.mp4">Download the Level 2 video</a>
</video>
<p class="teach-caption">Level 2: a second CNOT entangles three qubits in a GHZ state.</p>

This time there are three qubits. An H gate followed by two CNOT gates produces the **GHZ state**. In 1,024 ideal (noise-free) trials, only two outcomes appeared: `000` 490 times and `111` 534 times. All three bits matched every time.

**Your turn:** flip the middle qubit by adding an X gate to q1 in layer 4. What changes?

**Key features**

- Interactive quantum circuits supporting up to four qubits
- Expanded quantum gate library, including rotation, controlled-phase, SWAP, and Toffoli gates
- Multi-qubit entanglement and individual Bloch sphere visualizations
- Quantum state amplitude and phase analysis
- Step-by-step algorithm execution
- Ideal and SpinQ NMR noise simulation modes
- Interactive guided exercises and configurable measurement trials

**Featured quantum algorithms**

- Deutsch Algorithm
- Deutsch–Jozsa Algorithm
- Bernstein–Vazirani Algorithm
- Grover's Search Algorithm
- Quantum Fourier Transform
- Quantum Phase Estimation

**Recommended for:** senior high school STEM students, undergraduate and graduate students, educators, engineers, IT professionals, and aspiring quantum computing researchers.

**Prerequisites:** familiarity with fundamental quantum computing concepts and basic linear algebra is recommended.

**[Launch the Level 2 Quantum Simulator →](https://quantum-teach-level-2.mindlab-upb.chatgpt.site/){:target="_blank" rel="noopener"}**

## Bringing quantum computing beyond the laboratory

The collaboration between Project QuNex and QCSP reflects a shared commitment to making quantum education more inclusive, accessible, and relevant to the Filipino community. Both simulators are available for public educational use and can be integrated into classroom instruction, independent learning, science exhibitions, workshops, and introductory research activities.

They also complement Quantum TEACH's hands-on training with physical quantum computing systems, giving learners an opportunity to develop theoretical understanding and practical skills before working with actual quantum hardware.

Project QuNex and QCSP invite high schools, colleges, universities, research institutions, and industry partners throughout the Philippines to participate in quantum education, research, and workforce development. Together, these initiatives aim to strengthen the Philippine quantum technology ecosystem and prepare Filipino learners for emerging opportunities in quantum science and engineering. [Get in touch with QCSP]({{site.baseurl}}/contact.html) to take part.

## Project and institutional partners

**Developed under Project QuNex**<br>
UP Baguio Quantum Computing Nexus<br>
Machine Intelligence and Neural Dynamics Laboratory (MIND Lab)<br>
Department of Physical Sciences, College of Science<br>
University of the Philippines Baguio

**In collaboration with**<br>
[Quantum Computing Society of the Philippines (QCSP)](https://www.qcsp.ph/)

**Funded by**<br>
Department of Science and Technology – Philippine Council for Industry, Energy and Emerging Technology Research and Development (DOST-PCIEERD), through the Institutional Development Program
