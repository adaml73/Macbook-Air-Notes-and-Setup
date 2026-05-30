## Eyestrain
Noticed I'm having some eyestrain using the MBA. Not sure if this is a screen size issue. 
googling around and it doesnt seem like its just a "me" issue. 
some recommend turning off font smoothing

before changing anything I exported all my defaults to a txt file. 
```
defaults read > defaults-before.txt
```
maybe txt is not the "best" format? will follow up. 


```
defaults -currentHost write -g AppleFontSmoothing -int 0
```
to turn it back on 
```
defaults -currentHost delete -g AppleFontSmoothing
```

Will need to restart for change to be applied

I'll work with this for a bit and update here if I noticed any improvement

## Updates 5/30/2026
Still testing the above, this has seemed to really help. 
Will continue to use for a bit longer and see if any additional changes are needed