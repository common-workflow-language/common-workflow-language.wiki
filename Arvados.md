# Running CWL on Arvados
See [Running Common Workflow Language (CWL) workflows on Arvados](https://dev.arvados.org/projects/arvados/wiki/Running_Common_Workflow_Language_%28CWL%29_workflows_on_Arvados)

# [About Arvados](http://arvados.org)
<img align="right" src="http://i.imgur.com/niVZ8Qx.png">
The Arvados Project  is an open-source bioinformatics data analysis platform, funded by Boston-based startup [Curii](https://curii.com/). It's designed to be scalable, working on local and cloud-based systems.

> The Arvados core is a platform for production data science with very large data sets. It is made up of two major systems and a number of related services and components including APIs, SDKs, and visual tools.  You can watch a video introducing Arvados and the technical components. [Watch here >] (https://arvados.org/technology/)

> ### Keep
> Keep is the Arvados storage system for managing and storing large collections of files. Keep combines content addressing and a distributed storage architecture resulting in both high reliability and high throughput. Every file stored in Keep can be accurately verified every time it is retrieved. Keep supports the creation of collections as a flexible way to define data sets without having to re-organize or needlessly copy data. Keep works on a wide range of underlying filesystems and object stores. [Learn More >](https://dev.arvados.org/projects/arvados/wiki/Keep)

> ### Crunch
> Crunch is the orchestration system for running CWL workflows. It is designed to maintain data provenance and workflow reproducibility. Crunch automatically tracks data inputs and outputs through Keep and executes workflow processes in Docker containers. In a cloud environment, Crunch optimizes costs by scaling compute on demand.  [Learn More >] (https://dev.arvados.org/projects/arvados/wiki/Crunch)

The "core platform" has genomic specific projects such as [Lightning](https://dev.arvados.org/projects/lightning) (real-time queries and machine learning with population genomic datasets) and [Tapestry](https://dev.arvados.org/projects/tapestry) & [GET-Evidence](https://dev.arvados.org/projects/get-evidence) (web apps for managing open science research studies, in particular those collecting genomic data, for personal genomics projects worldwide).

If you would like to try Arvados out, there is [public Arvados playground] (https://playground.arvados.org/) which is a free-to-use installation of Arvados for evaluation and trial use.

### More Information:

* [Arvados Website] (https://arvados.org/)
* [Arvados blog](https://arvados.org/blog/)
* [Arvados Gitter] (https://gitter.im/arvados/community)
* [Arvados Forum] (https://forum.arvados.org/)
* [Arvados Documentation] (https://doc.arvados.org/)
* Twitter: [@arvados](https://twitter.com/arvados)
