![equation](http://www.sciweavers.org/tex2img.php?eq=1%2Bsin%28mc%5E2%29&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=)

<img src="https://latex.codecogs.com/svg.latex?\Large&space;x=\frac{-b\pm\sqrt{b^2-4ac}}{2a}" title="\Large x=\frac{-b\pm\sqrt{b^2-4ac}}{2a}" />

# Recovery rate

From [Kelley et al. (2014)](https://doi.org/10.5194/gmd-7-2411-2014)
NDVI/VDI recovery (_R_) after fire events
![Kelley et al. 2014](https://raw.githubusercontent.com/douglask3/savanna_fire_feedback_test/master/docs/rec.png) 
* 0 = lowest point post-fire, 100 = 5 years pre-fire average
* RS - sites dominated by reporting species before fire
* OS- sites dominated by obligate/serotinous reseeders before fire
* NR- sites dominated by species with no identifiable recovery strategy
* LPX -NR: And LPJ-SPITFIRE model variant
* LPX -NR: And LPJ-SPITFIRE model variant incorporating post-disturbance resprouting PFT

Compared using decay/recovery rate (_p_) after time (_t_) to fitted to _R_:
```math
R = 1-exp(-p*t)
```
```math
R = 1- 1/(1+p*t)
```

Site locations in Table S3: [https://gmd.copernicus.org/articles/7/2411/2014/gmd-7-2411-2014-supplement.pdf](https://gmd.copernicus.org/articles/7/2411/2014/gmd-7-2411-2014-supplement.pdf)



***

# TROBIT sites

![Trobit sites](https://github.com/douglask3/savanna_fire_feedback_test/blob/master/docs/trobit.png?raw=true)

![VCF disagreement](https://github.com/douglask3/savanna_fire_feedback_test/blob/master/docs/VCF_maps-mask2.png?raw=true)


***

# Areas ''sensitive'' to changes in disturbance

![](https://github.com/douglask3/savanna_fire_feedback_test/blob/master/docs/Sensitivity.png?raw=true)