# Importing Models from Other Editors and Formats to Visual Paradigm

> [!WARNING]
> **Historical, version-specific guidance (Wiki snapshot dated 8 November 2023).** The procedures below describe Visual Paradigm 16.3 and may not match current product features, editions, or licensing. Use the [current contribution guide](https://github.com/OntoUML/ontouml-models/blob/master/documentation/contributing.md) for repository submissions. A versioned copy with provenance is available in the [tracked historical reference](https://github.com/OntoUML/ontouml-models/blob/master/documentation/historical/importing-models-to-visual-paradigm.md).

In this page you are going to receive information about migrating models from other modeling editors to Visual Paradigm. This page provides the following information:

  - [Visual Paradigm built-in importing options](#visual-paradigm-built-in-importing-options)
  - [Importing from other editors to Visual Paradigm](#importing-from-other-editors-to-visual-paradigm)
    - [From Astah to Visual Paradigm](#from-astah-to-visual-paradigm)
  - [Documentation about importing to Visual Paradigm](#documentation-about-importing-to-visual-paradigm)

## Visual Paradigm built-in importing options

Visual Paradigm Version 16.3 already provide built-in importations from the following tools and formats:

* Bizagi
* Default Diagram Element Format
* Enterprise Architect
* Erwin Project (XML)
* Excel
* MXMI
* NetBeans UML Project
* PowerDesigner DataArchitect
* Rational DNX
* Rational Model
* Rational Rhapsody Project
* Rational System Architect
* Rose Project
* Text Based Sequence Diagram
* Visio
* Visual Paradigm Project
* Visual UML
* XML

However, just the following options are available for the Visual Paradigm Community version: 

* Default Diagram Element Format
* Erwin Project (XML)
* XML

The other importing can be done through the Visual Paradigm Modeler version, which can be freely evaluated. To import using one of the restricted options, please start the evaluation period first.

The importing options can be found in the **project** tab, **import** button.

## Importing from other editors to Visual Paradigm

### From Astah to Visual Paradigm

1. Start your [Astah](https://astah.net/) installation
2. Open your project
3. Go to: Tools > XML Input & Output > Save as XML project

<img src="https://github.com/Matt-81/.github-images/blob/main/astah2vpp0.png" 
  alt="Astah project to Visual Paradigm Project, Step 1."
  width="700"/>

**This will generate an XML Metadata Interchange (XMI) file**

4. Start your [Visual Paradigm](https://www.visual-paradigm.com/) installation
5. Go to: Project > Import > XMI

<img src="https://github.com/Matt-81/.github-images/blob/main/astah2vpp1.png" 
  alt="Astah project to Visual Paradigm Project, Step 2."
  width="400"/>

* **Notice that you will need at least the "modeler edition" of Visual Paradigm for this**
* **To generate your file you can use the "modeler edition" with the evaluation license**

6. Go to: Project > Save > Save as

<img src="https://github.com/Matt-81/.github-images/blob/main/astah2vpp2.png" 
  alt="Astah project to Visual Paradigm Project, Step 3."
  width="200"/>

* **Now you have your `.vpp` file that you can open with your Visual Paradigm Community Edition**

## Documentation about importing to Visual Paradigm

The [Visual Paradigm documentation regarding data importing](https://circle.visual-paradigm.com/docs/export-and-import/importing/) covers the following formats and tools:

* BPMN 2.0
* Bizagi
* ERwin Data Modeler
* Microsoft Excel
* NetBeans 6.x UML diagrams
* Rational Rhapsody
* Rational Rose
* Rational Software Architect DNX
* Rational Software Architect EMX
* Rational System Architect
* Visio drawing
* Visual Paradigm project
* XMI
* XML

For the complete description, please refer to the [Visual Paradigm documentation](https://circle.visual-paradigm.com/docs/export-and-import/importing/).
