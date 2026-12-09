__Final Project for BIOM5350__

_Author:_ Oliver Trejo

_Profesors:_ Drs Benjamin Voight & Ophir Shalem

_Submission Date:_ December 9, 2026

This project aims to identify genes that encode cell-surface-proteins
that are enriched on immature cDC1s in order to better rationalize active 
antibody-driven mRNA-LNP targeting of immature cDC1s. A targeting moiety 
restricted to immature cDC1s could improve transfection rates and antigen 
cross-presentation, since DCs lose phagocytic capacity as they mature.

It leverages two key datasets, one from ImmGen (GEO: GSE109125) which 
assessed mRNA expression across immune cell and lymph stromal cell 
populations, and the other from Ardouin et al, who used a microarray to 
assess dendritic cell maturity in the spleen.

This repository is intentionally small. It contains the README and the
Jupyter Notebook. The Jupyter Notebook was intended to by run from either
~/P00_Final_Project or ~/P00_Final_Project/biom5350_project in the BIOM
5350 CoCalc environment. The data is stored in ~/P00_Final_Project_Data,
in the same CoCalc environment. If, however, the data is lost or becomes
inaccessible, please follow the instructions in otrejo_final_project.ipynb
to redownload them.

Executing the notebook should be done in order. The cells are labeled for
user convenience. Required libraries are as follows: limma, edgeR, and 
ggplot2. It won't generate any output files, but will provide plots at the
very end below section 6.

Artificial Intelligence was not used for project ideation or programming, 
but I did run my logic and code by it prior to submission to ensure that 
I had not made any egregious error in my logic, and that I would be able 
to defend my decisions. Since I did not use it at the initial stages, I 
did not produce a plan with it. It was not involved in design, just at the
end once I wanted feedback.

Here is the link to the ChatGPT conversation I used to assess the project
at the end: https://chatgpt.com/share/6b19cb7a-cd3c-83ea-90ea-2e9b26b8e0ff
