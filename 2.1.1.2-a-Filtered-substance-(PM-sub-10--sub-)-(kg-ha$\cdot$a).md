|  CICES code |  Section |  Group |  Class   |
| :---:|:---:| :---:|:---:|
|  2.2.2.1 a |  Regulation & Maintenance (Biotic) |  Mediation of wastes or toxic substances of anthropogenic origin by living processes |  Filtration/sequestration/storage/accumulation by micro-organisms, algae, plants, and animals   | 

|  Simple descriptor |  Ecological clause |  Use clause |  Example Service |  Example Goods and Benefits |
| :---:|:---:| :---:|:---:|:---:|
|  Filtering wastes |  The fixing and storage of an organic or inorganic substance by a species of plant, animal, bacteria, fungi or algae… |  …that mitigates its harmful effects and reduces the costs of disposal by other means |  Dust filtration by urban trees Or Macrophytes, for example salt marsh grass, can trap particles in their roots, sequestering wastes/toxicants in the sediment |  Reduction in respiratory disease | 

|  Index |  Indicator and unit       |
| :---:|:---:|
|  Index <name> value (0-1) |  2.1.1.2 a: Filtered substance (PM<sub>10</sub>) (kg/ha$\cdot$a)       |

## Method:
The pollutant flux of PM<sub>10</sub> in iTree was estimated as the product of dry deposition velocity and hourly pollutant concentration:

$$F=V_d\cdot C$$

where F = pollutant flux (g/m<sup>2</sup>/sec); V<sub>d</sub> = deposition velocity (m/sec); C = pollutant concentration (g/m<sup>3</sup>).
To estimate total pollutant flux by ecosystems, the pollutant flux (F) was multiplied by the biotope type covered area A (m<sup>2</sup>), over the time period T (sec), for which pollutant concentration was known. 
According to Nowak (1994) these fluxes can be summed to estimate total daily, monthly or yearly fluxes. 
Deposition velocity is calculated as an inverse sum of the aerodynamic (R<sub>a</sub>), quasilaminar boundary layer (R<sub>b</sub>) and canopy resistance (R<sub>c</sub>) (Baldocchi et al. 1987):

$$V_d=(R_a+R_b+R_c)^{-1}$$

To estimate the total amount of PM<sub>10</sub> removed by each biotope type, mean monthly pollutant flux was integrated over the annual series (adapted from Manes et al. 2014):

$$\text{Total PM$_{10}$ removed}=\sum_{i=1}^{12}V_d\cdot C_i\cdot T_i\cdot 24\cdot 3600\cdot\text{LAI}\cdot\text{RR}$$

Dry deposition velocity (V<sub>d</sub>) for different biotope types was obtained from available literature, $C_i$ is the mean monthly PM<sub>10</sub> concentration (g/m<sup>3</sup>), $T_i$ is the number of days per month, Mean monthly Leaf Area Index (LAI) for biotope types was obtained from standard literature. 
Resuspension rate (RR) was set to 1 for measurements of direct V<sub>d</sub> (Litschke & Kuttler 2008), RR for modelled data was obtained from literature.<br>
PM<sub>10</sub> removal of days with precipitation > 0.5 mm are set to 0 (Wu et al 2018).

## Input data:
* Georeferenced Biotope types adjusted to predefined classification of the toolbox
* Mean monthly PM<sub>10</sub> concentration (g/m<sup>3</sup>)
* Daily Precipitation (mm)
* optional: Self-adjusted resuspension rates of PM<sub>10</sub> for predefined classes, LAI values for predefined classes

## Discussion, limitations, and further remarks:
The exposition to air pollution is linked to increase morbidity and mortality burden (Cohen et al. 2017; Lelieveld et al. 2018). 
Therefore computer modeling has been used to study the potential of air pollution removal by Green Infrastructure in the urban and peri-urban environment from local to even continental scale (Bottalico et al. 2016; Paoletti et al. 2011; Song et al. 2020; Nowak et al. 2014). 
In this context, iTree is one of the most common models used to get an approximation of the dry deposition of PM<sub>10</sub>. 
Although the iTree model is specialized on urban tree cover data, the calculations behind can be used for a wider range of ecosystems, including shrubs, grassland (Gopalakrishnan et al. 2018; Baraldi et al. 2019).

<u>Limitations</u>:
The estimation of PM<sub>10</sub> capture by vegetation remains subject to debate. 
Recent studies, such as Venter et al. (2024), have criticized the iTree Eco model and similar approaches for potentially overestimating the air quality benefits of urban vegetation, especially at local scales. 
While our model adapts core equations from iTree Eco, we improved the data basis by integrating land-use and tree species–specific values for dry deposition velocity and LAI, tailored to the age structure of urban forests in Western Europe and China. 
We also incorporated daily precipitation data to correct for wet deposition effects.<br>
However, the model’s validity is limited at fine spatial scales such as individual buildings or streets. 
Despite its value for broader urban planning and ecosystem service assessment, it does not replace detailed atmospheric dispersion models, which require specialized expertise and extensive data. 
While such models offer deeper insights, they are often impractical in everyday planning contexts. 
Our approach, therefore, aims to offer a practical first-step tool for identifying areas where resources for more detailed analysis should be prioritized.

<u>Maximum values and standardization</u>:
The LAI and the deposition velocity (V<sub>d</sub>) of a semi-mature beech forest (<i>Fagus sylvatica</i>) are assumed for the maximum value in Central Europe. 
In the Yangtze River Delta the maximal LAI and deposition velocity (V<sub>d</sub>) is based on semi-mature broadleaved forest (<i>Gingko biloba</i>).
These values are used in the standardization of the ES.

## State-of-the-art literature:
Baldocchi, D. D., Hicks, B. B., & Camara, P. (1987). A canopy stomatal resistance model for gaseous deposition to vegetated surfaces. Atmospheric Environment (1967), 21(1), 91–101.

Baraldi, R., Chieco, C., Neri, L., Facini, O., Rapparini, F., Morrone, L., Rotondi, A., & Carriero, G. (2019). An integrated study on air mitigation potential of urban vegetation: From a multi-trait approach to modeling. Urban Forestry & Urban Greening, 41, 127–138.

Bottalico, F., Chirici, G., Giannetti, F., De Marco, A., Nocentini, S., Paoletti, E., Salbitano, F., Sanesi, G., Serenelli, C., & Travaglini, D. (2016). Air pollution removal by green infrastructures and urban forests in the city of Florence. Agriculture and Agricultural Science Procedia, 8, 243–251. 

Cohen, A. J., Brauer, M., Burnett, R., Anderson, H. R., Frostad, J., Estep, K., Balakrishnan, K., Brunekreef, B., Dandona, L., Dandona, R., Feigin, V., Freedman, G., Hubbell, B., Jobling, A., Kan, H., Knibbs, L., Liu, Y., Martin, R., Morawska, L., ... Forouzanfar, M. H. (2017). Estimates and 25-year trends of the global burden of disease attributable to ambient air pollution: An analysis of data from the Global Burden of Diseases Study 2015. The Lancet, 389(10082), 1907–1918.

Gopalakrishnan, V., Hirabayashi, S., Ziv, G., & Bakshi, B. R. (2018). Air quality and human health impacts of grasslands and shrublands in the United States. Atmospheric Environment, 182, 193–199.

Lelieveld, J., Haines, A., & Pozzer, A. (2018). Age-dependent health risk from ambient air pollution: A modelling and data analysis of childhood mortality in middle-income and low-income countries. The Lancet Planetary Health, 2(7), e292–e300.

Litschke, T., & Kuttler, W. (2008). On the reduction of urban particle concentration by vegetation: A review. Meteorologische Zeitschrift, 17(3), 229–240.

Manes, F., Silli, V., Salvatori, E., Incerti, G., Galante, G., Fusaro, L., & Perrino, C. (2014). Urban ecosystem services: Tree diversity and stability of PM<sub>10</sub> removal in the metropolitan area of Rome. Annali di Botanica, 4, 19–26.

Nowak, D. J., Hirabayashi, S., Bodine, A., & Greenfield, E. (2014). Tree and forest effects on air quality and human health in the United States. Environmental Pollution, 193, 119–129.

Paoletti, E., Bardelli, T., Giovannini, G., & Pecchioli, L. (2011). Air quality impact of an urban park over time. Procedia Environmental Sciences, 4, 10–16.

Silli, V., Salvatore, E., & Manes, F. (2015). Removal of airborne particulate matter by vegetation in an urban park in the city of Rome (Italy): An ecosystem services perspective. Annali di Botanica, 5, 53–62.

Song, P., Kim, G., Mayer, A., He, R., & Tian, G. (2020). Assessing the ecosystem services of various types of urban green spaces based on i-Tree Eco. Sustainability, 12(4), 1630.

Venter, Z. S., Hassani, A., Stange, E., Schneider, P., & Castell, N. (2024). Reassessing the role of urban green space in air pollution control. Proceedings of the National Academy of Sciences of the United States of America, 121(6), e2306200121. https://doi.org/10.1073/pnas.2306200121

Wu, Y., Liu, J., Zhai, J., Cong, L., Wang, Y., Ma, W., Zhang, Z., & Li, C. (2018). Comparison of dry and wet deposition of particulate matter in near-surface waters during summer. PLOS ONE, 13(6), e0199241.
