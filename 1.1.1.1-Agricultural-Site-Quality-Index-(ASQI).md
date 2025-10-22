
|  CICES code |  Section |  Group |  Class   |
| :---:|:---:| :---:|:---:|
|  1.1.1.1 |  Provisioning (Biotic) |  Cultivated terrestrial plants for nutrition, materials or energy |  Cultivated terrestrial plants (including fungi, algae) grown for nutritional purposes   | 

|  Simple descriptor |  Ecological clause |  Use clause |  Example Service |  Example Goods and Benefits |
| :---:|:---:| :---:|:---:|:---:|
|  Any crops and fruits grown by humans for food; food crops |  The ecological contribution to the growth of cultivated, land-based crops….. |  …that can be harvested and used as raw material for the production of food |  Quality of a site to bear fruit repeatedly and sustainably |  Possible contribution to yield of fruit crops | 

|  Index |  Indicator and unit       |
| :---:|:---:|
|  Index <name> value (0-1) |  1.1.1.1: Agricultural Site Quality Index (ASQI) (-)       |


# Calculation of indicators (method, necessary input data, discussion)

1.1.1.1 Agricultural Site Quality Index (ASQI) (-)

## Method: 
The method for determining the quality of a site for the cultivation of crops for human consumption follows the minimum principle. It states that the minimum growth factor has a yield-limiting effect. This principle has been applied internationally (Shepherd, T. G. 2000), recently also by Mueller et al. (2007).
The assessment of site quality combines information on several aspects of the site that play a decisive role for crop yield. These are 
* workability of the soil with machines, 
* soil depth, 
* crop water supply, 
* nutrient availability, and 
* the presence/absence of stagnant water in the root zone.
In a first step, all aspects listed for the respective location are evaluated on the basis of defined criteria and standardised on a scale of 1 - 100. Figure 1 depicts the scoring functions for these 5 aspects. A score of 100 means that the aspect is optimally developed at the site. Sites with a value of 0 cannot be used for arable farming. The aspect with the lowest score determines the quality of the site and receives this score as the overall result, which can therefore also receive scores between 0 and 100.

<p align="center">
<img width="889" height="514" alt="1111_MS_1" src="https://github.com/user-attachments/assets/00900d6e-17ce-468f-a3b3-f700e1b86445" />

Fig. 1: Quality aspects in the assessment of site quality for agricultural crop production used in EnhancES

<p align="center">
<img width="553" height="453" alt="1111_MS_2" src="https://github.com/user-attachments/assets/12083f7c-142c-491a-813b-8d08f7997dd9" />

Fig. 2: Correlation of the site ratings according to the method used in EnhancES with the soil rating system used in Germany for financial taxation.

## Input data:
Ideally, the soils data set holds all mandatory spatially explicit input variables, rainfall and evapotranspiration are assumed constant over the AOI and provided in the mask, immediately before running the tool. If soil depth and pH-value of the soil are unknown, they are assigned default values. Available field capacity can be estimated within tool based on soil depth and texture (Fig. 3).
* Presence or absence of stagnant water 
* Soil depth
* Soil texture class
* Groundwater level
* Rainfall during summer (April – September)
* Annual grass reference evapotranspiration

<p align="center">
<img width="876" height="511" alt="1111_MS_3" src="https://github.com/user-attachments/assets/b444ec8d-b1fa-4e21-b21a-df97c896e084" />

Fig. 3: Mandatory input variables for the ES “Cultivated terrestrial plants  grown for nutritional purposes

The basic soil information is texture. We define texture classes 1 to 8 as suggested by Schrey (2014, 30) (Fig. 4). Texture classes must be assigned to all soil polygons. The digital Information System Soil Map 50 of Northrhine Westfalia (open data set) contains the texture classes. When map resources with other texture classes are used, they have to be converted to the system shown in Fig. 4. Alternatively, when particles size classes (percentages of clay and silt are available, attribution of soils to the texture classes can be done on the figures given for orientation in Table 1. 

Tab. 1: Soil texture classes, assigned medium clay and silt contents, plant available water storage and cation exchange capacity

<div align="center">

|Soil texture class |  Clay content (%) |  Silt content (%) |  aFC  (mm/dm) |  cation exchange capacity (cmol/kg) | 
| :---:|:---:| :---:|:---:| :---:|
|  1 |  65 |  15 |  13 |  119 | 
|  2 |  35 |  30 |  13 |   76 | 
|  3 |  18 |  65 |  21 |   55 | 
|  4 |  21 |  40 |  16 |   56 | 
|  5 |  18 |  20 |  16 |   49 | 
|  6 |   5 |  50 |  24 |   33 | 
|  7 |   8 |  17 |  18 |   33 | 
|  8 |   2 |   5 |   9 |   22 |

</div>
<p align="center">
<img width="432" height="431" alt="1111_MS_4" src="https://github.com/user-attachments/assets/fd1b169b-0fc7-4262-ab3d-b53e56c842e8" />

Fig. 4 Texture classes as defined by Geological Survey NRW (Schrey 2014). For the purpose of estimating cation exchange capacity, we simplified the clay contents and the silt contents as shown in table 1.

EnhancES assigns the workability of the soils based on the texture class as shown in Figure 1. 

Similarly, EnhancES assigns the available field capacity and cation exchange capacity based on Table 1, if these variables are not included in the digital soil information layer.

* The presence or absence of stagnant water must be given for all polygons. If this value coded according to the class used Fig. 1 is missing, EnhancES uses “absent” as default. The digital soil map contains the values.
* The soil depth or effective root depth must be given in decimeters (dm) for all polygons. If this value coded according to the class used Fig. 1 is missing, EnhancES uses “12” as default. The digital soil map contains the values.
* Crop water supply is a complex variable that takes into account the climatic situation and the soil characteristics. It therefore it depends on several other variables that are either inputted by the user as described above or additionally supplied. Necessary data are:
 
o	soil texture class, 

o	soil depth, 

o	groundwater class 



The classified groundwater level must be given for all polygons according to the class used Tab. 3-1. If this value (chapter “Preprocessing”  is missing, EnhancES uses “0” as default. The digital soil map contains the values.

Table 2 Groundwater level classification

<div align="center">

| Groundwater level | in dm |
| :---:|:---------:|
|  0 |   no GW    | 
|  1 |   0-4  dm  | 
|  2 |   4-8  dm  | 
|  3 |   8-13 dm  | 
|  4 |  13-20 dm  | 
|  5 |  20-30 dm  |

</div>


o	Summer rainfall (in mm)

o	Grass reference evapotranspration
ETo: The grass reference evapotranspiration value needs to be calculated in advance by using the FAO Penman-Monteith method e.g. by using the ETo calculator mentioned within the FAQ (see chapter 14.5). ETo represents an index of climatic demand (FAO o.J.).



EnhancES follows the procedure described in Wessolek et al. (2008), which is also used in the ecosystem service 4.2.2.1 (Groundwater recharge, Base flow regulation). Crop water supply is the available water for plant transpiration during the vegetation period April to September. It is the sum of the rainfall of these six months (Psummer) plus the plant available water storage capacity of the soil (aFC), and – if groundwater contributes to the crop water supply - the capillary rise (Qa):

CWS = Psummer + aFC + Qa     (all figures in mm)

aFC = mm/dm · soil depth (dm)

Capillary rise is estimated as a function of the depth of the groundwater table and aFC, as a proxy estimate for texture and pore size distribution. Hereby, EnhancES drastically simplifies the procedure of Wessolek et al. (2008), yet is based on the same set of data for the capillary rise as a function of soil texture and the distance between the groundwater table and the root zone (Ad hoc AG Boden 2005, 353)
Daily capillary rise (Qpot)(mm/d) for classes of groundwater depth (GWS1 to GWS4)

GWS1, GWS2: 		Qpot = 0.0304 (aFC/soil depth)1.6186

GWS3:			Qpot = 0.2909 (aFC/soil depth) - 3.0267

GWS4:			Qpot = 0.0875 (soil depth) - 1.0767

GWS1 and GWS2	Groundwater depth < 8 dm

GWS3			Groundwater depth 8-13 dm

GWS4			Groundwater depth 13-20 dm

To prevent irregular values:  If Qpot < 0, then Qpot = 0; if Qpot > 5, then Qpot = 5.
The following is again according to Wessolek et al. (2008). 

Qmax = Qpot · 120 (120 days is an empirical estimate for the length of active capillary rise)
ETo,S = 0.72 · ETo + 48
with ETo,S  	Grass reference evapotranspiration in the period April – September
ETo 		Grass reference evapotranspiration.
Qcli = 1.3 · ETo,S - ( Psummer + 0.5 · aFC)
If Qcli < 0, then Qa = 0
If Qmax  > Qcli, then Qa = Qcli
If Qmax < Qcli, then Qa = Qmax

Qcli =	upper limit of annual sum of capillary rise due to external conditions (Climate, crop, soil)(mm)
Qmax = 	maximum sum of capillary rise from the groundwater to the root zone, independent of climate conditions (mm)

### Nutrient availability
Necessary data: soil texture class, soil depth, depth of A-horizon, pH-value
The nutrient availability depends on the clay and silt content of the soil and the content of organic matter (Ad hoc AG Boden 2005, Hütter 1999). In EnhancES, we consider nutrients in the form of cations only. The cation exchange capacity is a measure that expresses the capacity of the soil to store cations that are available for the plants in the root zone, which in EnhancES is expressed as soil depth. The cation exchange capacity has the unit mol+/m².  It declines with the soils’ pH-value, according to the function in Figure 5. The cation exchange capacity of the subsoil below the organic A-horizon can be approximated by

CECsubsoil = (0.5 · clay content (%) + 0.05 · silt content (%)[cmol+/kg])·		(Estimation of cation exchange capacity)
(-0.0629 · pH2 + 0.8503 · pH2 - 1.8904) ·			(Correction for pH-value)
(soil depth [dm] - depth of A-horizon [dm]) · 1.55 [kg/dm³]	                (Summing up for the subsoil)

The nutrient availability of the A-horizon is approximated similarly with the exception that the content of organic matter is accounted for:

CECA-horizon (0.5 · clay content (%) + 0.05 · silt content (%) + 2 · organic matter (%) [cmol+/kg]) ·	(Estimation of cation exchange capacity)
(-0.0629 · pH2 + 0.8503 · pH2 - 1.8904) ·			(Correction for pH-value)
(depth of A-horizon [dm]) · 1.55 [kg/dm³]		(Summing up for the subsoil)

The total cation exchange capacity in the root zone (CECr) is the sum of the cation exchange capacity of the A-horizon and the subsoil.

CECr = CECA-horizon + CECsubsoil
 
<p align="center">
<img width="472" height="236" alt="1111_MS_5" src="https://github.com/user-attachments/assets/6e62747a-f1e9-4fa2-90a6-476810975998" />

Fig. 5: Cation exchange capacity declines with decreasing soil pH-value

Good agricultural practice for many soils in Western and Central Europe for many crops is to maintain the pH-value at a level of 6.5. In EnhancES, we set the default pH to that value. The user can change that according to his needs, either uniformly for all soils or for specifically for each soil unit in the soil dataset. Another common value of arable soils is an organic matter content of 2 % in the A-horizon, which has a thickness of 3 dm. It is recommended to use these default values if no other data are available from the AOI. 

*Presence/absence of stagnant water in the root zone*

Unfavourable soil pores in combination with excess water from rain or impeded drainage into the sub-soil can lead to a perched water table in the root zone. In this case, a temporary lack of oxygen im pedes plant growth. Temporary waterlogging can be recognised by reductomorphic features such as bleached patches or horizons or by oximorphic features in the form of Fe and Mn mottles or concre-tions. Modern soil maps classify the degree of waterlogging, e.g. in German soil maps as classes SW1-SW5. Classes SWS1 and SWS2 are characterised by a lack of oxygen and grey coloration in the topsoil, which extends into the top 3 dm of the soil (A horizon). SWS3 stands for a moderately strong influence that affects the B horizon. Only slight features of waterlogging in the subsoil do not usually have a strong impact on plant production. The variety of waterlogged soils and their causal factors is enormous. EnhancES users should strictly adhere to the information contained in the soil maps. If no information on stagnant water is available, this quality dimension should be neglected.

## Discussion, limitations, and further remarks:
<u>Limitations</u>:
The methods for crop water supply and nutrient availability relate to Western and Central Europe and regions with similar climate and soils. They have not been tested in other climates and for soils with different set of clay minerals other than dominated by illite. Accordingly, equations might have to be adapted in future.
By restricting the assessment to existing agricultural fields, the slope gradient was disregarded, as the decision to cultivate the fields in question has already been made by the farmer.
In cases of adverse topography (steep slope, micro-relief etc.) the scores must be adapted, i.e., reduced.
Paddy soils have not been rated.
For assessments of single sites and plots, detailed on-site field assessments supported by soil pits and borings are advisable.

<u>Maximum values and standardization</u>: 
A score of 100 represents the maximum score for areas that have no limitations and are generally best suited for the cultivation of agricultural crops for nutritional purposes. To enable comparisons reason with other ES, EnhancES converts the range of scores (0 – 100) to the range of 0 – 1.

## State-of-the-art literature:
Glawion, R. (1992): Biotisches Ertragspotential. In: Marks, R. et al.: Anleitung zur Bewertung des Leistungsvermögens des Landschaftshaushalts (BA LVL). Forschungen zur deutschen Landeskunde 229, 143-149.

Hütter, M. (1999): Boden. In Zepp, H. & Müller, M.J.: Landschaftsökologische Erfassungsstandards. Ein Methodenbuch. Forschungen zur deutschen Landeskunde 244, 89-127. Flensburg.<br>

Mueller, L., Schindler, U., Behrendt, A., Eulenstein, F. & Dannowski, R. (2007): The Muencheberg Soil Quality Rating (SQR). Field Manual for detecting and assessing properties and limitations of soils for cropping and grazing. Leibniz-Zentrum fuer Agrarlandschaftsforschung (ZALF), Muencheberg, Germany.<br>

Rothkegel, W. (1950, 1952): Geschichtliche Entwicklung der Bodenbonitierung und Wesen und Bedeutung der deutschen Bodenschätzung. Stuttgart (Ulmer).<br>

Schrey, H.P. (2014): Bodenkarte von Nordrhein-Westfalen 1:50,000 – BK 50. Geologischer Dienst Nordrhein-Westfalen. Krefeld.<br>

Shepherd, T. G. (2000): Visual soil assessment. Volume 1. Field guide for cropping and pastoral grazing on flat to rolling country. Horizons.mw/Landcare Research, Palmerston North. 84 p.).<br>

Wessolek, G., Duijnisveld, W.H:M. & Trinks, S. (2008):  Hydro-pedotransfer functions (HPTFs) for predicting annual percolation rate on a regional scale. Journal of Hydrology (2008) 356, 17– 27.
