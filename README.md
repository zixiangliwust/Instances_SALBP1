# Instances_SALBP1

## 1. Instances for the simple assembly line balancing problem to minimize the station number

This project contains Scholl’s 269 instances [1] and Otto’s instances [2] (in the `Instances` folder). To gain a more in-depth and thorough understanding of this problem, interested authors are encouraged to refer to our relevant paper [3].

## 2. Instances for the U-shaped assembly line balancing problem to minimize the station number

This project contains Scholl’s 269 instances [1] and Otto’s instances [2] (in the `Instances` folder). To gain a more in-depth and thorough understanding of this problem, interested authors are encouraged to refer to our relevant papers [4–6].

## 3. Instances for irace parameter tuning

The `Instances_Tuning_irace/` folder provides 95 parameterized SALBP-1 instances for irace parameter tuning of SALBP-1 solution algorithms. The set covers 20, 30, 50, 75 and 100 tasks, order strengths of 0.2, 0.5 and 0.8, and optional bimodal task times, chain structures and bottleneck tasks. `manifest_cpp.csv` lists the generation parameters (`nt`, `cycle_time`, `target_os`, `generated_os`, `bimodal`, `chains`, `bottlenecks`, `seed`, `rep`) and the designated `split` (`train`: 56, `test`: 39). All files follow the unified instance format described in Section 1.

## 4. Instances for SALBP-1 with ergonomic risks

The `Instances_Ergonomics` folder stores 7236 instances from [7]. They are built from 268 Scholl SALBP instances, each with 27 ergonomic replications. Files are named `P{tasks}_{cycle time}_{family}_{iteration}.txt`, for example `P111_10027_ARC_01.txt` and `P148B_84_BARTHOL2_01.txt`. Each file keeps the SALBP-1 task times, cycle time and precedence relations, and adds the ergonomic fields used in [7]: average force, task frequency, severe and mild postures, an additional factor, and repetitive actions. To gain a more in-depth and thorough understanding of this problem, interested authors are encouraged to refer to paper [7].

## References

[1] Armin Scholl, Robert Klein. SALOME: A bidirectional branch-and-bound procedure for assembly line balancing. *INFORMS Journal on Computing*, 1997, 9(4): 319–334.

[2] Alena Otto, Christian Otto, Armin Scholl. Systematic data generation and test design for solution algorithms on the example of SALBPGen for assembly line balancing. *European Journal of Operational Research*, 2013, 228(1): 33–45.

[3] Zixiang Li, Ibrahim Kucukkoc, Qiuhua Tang. A comparative study of exact methods for the simple assembly line balancing problem. *Soft Computing*, 2019, 24: 11459–11475.

[4] Zixiang Li, Ibrahim Kucukkoc, Qiuhua Tang. New MILP model and station-oriented ant colony optimization algorithm for balancing U-type assembly lines. *Computers & Industrial Engineering*, 2017, 112: 107–121.

[5] Zixiang Li, Ibrahim Kucukkoc, Zikai Zhang. Branch, bound and remember algorithm for U-shaped assembly line balancing problem. *Computers & Industrial Engineering*, 2018, 124: 24–35.

[6] Zixiang Li, Mukund Nilakantan Janardhanan, Humyun Fuad Rahman. Enhanced beam search heuristic for U-shaped assembly line balancing problems. *Engineering Optimization*, 2021, 53(4): 594–608.

[7] Alena Otto, Armin Scholl. Incorporating ergonomic risks into assembly line balancing. *European Journal of Operational Research*, 2011, 212(2): 277–286.

The other instances for the assembly/disassembly line balancing problem in papers by our team are now accessible on GitHub. Interested researchers can retrieve them from [https://github.com/zixiangliwust?tab=repositories](https://github.com/zixiangliwust?tab=repositories).

---

## Document Index

- [Descriptions of instance set (DOCX)](Descriptions%20of%20instance%20set.docx) — original instance-set description
- [Instances_Tuning_irace/manifest_cpp.csv](Instances_Tuning_irace/manifest_cpp.csv) — generation parameters and train/test split for the irace tuning instances
- [Instances_Ergonomics/](Instances_Ergonomics/) — SALBP-1 instances with ergonomic risk data
- [CHANGELOG.md](CHANGELOG.md) — version history and changelog
- [VERSION](VERSION) — current version
- [LICENSE](LICENSE) — license

**Maintainer:** IISO Team ｜ **Version:** 1.4.0 ｜ **Last Updated:** 2027-01-01
