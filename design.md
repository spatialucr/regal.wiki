The regional analysis library supports the structural and spatial analysis of regional economies.

# Modules

## data

- import from [LEHD](https://lehd.ces.census.gov/data/lodes/LODES7/LODESTechDoc7.3.pdf)
	- job and worker locations
	- job/work origin-destination matrices
- import from BEA ([available datasets](https://www.bea.gov/open-data))
	- [input-output tables](https://www.bea.gov/industry/input-output-accounts-data)
	- [pybea](https://github.com/davidrpugh/pyBEA/blob/master/examples/user-guide.ipynb)
	- local county-level employment totals
	- local county-level income
- import from OECD
	- [io tables](http://www.oecd.org/sti/ind/input-outputtables.htm)
	- world [io tables](https://stats.oecd.org/Index.aspx?DataSetCode=IOTSI4_2018)
- import from [world IO tables](http://www.wiod.org/database/wiots16)

## analytics

- industrial structure
	- input-output
	- ecosystem services impact
	- labor market effects

- [spatial structure](https://www.jstor.org/stable/2564805)
	- shift-share
	- herfindahl indices
	- spatial mismatch


## viz

- mapping
- industrial change over time
- network visualizations (representing flows)
- treemaps of industries
