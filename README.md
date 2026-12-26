# Shouwei Gao 👋

**Ph.D. Candidate in Computer Science · Oregon State University (HiPCastor Group)**  
*Systems for ML, LLM Inference & Hardware-Aware Co-Design*

[Google Scholar](https://scholar.google.com/citations?user=JKXGrWQAAAAJ&hl=en) · [Curriculum Vitae (PDF)](./Shouwei_Gao_CV.pdf) · [Email](mailto:gaosho@oregonstate.edu)

My research explores cross-stack co-design across model states, GPU virtual memory, and interconnects to make distributed LLM serving and scientific AI systems elastic, verifiable, and energy-efficient under dynamic workloads. I work closely with **vLLM**, **CUDA/ROCm**, and **InfiniBand RDMA / NVLink** systems, and I am open to research collaborations and opportunities in LLM inference and AI systems infrastructure.

---

## 🔥 News
- **12/2026:** Our first-author paper **"PeakPilot: Peak-Memory Optimization through Hierarchical Memory Attribution and Runtime Feedback"** is accepted to **IEEE IPDPS 2027** (Seattle, WA) 🎉
- **06/2026:** Presented *Flying Serving* in the **Best Paper Candidates Session** at **ACM ICS 2026** (Belfast, UK) and *LUMOS* at **IEEE IPDPS 2026** (New Orleans, LA).
- **05/2026:** *Flying Serving* is selected as a **Best Paper Candidate** (Top 3) at **ACM ICS 2026** 🏆
- **04/2026:** Received the **OSU Graduate Student Scholarly Presentation Award** 🎉
- **04/2026:** Our co-authored paper **"Evaluating LLM Coding Agents on SZ-Family Lossy Compression Across Architectures"** is accepted to **IEEE IPDPSW 2026 (HPAI4S)**.
- **02/2026:** Our first-author paper **"FLYING SERVING: On-the-Fly Parallelism Switching for Large Language Model Serving"** is accepted to **ACM ICS 2026**.
- **12/2025:** Our first-author paper **"LUMOS: Democratizing SciML Workflows with L0-Regularized Learning for Unified Feature and Parameter Adaptation"** is accepted to **IEEE IPDPS 2026**.
- **09/2025:** Joined **Oak Ridge National Laboratory (ORNL)** as a Graduate Research Intern working on large-scale LLM inference on 8× NVIDIA H200 GPUs (OLCF Defiant).
- **03/2025:** Presented *HurriCast* at the **AAAI 2025 Spring Symposium on GenAI@Edge** (Burlingame, CA).
- **02/2025:** Our first-author paper **"HurriCast: Synthetic Tropical Cyclone Track Generation for Hurricane Forecasting"** is accepted to **AAAI Spring Symposium Series 2025**.

---

## 📄 Selected Publications

- **[IPDPS '27]** **Shouwei Gao**, Xu Zheng, Dongkuan Xu, Dongsheng Luo, and Wenqian Dong. *"PeakPilot: Peak-Memory Optimization through Hierarchical Memory Attribution and Runtime Feedback."* **41st IEEE International Parallel and Distributed Processing Symposium (IPDPS)**, Seattle, WA, 2027 (Accepted). [[Code]](https://github.com/shwgao/MEMDredging)
- **[ICS '26]** **Shouwei Gao**, Junqi Yin, Feiyi Wang, and Wenqian Dong. *"FLYING SERVING: On-the-Fly Parallelism Switching for Large Language Model Serving."* **40th ACM International Conference on Supercomputing (ICS)**, pp. 17–29, 2026. **Best Paper Candidate** [[DOI]](https://doi.org/10.1145/3797905.3800525) [[Code]](https://github.com/Picomp-lab/Flying-Serving)
- **[IPDPS '26]** **Shouwei Gao**, Xu Zheng, Dongsheng Luo, Sheng Di, and Wenqian Dong. *"LUMOS: Democratizing SciML Workflows with L0-Regularized Learning for Unified Feature and Parameter Adaptation."* **40th IEEE International Parallel and Distributed Processing Symposium (IPDPS)**, pp. 654–668, 2026. [[DOI]](https://doi.org/10.1109/IPDPS65963.2026.00061) [[Code]](https://github.com/Picomp-lab/LUMOS-IPDPS26)
- **[IPDPSW '26]** Changqing Li, **Shouwei Gao**, Kai Zhao, Sheng Di, and Wenqian Dong. *"Evaluating LLM Coding Agents on SZ-Family Lossy Compression Across Architectures."* **IEEE IPDPS Workshops (IPDPSW / HPAI4S)**, pp. 672–676, 2026. [[DOI]](https://doi.org/10.1109/IPDPSW71298.2026.00111)
- **[AAAI-SS '25]** **Shouwei Gao**, Meiyan Gao, Yuepeng Li, and Wenqian Dong. *"HurriCast: Synthetic Tropical Cyclone Track Generation for Hurricane Forecasting."* **AAAI Spring Symposium Series (GenAI@Edge)**, 5(1), pp. 143–150, 2025. [[DOI]](https://doi.org/10.1609/aaaiss.v5i1.35581)
- **[Sensors '24]** **Shouwei Gao**, Yali Zheng, Shengping Li, Jie Zhang, Libing Bai, and Yaoyu Ding. *"Eddy Current Array for Defect Detection in Finely Grooved Structure Using MSTSA Network."* **Sensors**, 24(18), 6078, 2024. [[DOI]](https://doi.org/10.3390/s24186078)
- **[ICSMD '22]** **Shouwei Gao**, Yali Zheng, Jie Zhang, and Libing Bai. *"Eddy Current Array for Defects Detection Based on Spatiotemporal Self-Attention Network."* **IEEE ICSMD**, pp. 1–6, 2022. [[DOI]](https://doi.org/10.1109/ICSMD57530.2022.10058281)

---

## 🛠️ Open-Source Systems

- [**Flying Serving**](https://github.com/Picomp-lab/Flying-Serving): Dynamic vLLM v1 DP↔TP online parallelism switching runtime (ACM ICS '26 Best Paper Candidate).
- [**LUMOS**](https://github.com/Picomp-lab/LUMOS-IPDPS26): End-to-end $L_0$ structured pruning and unified feature adaptation framework for SciML (IEEE IPDPS '26).
- [**PeakPilot**](https://github.com/shwgao/MEMDredging): Hierarchical memory attribution and runtime-feedback PyTorch peak-memory optimizer (IEEE IPDPS '27).
- [**PyGPUEnergy**](https://github.com/shwgao/PyGPUEnergy): Lightweight GPU power and energy profiling toolkit for AI workloads.

---

## 🔬 Research Experience

- **Oregon State University (HiPCastor Group)** — *Graduate Research Assistant* (Aug. 2023 – Present, Corvallis, OR)  
  NSF- and DOE-funded research with Oak Ridge and Argonne National Laboratories on elastic prefill-decode LLM serving, cross-vendor inference engines, GPU peak-memory optimization, and energy-efficient SciML.
- **Oak Ridge National Laboratory (ORNL)** — *Graduate Research Intern* (Fall 2025, Oak Ridge, TN)  
  Collaborated with Dr. Junqi Yin and Dr. Feiyi Wang on dynamic parallelism switching and GPU memory management for LLM inference on 8× NVIDIA H200 GPUs (OLCF Defiant).

---

## 🎓 Education

- **Oregon State University** — Ph.D. Candidate in Computer Science (Aug. 2023 – Present)  
  *HiPCastor Group (Advisor: Prof. Wenqian Dong)*
- **University of Electronic Science and Technology of China (UESTC)** — M.Eng. in Electronic Information (Sep. 2020 – Jun. 2023)
- **Xihua University** — B.S. in Energy and Power Engineering (Sep. 2014 – Jun. 2018)

---

## 🏆 Honors & Awards
- **Best Paper Candidate**, ACM International Conference on Supercomputing (ICS 2026)
- **Graduate Student Scholarly Presentation Award**, Oregon State University (2026)
- **Second Prize (7th/611)**, 2022 Huawei Software Elite Challenge
- **8th/48**, 2022 Huawei Embedded Software Contest
- **Award**, 2022 ZTE Software Elite Challenge — Image Denoising Algorithm Contest

---

## 💻 Technical Skills
- **LLM & ML Systems:** vLLM (v0/v1 Core, PagedAttention, PD Disaggregation), SGLang, PyTorch (DDP, TorchDynamo/Inductor), 4D Parallelism (TP/PP/DP/EP)
- **GPU Kernels & Memory:** CUDA, ROCm/HIP, CUDA Driver VMM API (`cuMemCreate`), Full & Piecewise CUDA Graphs, Triton, FlashAttention-2/3, FlashInfer, Marlin (FP8/NVFP4 MoE)
- **Networking & HPC:** NCCL, Gloo, One-Sided InfiniBand RDMA (Verbs, NVIDIA NIXL, UCX), PCIe/NVLink Topology Optimization, OpenMP, MPI, ZeroMQ
- **Profiling & Languages:** NVIDIA Nsight Systems (`nsys`), GPU Power & Execution-Trace Memory Profiling, Prometheus/Grafana, Python, C/C++, Linux `sysfs`

---

## 🧑‍🏫 Teaching Experience
- **Graduate Teaching Assistant**, School of EECS, Oregon State University (2024 – 2026)  
  *CS 475/575: Intro to Parallel Programming* (Spring 2026), *Advanced Topics in Deep Learning & High-Performance Computing*, *Operating Systems*, and *CS 381: Programming Languages*.

## 💼 Prior Industry Experience
- **Automation Equipment Maintenance Engineer**, Sichuan Datang International Ganzi Hydropower Development Co., Ltd. (Jul. 2018 – Aug. 2019)

---

📫 **Contact:** [gaosho@oregonstate.edu](mailto:gaosho@oregonstate.edu) · [Google Scholar](https://scholar.google.com/citations?user=JKXGrWQAAAAJ&hl=en)
