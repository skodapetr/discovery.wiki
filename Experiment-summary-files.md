If a discovery is run as an experiment, then a few CSV summary files are produced. Their content is described in the rest of this page. For each file, we list all columns and describe their meaning.

## File 'discovery.csv'
* *discovery* - IRI of the discovery definition.
* *pipelines count* - Number of pipelines discovered.
* *time (s) total* - Total time used for running the discovery with initial loading and final export. Does not support resume.
* *time (s) discovery* - Time used only for level expansions.
* *applications count* - Number of applications in the definition, i.e. number of available applications.
* *used in pipelines applications count* - Number of applications used in at least one pipeline. As each application use leads to a pipeline, there is no point in having *used applications counts*.
* *datasets counts* - Number of datasets in definition, i.e. number of available datasets.
* *used datasets counts* - Number of datasets for which at least one application or transformer was found.
* *used in pipelines datasets counts* - Number of datasets that were used in at least one pipeline.
* *transformers count* - Number of transformers in definition, i.e. number of available transformers.
* *used transformers count* - Number of transformers that can be applied to any discovered data sample.
* *used in pipelines transformers count* - Number of transformers used in at least one pipeline.

## File 'discovery-dataset.csv'
* *path* - Path to discovery folder.
* *dataset* - IRI of a dataset.
* *dataset sparql endpoint* - SPARQL endpoint, if available, of the dataset.
* *discovery* - Discovery IRI.
* *dataset label* - Dataset label.
* *pipelines count* - Number of pipelines discovered.
* *applications count* - Number of applications used in discovered pipelines. This number should be smaller or equal to *pipelines count* as each application can be used in multiple pipelines.

## File 'dataset-application-discovery.csv'
* *path* - Path to discovery folder.
* *dataset* - IRI of a dataset.
* *dataset sparql endpoint* - SPARQL endpoint, if available, of the dataset.
* *application* - Application IRI. 
* *discovery* - Discovery IRI.
* *dataset label* - Dataset label.
* *application label* - Application label.
* *pipelines count* - Number of pipelines for given discovery, dataset and application.

## File 'application-discovery.csv'
* *application* - Application IRI. 
* *discovery* - Discovery IRI.
* *application label* - Application label.
* *dataset count* - Number of datasets in definition, i.e. number of available datasets.
* *used in pipelines dataset count* - Number of datasets that were used in at least one pipeline.
* *pipelines count* - Number of pipelines.





