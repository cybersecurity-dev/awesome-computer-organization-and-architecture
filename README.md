<div align="center">

```mermaid
flowchart TB
    COA["Computer Organization and Architecture"]

    COA --> ISA["Computer Architecture<br/>Programmer-visible design"]
    COA --> ORG["Computer Organization<br/>Hardware implementation"]
    COA --> SYS["System Integration and Performance"]

    ISA --> ISA1["Instruction Set Architecture<br/>x86-64, ARM, RISC-V"]
    ISA --> ISA2["Registers and Data Types"]
    ISA --> ISA3["Addressing Modes and Instructions"]
    ISA --> ISA4["Exceptions and Privilege Levels"]

    ORG --> CPU["Processor Datapath and Control"]
    ORG --> MEM["Memory Hierarchy"]
    ORG --> IO["Input / Output Organization"]
    ORG --> INT["Interconnects and Buses"]

    CPU --> CPU1["ALU and Register File"]
    CPU --> CPU2["Control Unit and Micro-operations"]
    CPU --> CPU3["Fetch - Decode - Execute"]
    CPU --> CPU4["Pipelining and Hazards"]
    CPU --> CPU5["Multicore and Parallelism"]

    MEM --> MEM1["Registers and Caches"]
    MEM --> MEM2["RAM and Virtual Memory"]
    MEM --> MEM3["Secondary Storage"]
    MEM --> MEM4["Locality and Cache Coherence"]

    IO --> IO1["Interrupts and DMA"]
    IO --> IO2["Device Controllers"]
    IO --> IO3["Memory-mapped I/O"]

    INT --> INT1["Address, Data, Control Paths"]
    INT --> INT2["PCIe and On-chip Interconnects"]

    SYS --> PERF["Performance Evaluation"]
    SYS --> SEC["Architecture and Security"]
    SYS --> SW["Hardware-Software Interface"]

    PERF --> PERF1["Latency, Throughput, CPI"]
    PERF --> PERF2["Amdahl's Law and Benchmarks"]

    SEC --> SEC1["Privilege and Isolation"]
    SEC --> SEC2["Side Channels and Speculation"]

    SW --> SW1["Compiler and Assembly"]
    SW --> SW2["OS, Drivers, System Calls"]

    classDef root fill:#243447,color:#ffffff,stroke:#142333,stroke-width:3px
    classDef branch fill:#1565c0,color:#ffffff,stroke:#0d47a1,stroke-width:2px
    classDef group fill:#dcecff,color:#123a60,stroke:#4782ba,stroke-width:1.5px
    classDef leaf fill:#e9f5ee,color:#20512e,stroke:#75ad83,stroke-width:1px

    class COA root
    class ISA,ORG,SYS branch
    class CPU,MEM,IO,INT,PERF,SEC,SW group
    class ISA1,ISA2,ISA3,ISA4,CPU1,CPU2,CPU3,CPU4,CPU5,MEM1,MEM2,MEM3,MEM4,IO1,IO2,IO3,INT1,INT2,PERF1,PERF2,SEC1,SEC2,SW1,SW2 leaf
```

# **`Awesome`** [Computer Organization](https://wikipedia.org/wiki/Microarchitecture) and [Architecture](https://wikipedia.org/wiki/Computer_architecture) [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
</div>

[![YouTube](https://img.shields.io/badge/YouTube-%23FF0000.svg?style=for-the-badge&logo=YouTube&logoColor=white)](https://youtube.com/playlist?list=PLayVZuTBoKhk&si=0QeCqsDOt93VKJ32)
[![Reddit](https://img.shields.io/badge/Reddit-FF4500?style=for-the-badge&logo=reddit&logoColor=white)](https://www.reddit.com/r/csMajors/new)

<p align="center">
    <a href="https://github.com/cybersecurity-dev/"><img height="25" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/github.svg" alt="GitHub"></a>
    &nbsp;
    <a href="https://www.youtube.com/@CyberThreatDefense"><img height="25" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/youtube.svg" alt="YouTube"></a>
    &nbsp;
    <a href="https://cyberthreatdefence.com/my_awesome_lists"><img height="20" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/blog.svg" alt="My Awesome Lists"></a>
    <img src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/bar.gif">
</p>

```mermaid
gantt
    title Computer Organization and Architecture - 24-Week Lecture Plan
    dateFormat YYYY-MM-DD
    axisFormat Week %W
    tickInterval 1week

    section Foundations
    W01 - Introduction to Computer Systems       :w01, 2027-02-01, 7d
    W02 - Number Systems and Data Representation  :w02, after w01, 7d
    W03 - Boolean Algebra and Logic Gates         :w03, after w02, 7d
    W04 - Combinational Logic Circuits            :w04, after w03, 7d

    section Digital Systems
    W05 - Sequential Logic and FSM                :w05, after w04, 7d
    W06 - Registers and Datapaths                 :w06, after w05, 7d
    W07 - Instruction Set Architecture            :w07, after w06, 7d
    W08 - Assembly and Addressing Modes           :w08, after w07, 7d

    section Processor Architecture
    W09 - CPU Datapath and Control Unit           :w09, after w08, 7d
    W10 - Instruction Execution Cycle             :w10, after w09, 7d
    W11 - Pipelining and Hazards                  :w11, after w10, 7d
    W12 - Branch Prediction and Superscalar CPU   :w12, after w11, 7d

    section Memory Systems
    W13 - Memory Hierarchy                        :w13, after w12, 7d
    W14 - Cache Organization                      :w14, after w13, 7d
    W15 - Virtual Memory and TLB                  :w15, after w14, 7d
    W16 - Storage Systems                         :w16, after w15, 7d

    section System Integration
    W17 - Input and Output Systems                :w17, after w16, 7d
    W18 - Interrupts and DMA                      :w18, after w17, 7d
    W19 - Buses and Interconnects                 :w19, after w18, 7d
    W20 - Multicore Architecture                  :w20, after w19, 7d

    section Advanced Topics
    W21 - Parallelism and Cache Coherence         :w21, after w20, 7d
    W22 - Performance and Amdahl's Law            :w22, after w21, 7d
    W23 - Hardware Security and Side Channels     :w23, after w22, 7d
    W24 - GPUs, Accelerators and Final Review     :w24, after w23, 7d
```

## 📖 Contents
- [My Other Awesome Lists](#my-other-awesome-lists)
- [Contributing](#contributing)
- [Contributors](#contributors)


##

### My Other Awesome Lists
You can access the my other awesome lists [here](https://cyberthreatdefence.com/my_awesome_lists)

### Contributing
[Contributions of any kind welcome, just follow the guidelines](contributing.md)!

### Contributors
[Thanks goes to these contributors](https://github.com/cybersecurity-dev/awesome-computer-organization-and-architecture/graphs/contributors)!

### License
[![CC0](http://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](http://creativecommons.org/publicdomain/zero/1.0)

[🔼 Back to top](#awesome-computer-organization-and-architecture-)
