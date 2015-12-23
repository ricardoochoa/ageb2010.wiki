As described by INEGI, an Urban Basic Geostatistical Area (AGEB) is the territorial extent which constitutes the basic unit of the National Geostatistical Framework. AGEBs are a set of blocks (generally ranging from 1 to 50), which are bounded by streets, avenues, walkways or any other feature of easy identification in the field. They are always located within urban localities and their land use is commonly residential, industrial, services or commercial. This package contains census data (2010) for all AGEBs in Mexico in two different formats: tabular and spatial. The former was prepared to be easily plotted with ggplot2. 

This Wiki includes a couple of examples for the **ageb2010 package**. In the first one we will plot **gross population density** in Mexico City (formally known as the Metropolitan Area of the Valley of Mexico), and in the second one we will plot the Metropolitan Area of Mérida, Yucatán and its municipalities. 
 
## Population density in Mexico City
### Installation and loading
Install the package with devtools.
```r
devtools::install_github('ricardoochoa/ageb2010')
```
Once that the package is installed, just call it. Please note that in the following examples we will use **ggplot2** as well. 
```r
# libraries
library(ggplot2)
data(ageb2010)
```

### setup data
The **ageb2010** package contains two main tables: one with tabular data and one with spatial data. In this example we will subset and merge them in a single data frame (df). Please note that Mexico City's Metropolitan Zone Code (CVE_ZOM) is "13".

```r
df <- merge(subset(ageb_spatial, CVE_ZOM == "13"), 
            ageb_tabular[,c("CVE_ENT", "CVE_MUN", "NOM_ZOM", "CVE_ZOM", 
                            "NOM_ENT", "NOM_MUN", "CVE_LOC", "NOM_LOC", 
                            "CVE_AGEB", "POBTOT", "TVIVHAB", "area")])
```
### plot
Finally, we can plot the data with **ggplot2**. Please remember to order the data after subsetting the data.frame. 

```r
ggplot(data=df[order(df$order),]) + # order the data
  geom_polygon(aes(long, lat, group=group, fill = POBTOT/area))+
  ylab('') + xlab('')+
  theme_bw() + coord_equal() +
  scale_fill_continuous(name="persons/ha")
```

Have a look to the results:
[[https://github.com/ricardoochoa/ageb2010/blob/master/img/example01.png|alt=example01]]

## Metropolitan Area of Mérida, Yucatán
### Installation and loading
Please check previous example for package installation and libraries loading. 

### setup data
As mentioned before, the **ageb2010** package contains two main tables. In this example we will subset and merge them in a single data frame (df). Please note that Mérida Metropolitan Zone Code (CVE_ZOM) is "55".

Will continue...