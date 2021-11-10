## Requirements

* **Visual Paradigm**: A multi-platform modeling tool, in which models should be designed. You can get the community edition of Visual Paradigm [here](https://www.visual-paradigm.com/download/community.jsp).

* **OntoUML Plugin**: An extension of Visual Paradigm that adds support for OntoUML modeling. You can download the latest version of the plugin [here](https://github.com/OntoUML/ontouml-vp-plugin).

* **Git**: A distributed version control system.

* **GitHub**: A provider of Internet hosting for software development and version control using Git. You will need a GitHub account to submit your models, which you can create [here](https://github.com/signup).

* **Git Client (OPTIONAL)**: To help you use Git, you can use a desktop client. Good free alternatives are [GitHub Desktop](https://desktop.github.com/) and [GitKraken](https://www.gitkraken.com/download).

## How to submit an ontology

1. Fork the [`ontouml-models`](https://github.com/unibz-core/ontouml-models) repository. Detailed instructions are available [here](https://docs.github.com/get-started/quickstart/fork-a-repo).

2. Clone your forked repository into your computer. You can do this via a terminal (instructions [here](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository)) or a Git client.

3. Create your ontology directory according to [these](#how-to-structure-a-model-directory) instructions

4. Commit your local changes.

5. Push your local changes to Github.
As you commit changes to your project locally, you can push those changes to GitHub so that others may access them from the remote repository. Detailed instructions are available [here](https://docs.github.com/en/desktop/contributing-and-collaborating-using-github-desktop/making-changes-in-a-branch/pushing-changes-to-github)

6. Open a pull request. 
Create a pull request to propose and collaborate on changes to a repository. These changes are proposed in a branch, which ensures that the default branch only contains finished and approved work. Detailed instructions are available [here](https://docs.github.com/en/github/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request)

    **Please create one pull request per ontology.**

7. A moderator will review your submission and, if it complies to the guidelines listed below, will accept it and merge it into the [`ontouml-models`](https://github.com/unibz-core/ontouml-models) repository. Moderators may ask you to adjust the contents of your submission.

## How to structure an ontology directory

Each directory should contain data about a single ontology.

The name of this directory should be either:

- the 'name of the ontology + year' (e.g. `soccer-ontology2016`), or 
- the Google Scholar citation key of the main source publication (e.g. `nardi2015commitment`). 

It MUST contain the following files and folders:

- `metadata.yaml`: a file containing the metadata on the ontology (see more details below)
- `ontology.vpp`: a file containing the Visual Paradigm project of the ontology
- `ontology.json`: a file containing the JSON serialization of the ontology exported via the OntoUML Plugin for Visual Paradigm
- `references.bib`: a file containing the Bibtex citation data for each publication about the ontology
- `original diagrams/`: a folder containing figures of the diagrams created by the authors of the ontology 
- `new diagrams/`: a folder containing figures of all diagrams redrawn on Visual Paradigm. 

Here is what you ontology directory should look like:

```txt
author2015title/
├── original diagrams/
│   ├── diagram1.png
│   ├── diagram2.png
│   ├── diagram3.png
├── new diagrams/
│   ├── diagram1.png
│   ├── diagram2.png
│   ├── diagram3.png
├── metadata.yaml
├── ontology.json
├── references.bib
```

A `metadata.yaml` file must have the following fields:

* `title`: The title of the ontology as given by its authors or by the documenting person.
  * Mandatory field
  * Examples: `UFO-S`, `Common Ontology of Value and Risk`, `Music Ontology Refactored` 

* `created-at`: The year of the first publication of the ontology. 
  * Optional field
  * Example: `2014`

* `last-update`: The year of the most recent publication of the ontology, if different from `creation-year`.
  * Optional field
  * Examples: `2018`

* `domain`: The list of domains covered in the ontology. 
  * Mandatory field
  * Examples: `services`, `value`, `risk`, `music`

* `editorial-notes`: Notes on the ontology documentation process.
  * Optional field
  * Example: `Ontology was originally designed in Portuguese.`

* `types`: The list of types that apply to the ontology, either claimed by the authors or assessed by the documenting person. 
  * Mandatory field
  * Examples: `core`, `domain`, `application`

* `language`: The language in which the labels of the ontology are written. This field should use IANA's standard for language tags, which are listed [here](https://www.iana.org/assignments/language-subtag-registry/language-subtag-registry).
  * Mandatory field
  * Examples: `en` for English, `pt-br` for Brazilian Portuguese

* `purpose`: The list of goals that motivated the development of the ontology
  * Optional field
  * Examples: `conceptual clarification`, `database design`, `api design`, `interoperability`

* `context`: The list of contexts in which the ontology was developed
  * Optional field
  * Examples: `research`, `industry`, `classroom`

* `main-source`: The BibTex id of the main source publication for the ontology, which should be available in `references.bib`
  * Optional field
  * Examples: `nardi2015commitment`

* `style`: The list of representation styles adopted in the ontology. 
  * Mandatory field
  * Examples: `ontouml` if the ontology was designed only using OntoUML stereotypes; `ufo` if the ontology was developed by extending UFO concepts.

* `urls`: An object listing URLs of related resources to the documented ontology.
  * Optional field
  * Examples: `github: "https://github.com/unibz-core/UFO-S"`

Note that optional fields should be kept in the file without any value, as the editorial-note shown below:

```yaml
title: My Ontology
created-at: 2013
editorial-note:  
```

Here is what the `metadata.yaml` file for the UFO-S ontology would look like:

```yaml
title: UFO-S
created-at: 2013
last-update: 2015
domain:
  - services
editorial-notes: The ontology was documented based on the version on the journal publication.
types:
  - core
language: en
purpose: 
  - conceptual clarification
context:
  - research
main-source: nardi2015commitment
style:
  - ontouml
urls:
  github: "https://github.com/unibz-core/UFO-S"
```

Here is what the `references.bib` file for the UFO-S ontology would look like:

```bibtex
@inproceedings{nardi2013towards,
  title={Towards a commitment-based reference ontology for services},
  author={Nardi, Julio Cesar and de Almeida Falbo, Ricardo and Almeida, Jo{\~a}o Paulo A and Guizzardi, Giancarlo and Pires, Lu{\'\i}s Ferreira and van Sinderen, Marten J and Guarino, Nicola},
  booktitle={2013 17th IEEE International Enterprise Distributed Object Computing Conference},
  pages={175--184},
  year={2013},
  organization={IEEE}
}

@article{nardi2015commitment,
  title={A commitment-based reference ontology for services},
  author={Nardi, Julio Cesar and de Almeida Falbo, Ricardo and Almeida, Jo{\~a}o Paulo A and Guizzardi, Giancarlo and Pires, Lu{\'\i}s Ferreira and van Sinderen, Marten J and Guarino, Nicola and Fonseca, Claudenir Morais},
  journal={Information systems},
  volume={54},
  pages={263--288},
  year={2015},
  publisher={Elsevier}
}
```

## Step-by-step

1. Create models repository:	
> Create a folder fot each assigned model and populate the folder according to the guidelines provided by the README.md file at the main github project url. Detailed instructions are available [here](https://github.com/unibz-core/ontouml-models)

2. Check the gold standard	
> Use gold standard model (which is already created according to shared principles) [here]() as reference standard

3. Check related papers
> Before documenting a paper, it is worth it to go through its citations on Google Scholar and check whether other papers should be included as parts of the same ontology

4 Design model
> Do not reinterpret the model you are recreating

> Use the same stereotypes the authors used, with the exception of capitalization differences (e.g. _Subkind_ or _SubKind_ should be added as _subkind_)

> Keep errors

> Create "Model" folder

> Create a diagram for each view (these usually map into modules described in the reference paper)

> Keep the original diagrams' layout as much as possible

> Populate the repository and create a pull request with your contribution

> ...

5. Resize files
> Resize graph images by using [TinyPng](https://tinypng.com/)