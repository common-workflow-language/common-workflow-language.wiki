This is a proposal document for Research Objects to capture provenance of CWL workflow runs, as well as associated metadata. 

Draft notes by: @FarahZKhan, @stain

Random link collection (**TODO** Describe and organize)

* **Previous CWL discussions**
  * https://github.com/common-workflow-language/common-workflow-language/issues/84

    @ntijanic Proposed that we specify the properties to extend [wfprov](http://wf4ever.github.io/ro/#wfprov) to include information about command line and environment setup used for the workflow run. He further suggested we can use [EDAM](http://edamontology.org/page), an ontology of bioinformatics operations, types of data and identifiers, application domains and formats. 

    @stain suggested [**Research Object**](http://www.researchobject.org/) [bundle](https://w3id.org/bundle/) including all the files generated as a result of a workflow run and copies of CWL workflow and tool descriptions at the time of running. We can also have a discussion about specifications, use and principles,  in their [**gitter channel**](https://gitter.im/ResearchObject/ResearchObject). Few points from his comment: 

    1. `cwl:CommandLineTool` can be represented as [wfdesc:ProcessImplementation](http://wf4ever.github.io/ro/2016-01-28/wfdesc/#hasImplementation)
    2. `wfdesc:Workflow` can be similar to [wfdesc:WorkflowDefinition](http://wf4ever.github.io/ro/2016-01-28/wfdesc/#WorkflowDefinition)and the Workflow as a structure can have a common UUID identifier. In addition, when a workflow is used as a nested workflow more than once, we can make an identifier for each of the sub-workflow to match the outer `cwl:Step`, where both identifiers will refer to same `wfdesc:hasWorkflowDefinition`. **We might face problems with tracking provenance of the sub-workflow runs as two runs will be associated with the same parameter name.**
    3. If `cwl:Step` is a sub-workflow, then the equivalent [wfdesc:ProcessRun](http://wf4ever.github.io/ro/2016-01-28/wfprov/#ProcessRun)s gets 'upgraded' to [wfdesc:WorkflowRun](http://wf4ever.github.io/ro/2016-01-28/wfprov/#WorkflowRun)s  which would have inner `ProcessRun`s linked to it with [wfprov:wasPartOfWorkflowRun](http://wf4ever.github.io/ro/2016-01-28/wfprov/#wasPartOfWorkflowRun). 

We can also benefit from existing resources such as many experiments represented as research object bundle using [ROHUB](http://www.rohub.org/portal/home) (Research Object Digital Library) to better capture the required details in the bundle and preserve it for future use. A significant characteristic of ROHUB is keeping track of history of RO to identify the points of difference between two versions of any study. In addition, the quality checks are also worth exploring as this is similar to what we talked about (guiding the user to capture all the necessary domain specific details by providing quality checks of the RO).  A key example case study using RO to aggregate data and metadata that enrich the workflow specifications is [a workflow based experiment](https://doi.org/10.1016/j.websem.2015.01.003) investigating aspects of Huntington’s disease. 

  * https://github.com/common-workflow-language/common-workflow-language/issues/214

    @stain suggests re-using existing vocabularies such as [JSON-LD context](https://w3id.org/bundle/#json-ld) and adding provenance properties such as `retrievedFrom` and `authoredBy` to core CWL JSON-LD context to facilitate usage without prefixes. 


* [**Exported provenance in Taverna**](https://github.com/apache/incubator-taverna-engine/tree/master/taverna-prov#structure-of-exported-provenance):

This document details the provenance bundle provided as a downloadable object for any Taverna workflow. It contains all the components required to fully understand a workflow run. [wfdesc](http://wf4ever.github.io/ro/2016-01-28/wfdesc/) is used to represent the workflow in abstract representation which we can use to generate an abstract visual representation of the workflow for better readability. In addition, the bundle contains a provenance file for that particular workflow run for which the bundle was created. This file uses provenance vocabularies such as [PROV-O](https://www.w3.org/TR/prov-o/), [wfprov](https://w3id.org/ro/2016-01-28/wfprov) and tavernaprov to capture details of inputs, outputs, intermediate results and parameters. There are four more sub-directories in the bundle named as `inputs`, `outputs`, `intermediates` and `.ro` containing inputs to the workflow run, outputs produced as a result of workflow execution, intermediate results from the processes of the workflow, manifest and abstract workflow description (mentioned above). `This document can definitely be used to build upon and add other provenance related factors such as compute and storage requirements (such requirements can be extracted from CWL description and annotated in the provenance file) to provide more information to the users before they enact the workflow.`  

* [**Biocompute Objects**](http://tinyurl.com/bcospec):

Biocompute Objects aim to store and transfer inter operable information about NGS computational analysis (mainly carried out chaining different tools together in a workflow) such as version and parameter setting of the tools in a pipeline, availability/reference of the input and output data for authenticity and verification of the results and the pipeline and other important metadata resulting in improved standards for evaluation, validation and verification of the bioinformatics analysis. Currently everything is saved in one JSON file. We can think of ways to connect to the other files for keeping track of the provenance information. A CWL executable workflow with BCO packaged in an RO will hopefully cover enough information and will be inter operable ans portable as suggested by [Stian](https://hive.biochemistry.gwu.edu/prd/htscsrs//content/slideDecks/19_Soiland-Reyes_Stian_Session2ADay2.pdf) in this [workshop](https://hive.biochemistry.gwu.edu/htscsrs/workshop_2017_agenda). 

[Current work](https://view.commonwl.org) produces a RO bundle when provided the link to the workflow specification (an example can be visualized [here](https://view.commonwl.org/workflows/github.com/ProteinsWebTeam/ebi-metagenomics-cwl/tree/2104dc3/tools/rRNA_selection.cwl)). The viewer provides [visual representation](https://view.commonwl.org/workflows/5915270d857aba0001d389cc/graph/svg) of the workflow specification which includes nodes for sub-workflows as well. The resulting bundle contains the workflow specification, manifest file containing metadata and `prospective provenance` aspects that can be shared as a zipped folder for later use. This can be extended to track `retrospective provenance` for the workflow run. In this process, the intermediate files can be tracked along with their checksums and metadata using the file system structure called [**BagIt**](https://w3id.org/ro/bagit) for transferring and archiving files. 

* [**PROV Model Primer**](http://www.w3.org/TR/prov-primer/)


* * https://www.w3.org/Submission/prov-json/
* * https://lucmoreau.github.io/ProvToolbox/ 
* https://json-ld.org/
* * https://github.com/apache/incubator-taverna-databundle-viewer
..
## Notes from Code fest:
To work for development purposes, you can install cwltool in a virtual environment: 
* Install virtualenv via pip: `pip install virtualenv`
* Clone the cwltool: `git clone https://github.com/common-workflow-language/cwltool.git`
* Switch to cwltool directory: `cd cwltool`
* Create a virtual environment: `virtualenv cwltool`
* To begin using the virtual environment, it needs to be activated: `source bin/activate`
* To check if you have the virtual environment set up: `type type` and `type python`
* Install cwltool in the virtual environment: `pip install .`
* Check the version which might be different from the version installed in general on any system: `cwltool --version`
### Structure of Research Object (RO):
Following is the proposed structure of a Research Object:

We can have a basic directory structure as
* **data**: The data directory should have three subdirectories as _inputs_, _outputs_ and _intermediates_. 
* **workflow**: The workflow directory should contain the input object (json file) with relativised paths, normalised and centralised executable workflow file and a subdirectory named as _main_, containing the workflow specification and tool specifications with relativised paths to re-run inside an RO. 
* **snapshot**: This directory contains copies of the original workflow and tool specifications as-is (thus might contain absolute paths or be host-specific). 
* **metadata**:  The metadata directory contains mainly provenance about the workflow run, its data products and manifest for this Research Object. The **provenance** subdirectory should contain at least two files, _job-environment.jsonld_ and _workflow-execution.jsonld_. _job-environment.jsonld_ should capture arguments to cwltool actual command line and might contain absolute paths to the files (also copied in the snapshot). _workflow-execution.jsonld_ should contain the information about the workflow execution associated with this RO. The _manifest.json_ file must list all the resources aggregated by this RO which may contain external resources like docker images. 

### Level 1 provenance

Potential attributes/elements of the _workflow-execution.jsonld_ provenance document:

We expect that each workflow run at least contains two files that is, the cwl workflow description file and json input object. 
* **wfprov:WorkflowRun** requires a runID for every workflow execution. This could be achieved by generating a UUID. 
* **wfprov:describedByWorkflow** can point to the relativised path for workflow specification aggregated in the RO. 
* **wfprov:ProcessRun** requires an ID which can be associated to the nested sub-workflow if the process/step consists of a sub-workflow. Every ProcessRun/ProcessExecution will use a set of inputs of possibly various data types. In case of input files or default arguments requiring file object, these should be included into the RO for that run. For all the other input arguments such as string, float, int etc. the ID can be mapped from input object json file to the prov document. 
* **wfprov:waspartofWorkflowRun** is easy to capture if we decide to have a UUID for the workflow run.
* **wfprov:describedbyProcess** can either be a cwl underlying tool description or it can be simply a step without any underlying tool description but for the cases when the step/process does not require any underlying tool description, this value should be declared `null` or equivalent. 
* **wfprov:Artifact** Each artifact in the workflow should be given an ID so that it can be linked to more than one processes if required. 
* **wfprov:describedbyParameter** can have a link to the workflow input object and the workflow description for the exact value and type respectively. 

Draft [JSON-LD](https://json-ld.org/playground/):

```json
{ "@context": {
   
    "prov": "http://www.w3.org/ns/prov#",
  "wfdesc": "http://purl.org/wf4ever/wfdesc#",
  "wfprov": "http://purl.org/wf4ever/wfprov#",
  "@vocab": "http://purl.org/wf4ever/wfprov#",
  "steps": { "@reverse": "wfprov:wasPartOfWorkflowRun", "@type": "@id" },
  "workflow": {"@id": "wfprov:describedByWorkflow", "@type": "@id" },
  "step": {"@id": "wfprov:describedByWorkflow", "@type": "@id" },
  "inputs": {"@id": "wfprov:describedByProcess","@type": "@id" },
  "outputs": { "@reverse": "wfprov:wasOutputFrom"}
},
 
 "@id": "urn:uuid:2e1287e0-6dfb-11e7-8acf-0242ac110002",
 "@type": "WorkflowRun",
 "workflow": "workflow/packed.cwl#main",
 "inputs": [
   {"@id": "urn:hash:sha256:5891b5b522d5df086d0ff0b110fbd9d21bb4fc7163af34d08286a2e846f6be03",
    "describedByParameter": "workflow/packed.cwl#main/in1"
    },
   
   {"@id": "workflow/input.json#in2",
    "describedByParameter": "workflow/packed.cwl#main/in2"
    },

   {"@id": "workflow/input.json#in3",
    "describedByParameter": "workflow/packed.cwl#main/in3"
     } 
   
 ],
 "outputs": [
    {"@id": "urn:hash:sha256:00688350913f2f292943a274b57019d58889eda272370af261c84e78e204743c",
      "describedByParameter": "workflow/packed.cwl#main/in1"
    }
 ],
 "steps": [
   {
     "@id": "urn:uuid:4305467e-6dfb-11e7-885d-0242ac110002",
     "@type": "ProcessRun",
     "step": "workflow/packed.cwl#main/step1"
   },
   {
     "@id": "urn:uuid:c42dc36e-6dfd-11e7-bc24-0242ac110002",
     "@type": "ProcessRun",
     "step": "workflow/packed.cwl#main/step2"
   }   
 ]
}
```

#### PROV-N

Attempt to model the above as [PROV-N](https://www.w3.org/TR/prov-n/) with a couple of `wfprov` terms: https://gist.github.com/stain/610e6802b10dfbadf5d32c9d8d258a25




### Issues:
* **unable to run packed.cwl** when tried executing as `../../cwltool.py --debug --provenance fred packed.cwl master-job.json` where `packed.cwl` is the normalized workflow specification file and `master-job.jsob` is the newly created relativised job file, it generated an error as 
```
file:/cwltool/fred/workflow/packed.cwl#revtool.cwl
```
This is probably because of the fact that `provenance` component is trying to pack already packed cwl workflow specification. 

**Resolved:** When a packed cwl file is executed, the command is as follows: 
```
../../cwltool.py --debug --provenance fred packed.cwl#main master-job.json
```
### Existing RO: 
The existing RO contains the relativised inputs, outputs, packed CWL workflow file and master job file containing relative path to the files in the RO. There is a **limitation** yet to be resolved in case of outputs. Currently we are only collecting and storing the file type outputs whereas there might be a workflow producing a different format of output. That will also be captured as we go ahead possibly by writing that particular object in a file. 

**SHA1 OR SHA256 for PROV document:**
Currently we are using SHA1 hash to relativise the paths of the input and output files with respect to an RO but there has been an interesting discussion [here](https://github.com/common-workflow-language/cwlviewer/issues/173) about hash collisions so possibly we can consider sha256 or stronger in future.The existing cwltool implementation provides sha1 hash checksums for the file objects which will be required to be converted to **sha256** in order to be consistent for all the files in the RO including data files and job files. 

**Getting started with PROV documents:** We can start with [prov Python package](http://prov.readthedocs.io/en/latest/)as format to write this document. The sample PROV document given above is using sha256 identifiers so as mentioned earlier we can relate that to data in the RO (relativised using sha1 hash). 

Here is a [sample PROV document](https://gist.github.com/stain/610e6802b10dfbadf5d32c9d8d258a25) which is using different specifications such as PROV-N, wfdesc and wfprov.  




