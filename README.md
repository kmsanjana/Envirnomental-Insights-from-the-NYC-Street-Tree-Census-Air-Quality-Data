## NYC Air Quality & Urban Tree Mapping Dashboard

🌳 Project Summary

This project examines spatial relationships between urban tree coverage, species diversity, and air pollution levels across New York City community districts through interactive Tableau dashboards.

The objective is not to establish causation, but to identify geographic patterns and statistical associations that may support discussions in urban planning, environmental equity, and public health. By integrating NYC’s Street Tree Census data with district-level air pollution metrics (PM2.5 and NO₂), the analysis delivers insight through structured visual exploration and spatial storytelling.

📊 Data Sources
1. NYC Street Tree Census (2015)

Source: NYC Department of Parks & Recreation (NYC Open Data)
Scope: 683,788 street trees

Core Variables:

Species type

Diameter at breast height (DBH)

Health condition

Stewardship participation

Physical stress indicators (e.g., stones, lights, grates)

Geographic coordinates (latitude/longitude)

Note: Dataset represents street trees only and excludes trees in parks or private properties.

2. NYC Community Air Quality Dataset

Source: NYC Department of Health & Mental Hygiene
Measures: PM2.5 and NO₂ concentrations
Granularity: Community District level
Volume: ~18,000 observations across multiple years

🛠 Data Processing & Integration

Performed spatial mapping using latitude and longitude coordinates

Aggregated individual tree records to Community District boundaries

Calculated tree density normalized by district land area

Integrated air pollution metrics using standardized district identifiers

Completed all preprocessing and transformation steps prior to Tableau visualization

📈 Analytical Themes & Visual Insights
Urban Tree Coverage & Biodiversity

Tree density mapping highlights greater street tree concentration in Queens and Brooklyn, with comparatively lower density in Manhattan.

Species diversity varies significantly by district, suggesting uneven ecological resilience across the city.

Analysis of the top ten species reveals dominance by a small number of species (e.g., London planetree), raising potential biodiversity vulnerability concerns.

Tree Health & Community Stewardship

Trees supported by active stewards demonstrate higher proportions of “Good” health classifications.

Districts with greater stewardship intensity exhibit stronger health outcomes overall.

Findings emphasize the role of community involvement in sustaining urban forestry systems.

Infrastructure-Related Stressors

Approximately 21% of street trees are affected by structural barriers such as stones surrounding tree beds.

Additional stress factors include trunk damage, nearby lighting infrastructure, and root obstructions.

Results indicate that urban infrastructure directly influences tree vitality and longevity.

Air Quality Distribution

Elevated PM2.5 levels are concentrated near industrial areas and major traffic corridors.

Improved air quality is observed near parks and waterfront zones.

Geographic disparities align with established environmental justice patterns across NYC.

🔎 Core Findings

Street tree density and biodiversity show substantial variation across community districts.

Stewardship engagement is positively associated with improved tree health outcomes.

Built-environment constraints present measurable stress to urban trees.

Higher species diversity is statistically associated with improved air quality indicators (association only; no causal claim).

Interactive visualization enables clearer understanding of complex urban-environment relationships.
<img width="1349" height="745" alt="image" src="https://github.com/user-attachments/assets/fff2228c-e02a-439e-8c3f-c7367acfa399" />

The Visualizations and Dashboard created for this project explores the intersection of urban forestry and air quality in New York
City by analysing tree distribution, biodiversity, health, and environmental stress
indicators alongside district-level air pollution data. Rather than seeking causality, our
aim was to uncover spatial and relational patterns that could inform environmental
planning and policy.

Through our analyses and visualizations, we identified notable disparities in tree density
and species diversity across NYC’s community districts. Outer boroughs such as Queens
and Brooklyn showed both high tree density and biodiversity, while central districts in
Manhattan lagged, likely due to limited green infrastructure. The top 10 most common
tree species were heavily dominated by a few types, such as the London planetree and
honey locust, indicating a potential vulnerability to species-specific threats.
Stress factor analysis revealed that over 21% of trees face physical barriers like stones,
while issues such as lights and trunk damage further complicate tree health. Notably, our
stewardship analysis demonstrated that trees cared for by even 1 or 2 stewards were
more frequently in ‘Good’ condition, underscoring the importance of community
involvement in urban greenery maintenance.

The overlay of tree and air quality data brought forward compelling insights: districts with
greater tree species diversity and higher tree density tended to exhibit lower levels of air
pollution (PM2.5). Our regression analysis confirmed a statistically significant negative
correlation between biodiversity and air pollution, with an R² value of 0.557 and a p-value
< 0.0001. These findings support the notion that diverse and well-maintained urban
forests can play a role in mitigating air pollution, while also fostering public health and
environmental equity.

In sum, our project highlights how data visualization and spatial analysis can bring clarity
to complex urban systems, emphasizing the co-benefits of urban forestry not only for
aesthetics and ecology but also for clean air and resilient communities. These insights
can guide city planners, environmental agencies, and local communities in making
informed, data-driven decisions to create greener and healthier urban environments.
