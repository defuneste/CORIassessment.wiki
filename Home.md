Welcome to the senior-data-engineer-assessment wiki!

TODO list:

## stuff to read:  
* [x] CORI publication: https://ruralinnovation.us/blog/defining-rural-america/   
* [x] RUCA publication: https://www.ers.usda.gov/data-products/rural-urban-commuting-area-codes/documentation/  
* [x] 2010-2020 Relationship: https://www2.census.gov/geo/pdfs/maps-data/data/rel2020/tract/explanation_tab20_tract20_tract10.pdf  
* [x] ids: https://www.census.gov/programs-surveys/geography/guidance/geo-identifiers.html   

## DATA:  
* [x] store and format data into `data/` (should be better outside of the repo but it will be fine for this exercise) 
* [x] census 2010, 2020
* [x] RUCA 
* [x] 2020 census tract to 2010 census tract relationship file       
* [x] document data sets  

## Wrangle data

* [x] Merge RUCA and 2010 -> prob not needed

### Tract without change: 

* [x] Define w/o change (prob. allow a small % of change)
* [x] I went with percentage of rural cover in 2010 as basis 

### Tract with change, Potential ideas:

- Test secondary RUCA -> not in this assignment 
- "Queen" relationship with neighbors (w/o or w weight)
- Use the same data\methodology than RUCA to get the result for 2020 
- Redo the intersect to work with Sparse geometry binary predicate list instead of "relationship table"  (also allow to use other spatial predicate than intersect)
