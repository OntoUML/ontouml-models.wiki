### How do I interpret the direction of relations when documenting an ontology?

If the relation has a mandatory direction given by its stereotype and the related classes, this direction should be used. In case the direction is still unclear (e.g., no mandatory direction, custom, or missing stereotype), the model but be interpreted and a direction must be chosen. Relation labels and reading directions can be highly informative in this case.

Remember, however, to keep the original's reading direction of the relations at all times, as the reading direction and the relations are not necessarily the same.


### How do I interpret the ontological natures of non-sortals classes (i.e., «category», «phaseMixin», «roleMixin», «historicalRoleMixin», and «mixin») when documenting an ontology?

In 2018, changes were introduced to OntoUML allowing for non-sortal classes to have moments as instances. Therefore, if the model being documented was last updated prior to that, the instances of non-sortal classes should be assumed to be substantials (i.e., functional-complexes, collectives, or quantities), unless stated otherwise. You should also check the references of your source files, as they most likely incorporate these changes to OntoUML if they cite [this paper](https://link.springer.com/chapter/10.1007/978-3-030-00847-5_12) or some other recent one.


### How do I document stereotypes that are not part of the current OntoUML profile?

Some stereotypes have been spelled in different ways throughout different publications, especially for concepts that were yet to be developed. For consistency, document every stereotype like the one presented in the original source files with the exception of the ones listed in the table below.

If you believe some other stereotype mapping should be included in this table, feel free to open an [issue](https://github.com/unibz-core/ontouml-models/issues) reporting your suggestion.

| Original Stereotype | Translation into Current Profile |
|---------------------|----------------------------------|
| «powertype» | «type» |
| «highordertype» | «type» |
| «hou» | «type» |
| «universal» | «type» |
| «2ndOT» | «type» |

### How should I layout a diagram?

Keep the diagrams as similar to the original ones as possible. The way that people build diagrams also carries a lot of information that can be processed as well. Also, avoid applying automatic layouts as much as possible.


### How to interpret the {frozen} constraint on attributes and relation ends?

Some tools rename the `{readOnly}` constraint to `{frozen}`, in which case `{readOnly}` must be used. Other tools also instruction the `{addOnly}` constraint, but this one does not have a translation into OntoUML at the moment. Document `{addOnly}` in the same way as in the original model.

### How to interpret the {essential} and {inseparable} constraints on compositions and aggregations?

For `{essential}`, set the part association end as `{readOnly}`.

For `{inseparable}`, set the whole association end as `{readOnly}`.

### Interpreting Generalization Sets

Do not infer that generalizations from the same class are part of a generalization set just from their diagrammatical representation. In a diagram, a generalization set can be identified when the generalizations that are part of it are clearly indicated with a name or with the generalization set's properties (e.g., isDisjoint, isCovering).

According to the [UML Specification](https://www.omg.org/spec/UML/2.5.1/About-UML/), when generalization relationship lines are named, that name designates a GeneralizationSet to which the Generalization belongs. If there are no labels on the Generalization arrows it cannot be determined from the diagram whether there are any GeneralizationSets in the model.