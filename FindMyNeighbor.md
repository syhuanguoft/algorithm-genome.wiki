The purpose of this function is to find the shortest physical distance between the markers from a specific genotyping platform (**inf**erence marker) and a reference genome panel markers (**ref**erece marker, e.g. recombination hotspot). Usually, the users would have one set of data from a local platform and on set of data from reference panel (e.g. HapMap, 1KG etc).   
This algorithm improves searching efficiency. It jump-searches the `inf` markers or block of `inf` markers from the merged data set (inf and ref); then queries the neighbors of that `inf` marker at each position on the chromosome and find the minimum discrepancies, as opposed to the linear searching algorithm.  Once the `inf` marker position is located, the algorithm will query the `+1` (forward) and `-1` (backward) neighbor markers that are coming from the `ref` markers. Then the minimal distances were selected from the distances to the forward and backward markers. The details are illustrated in below: 

```
 ref strand: ---^-----^^^---^--    ^<- ref marker  
 inf strand: *********----*****    *<- inf marker  
 merged    : ***o*****^^^-**o**    o<- both markers at this position  
                j--i--j  
``` 
for marker `i`  look for the neighboring `j` ref marker  
 starting from the first marker position, define the first marker, not necessarily the first row in the data  
 `i` is the rank of the rows of the data frame, not the genetic position.   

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