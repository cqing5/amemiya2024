# Replication of "Calculated Comparisons: Manufacturing Societal Causal Judgments by Implying Different Counterfactual Outcomes"

Stimuli, data, and analysis script for a replication of Study 2 of Amemiya et al. (2024). Informed by counterfactual theories of causal judgment, this work aims to explain disagreements in people’s causal judgments about societal events, proposing that one mechanism may be that people can be made to have different counterfactuals in mind via comparison cases, which can lead them to make opposing causal judgments. Study 1 established people’s sensitivity to comparison cases by showing that their judgments about the causal impact of a policy could be pushed in opposite directions by emphasizing comparison cases that imply different counterfactual outcomes. Study 2 tested whether people can leverage this approach to manipulate others’ causal judgments to support a particular agenda.

---

## Repository Layout
```
.
├── data/  
│   └── raw/ # shareable data; no PII (CSV) 
├── stimuli/
│   ├── A-HawaiiOnly.png                     
│   ├── Axes-Training.png                    
│   ├── Graph-Comprehension.png             
│   ├── /IslandCausal-B-Support.png           
│   ├── IslandCausal-C-NotSupport.png       
│   ├── IslandCausal-D-AllCounterfactuals.png
│   ├── IslandEmphasis-Map-Training.png      
│   ├── Trends-Training.png                  
│   ├── USCausal-B-Support.png               
│   ├── USCausal-C-NotSupport.png           
│   ├── USCausal-D-AllCounterfactuals.png  
│   └── USEmphasis-Map-Training.png
├── index.html   # code for web experiment 
├── original_paper/
│   └── Cognitive Science - 2024 - Amemiya.pdf
├── writeup/
│   ├── amemiya2024_fig6.png # original figure
│   ├── Replication Report Write Up.qmd
│   ├── Replication Report Write Up.pdf
│   ├── Replication Report Write Up.html
│   └── Replication Report Write Up_files/
├── renv/
├── renv.lock
├── LICENSE
├── README.md
└── amemiya2024.Rproj
```
