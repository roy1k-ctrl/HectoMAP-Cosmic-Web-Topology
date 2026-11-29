# Galaxy Group Identification and Topological Analysis of HectoMAP

## Project Overview

This project investigates the spatial and topological characteristics of galaxy distributions using the HectoMAP catalog and the Mulguisin (MGS) clustering algorithm.

Conducted during undergraduate astronomy research at Seoul National University, the project focuses on catalog preprocessing, Voronoi-based clustering, spatial visualization, and statistical characterization of galaxy groups. A preliminary Friends-of-Friends (FoF) analysis is also included to explore an alternative clustering approach.

## Key Contributions

- **Data Processing:** Developed a Python pipeline to process 1,148,697 catalog entries, selecting 98,175 entries through redshift and coordinate filtering.
- **Numerical Preprocessing:** Applied coordinate transformation, deduplication, normalization, and Gaussian jitter to prepare the data for Voronoi-based clustering.
- **Galaxy Group Identification:** Applied the Mulguisin algorithm, obtaining 36,253 groups under the selected preprocessing and linking-length configuration.
- **Topological Analysis:** Computed statistical distributions of group lengths, generation depth, branching properties, node degrees, and angular measurements.
- **Spatial Visualization:** Visualized selected galaxy groups in three-dimensional spatial coordinates, two-dimensional projections, and hybrid position–velocity coordinates.

## Analysis Pipeline

### 1. Catalog Preprocessing

The analysis begins with a FITS catalog containing 1,148,697 entries.

Redshift and coordinate filters are applied to select entries for clustering. The MGS preprocessing stage retains 98,175 entries before coordinate deduplication.

### 2. Coordinate Transformation

Right ascension, declination, and redshift measurements are transformed into approximate three-dimensional Cartesian spatial coordinates using the linear Hubble-law approximation.

Coordinates are subsequently deduplicated, normalized, and perturbed with Gaussian jitter to improve numerical stability during Voronoi tessellation.

### 3. Mulguisin Clustering

The external Mulguisin implementation is applied to the preprocessed coordinates using its Voronoi-based clustering method.

The normalized linking length is adjusted using a numerical lower bound to improve stability. Under the selected configuration, the algorithm reports 36,253 groups.

### 4. Topological Analysis

The identified groups are characterized using statistical distributions of:

- Total group length
- Length measurements returned by the MGS implementation
- Generation depth
- Number of child nodes
- Node degree
- Number of branches
- Opening angle
- Polar angle

### 5. Spatial and Redshift-Space Visualization

Selected galaxy groups are visualized using approximate spatial coordinates and redshift-derived velocity estimates to examine their spatial distributions and redshift-space characteristics.

## Exploratory Clustering Results

| Metric | Friends-of-Friends (FoF) | Mulguisin (MGS) |
|---|---:|---:|
| Raw Catalog Entries | 1,148,697 | 1,148,697 |
| Entries After Initial Filtering | 112,701 | 98,175 |
| Entries After Deduplication | Not applied | 98,174 |
| Total Groups Reported | 111,224 | 36,253 |
| Single-Member Groups | Not reported | 21,601 |
| Groups Containing at Least 10 Members | 3 | 1,696 |
| Largest Group Membership | 1,160 | 210 |
| Coordinate Representation | Redshift-derived velocity coordinates | Normalized spatial coordinates |

The two analyses use different filtering procedures, coordinate representations, and linking parameters. Therefore, these results represent exploratory clustering outputs rather than a controlled quantitative comparison of algorithm performance.

The reported group counts should not be interpreted as confirmed populations of gravitationally bound galaxy clusters.

## Visualizations

### Spatial Distribution of Selected Galaxy Groups

![Galaxy Group Spatial Projection](img/Galaxy_Group_Spatial_Projection.png)

Two-dimensional projection of selected galaxy groups identified by the Mulguisin algorithm. The visualization illustrates their projected spatial distribution using approximate Cartesian coordinates derived from redshift measurements and angular positions.

The displayed groups are selected based on their recorded link counts.

### Galaxy Groups in Hybrid Position–Velocity Space

![Galaxy Groups in Hybrid Position–Velocity Space](img/Hybrid_Position_Velocity.png)

Selected galaxy groups visualized using approximate spatial coordinates and redshift-derived velocity estimates.

### Topological Statistics

![Topological Statistics](img/Topological_Statistics.png)

Statistical distributions of group lengths, hierarchy, connectivity, branching properties, and angular measurements.

## Repository Structure

```text
HectoMAP-Cosmic-Web-Topology/
├── README.md
├── LICENSE
├── .gitignore
├── requirements.txt
├── notebooks/
│   ├── analysis_mgs.ipynb
│   ├── comparison_fof.ipynb
│   └── data_info.ipynb
└── img/
    ├── Galaxy_Group_Spatial_Projection.png
    ├── Hybrid_Position_Velocity.png
    └── Topological_Statistics.png
```

## Technical Specifications

| Component | Implementation |
|---|---|
| Programming Language | Python |
| Numerical Computing | NumPy, SciPy |
| Catalog Processing | Astropy, Pandas |
| Visualization | Matplotlib |
| Preliminary Clustering | Friends-of-Friends with cKDTree |
| Primary Clustering | External Mulguisin implementation |
| Density Estimation | Voronoi-based method |
| Coordinate Approximation | Linear Hubble law |
| Hubble Constant | 70 km/s/Mpc |
| Normalization Scale | Maximum spatial span scaled to 100 |
| Gaussian Jitter Standard Deviation | 0.05 normalized units |
| Random Seed for Jitter | 42 |
| Recorded Normalized Linking Length | 0.25 |

## How to Run

### 1. Clone the Repository

```bash
git clone https://github.com/roy1k-ctrl/HectoMAP-Cosmic-Web-Topology.git
cd HectoMAP-Cosmic-Web-Topology
```

### 2. Install Python Dependencies

```bash
pip install -r requirements.txt
```

### 3. Obtain External Research Resources

The following resources are required to reproduce the analysis:

- HectoMAP FITS catalog
- External Mulguisin Python implementation

These resources are not distributed with this repository. Users with authorized access must configure their local catalog path and ensure that the Mulguisin implementation is accessible to Python before running the notebooks.

### 4. Launch Jupyter Notebook

```bash
cd notebooks
jupyter notebook
```

The notebooks serve the following purposes:

- `data_info.ipynb`: Explore the FITS catalog structure.
- `comparison_fof.ipynb`: Conduct preliminary Friends-of-Friends clustering.
- `analysis_mgs.ipynb`: Perform MGS clustering, visualization, and topological analysis.

Adjust the catalog path and ensure that the Mulguisin implementation is accessible to Python before running the notebooks.

## Scope and Limitations

This project represents exploratory computational astronomy research.

- Spatial coordinates are estimated using a simplified linear Hubble-law approximation rather than a full cosmological distance model.
- Redshift-derived velocity estimates are not direct measurements of individual galaxy peculiar velocities.
- Normalization and Gaussian jitter introduce numerical preprocessing assumptions.
- The reported MGS group count depends on filtering, deduplication, jitter, and linking-length settings.
- The FoF and MGS analyses do not constitute a controlled algorithm-performance comparison.
- Spatial and redshift-space visualizations do not independently establish whether the identified groups are gravitationally bound.
- Full reproduction of the analysis requires external access to the original catalog and Mulguisin implementation.

## Future Improvements

- Conduct a controlled FoF–MGS comparison using consistent input data and appropriate clustering parameters.
- Evaluate the sensitivity of clustering results to linking length and Gaussian jitter.
- Incorporate more accurate cosmological distance calculations.
- Further investigate the physical characteristics of identified galaxy groups.
- Improve reproducibility through standardized data access and environment documentation.

## Acknowledgments

This project originated from undergraduate astronomy research conducted at Seoul National University under the supervision of Professor Jubee Sohn during Summer 2025.

Credit for the original HectoMAP catalog and Mulguisin clustering methodology belongs to their respective researchers and developers.

## License

The original code in this repository is distributed under the MIT License where applicable.

External datasets and clustering implementations remain subject to their respective ownership, licensing, and distribution terms.
