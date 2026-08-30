# Frequent Asked Questions (FAQ)

> [!WARNING]
> **Historical guidance (Wiki snapshot dated 8 November 2023).** This page preserves earlier model-reconstruction advice and has not been revalidated as current curation policy. Use the [current contribution guide](https://github.com/OntoUML/ontouml-models/blob/master/documentation/contributing.md) for submissions and support. A versioned copy with provenance is available in the [tracked historical reference](https://github.com/OntoUML/ontouml-models/blob/master/documentation/historical/model-reconstruction.md).

This page intends to provide useful information for anyone who wants to contribute to the OntoUML/UFO Catalog by recreating and sending an ontology, especially the ones from the [List of UFO and OntoUML Ontology Models](https://docs.google.com/spreadsheets/d/1JXEA3k58yAkV_jbmEc7HP9QK7RgZC5Jk1y8MR7ylFyQ/edit?usp=sharing).

If you already have the ontology to be migrated in an editable format different from `vpp`, please check the [Importing models from other editors and formats to Visual Paradigm](https://github.com/OntoUML/ontouml-models/wiki/Importing-Models-from-Other-Editors-and-Formats-to-Visual-Paradigm) page.

This document complements the [current contribution and support guide](https://github.com/OntoUML/ontouml-models/blob/master/documentation/contributing.md). If you have not read that guide, please do so before continuing.

Here you are going to find answers for the following questions:

  - [How do I interpret the direction of relations when documenting an ontology?](#how-do-i-interpret-the-direction-of-relations-when-documenting-an-ontology)
  - [How do I interpret the ontological natures of non-sortals classes (i.e., «category», «phaseMixin», «roleMixin», «historicalRoleMixin», and «mixin») when documenting an ontology?](#how-do-i-interpret-the-ontological-natures-of-non-sortals-classes-ie-category-phasemixin-rolemixin-historicalrolemixin-and-mixin-when-documenting-an-ontology)
  - [How do I document stereotypes that are not part of the current OntoUML profile?](#how-do-i-document-stereotypes-that-are-not-part-of-the-current-ontouml-profile)
  - [How should I layout a diagram?](#how-should-i-layout-a-diagram)
  - [How to interpret the {frozen} constraint on attributes and relation ends?](#how-to-interpret-the-frozen-constraint-on-attributes-and-relation-ends)
  - [How to interpret the {essential} and {inseparable} constraints on compositions and aggregations?](#how-to-interpret-the-essential-and-inseparable-constraints-on-compositions-and-aggregations)
  - [How to interpret Generalization Sets?](#how-to-interpret-generalization-sets)
  - [When documenting an ontology, how to represent imported classes? (e.g., classes with names like "UFO::Endurant")](#when-documenting-an-ontology-how-to-represent-imported-classes-eg-classes-with-names-like-ufoendurant)

## How do I interpret the direction of relations when documenting an ontology?

If the relation has a mandatory direction given by its stereotype and the related classes, this direction should be used. In case the direction is still unclear (e.g., no mandatory direction, custom, or missing stereotype), the model but be interpreted and a direction must be chosen. Relation labels and reading directions can be highly informative in this case.

Remember, however, to always keep the original’s reading direction of the relations, as the reading direction and the relations are not necessarily the same.


## How do I interpret the ontological natures of non-sortals classes (i.e., «category», «phaseMixin», «roleMixin», «historicalRoleMixin», and «mixin») when documenting an ontology?

In 2018, changes were introduced to OntoUML allowing for non-sortal classes to have moments as instances. Therefore, if the model being documented was last updated before that, the instances of non-sortal classes should be assumed to be substantials (i.e., functional-complexes, collectives, or quantities), unless stated otherwise. You should also check the references of your source files, as they probably have incorporated these changes to OntoUML if they cite [this paper](https://link.springer.com/chapter/10.1007/978-3-030-00847-5_12) or any other more recent.


## How do I document stereotypes that are not part of the current OntoUML profile?

Some stereotypes have been spelled in different ways throughout diverse publications, especially for concepts that were yet to be developed. For consistency, document every stereotype like the one presented in the original source files except for the ones listed in the table below.

If you believe that some other stereotype mapping should be included in this table, feel free to open an [issue](https://github.com/OntoUML/ontouml-models/issues) reporting your suggestion.

| Original Stereotype | Translation into Current Profile |
|---------------------|----------------------------------|
| «powertype» | «type» |
| «highordertype» | «type» |
| «hou» | «type» |
| «universal» | «type» |
| «2ndOT» | «type» |
| «relatorKind» | «relator» |
| «modeKind» | «mode» |
| «quantityKind» | «quantity» |
| «collectiveKind» | «collective» |
| «qualityKind» | «quality» |

## How should I layout a diagram?

Keep the diagrams as similar to the original ones as possible. The way that people build diagrams also carries a lot of information that can be processed as well. Also, avoid applying automatic layouts as much as possible.


## How to interpret the {frozen} constraint on attributes and relation ends?

Some tools rename the `{readOnly}` constraint to `{frozen}`, in which case `{readOnly}` must be used. Other tools also instruction the `{addOnly}` constraint, but this one does not have a translation into OntoUML at this moment. Document `{addOnly}` in the same way as in the original model.

## How to interpret the {essential} and {inseparable} constraints on compositions and aggregations?

For `{essential}`, set the part association end as `{readOnly}`.

For `{inseparable}`, set the whole association end as `{readOnly}`.

## How to interpret Generalization Sets?

Do not infer that generalizations from the same class are part of a generalization set just from their diagrammatical representation. In a diagram, a generalization set can be identified when the generalizations that are part of it are clearly indicated with a name or with the generalization set's properties (e.g., isDisjoint, isCovering).

According to the [UML Specification](https://www.omg.org/spec/UML/2.5.1/About-UML/), when generalization relationship lines are named, that name designates a Generalization Set to which the Generalization belongs. If there are no labels on the Generalization arrows, it cannot be determined from the diagram whether there are any Generalization Sets in the model.

## When documenting an ontology, how to represent imported classes? (e.g., classes with names like "UFO::Endurant")

In UML, classes from packages different than the one being viewed are represented with their package's name before the class's name followed by a double colon ("::"). I.e., the nomenclature of "UFO::Endurant" indicates that it is the class "Endurant", defined in the package "UFO" and imported into the current package being exhibited.

For documenting an ontology with imported classes, you must **not** write the package name and double colon in the class's name field. You must represent it by creating the class into a different package. This can be done following this procedure:
1. In the Visual Paradigm "Model Explorer", right click the higher level item (which has the name of the model) and select "Model Element > Package". 
2. A new package will be created and a pop-up named "Package Specification" will be opened to give the name to the package. As an example, for the class "UFO::Endurant", please set the name "UFO" and press OK.
3. At the same visualization ("Model Explorer"), right click the created package (e.g., "UFO") and create a new class on it (e.g., "Endurant"). To do so, select "Model Element > Class" and enter the class's name into the new pop-up ("Class Specification").
4. Finally, still using the "Model Explorer", drag and drop the created class from its package to the desired diagram in which it will be represented. 
This will import the class into the diagram.
5. For visually represent imported classes, right click an empty spot in the diagram being viewed and select "Presentation Options > Class Display Options > When Different From View".
