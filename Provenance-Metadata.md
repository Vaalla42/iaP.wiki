[Paper 1](http://ceur-ws.org/Vol-890/paper2.pdf)
Provenance-related indicators such as:
* _source reputation_ (trustworthiness  of  its  source)
* _freshness_ (that old information is more likely to be outdated and unreliable)
* _plausibility_ (identification of typos, outliers or other incorrect values)

Also, freshness alone may not be an adequate metric; a piece of data may be up-to-date for
* several years (e.g. total area of a country)
* a few minutes or hours (e.g, temperature)
* a few seconds (e.g., location of a moving car).

A more refined metric (_weighted freshness_) could first determine whether a certain piece of data is outdated if so, then its assessment would be based solely on freshness (assessing “how much” it is outdated); if not, then source trustworthiness should be used.

The second metric (_conditional source trustworthiness_) is based on the idea that the reliability of a source sometimes depends on the data itself. We could assume that the Portuguese Wikipedia is the closest to the domain Brazilian cities and is likely to be better for small  cities,  whereas  the  English  one,  being  the  largest  and  most  edited,  is likely to be more reliable for larger cities. Thus, a sophisticated metric could take into account the data itself before determining source trustworthiness.

====

["Paper" 2](https://www.researchgate.net/file.PostFileLoader.html?id=57a5b7cc96b7e446b3259450&assetKey=AS%3A392028488781827%401470478283255)
By dynamically marking the trustworthiness of web content, users can quickly determine what data they can trust so they can make more informed decisions.
