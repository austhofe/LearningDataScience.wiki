I attended the Demystifying APIs for Scientists workshop on 9/28/2022 by David LeBauer.

# Notes
* An API is useful for getting data for analyses. The API is made for machines, it's programmable, you can automate it, and it can export in an analysis-ready format.
* Endpoints are additional URLs where you can query data. Parameters are additional types of information you can use, such as coding or filters you want to include when querying data. Constructing the endpoint will allow you to get text data from a website.
  - For example: api.gbig/org/v1/species?name=Puma%20concolor
  - Species is the endpoint, name is the parameter, %20 is a space character
  - You get a lot of text data which is not human-readable
  - You can get a JSON formatter extension in order to read the data better