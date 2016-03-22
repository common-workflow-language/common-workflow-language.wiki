Example, [adapted from bedtools-genomecov.cwl](https://github.com/common-workflow-language/workflows/blob/master/tools/bedtools-genomecov.cwl)

Overall citation
```
adms:includedAsset:
  doap:name: "bedtools"
  foaf:publications:
  - id: urn:pmid:20110278
    foaf:title: "Aaron R. Quinlan, Ira M. Hall (2010) BEDTools: a flexible suite of utilities for comparing genomic features. Bioinformatics, 26(6) 841-842, http://dx.doi.org/10.1093/bioinformatics/btq033"
    foaf:homepage: "http://bioinformatics.oxfordjournals.org/content/26/6/841"
```

What if the citation is only appropriate if a particular command line option is used? Easy, move the citation within the tool definition to that command line option.

```
TODO, add example here
```
Namespaces used
```
$namespaces:
  foaf: http://xmlns.com/foaf/0.1/
  doap: http://usefulinc.com/ns/doap#
  adms: http://www.w3.org/ns/adms#

$schemas:
- http://xmlns.com/foaf/spec/20140114.rdf
- http://usefulinc.com/ns/doap#
- http://www.w3.org/ns/adms#
```


Credits:

Initial work by [Andrey Kartashov](https://github.com/portah)

Linked data support in the CWL reference implementation by [Peter Amstutz](https://github.com/tetron)