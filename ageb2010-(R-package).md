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
library(ggplot2)
data(ageb2010)
```

### setup data
The **ageb2010** package contains two main tables: one with tabular data and one with spatial data. In this example we will subset and merge them in a single data frame (df). Please note that Mexico City's Metropolitan Zone Code (CVE_ZOM) is "13".

```r
df <- merge(subset(ageb_spatial, CVE_ZOM == "13"), 
            ageb_tabular[,c("CVE_ENT", "CVE_MUN", "NOM_ZOM", "CVE_ZOM", 
                            "NOM_ENT", "NOM_MUN", "CVE_LOC", "CVE_AGEB", 
                            "POBTOT", "TVIVHAB", "area")])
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

## Metropolitan Area of Mérida: political boundaries
In the following example we will plot the political boundaries of the Metropolitan Area of Mérida, Yucatán. Please note that we will plot only the urban area (i.e. all AGEBs). Please check previous example for package installation and libraries loading. 

### setup data
As mentioned before, the **ageb2010** package contains two main tables. We will subset and merge them in a single data frame (df). Please note that Mérida Metropolitan Zone Code (CVE_ZOM) is "55".

```r
df <- merge(subset(ageb_spatial, CVE_ZOM == "55"), 
            ageb_tabular[,c("CVE_ENT", "CVE_MUN", "NOM_ZOM", "CVE_ZOM", 
                            "NOM_ENT", "NOM_MUN", "CVE_LOC", "CVE_AGEB", 
                            "VIVPAR_DES", "POB65_MAS", "P_12YMAS", "POBTOT", "TVIVHAB", "area")])
```

### plot
Now we can plot the data with **ggplot2**. Please remember to order the data after subsetting the data.frame. 

```r
  ggplot(data=df[order(df$order),]) + # order the data
    geom_polygon(aes(long, lat, group=group, fill = NOM_MUN))+
    ylab('') + xlab('')+
    theme_bw() + coord_equal() +
    scale_fill_discrete(name="Municipio")
```

Have a look to the results:
[[https://github.com/ricardoochoa/ageb2010/blob/master/img/example02.png|alt=example02]]

## Metropolitan Area of Mérida: age groups
The following example is slightly more complicated than the previous ones. We will plot population density (all age groups), infant population density (less than 12 years old) and senior population density (more than 64 years old). Please take a look to the previous examples for package installation, libraries loading and data setup.

Have a look to the code:
```r
# total population
  ggplot(data=df[order(df$order),]) + # order the data
  geom_polygon(aes(long, lat, group=group, fill = (POBTOT)/area))+
  ylab('') + xlab('')+
  theme_bw() + coord_equal()+
  scale_fill_continuous(name="habitants\nper ha")+
  ggtitle("population density (all age groups)")

# infant population
  ggplot(data=df[order(df$order),]) + # order the data
  geom_polygon(aes(long, lat, group=group, fill = POB65_MAS/area))+
  ylab('') + xlab('')+
  theme_bw() + coord_equal()+
  scale_fill_continuous(name="habitants\nper ha")+
  ggtitle("senior population density (more than 64 y.o.)")

# senior population
  ggplot(data=df[order(df$order),]) +
  geom_polygon(aes(long, lat, group=group, fill = (POBTOT-P_12YMAS)/area))+
  ylab('') + xlab('')+
  theme_bw() + coord_equal()+
  scale_fill_continuous(name="habitants\nper ha")+
  ggtitle("infant population density (less than 12 y.o.)")
```

Have a look to the results:
[[https://github.com/ricardoochoa/ageb2010/blob/master/img/example03.png|alt=example03]]
