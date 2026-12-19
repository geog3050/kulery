# SEES 3050 | Geospatial Programming

**Karin Ulery**  
**Fall 2026 | University of Iowa**  
**Instructor:** Dr. Caglar Koylu

## About This Repository

This repository documents my coursework, programming assignments,
experiments, and final project for SEES:3050, Geospatial Programming,
at the University of Iowa.

The course introduces Python programming for geographic information
science, including spatial data processing, ArcPy automation,
geospatial analysis, and reproducible computational workflows.

My primary interests involve applying geospatial programming to
historical demographic research, disability studies, population
geography, and migration.

Throughout the semester, I have focused on developing practical
Python skills while learning how to design, troubleshoot, validate,
and document geospatial workflows.

---

## Course Objectives

The course emphasizes:

- Python programming fundamentals and data structures
- Functions, loops, conditional statements, and modules
- Object-oriented programming concepts
- ArcGIS Pro and ArcPy geoprocessing
- Spatial data management and geographic coordinate systems
- Spatial analysis and GIS-based modeling
- Automation of repetitive geospatial tasks
- Reproducible research and documentation

---

# Final Research Project

## Historical Disability Classification and Institutional Geography
### United States, 1860–1870

My final project examines the geographic distribution of historical
disability classifications recorded in the 1860 and 1870 United
States censuses.

The project developed from my broader research interest in disability
and historical migration.

Although the original research plan involved linked census records
and migration, limitations in the available linked data led to a
revised focus on descriptive analysis using full-count census records.

The resulting project establishes a geographic baseline for
investigating historical disability classification and institutional
enumeration.

### Research Objectives

1. Examine the geographic distribution of recorded historical
   disability classifications at the county level.

2. Compare county-level patterns between 1860 and 1870.

3. Investigate the relationship between recorded disability
   classifications and group-quarters enumeration.

4. Develop and evaluate a reproducible workflow connecting historical
   census records with historical county boundaries.

### Data Sources

**IPUMS USA**

- Full-count census extracts for 1860 and 1870
- Individual-level demographic records
- Historical disability classification variables
- Group-quarters and institutional enumeration variables
- County and year identifiers

**NHGIS Historical Geographic Boundaries**

- Historical county shapefiles
- County geographic identifiers
- Spatial boundaries corresponding to the census years

### Methods

The project combines Python-based data processing with GIS analysis.

The principal workflow includes:

1. Inspecting historical census variables and classification codes.
2. Processing large census datasets using pandas.
3. Reading data in chunks to manage memory requirements.
4. Aggregating individual records into county-year summaries.
5. Calculating recorded cases per 10,000 enumerated residents.
6. Examining group-quarters enumeration.
7. Comparing geographic identifiers with historical county polygons.
8. Creating county-level choropleth maps.
9. Evaluating data quality, geographic matching, and limitations.

### Important Methodological Considerations

Historical census classifications are administrative categories
and should not be interpreted as equivalent to contemporary
medical diagnoses.

The project measures recorded classifications rather than the
underlying prevalence of disability.

County-level comparisons may also be affected by:

- Differences in historical enumeration practices
- Institutional concentration
- Changes in county boundaries
- Missing or unmatched geographic identifiers
- Small population denominators
- Differences in historical classification practices

The current analysis is descriptive and does not estimate
individual migration.

---

# GIS Mapping Outputs

## Historical Census Classification Maps

The final project includes county-level choropleth maps showing
the geographic distribution of the historical census classification
labeled "INSANE."

Rates represent recorded cases per 10,000 enumerated residents.

### 1860 Geographic Distribution

![Historical Census Classification Map, 1860](Layout1860.png)

**File:** `Layout1860.png`

This map displays county-level variation in the recorded historical
classification for the 1860 census.

### 1870 Geographic Distribution

![Historical Census Classification Map, 1870](Layout1870.png)

**File:** `Layout1870.png`

This map displays county-level variation in the recorded historical
classification for the 1870 census.

### Interpretation

The maps provide a visual comparison of historical geographic
patterns.

Differences between census years should be interpreted cautiously
because changes may reflect enumeration practices, institutional
residence, geographic coverage, or population denominators.

Missing geographic data should not be interpreted as zero cases.

---

# Repository Files

The following files document coursework, exploratory programming,
and development of the final project.

## 1. Programming Environment and Early Coursework

### `Enviroment_for_geoprocess.ipynb`

Notebook documenting the geospatial programming environment.

This notebook supports exploration of the software environment
and preparation for Python-based GIS workflows.

### `Geo_2026_9_23.ipynb`

Course notebook dated September 23, 2026.

Preserved as part of the chronological record of programming
practice and coursework.

### `Geo_2026_9_28.ipynb`

Course notebook dated September 28, 2026.

Preserved as part of the chronological record of programming
practice and coursework.

---

## 2. Programming Assignments

### `kulery_assignment_1.py`

Python programming assignment.

This script represents early coursework focused on developing
foundational programming skills.

### `kulery_assignment_3.ipynb`

Jupyter notebook containing coursework associated with
Assignment 3.

### `kulery_assignment_5.ipynb`

Jupyter notebook containing coursework associated with
Assignment 5.

These assignments document the progression of my programming
skills throughout the semester.

---

## 3. Historical Census Data Exploration

### `census_examination.ipynb`

Exploratory notebook for examining historical census data.

The notebook supports investigation of census variables,
data structure, and the information available for analysis.

### `full_count_census_1860_1870.ipynb`

Notebook associated with processing and analyzing full-count
census records for 1860 and 1870.

The full-count census workflow supports the development of
county-level demographic summaries.

### `full_count_census_1860_1870 (1).ipynb`

Additional version of the full-count census notebook.

Retained to document an iteration of the census processing
and analytical workflow.

---

## 4. Final Project Development

### `geo_final_project (2).ipynb`

Notebook associated with development of the final geospatial
programming project.

The project integrates historical demographic analysis with
the preparation and examination of geographic data.

### `simplified_project_code.ipynb`

Notebook containing a simplified version of project code.

This file supports review and explanation of the analytical
workflow.

---

## 5. GIS Maps and Documentation

### `Layout1860.png`

Exported GIS map showing county-level rates for the historical
census classification in 1860.

### `Layout1870.png`

Exported GIS map showing county-level rates for the historical
census classification in 1870.

### `README.md`

Repository documentation describing the course, research project,
programming files, GIS outputs, and learning objectives.

---

# Programming Workflow

The final project uses a sequence of computational and geographic
processing steps.

## Stage 1: Data Examination

- Inspect census records and available variables.
- Identify relevant historical classification codes.
- Examine geographic identifiers.
- Review group-quarters variables.

## Stage 2: Data Processing

- Import census data using pandas.
- Process large files in manageable chunks.
- Create classification indicators.
- Aggregate individual records by county and census year.

## Stage 3: Data Validation

- Compare aggregated totals with person-level counts.
- Inspect missing values.
- Check geographic identifiers.
- Identify unmatched county records.

## Stage 4: Geographic Analysis

- Prepare historical county boundary datasets.
- Examine geographic join keys.
- Connect county-level summaries with historical geography.
- Calculate and examine county-level rates.

## Stage 5: Mapping and Interpretation

- Produce GIS choropleth maps.
- Compare 1860 and 1870 geographic patterns.
- Examine the influence of institutional enumeration.
- Document limitations affecting interpretation.

---

# Tools and Technologies

The coursework and project development involve:

- Python 3
- pandas
- Jupyter Notebook and JupyterLab
- ArcGIS Pro
- ArcPy
- Historical census microdata
- CSV data processing
- Historical county shapefiles
- Git and GitHub

The University of Iowa Interactive Data Analytics Service
was used for processing large historical census datasets.

---

# Programming and Research Skills Developed

Throughout this course, I have worked on strengthening my
ability to:

- Write and organize Python programs.
- Understand and apply programming structures.
- Work with large datasets.
- Develop memory-aware processing workflows.
- Aggregate and summarize demographic records.
- Identify and troubleshoot programming errors.
- Validate analytical outputs.
- Work with historical geographic identifiers.
- Interpret county-level spatial patterns.
- Document reproducible research workflows.

A particularly important lesson from the final project was
the need to validate intermediate results rather than assume
that successfully executing code guarantees accurate output.

---

# Research Interests

My broader research interests include:

- Historical disability and migration
- Population geography
- Spatial demography
- Historical census data
- Institutional geography
- Geographic information science
- Computational social science
- Reproducible geospatial research

I am interested in combining historical demographic sources,
geospatial analysis, and computational methods to better
understand relationships between disability, institutions,
and population movement.

---

# Academic Integrity and AI Use

This repository is maintained as part of my academic coursework.

The course permits AI-assisted learning and troubleshooting
while requiring independent understanding, authorship,
testing, and verification of submitted work.

Any AI-assisted explanations or documentation should be
reviewed for accuracy and acknowledged where required
by course policy.

---

# Repository Status

**Fall 2026 coursework and final project documentation**

This repository preserves programming assignments,
exploratory notebooks, research development, and GIS outputs
produced during the semester.

Some notebooks represent intermediate stages of development
rather than finalized, standalone analytical workflows.

The repository also serves as a record of my continued
development in Python programming and geographic information
science.

---

**Karin Ulery**  
University of Iowa  
SEES 3050 | Geospatial Programming  
Fall 2026

