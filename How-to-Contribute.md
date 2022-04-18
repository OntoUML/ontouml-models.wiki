# Tool requirements

* **Visual Paradigm**: A multi-platform modeling tool, in which models should be designed. You can get the community edition of Visual Paradigm [here](https://www.visual-paradigm.com/download/community.jsp).

* **OntoUML Plugin**: An extension of Visual Paradigm that adds support for OntoUML modeling. You can download the latest version of the plugin [here](https://github.com/OntoUML/ontouml-vp-plugin).

* **Git**: A distributed version control system.

* **GitHub**: A provider of Internet hosting for software development and version control using Git. You will need a GitHub account to submit your models, which you can create [here](https://github.com/signup).

* **Git Client (OPTIONAL)**: To help you use Git, you can use a desktop client. Good free alternatives are [GitHub Desktop](https://desktop.github.com/) and [GitKraken](https://www.gitkraken.com/download).

# How to submit an ontology

1. Fork the [`ontouml-models`](https://github.com/unibz-core/ontouml-models) repository. Detailed instructions are available [here](https://docs.github.com/get-started/quickstart/fork-a-repo).

2. Clone your forked repository into your computer. You can do this via a terminal (instructions [here](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository)) or a Git client.

3. Create your ontology directory according to [these](#how-to-structure-a-model-directory) instructions

4. Commit your local changes.

5. Push your local changes to GitHub. Instructions are available [here](https://docs.github.com/en/desktop/contributing-and-collaborating-using-github-desktop/making-changes-in-a-branch/pushing-changes-to-github)

6. Open a pull request from your fork to the `ontouml-models` repository. Instructions are available [here](https://docs.github.com/en/github/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request)

    **Please create one pull request per ontology.**

7. A moderator will review your submission and, if it complies with the guidelines listed below, will accept it and merge it into the [`ontouml-models`](https://github.com/unibz-core/ontouml-models) repository. Moderators may ask you to adjust the contents of your submission.

# How to structure an ontology directory

Each directory regards a single ontology.

The name of this directory must always be in lowercase letters and should be either (in order of preference):

- ontology's author name + year + ontology's short name (e.g., `albuquerque2015ontobio`), or
- ontology's short name + year (e.g., `soccer-ontology2016`), or 
- ontology's short name, when the development year is unknown (e.g., `soccer-ontology`).

It MUST contain the following files and folders:

- `metadata.yaml`: a file containing the metadata on the ontology (see more details below)
- `ontology.vpp`: a file containing the Visual Paradigm project of the ontology
- `ontology.json`: a file containing the JSON serialization of the ontology exported via the OntoUML Plugin for Visual Paradigm
- `references.bib`: a file containing the BibTeX citation data for each publication about the ontology. This file is not required for ontologies that were not published.
- `original diagrams/`: a folder containing figures of the diagrams created by the authors of the ontology (only diagrams that were used). Keep the original diagram names whenever available.
- `new diagrams/`: a folder containing figures of all diagrams redrawn on Visual Paradigm (keeping matching names with original ones). Do not use this folder if you have the original ontology in Visual Paradigm already, as it is intended only for ontologies that are being manually replicated.

Here is what your ontology directory should look like:

```txt
author2015title/
├── original diagrams/
│   ├── diagramName1.png
│   ├── diagramName2.png
│   ├── diagramName3.png
├── new diagrams/
│   ├── diagramName1.png
│   ├── diagramName2.png
│   ├── diagramName3.png
├── metadata.yaml
├── ontology.vpp
├── ontology.json
├── references.bib
```

## The ontology metadata file

A `metadata.yaml` file must have the following fields:

* **`title`**: The title of the ontology as given by its authors or by the documenting person.
  * Mandatory field.
  * Value must be a string. 
  * Examples: `UFO-S`, `Common Ontology of Value and Risk`, `Music Ontology Refactored`
    ```yaml
    title: Common Ontology of Value and Risk.
    ```

* **`created-at`**: The year of the first publication of the ontology. 
  * Optional field.
  * Value must be a positive integer.
    ```yaml
    created-at: 2014
    ```

* **`last-update`**: The year of the most recent publication of the ontology, if different from `created-at`.
  * Optional field.
  * Value must be a positive integer.
    ```yaml
    last-update: 2018
    ```

* **`domain`**: The list of domains covered in the ontology.
  * Mandatory field.
  * Each list entry must be a string. Examples: `services`, `value`, `risk`, `music`.
    ```yaml
    domain:
     - robotics
     - technology
    ```

* **`library-classification`**: Library classification of the main ontology domain using the [Library of Congress Classification System (LCC)](https://www.loc.gov/catdir/cpso/lcco/).
  * Mandatory field.
  * Allowed values are: `Class A - General Works`, `Class B - Philosophy, Psychology, Religion`, `Class C - Auxiliary Sciences of History`, `Class D - World History and History of Europe, Asia, Africa, Australia, New Zealand, etc.`, `Class E - History of America`, `Class F - History of the Americas`, `Class G - Geography, Anthropology, and Recreation`, `Class H - Social Sciences`, `Class J - Political Science`, `Class K - Law`, `Class L - Education`, `Class M - Music`, `Class N - Fine Arts`, `Class P - Language and Literature`, `Class Q - Science`, `Class R - Medicine`, `Class S - Agriculture`, `Class T - Technology`, `Class U - Military Science`, `Class V - Naval Science`, `Class Z - Bibliography, Library Science, and General Information Resources`.
    ```yaml
    editorial-notes: Class T - Technology
    ```

* **`editorial-notes`**: Any notes on the ontology documentation process.
  * Optional field.
  * Value must be a string. 
    ```yaml
    editorial-notes: Ontology was originally designed in Portuguese.
    ```


* **`types`**: The list of types that apply to the ontology, either claimed by the authors or assessed by the documenting person. 
  * Mandatory field.
  * Allowed values are: `core`, `domain`, and `application`.
    ```yaml
    types:
    - domain
    ```

* **`language`**: The language in which the labels of the ontology are written.
  * Mandatory field.
  * This field should use IANA's standard for language tags, which are listed [here](https://www.iana.org/assignments/language-subtag-registry/language-subtag-registry). Examples: `en` for English, `pt-br` for Brazilian Portuguese.
    ```yaml
    language: pt-br
    ```

* **`purpose`**: The list of goals that motivated the development of the ontology.
  * Mandatory field.
  * Allowed values are: `conceptual clarification`, `data publication`, `decision support system`, `example`, `information retrieval`, `interoperability`, `language engineering`, `learning`, `ontological analysis`, `software engineering`.
    ```yaml
    purpose:
     - conceptual clarification
     - ontological analysis
    ```

* **`context`**: The list of contexts in which the ontology was developed.
  * Mandatory field.
  * Allowed values are: `research`, `industry`, `classroom`
    ```yaml
    context: 
     - research.
    ```

* **`main-source`**: The BibTeX key of the main source publication for the ontology, which should be available in `references.bib`; use only a single source per folder giving preference for documenting the latest version of the model. In the case where the Ontology was not published and, consequently, when the ontology does not have references, this field must be left blank.
  * Optional field.
    ```yaml
    main-source: nardi2015commitment
    ```

* **`style`**: The list of representation styles adopted in the ontology. 
  * Mandatory field.
  * Allowed values are: `ontouml` if the ontology was designed only using OntoUML stereotypes; or `ufo` if the ontology was developed by extending UFO concepts.
    ```yaml
    styles:
     - ontouml
    ```

* **`urls`**: An object listing URLs of related resources to the documented ontology.
  * Optional field.
    ```yaml
    urls: 
     github: "https://github.com/unibz-core/UFO-S"
     publication: "http://example.com/UFO-S"
    ```

In YAML syntax, all members of a list are lines beginning at the same indentation level starting with a `"- "` (a dash and a space). All fields that require insertion of values as lists must follow this syntax.

Note that optional fields should be kept in the file without any value, as `editorial-note` shown below. Please refrain from using `null` and `""` (empty string).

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
library-classification: Class H - Social Sciences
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

### Purpose field

Please take into consideration the following descriptions for choosing the correct allowed value for the ontology's purpose field value:

- **conceptual clarification**: the modeler had the objective to represent, define or document a domain, to create a domain ontology or reference model.
- **data publication**: the modeler had the objective to organize or categorize data to be further publicly published using semantic web technologies (e.g., for linked data) or not (e.g., databases, JSON, or XML files).
- **decision support system**: the modeler aimed at organizing or categorizing data for (manual or automated) inferencing or reasoning purposes. It is a specific type of software engineering purpose.
- **example**: the modeler created an artificial scoped model for educational, demonstration or exemplification purposes.
- **information retrieval**: the modeler created the model for using its concepts to annotate or classify data from other sources or databases, intending to be able to better query and retrieve information. It is a specific type of software engineering purpose.
- **interoperability**: the modeler intended to create an ontology to support interoperability between systems, specifications, languages, standards, or other models.
- **language engineering**: model build with the intention to be used in the design of a domain-specific or modelling language.
- **learning**: the model was created with knowledge improvement purposes, for learning, teaching, or training the modeling language or technologies.
- **ontological analysis**: the modeler had the intention to represent existent languages, systems, standards, vocabularies, laws, definitions, or thesauri with the intention to expose or correct possible ontological deficiencies.
- **software engineering**: model build to describe, design, or implement a piece of software, like an API, a database, etc.

## The references file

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

When listing the references of an ontology, please go through its citations on Google Scholar to see if there are updates or extensions by the same authors. 

Always document the latest version of the ontology.

# How to recreate an ontology on Visual Paradigm

We want this dataset to be as truthful as possible to the original ontologies. So, please remember to:

* Not reinterpret the model you are recreating.

* Use the same stereotypes the authors used, except for:
  
  * Capitalization differences (e.g., «Subkind» or «SubKind» should be added as «subkind»)
  * Renamed stereotypes (see list [here](https://github.com/unibz-core/ontouml-models/wiki/Frequently-Asked-Questions#how-do-i-document-stereotypes-that-are-not-part-of-the-current-ontouml-profile))

* Classes or associations without stereotypes must be represented just like they are.

* Keep syntactical and grammatical errors.

* Create only the diagrams created by the authors. If the ontology is presented in a paper, create one diagram per figure containing a fragment of the ontology.

* Stick with the original diagram layout as much as possible, including crossing lines and "ugly" layout decisions.

* Keep the original language used in the model.

* Add any notes, constraints, and rules present in the original model as notes in the new model.

* Only assume that a generalization set exists in the original model if it is represented as a label or via constraints (`{disjoint, complete}`)

<img src="https://user-images.githubusercontent.com/2519935/141315565-1ee2e7db-25ed-458e-a739-0543f3531063.png" 
  alt="Examples and counterexamples of the representation of generalization sets in OntoUML diagrams."
  width="700"/>

* If only the label of a generalization set is shown in a diagram, assume that it is `isDisjoint = false` and `isCovering = false`.

Frequent questions on recreating ontologies in Visual Paradigm are available [here](https://github.com/unibz-core/ontouml-models/wiki/Frequently-Asked-Questions).

* If the multiplicity on an association end is not visible, it MUST be set to `unspecified` in the recreated diagram.

# Diagram images

* Use Visual Paradigm's embedded feature to export diagrams. It can be found on the `Project` > `Export` > `Diagrams as Image`. Please select the following options:
  * Export type: `PNG with Background`
  * DPI: `300`
  * Graphics Antialiasing: `checked`
  * Text Antialiasing: `checked`