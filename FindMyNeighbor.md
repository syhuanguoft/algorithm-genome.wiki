 The idea: 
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