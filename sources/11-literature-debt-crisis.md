# Sources 11 — Literature Review: Debt, Debt Crises, Debt Sustainability

22 canonical works selected for relevance to **analyzing debt trends and predicting crises** — the methodological foundation for the debt-monitor's indicators. Retrieved via **OpenAlex** on 2026-08-19 using `title.search` precision queries (the generic `search` endpoint proved too noisy for this domain); journal versions preferred over working papers; years corrected to issue years; authors verified. Citation counts from OpenAlex. Full BibTeX with abstracts and DOIs: [references.bib](references.bib) — DOIs resolve the full works.

Selection criteria: (1) top-field journals (AER, QJE, JF, JFE, RFS, Econometrica, REStud, JIE, JMCB...) or field-leading outlets; (2) direct relevance to debt-volume trends, debt health, or crisis prediction; (3) coverage across the pipeline: measurement → transmission → prediction → policy.

---

## A. Early-warning systems & crisis prediction (the direct ancestors of the dashboard)

1. **Kaminsky & Reinhart (1999), "The Twin Crises," *American Economic Review*.** The canonical signals-extraction early-warning paper: banking and currency crises are linked, banking problems typically precede currency crises, and crashes follow credit-fueled booms. The signals approach (indicator > threshold → signal) is the direct template for our threshold-based alert layer. 5,027 cites. `KaminskyLizondoReinhart1999`
2. **Frankel & Saravelos (2012), "Can leading indicators assess country vulnerability?", *Journal of International Economics*.** Compares leading indicators across the 2008-09 crisis: FX reserves adequacy and real exchange-rate overvaluation are the most robust early indicators, with credit measures close behind. Grounds the multi-indicator design. 526 cites. `FrankelSaravelos2012`
3. **Drehmann & Juselius (2014), "Evaluating early warning indicators of banking crises", *International Journal of Forecasting*.** The policy-requirements evaluation (usefulness at 1% noise-to-signal, timeliness, consistency): **credit-to-GDP gap best beyond 2 years; debt-service ratio best at 1-2 years**. This single paper justifies the dashboard's two headline indicators (we serve both series — dossiers 01, 04). 116 OpenAlex cites. `DrehmannJuselius2014`
4. **Beutel et al. (2019), "Does machine learning help us predict banking crises?", *Journal of Financial Stability*.** Systematic comparison of ML classifiers vs logit on 16 EWS predictors across 16 countries: constrained/logit models remain competitive; neural nets don't dominate; macro-financial state dependence matters. A caution against over-engineering — motivates our interpretable-first modeling. 134 cites. `BeutelEtAl2019`
5. **Bluwstein et al. (2023), "Credit growth, the yield curve and financial crisis prediction", *Journal of International Economics*.** ML on the JST Macrohistory crisis dates: tree models beat logit for the US, detecting pre-crisis patterns of compressed risk spreads and fast credit growth; **nonlinearity matters most at short horizons**. The bridge from EWS to modern ML — directly shapes our model menu. `BluwsteinEtAl2023`

## B. Credit booms & long-run debt cycles (why credit volumes predict crises)

6. **Schularick & Taylor (2012), "Credit Booms Gone Bust", *American Economic Review*.** 14 countries, 1870-2008: credit growth is a powerful predictor of financial crises ("policymakers ignore credit at their peril"). The intellectual license for the entire credit-volume block of the dashboard. `SchularickTaylor2012`
7. **Jordà, Schularick & Taylor (2013), "When Credit Bites Back", *Journal of Money, Credit and Banking*.** More credit-intensive expansions → deeper recessions and slower recoveries; financial-crisis recessions are costlier. Local projections = our impulse-response tool. `JordaSchularickTaylor2013`
8. **Jordà, Schularick & Taylor (2016), "The Great Mortgaging", *Economic Policy*.** The rise of mortgage credit drives the postwar leverage build-up; mortgage booms (not business credit) are the dangerous kind. Justifies the mortgage/consumer split in dossier 03. `JordaSchularickTaylor2016`
9. **Mian, Sufi & Verner (2017), "Household Debt and Business Cycles Worldwide", *Quarterly Journal of Economics*.** 30 countries: rising household debt-to-GDP predicts lower future growth and higher crisis probability, via an aggregate-demand externality. The core household-debt → crisis transmission result. `MianSufiVerner2017`
10. **Bianchi (2011), "Overborrowing and Systemic Externalities in the Business Cycle", *American Economic Review*.** The macroprudential case: households overborrow because they ignore pecuniary externalities; optimal policy constrains credit during booms. Theory backbone for why credit gaps matter. `Bianchi2011`

## C. Sovereign debt: default, sustainability, costs (the government side)

11. **Eaton & Gersovitz (1981), "Debt with Potential Repudiation", *Review of Economic Studies*.** The founding model of sovereign lending under repudiation risk — incentives and penalties instead of collateral. 2,659 cites. `EatonGersovitz1981`
12. **Arellano (2008), "Default Risk and Income Fluctuations in Emerging Economies", *American Economic Review*.** Workhorse quantitative sovereign-default model: default happens in bad states; spreads are countercyclical. Frames sovereign-spread monitoring (dossier 06). `Arellano2008`
13. **Reinhart & Rogoff (2011), "From Financial Crash to Debt Crisis", *American Economic Review*.** 800 years, 70 countries: private debt surges turn into public debt crises post-crash (bailed-out financial sectors), and external or domestic default/ restructuring often follows. The private→public debt migration channel the dashboard should track. `ReinhartRogoff2011`
14. **Reinhart, Reinhart & Rogoff (2012), "Public Debt Overhangs", *Journal of Economic Perspectives*.** Episodes where gross public debt exceeds 90%+ for 5+ years associate with materially lower growth. The debt-overhang threshold concept. `ReinhartReinhartRogoff2012`
15. **Bohn (1998), "The Behavior of U.S. Public Debt and Deficits", *Quarterly Journal of Economics*.** The sustainability test: debt/GDP mean-reverts when the primary balance responds positively to debt — the reaction-function approach to fiscal sustainability. Our sustainability-layer methodology. 1,560 cites. `Bohn1998`
16. **Ghosh et al. (2013), "Fiscal Fatigue, Fiscal Space and Debt Sustainability", *Economic Journal*.** Fiscal reaction functions flatten at high debt ("fiscal fatigue"); fiscal space = distance to the debt limit where the reaction fails. Gives the dashboard a fiscal-space indicator. `GhoshEtAl2013`
17. **Longstaff, Pan & Pedersen (2011), "How Sovereign Is Sovereign Credit Risk?", *AEJ: Macroeconomics*.** Sovereign CDS co-move more with global factors (US equity, VIX, FX) than with domestic fundamentals — global risk appetite drives sovereign spreads. Critical for interpreting dossier 06's spread signals. `LongstaffEtAl2011`
18. **Cruces & Trebesch (2013), "Sovereign Defaults: The Price of Haircuts", *AEJ:Macro*.** Haircut size maps monotonically to post-default market exclusion and borrowing costs. The cost-side of the default decision. `CrucesTrebesch2013`

## D. Household & corporate credit health (micro-to-macro signals)

19. **Juselius & Drehmann (2020), "Leverage Dynamics and the Burden of Debt", *Oxford Bulletin of Economics and Statistics*.** US 1985-2017: debt-service burdens have sizeable negative effects on expenditure; leverage gaps and debt-service gaps (deviations from long-run relationships) predict output weakness — the two-gap framework behind BIS's DSR indicators (which we serve). `JuseliusDrehmann2020`
20. **Greenwood & Hanson (2013), "Issuer Quality and Corporate Bond Returns", *Review of Financial Studies*.** Low-quality-issuer share of corporate bond issuance forecasts negative bond excess returns — a **credit-quality composition signal** buildable from our EDGAR + yield data. `GreenwoodHanson2013`
21. **Adrian & Brunnermeier (2016), "CoVaR", *American Economic Review*.** Institution-specific systemic-risk contribution (ΔCoVaR). 2,373 cites. The template if we extend to institution-level risk from filings data. `AdrianBrunnermeier2016`
22. **Billio, Getmansky, Lo & Pelizzon (2012), "Econometric measures of connectedness and systemic risk in the finance and insurance sectors", *Journal of Financial Economics*.** Granger-causality networks measure systemic connectedness across financial institutions — the method for FI-network stress from market data. `BillioEtAl2012`

---

## Mapping to the pipeline

| Pipeline block (dossiers) | Literature anchors |
|---|---|
| Credit volumes, credit-to-GDP gap (01–03) | Schularick-Taylor 2012; Jordà-Schularick-Taylor 2013/2016; Bianchi 2011 |
| DSR & leverage gaps (04) | Drehmann-Juselius 2014; Juselius-Drehmann 2020 |
| Household vs corporate split (03) | Mian-Sufi-Verner 2017; Jordà et al. 2016 |
| Sovereign volumes & sustainability (02) | Bohn 1998; Ghosh et al. 2013; Reinhart-Rogoff 2011/2012 |
| Yields & spreads (06) | Arellano 2008; Longstaff et al. 2011; Greenwood-Hanson 2013 |
| Crisis-prediction layer | Kaminsky-Reinhart 1999; Frankel-Saravelos 2012; Beutel et al. 2019; Bluwstein et al. 2023 |
| FI-level extension (10) | Adrian-Brunnermeier 2016; Billio et al. 2012; Cruces-Trebesch 2013 |

**Practical takeaways for the dashboard**: (1) credit-to-GDP gap + DSR are the two best-validated leading indicators — both already served keylessly (dossiers 01/04); (2) household debt is the more dangerous marginal predictor (Mian-Sufi-Verner); (3) yield-curve slope and credit spreads add short-horizon signal (Bluwstein; Longstaff); (4) keep models interpretable-first (Beutel), tree-based as challenger; (5) fiscal-space / reaction functions for the sovereign layer (Bohn; Ghosh).

## Retrieval & audit notes

- OpenAlex `title.search` (not generic `search`) avoided the high-citation off-topic pollution seen in exploratory passes (China-Syndrome, minimum-wage papers ranking top).
- 6 entries initially matched WP/NBER/SSRN duplicates; resolved to journal versions via journal-source filter and DOI lookups (2 needed web-search verification: Juselius-Drehmann published as OBES 2020 10.1111/obes.12330; Longstaff et al. = AEJ:Macro 2011 10.1257/mac.3.2.75).
- 2 abstracts (Drehmann-Juselius 2014; Bluwstein et al. 2023) are Elsevier-restricted in OpenAlex/Semantic Scholar/Crossref — replaced by clearly-marked reviewer summaries.
- One entry (Kaminsky-Reinhart) lists 2 OpenAlex authors (Kaminsky & Reinhart); the print paper is Kaminsky, Lizondo & Reinhart — citation key kept as `KaminskyLizondoReinhart1999` per the printed byline.
