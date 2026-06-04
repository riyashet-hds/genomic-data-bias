# Bias in Genomic Data: A Written Summary

This is a short walkthrough of the talk in `presentation.pdf`. It covers the same argument in readable form,
with the full reference list at the end.

## Why this matters

Genome-wide association studies (GWAS) link DNA variants to disease. We have now run them on millions of
people. As of 2021, about 86% of those people were of European ancestry. East Asians made up around 6%, and
Africans just over 1%. Middle Eastern and Gulf Arab populations were barely visible.

The clinical product of GWAS is the polygenic risk score (PRS), a single number for inherited risk of a
condition such as type 2 diabetes or heart disease. Several studies, including Martin et al. (2019) and Ding
et al. (2023), show these scores are several-fold less accurate in non-European populations. As genomic
medicine scales, it can widen the health disparities it was meant to reduce.

## Policy and ethical frame

Two lenses structure the talk. The first is the principle of justice from Beauchamp and Childress: the
benefits of medical research should be distributed equitably. A genomic medicine that mainly serves one
ancestry fails that test.

The second is the policy landscape, where three jurisdictions answer the same problem differently. The
United States produced All of Us through a 2015 NIH mandate to enrol a diverse cohort. The United Kingdom
treats genetic data as a special category under GDPR Article 9 and the Data Protection Act 2018. The UAE
launched the Emirati Genome Programme in 2019 to build a national reference genome, precisely because Gulf
Arabs were absent from global databases.

## The case: All of Us, 2024

In February 2024, the All of Us program published its flagship genomics paper in *Nature* (Bick et al.).
The team sequenced 245,000 whole genomes, and about 46% came from people of non-European ancestry. They
reported 275 million previously unknown variants and roughly 150 new loci linked to type 2 diabetes. Press
coverage framed it as a milestone for equitable genomics. On the surface, the sampling problem was being
solved.

## The controversy: one paper, two views of the same data

The paper's headline figure was a UMAP projection of the genomes, coloured by self-described race. It
produced five visually distinct clusters. A second panel showed the same individuals as proportions of
inferred genetic ancestry, which is continuous and has no clean groups.

Within two weeks, geneticists including Roshni Patel, Ewan Birney, and Lior Pachter criticised the UMAP
panel. UMAP exaggerates cluster separation by design. Combined with race labels, the figure visually
equates social race with discrete biology. The paper contained both views, and the admixture plot told the
honest story, yet the UMAP became the press image. The lead author acknowledged the labelling could be
clearer but issued no correction.

The lesson: bias enters genomics not only through who is sampled, but through which figure reaches the front
page.

## Stakeholders

Several groups carry the consequences. Patients of non-European ancestry are the intended beneficiaries, and
their stake is whether the resulting scores actually serve them. Researchers must now defend the dataset's
framing whenever they cite it. The NIH spent over 3.1 billion dollars, so the program's legitimacy depends
on getting both the science and the communication right. Clinicians need to know whether a PRS from this
data is safe to act on. Policymakers face a new question: whether to regulate how genomic data is visualised,
not just what is collected.

## UK comparator and Gulf implications

The UK addressed the same problem by a different route. The Pan-UK Biobank multi-ancestry GWAS (Karczewski
et al., 2024) retrofitted an existing cohort to handle multiple ancestries rather than building a new one.

The Gulf is taking a third path. The Emirati Genome Programme aims to sequence the national population to
create a reference genome, because Gulf Arabs are essentially absent from All of Us, UK Biobank, and 1000
Genomes. The Qatar Genome Programme has already sequenced more than 30,000 individuals. The implication is
direct: a PRS trained on All of Us, even with its 46% non-European cohort, will not transfer cleanly to an
Emirati patient, because Middle Eastern ancestry is barely represented even there. For the region, local
cohorts are a precondition for safe genomic medicine.

## Critical discussion: benefits and risks

The benefits are real. The 275 million new variants are a genuine scientific gain, and 46% non-European
participation is a step change. The data are publicly accessible under a federated model. The program has
also raised the visibility of the bias problem, which helps regional efforts.

The risks are equally real. The UMAP figure shows that visualisation choices can undo communication gains.
"Diverse" in All of Us still means almost no Middle Eastern, Indigenous Australian, or Pacific Islander
representation. The consent and governance norms are US-specific and do not map cleanly onto Gulf
jurisdictions. International datasets can also crowd out funding for local cohorts that would serve regional
patients better.

## Recommendations

1. Treat ancestry as a continuum, not as categories, in figures and in PRS reporting.
2. Introduce a mandatory bias-and-equity review for genomic publications, parallel to ethics review.
3. In the UAE, default clinical decision tools to PRS calibrated on Emirati Genome Programme data.
4. Train clinicians to read PRS as a confidence interval that varies by ancestry, not a single point.
5. Pre-register visualisation choices, not just analyses, because the figure can become the finding.

## Take-home

Even a deliberately diverse, well-funded, well-intentioned genomics study can produce bias through its
visualisation. For the Gulf, the practical message is that regional cohorts are necessary, not redundant.

## References

1. Beauchamp, T. L., & Childress, J. F. (2019). *Principles of biomedical ethics* (8th ed.). Oxford
   University Press.
2. Bick, A. G., Metcalf, G. A., Mayo, K. R., et al. (2024). Genomic data in the All of Us Research Program.
   *Nature*, 627(8003), 340–346. https://doi.org/10.1038/s41586-023-06957-x
3. Department of Health, Abu Dhabi. (n.d.). *The Emirati Reference Genome Programme*. Retrieved 2026, from
   https://www.doh.gov.ae/en/research/the-emirati-reference-genome-programme
4. Ding, Y., Hou, K., Xu, Z., et al. (2023). Polygenic scoring accuracy varies across the genetic ancestry
   continuum. *Nature*, 618(7966), 774–781. https://doi.org/10.1038/s41586-023-06079-4
5. Gulf Times. (2024). *Qatar completes genome sequencing of 30,000 citizens*.
   https://www.gulf-times.com/article/668469/qatar/qatar-completes-genome-sequencing-of-30000-citizens
6. Kaiser, J. (2024, March 7). Huge genome study confronted by concerns over race analysis. *Science*.
   https://www.science.org/content/article/huge-genome-study-confronted-concerns-over-race-analysis
7. Karczewski, K. J., Gupta, R., Kanai, M., et al. (2024). Pan-UK Biobank GWAS improves discovery, analysis
   of genetic architecture, and resolution into ancestry-enriched effects [Preprint]. *medRxiv*.
   https://doi.org/10.1101/2024.03.13.24303864
8. Kozlov, M. (2024, February 27). 'All of Us' genetics chart stirs unease over controversial use of race
   labels. *Nature News*. https://www.nature.com/articles/d41586-024-00568-w
9. Martin, A. R., Kanai, M., Kamatani, Y., et al. (2019). Clinical use of current polygenic risk scores may
   exacerbate health disparities. *Nature Genetics*, 51(4), 584–591.
   https://doi.org/10.1038/s41588-019-0379-x
10. Sirugo, G., Williams, S. M., & Tishkoff, S. A. (2019). The missing diversity in human genetic studies.
    *Cell*, 177(1), 26–31. https://doi.org/10.1016/j.cell.2019.02.048
