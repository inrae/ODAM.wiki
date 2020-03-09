## ODAM: Open Data, Access to data Mining
## Give an open access to your data and make them ready to be mined


### Purpose
Here, we propose a simple way to make research data broadly accessible and fully available for reuse, including by a script language such as R or Python. The main purpose is to make a dataset accessible online with minimal effort from the data provider, and to allow any scientists or bioinformaticians to be able to explore the dataset and then extract a subpart or the totality of the data according to their needs.

Each time we plan to share data coming from a common experimental design, the classical challenges for fast using data by every partner are data storage and data access. We propose an approach for sharing project data all along its development phase, from the setup of the experimental schema up to the data acquisition from the various analyzes of samples, so that all data is readily available as soon as they are generated. 
Based on the following criteria:
* Centrally manage identifiers (plants, harvests, samples, ...) so that they are unique and shared by all
* Avoid the implementation of a complex data management system (requiring a data model) given that many changes can occur during the project. (possibility of new analysis, new measures or give up some others,  ...)
* Facilitates the subsequent publication of data: either the data can serve to fill in an existing database or the data can be broadcast through a web-service approach with the associated metadata.

For this work, we made the choice to keep the good old way of scientist to use worksheets, thus using the same tool for both data files and metadata definition files. Moreover, our approach gives data access through web-services thus providing a good way to connect distributed data. 
This approach has to be regarded as complementary with publication of the data online within an institutional data repository as described in re3data.org for instance (e.g. [INRAE Data Portal](https://data.inra.fr/)), associated or not with a scientific paper. Whereas institutional data repository focus on the experiment description with the corresponding descriptive metadata (e.g. [FRIM1 dataset](https://data.inra.fr/dataset.xhtml?persistentId=doi:10.15454/95JUTK)), our approach, by adjoining some minimal but relevant structural metadata,  gives access to the data themselves with the possibility to explore and mine them.

### Data Type
Whatever the kind of experiment, this assumes a design of experiment (DoE) involving individuals, samples or whatever things, as the main objects of study. This also assumes the observation of dependent variables resulting from effects of some controlled experimental **factors**. Moreover, the objects of study usually have an **identifier** for each of them, and the variables can be **quantitative** or **qualitative**. The files generated during data collection have to be organized according to the entity-attribute relational model. Indeed, each entity corresponds to a type of collected data (samples, compounds, ...) for which is associated a set of attributes, i.e. observed or measured variables.  A link is established for each subset with the subset from which it was obtained, so that the links can be interpreted as "obtained from", since each column of each subset of data must be associated with a type of experimental data (called a category), especially those corresponding to identifiers that the links are based on.

![figure1](https://user-images.githubusercontent.com/3490052/76215164-6d3d0080-620e-11ea-8fb6-3777f8b5140a.png)
_**Figure 1:** A link is established for each subset with the subset from which it was obtained, so that the links can be interpreted as "obtained from", since each column of each subset of data must be associated with a type of experimental data (called a category), especially those corresponding to identifiers that the links are based on._


An ODAM dataset is a bundle that contains a set of TSV files. The TSV files are simple tables containing the data of the dataset. Two specific TSV files, namely s_subsets.tsv and a_attributes.tsv, describe the metadata of the dataset, including informational metadata like descriptions of measures, as well as structural metadata like references between tables. The metadata lets non-expert users explore and visualize your data. 


![figure2](https://user-images.githubusercontent.com/3490052/76215165-6f9f5a80-620e-11ea-9f2e-4ef0e236a38a.png)
_**Figure 2**: s_subsets.tsv: a file allowing to associate with each subset of data a key concept corresponding to the main entity of the subset and the relations of the type "obtainedFrom" between these concepts_


![figure3](https://user-images.githubusercontent.com/3490052/76214628-7083bc80-620d-11ea-9be8-a1c7c9a96626.png)
_**Figure 3**: a_attributes.tsv: a metadata file allowing each attribute (concept/variable) to be annotated with some minimal but relevant metadata_


### Web-Services
Based on REST services using a Resource Naming convention: an understandable resource naming leading to an easily leveraged Web service API (Identification/querying of resources) and easy to implement within R. Output formats: TSV, JSON and XML. Even if the WS outputs are not dedicated to human readers (the script languages as R are the typical clients), the XML outputs can be human readable in a web browser, made possible by using a XSL transformation mechanism which converts the XML outputs to HTML format.

![figure4](https://user-images.githubusercontent.com/3490052/76215171-73cb7800-620e-11ea-8799-9c4118212543.png)
_**Figure 4**: REST Services: hierarchical tree of resource naming (URL)_



### Data Explorer
The Data Explorer makes data easy to explore, visualize, and subsequently to better understand the data as a whole. A range of univariate, bivariate and multivariate approaches have been implemented so that they are very easy to be interactively used.

![figure5](https://user-images.githubusercontent.com/3490052/76215177-762dd200-620e-11ea-88dd-b8600c133cbd.png)
_**Figure 5**: The Data Explorer_


See [FAIR_and_DataLife_DJ_Oct2019.pdf](https://github.com/INRA/ODAM/files/4306784/FAIR_and_DataLife_DJ_Oct2019.pdf) for a presentation on the ODAM framework, its aims and what can we do with it for what purposes.
