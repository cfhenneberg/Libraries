# Library Research Project

## Project Overview
This project analyzes library use patterns and locations to understand the relationship between library characteristics, geographic factors, and socioeconomic variables. The research aims to provide insights into library accessibility, usage patterns, and their impact on communities.

## Folder Structure

### 01_data/
Contains all research data organized by type and processing stage.

#### 1_raw/
- **1_library_use/**: Library usage statistics, circulation data, visitor counts
- **2_library_characteristics/**: Library size, staff numbers, operating hours, services offered
- **3_geographic/**: Location data, maps, coordinates, geographic boundaries
- **4_socioeconomic/**: Demographics, income data, education levels, community characteristics

#### 2_processed/
- **1_library_use/**: Cleaned and prepared library usage data
- **2_library_characteristics/**: Processed library characteristic data
- **3_geographic/**: Processed geographic and location data
- **4_socioeconomic/**: Processed socioeconomic and demographic data

### 02_scripts/
Utility and helper scripts for data processing and analysis.

- **1_data_processing/**: Data cleaning, merging, and preparation scripts
- **2_analysis_helpers/**: Common analysis functions and utilities
- **3_visualization_helpers/**: Plotting and visualization utilities

### 03_analysis/
Core analysis scripts and notebooks organized by analysis stage.

- **1_data_preparation/**: Data cleaning, merging, and preparation notebooks
- **2_descriptive_analysis/**: Summary statistics and initial data exploration
- **3_main_analysis/**: Primary research questions and core analysis
- **4_robustness/**: Sensitivity analysis and robustness checks

### 04_outputs/
Generated results and visualizations.

- **1_figures/**: Charts, graphs, maps, and other visualizations
- **2_tables/**: Statistical tables, summary tables, and data summaries

### 05_literature/
Academic papers and reference materials.

- **1_pdfs/**: Downloaded research papers and articles
- **2_notes/**: Reading notes and summaries of literature
- **3_bibliography/**: Reference management files (.bib, .ris, etc.)

### 06_docs/
Documentation and writing materials.

- **1_literature/**: Literature review materials and notes
- **2_notes/**: Research notes, meeting notes, and observations
- **3_drafts/**: Paper drafts, sections, and writing materials
- **4_references/**: Bibliography files and citation management

## Workflow

1. **Data Collection**: Place raw data in `01_data/1_raw/` organized by data type
2. **Data Processing**: Use scripts in `02_scripts/1_data_processing/` to clean and prepare data
3. **Analysis**: Follow the numbered sequence in `03_analysis/`:
   - Data preparation
   - Descriptive analysis
   - Main analysis
   - Robustness checks
4. **Output Generation**: Save figures and tables in `04_outputs/`
5. **Documentation**: Use `06_docs/` for writing and `05_literature/` for references

## Dependencies

- **Python 3.x** with packages listed in `requirements.txt`
- **Jupyter Notebook** for analysis
- **Reference management software** (Zotero, Mendeley, etc.) for bibliography

## Getting Started

1. Install dependencies: `pip install -r requirements.txt`
2. Place your raw data in the appropriate `01_data/1_raw/` subfolders
3. Start with data preparation in `03_analysis/1_data_preparation/`
4. Follow the numbered analysis sequence

## Notes

- Keep raw data unchanged - always work with processed data
- Use descriptive filenames with dates for outputs
- Document all data sources and processing steps
- Maintain version control for analysis scripts
