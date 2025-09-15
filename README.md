# The State and Sustainable Use of Metropolis Recreational Open Spaces in Kumasi

## Overview
This repository contains an R-based analysis of the state, decline, and sustainable management of recreational open spaces (ROS) in Kumasi Metropolis, Ghana, based on a survey of 150 residents conducted in 2025. The study evaluates resident perceptions, factors contributing to ROS decline, and sustainable management frameworks, addressing three objectives and testing three hypotheses. The dataset includes demographic characteristics, ROS conditions, functionality, safety, facility availability, decline factors, and management preferences.

**Author**: Laurens  
**Last Updated**: June 9, 2025

## Data Overview
The dataset (`R_O_S_df_cleaned_final.csv`) comprises 150 respondents with 54 variables, including:

- **Demographics**: Gender (54.7% female), age (mean: 42.6 years), education level (32.7% tertiary), occupation (36.7% businesspersons), residence length (mean: 25.79 years).
- **ROS Knowledge**: Awareness of ROS types (e.g., sports fields: 45%, parks/gardens: 16%).
- **ROS Usage**: Visited ROS (90.7% Yes), visit frequency (52.7% occasional), choice factors (e.g., accessibility: 23%, safety: 7%).
- **Facilities**: Play equipment (48.7%), benches (43.3%), sports courts (36.7%), paths (10.7%), restrooms (4.7%).
- **Condition and Functionality**: Poorly maintained (38.7%), abandoned (21.3%), non-functioning (58.7%).
- **Safety**: Mean rating ~2.75 (1–5 scale).
- **Decline**: Noticed by 88.7%, caused by poor maintenance (26%), abandonment (20%), conversions (88.7%, mostly commercial: 52.6%).
- **Barriers**: Lack of facilities (77.3%), insecurity (13.3%).
- **Management**: Local government responsible (59.3%), preferred measures include regular maintenance (62.7%), stronger policies (38%).
- **Support**: High for community participation (mean: 4.35), preservation (mean: 4.01), moderate for entrance fees (mean: 3.88).

**Key Observations**:
- **Demographics**: Mature (median age: 43), educated (55.4% secondary+), and long-residing (median: 26 years) population.
- **ROS State**: Predominantly poorly maintained (38.7%) or abandoned (21.3%), with 58.7% non-functioning and low safety (48.6% rate 1 or 2).
- **Decline**: Driven by maintenance neglect (26%), abandonment (20%), and urbanization (88.7% conversions).
- **Management**: Residents prioritize government-led maintenance (62.7%) and policies (38%), with strong community support (mean: 4.35).

**Limitations**: Small sample size (N=150) limits generalizability. Proxy measures (e.g., conversions for urbanization) may not fully capture dynamics. Sparse data for some variables (e.g., restrooms: 4.7%) affects statistical power.

## Demographic Distribution
- **Age**: Mean ~42.6 years, median ~43, SD ~9.99, range 24–63, slightly right-skewed (IQR: 36–50). Middle-aged respondents dominate, suggesting safety and functionality priorities (H1, H2).
- **Residence Length**: Mean ~25.79 years, median ~26, SD ~13.78, range 2–60, right-skewed (IQR: 14.25–33). Long-term residency may increase ROS attachment (H3).
- **Education Level**: Tertiary (32.7%), Secondary (22.7%), Postgraduate (18.7%), Primary (11.3%), No Formal Education (14.7%). Educated sample (55.4% secondary+) likely drives sustainability awareness (H3).
- **Occupation**: Businesspersons (36.7%), Civil Servants (32%), Private Sector (31.3%). Diverse occupations suggest varied ROS usage patterns (H3).
- **Gender**: Balanced (Female: 54.7%, Male: 45.3%), ensuring equitable perceptions.

**Visualizations**:
- **Histograms with Density**: Age and residence length show right-skewed distributions.
- **Bar Plots**: Education and occupation distributions highlight educated, diverse sample.
- **Boxplots**: Confirm median age (~43) and residence length (~26).

## Descriptive
### Categorical Variables
- **Condition**: Poorly maintained (38.7%), partially maintained (26.7%), abandoned (21.3%), well-maintained (13.3%).
- **Functionality**: Not functioning (58.7%), well-functioning (41.3%).
- **Decline Noticed**: Yes (88.7%), No (11.3%).
- **Deterioration Causes**: Poor maintenance (26%), abandonment (20%), unknown (16%), weak policies (14%), encroachment (12%), lack of funding (8.7%).
- **Conversions**: Observed (88.7%), mainly commercial (52.6%), residential (27.1%).
- **Barriers**: Lack of facilities (77.3%), insecurity (13.3%), distance (7.3%), high charges (2%).
- **Maintenance Responsibility**: Local government (59.3%), community (32.7%), private investors (8%).
- **Sustainability Measures**: Regular maintenance (54.7%), stronger policies (29.3%), community involvement (4.7%).
- **Visit Frequency**: Occasional (52.7%), monthly (32.7%), never (9.3%).
- **Facilities**: Play equipment (48.7%), benches (43.3%), sports courts (36.7%), paths (10.7%), restrooms (4.7%).

### Numerical Variables
- **Age**: Mean 42.6, median 43, SD 9.99.
- **Residence Length**: Mean 25.79, median 26, SD 13.78.
- **Safety Rating**: Mean 2.75, median 3, SD 1.31.
- **Support for Community Participation**: Mean 4.35, median 5, SD 1.00.
- **Support for Preservation**: Mean 4.01, median 4, SD 1.10.
- **Support for Entrance Fee**: Mean 3.88, median 4, SD 1.31.

**Correlation Matrix**:
- Strong: Age vs. residence length (r = 0.84).
- Moderate: Support for preservation vs. community participation (r = 0.57), preservation vs. entrance fee (r = 0.52).
- Weak: Safety rating vs. support variables (r ~0.13–0.14).

**Visualizations**:
- **Bar Plots**: Show condition, functionality, and barriers distributions.
- **Stacked Bar Plots**: Highlight conversion types and sustainability measures.
- **Boxplots**: Display safety and support metrics.

## Main Objective
To assess the current state of recreational open spaces in Kumasi Metropolis and develop sustainable strategies for their management to ensure long-term availability, effective, and efficient use.

## Objective 1: Physical State & Functionality
**Goal**: Evaluate the physical state and functionality of ROS in Kumasi.

- **Findings**:
  - **Condition**: 60% of ROS are poorly maintained (38.7%) or abandoned (21.3%), only 13.3% well-maintained.
  - **Functionality**: 58.7% non-functioning, 41.3% well-functioning. Well-maintained ROS are 100% functional, poorly maintained 86.2% non-functional (p < 0.001).
  - **Safety**: Mean rating ~2.75, with 48.6% rating 1 or 2 (unsafe/very unsafe).
  - **Facilities**: Play equipment (48.7%) and benches (43.3%) common, restrooms (4.7%) and paths (10.7%) scarce.
  - **Demographic Influence**: Males report poorer conditions (50% vs. 29.3%, p < 0.001) and lower safety (33.8% rate 1 vs. 7.3%, p < 0.001). Older age reduces safety perceptions (β = -0.05, p = 0.007).

- **Implications**:
  - Poor conditions and non-functionality drive negative perceptions, especially among males and older residents.
  - Facility scarcity (e.g., restrooms) limits appeal, particularly for families or businesspersons.
  - Links to H1 (maintenance) and H2 (urbanization) highlight the need for upkeep and protection against land-use changes.

## Objective 2: Factors Contributing to Decline
**Goal**: Investigate factors contributing to ROS decline in Kumasi.

- **Findings**:
  - **Decline**: 88.7% noticed, driven by poor maintenance (26%), abandonment (20%), weak policies (14%), encroachment (12%).
  - **Conversions**: 88.7% observed, mostly commercial (52.6%) and residential (27.1%), strongly associated with decline (p < 0.001).
  - **Barriers**: Lack of facilities (77.3%), insecurity (13.3%).
  - **Causes Among Converted ROS**: Poor maintenance (29.3%), abandonment (22.6%), weak policies (15.8%).

- **Implications**:
  - Urbanization (conversions) and maintenance neglect are primary decline drivers, reducing availability and functionality.
  - Facility scarcity and insecurity deter usage, exacerbating decline.
  - Links to H2 (urbanization) confirm conversions as a key factor, while H1 (maintenance) underscores neglect.

## Objective 3: Sustainable Management Frameworks
**Goal**: Identify sustainable management frameworks for ROS development and preservation.

- **Findings**:
  - **Preferred Measures**: Regular maintenance (54.7%, 62.7% support), stronger policies (29.3%, 38% support), community involvement (9.3%), partnerships (5.3%).
  - **Responsibility**: Local government (59.3%), community (32.7%), private investors (8%).
  - **Strategies**: Government investment (51.5%), public awareness (27.8%), community programs (17.2%), NGO partnerships (3.6%).
  - **Support**: High for community participation (mean: 4.35), preservation (mean: 4.01), moderate for entrance fees (mean: 3.88).
  - **Regression**: Community/partnership frameworks (β = 1.43, p = 0.010) and government responsibility (β = 1.92, p < 0.001) strongly predict preservation support (R² = 0.68).

- **Implications**:
  - Government-led maintenance and policies are prioritized, with community engagement as a strong secondary strategy.
  - High preservation support suggests resident buy-in for sustainable frameworks.
  - Links to H3 (management) confirm frameworks enhance utilization and preservation.

## Statistical Analysis
- **Methods**:
  - **Descriptive**: Frequencies, means, SDs for demographics, conditions, and management preferences.
  - **Chi-Square Tests**: Associations (e.g., maintenance vs. deterioration: p < 0.001; conversion vs. condition: p < 0.001).
  - **Logistic Regression**: Functionality (maintenance OR = 2.03, p = 0.077), facility availability (conversion OR unreliable, p = 0.984).
  - **Linear Regression**: Safety (R² = 0.189), preservation support (R² = 0.724, conversion β = 2.59, p < 0.001).
  - **Visualizations**: Bar plots, boxplots, stacked/dodged bars using `ggplot2`.

- **Key Results**:
  - **H1 (Maintenance)**: Maintenance reduces deterioration (51.79% to 10.64%, p < 0.001) but functionality effect is inconclusive (p = 0.111). Partially supported.
  - **H2 (Urbanization)**: Conversions (88.7%) degrade conditions (p < 0.001, β = -2.17) and facilities (p = 0.034), with strong preservation support (β = 2.59, p < 0.001). Strongly supported.
  - **H3 (Management)**: Sustainability measures increase visit frequency (p = 0.018) and preservation support (R² = 0.68). Strongly supported.

- **Challenges**: Small sample size (N=150), sparse data (e.g., restrooms, partnerships), and proxy measures (e.g., conversions for urbanization) limit precision.

## Conclusion
The study confirms significant ROS decline in Kumasi due to urbanization (88.7% conversions) and maintenance neglect (26%), resulting in poor conditions (60%), non-functionality (58.7%), and low safety (48.6% unsafe). Residents support government-led maintenance (62.7%), stronger policies (38%), and community participation (mean: 4.35) to ensure sustainability.

- **Key Findings**:
  - **Objective 1**: Poor conditions and safety drive negative perceptions, especially among males (p < 0.001).
  - **Objective 2**: Urbanization (conversions) and maintenance neglect are primary decline factors.
  - **Objective 3**: Government-led frameworks with community engagement are prioritized, with strong preservation support (mean: 4.01).
  - **Hypotheses**:
    - H1: Partially supported (maintenance reduces deterioration, p < 0.001, but functionality inconclusive).
    - H2: Strongly supported (urbanization degrades ROS, p < 0.001).
    - H3: Strongly supported (frameworks enhance utilization/preservation, p = 0.018).

- **Recommendations**:
  - **Immediate Actions**: Prioritize maintenance and safety enhancements (e.g., lighting, patrols).
  - **Policy**: Enforce land-use policies to curb conversions (52.6% commercial, 27.1% residential).
  - **Community**: Leverage high community support (mean: 4.35) via awareness campaigns (27.8%) and programs (17.2%).
  - **Funding**: Secure government investment (51.5%) and explore entrance fees (mean: 3.88).
  - **Research**: Expand sample size and refine urbanization measures.

## Installation
- **R Version**: 4.0+ recommended.
- **Packages**:
  ```R
  install.packages(c("dplyr", "ggplot2", "stats", "MASS"))
