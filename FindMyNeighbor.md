The purpose of this function is to find the shortest physical distance between the markers from a specific genotyping platform (inf marker) and a reference genome panel markers (ref marker, e.g. recombination hotspot). Usually, the users would have one set of data from a local platform and on set of data from reference panel (e.g. HapMap, 1KG etc). 
The idea of improving searching algorithm efficiency is to merge two datasets and order them according to their physical locations; then find the inference marker (at `i` th position) and query the neighbors of that marker, instead of computing the discrepancy between the two and find the minimum. If the neighbor markers are from the platform, the query will propagate to the `i+1` for th forwarding query and `i-1` for the backward query until it reaches the ref marker, figuratively. Then the minimal distances were selected from the distances to the foward and backward markers. The details are illustrated in below: 

```
 ref strand: ---^-----^^^---^--    ^<- ref marker  
 inf strand: *********----*****    *<- inf marker  
 merged    : ***o*****^^^-**o**    o<- both markers at this position  
                j--i--j  
``` 
for marker `i`  look for the neighboring `j` ref marker  
 starting from the first marker position, define the first marker, not necessarily the first row in the data  
 `i` is the rank of the rows of the data frame not the position number.   

Data prep for function `FindMyNeighbor`:   
 variables:    
 `source` <- indicating inference or reference; MUST be character string with 'inf' or 'ref'.   
 `pos` <- indicating the BP position; MUST be order from min to max; MUST be numeric    
  need to sort the rownames before running


```
       pos source
1 10865933    ref
2 10906723    ref
3 10906915    inf
4 10906989    ref
5 10907208    ref
6 10910347    ref
```
**FindMyNeighbor.2** is updated version of **FindMyNeighbor**. When an `inf` marker falls on a `ref` marker, `FindMyNeighbor` will report 0 for the nearest neighbor/ position, while `FindMyNeighbor.2` will keep searching the next `ref` position that has a non-zero distance to the `inf` marker.