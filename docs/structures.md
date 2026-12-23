---
hide:
  - navigation
  - toc
---

# Structure queries

!!! note
    To enhance readability of the large tables on this page, navigation
    panels are hidden. To return to the introduction, click [REST API](./index.md).

## Overview

Structure queries allow **retrieving structural metadata**.

Below is a list of popular types of structural metadata, that you will typically find in SDMX web services.

- `Concept schemes`: In order to make sense of some statistical data, we need to know the *concepts* associated with them. For example, on its own, the figure 1.2953 is pretty meaningless, but if we know that this is an exchange rate for the US dollar against the euro on 23 November 2006, it starts making more sense. The various concepts are typically grouped into collections known as *concept schemes*.
- `Codelists`: Some of the concepts can be *free text* (such as a comment about a particular observation value) but others take their values from a *controlled vocabulary list* (such as, for example, a list of countries). These are known as *codelists* in SDMX.
- `Data structure definitions`: All the concepts that describe a particular domain (such as exchange rates or inflation) are grouped into a *data structure definition (DSD)*. In a DSD, concepts are divided into *dimensions* and *attributes*. Dimensions, when combined, allow to uniquely *identify* statistical data. Attributes on the other hand do not help identifying statistical data, but add useful information (like the unit of measure or the number of decimals). In order to perform granular data queries, one must know the concepts that are used as dimensions, as well as their allowed values (as defined in the codelists).
- `Dataflows`: Dataflows represent the data that cover a particular domain (such as, for example, balance of payments). A *dataflow* provides a reference to the data structure definition that applies for a particular domain, thereby indicating how the data for that domain will look like.

Structure queries in SDMX allow you to retrieve structural metadata at various levels of granularity, from all structural metadata available in the source to a single code from a particular version of a particular codelist maintained by a particular agency.

## Syntax

        protocol://ws-entry-point/structure/{artefactType}/{agencyID}/{resourceID}/{version}?{detail}&{references}&{asOf}

For item schemes, an additional path parameter (itemID) is permissible.

        protocol://ws-entry-point/structure/{artefactType}/{agencyID}/{resourceID}/{version}/{itemID}?{detail}&{references}&{asOf}

Parameter | Type | Description | Default | Multiple values?
--- | --- | --- | --- | ---
artefactType | One of the following types: datastructure, metadatastructure, categoryscheme, conceptscheme, codelist, hierarchy, hierarchyassociation, valuelist,  agencyscheme, dataproviderscheme, metadataproviderscheme, dataconsumerscheme, organisationunitscheme, dataflow, metadataflow, reportingtaxonomy, provisionagreement, metadataprovisionagreement, structuremap, representationmap, conceptschememap, categoryschememap, organisationschememap, reportingtaxonomymap, process, categorisation, dataconstraint, metadataconstraint, transformationscheme, rulesetscheme, userdefinedoperatorscheme, customtypescheme, namepersonalisationscheme, vtlmappingscheme, vtlexecution, customstructuredefinition, or a namespaced custom structure class token of the form `{csd-agency}:{classtype}` (e.g. `imf:pivottable`, see [Custom structure definitions and their instances](#custom-structure-definitions-and-their-instances)) | The type of structural metadata to be returned. | * | No
agencyID | A string compliant with the SDMX *common:NestedNCNameIDType* | The agency maintaining the artefact to be returned. It is possible to set more than one agency, using `,` as separator (e.g. BIS,ECB). | * | Yes
resourceID | A string compliant with the SDMX *common:IDType* | The id of the artefact to be returned. It is possible to set more than one id, using `,` as separator (e.g. CL_FREQ,CL_CONF_STATUS). | * | Yes
version | A string compliant with the [SDMX *semantic versioning* rules](querying_versions.md) | The version of the artefact to be returned. It is possible to set more than one version, using `,` as separator (e.g. 1.0.0,2.1+.7). | ~ | Yes
itemID | A string compliant with the SDMX *common:NCNameIDType* for conceptscheme and agencyscheme, any type for valuelist or with the SDMX *common:NestedIDType* in all other cases | The id of the item to be returned. It is possible to set more than one id, using `,` as separator (e.g. A,Q,M). **This parameter is valid for item schemes only** | * | Yes
detail | *String* | This attribute specifies the desired amount of information to be returned. For example, it is possible to instruct the web service to return only basic information about the maintainable artefact (i.e.: id, agency id, version and name). Most notably, items of item schemes will not be returned (for example, it will not return the codes in a code list query). Possible values are: <br> - `full`: all available information for all returned artefacts should be returned. Returned extended codelists are to be resolved, i.e. include all inherited codes, and must not include the CodelistExtension property. As the inherited codelists must be resolved, they should not be returned a second time as separated codelists.<br> - `allstubs`: Only the following information may be returned: identification information (id, agency, version), the artefact names, isExternalReference, and structureURL. In addition, isExternalReference **must** be set to true.<br> - `referencestubs`: same as full with the exception that referenced artefacts should be returned only as stubs.<br> - `allcompletestubs`: Only the following information may be returned: identification information (id, agency, version), the artefact names, descriptions and annotations (when available), isExternalReference, and structureURL. In addition, isExternalReference **must** be set to true.<br> - `referencecompletestubs`: same as full with the exception that referenced artefacts should be returned as complete stubs.<br> - `referencepartial`: same as full with the exception that referenced structures should only include items and/or components used by the artefact to be returned. For example, a concept scheme would only contain the concepts used in a DSD, and its isPartial flag would be set to true. Likewise, if a dataflow has been constrained, then the codelists referenced by the DSD referenced by the dataflow should only contain the codes referenced by the content constraint. <br> - `raw`: same as full with the exception that the returned extended codelists are not resolved and must include the CodelistExtension property, and if referenced codelists or descendants are to be returned then they include also all inherited codelists. | **full** | No
references | *String* | This attribute instructs the web service to return (or not) the artefacts referenced by the artefact to be returned (for example, the code lists and concepts used by the data structure definition matching the query), as well as the artefacts that use the matching artefact (for example, the dataflows that use the data structure definition matching the query). Possible values are: <br> - `none` (no references will be returned), <br> - `parents` (the artefacts that use the artefact matching the query), <br> - `parentsandsiblings` (the artefacts that use the artefact matching the query, as well as the artefacts referenced by these artefacts), <br> - `ancestors` (the artefacts that use the artefact matching the query, up to any level), <br> - `children` (artefacts referenced by the artefact to be returned),  <br> -`descendants` (references of references, up to any level, will also be returned), <br> - `all` (the combination of parentsandsiblings and descendants). <br> - In addition, a `concrete type of resource` may also be used (for example, references=codelist). | **none** | Yes
asOf | xs:dateTime | Retrieve the artefact as it was at the specified point in time (aka time travel). | | No

### Notes about the VTL artefact types

The VTL artefact types follow the *Transformations and Expressions* package of the SDMX Information Model, as simplified in SDMX 3.2:

- `vtlexecution` is new in SDMX 3.2. A VTL Execution specifies how the data of the input VTL Data Sets of a transformation scheme are retrieved. It is a maintainable artefact but **not** an item scheme.
- `vtlmappingscheme` returns the VTL mappings, i.e. `VtlDatasetMapping` (new in SDMX 3.2) and `VtlCodelistMapping`, as well as the deprecated `VtlDataflowMapping` and `VtlConceptMapping`.
- `customtypescheme` and `namepersonalisationscheme` are **deprecated** in SDMX 3.2. They remain valid artefact types, so that the existing definitions can still be retrieved.

### Notes about using `itemID`

As mentioned, `itemID` can be used for item scheme queries only! These are:

- categoryscheme
- conceptscheme
- codelist
- agencyscheme
- dataproviderscheme
- metadataproviderscheme
- dataconsumerscheme
- organisationunitscheme
- reportingtaxonomy
- transformationscheme
- rulesetscheme
- userdefinedoperatorscheme
- customtypescheme (deprecated)
- namepersonalisationscheme (deprecated)
- vtlmappingscheme
- custom structure instances whose custom structure definition has the *ItemScheme* base (e.g. `imf:glossary`, see below)

Although it is not following the *item scheme* pattern, the *valuelist* is also a collection, i.e. a collection of values.

If `itemID` is set and is a *top-level* id (e.g.: Code A (Annual) in the Frequency Codelist), and such an item exists in the matching item scheme, the item scheme returned should contain only the matching item and its `isPartial` parameter should be set to `true`.

If `itemID` is set and is a *nested* id (e.g.: Category A.1.1, belonging to Category A.1, belonging to Category A in a Category Scheme), and such an item exists in the matching item scheme, the item scheme returned should contain the matching item and its ancestors, and its `isPartial` parameter should be set to `true`.

The `detail` parameter allows specifying the amount of details to be retrieved. When `itemID` is used, the full details of the items requested are the following:

- Identification
- Names
- Descriptions
- Annotations
- Other details except Items

Since details are not exactly the same for all Item Schemes, the following table provides these details per Artefact type (`@` is used for XML attributes and `/` for XML elements).

| Item | flat/nested | Details in Item Query |
| ---- | ----------- | --------------------- |
| Code | flat | @id, @urn, @uri, /Annotations, /Name, /Description, /Parent |
| Concept | flat | @id, @urn, @uri, /Annotations, /Name, /Description, /Parent, /CoreRepresentation, /ISOConceptReference |
| Agency | flat | @id, @urn, @uri, /Annotations, /Name, /Description, /Contact |
| DataProvider | flat | @id, @urn, @uri, /Annotations, /Name, /Description, /Contact |
| DataConsumer | flat | @id, @urn, @uri, /Annotations, /Name, /Description, /Contact |
| OrganisationUnit | flat | @id, @urn, @uri, /Annotations, /Name, /Description, /Parent, /Contact |
| Category | nested | @id, @urn, @uri, /Annotations, /Name, /Description |
| ReportingCategory | nested | @id, @urn, @uri, /Annotations, /Name, /Description, /StructuralMetadata, /ProvisioningMetadata |

While most Item Schemes are flat, hence the above table is easy to interpret, for Category Schemes and Reporting Taxonomies (which have a nested structure) the above table indicates that any child Item(s) of the Item(s) requested must not be included in an Item Query request.

Further to the above, the reference resolution mechanism will be applied to all items returned. For example, querying for a category which has two ancestors in the hierarchy of the category scheme, will result into returning three categories (the requested one and its ancestors), as well as all references of those three categories.

### Custom structure definitions and their instances

A *custom structure definition* (CSD) defines a new structure type (a *class*) which does not exist in the SDMX Information Model, for example a PivotTable. The definition itself is a maintainable artefact and is queried with the `customstructuredefinition` artefact type, like any other structure:

        https://ws-entry-point/structure/customstructuredefinition/IMF/PIVOT_TABLE/1.0.0

A *custom structure instance* (CSI) is an instance of metadata, which conforms to the rules defined by the CSD.  The CSI is also a maintainable artefact, and are addressed with a **namespaced artefact type token** of the form `{csd-agency}:{classname}`:

        https://ws-entry-point/structure/imf:pivottable/OECD/POP_SEX_AGE/1.0.0

- `{csd-agency}` is the agency path of the agency **maintaining the custom structure definition**, in lower case, with `.` separating an agency from a sub-agency (e.g. `imf.sta:pivottable`). The *agency* prefix to the class name is required because class names are only unique within the namespace of the agency that defines them.
- `{classname}` is the class name defined by the custom structure definition, in lower case (matching against the definition's classType is case-insensitive).
- The remaining path parameters (`agencyID`, `resourceID`, `version`) identify the **instance** and behave exactly as for any other artefact type, including wildcards, multiple values and version forms.

The class token does not carry the version of the custom structure definition: the returned instance identifies the exact definition version it conforms to through its mandatory CustomStructureDefinition reference.

The catch-all artefact type (`*`) includes custom structure definitions **and all custom structure instances**.

References work as for every other artefact type, with no special rules. An instance references its custom structure definition (as well as any artefact referenced by its reference properties), so:

- querying an instance with `references=children` also returns the custom structure definition it conforms to (and the other artefacts it references, e.g. a dataflow);
- querying a custom structure definition with `references=parents` also returns the instances that conform to it.

### Applicability and meaning of references (including referencepartial)

The table below lists the 1st level artefacts (one level up, one level down) that will be returned if the references parameter is set to `all`. Artefacts referenced by the matching artefact are displayed in regular style, artefacts that reference the matching artefact are displayed in *Italic* and artefacts that can both reference and be referenced by the matching artefact are displayed in ***bold italic***.

Maintainable artefact | Artefacts returned
--- | ---
AgencyScheme | *All*
Categorisation | All, *HierarchyAssociation*, *Metadataflow*, *MetadataProvisionAgreement*, *Process*
CategoryScheme | AgencyScheme, *Categorisation*, *CategorySchemeMap*, *Metadataflow*, *MetadataProvisionAgreement*, *Process*
CategorySchemeMap | AgencyScheme, *Categorisation*, CategoryScheme, *HierarchyAssociation*, *Metadataflow*, *MetadataProvisionAgreement*, *Process*, ReportingTaxonomy
Codelist | AgencyScheme, *Categorisation*, ***Codelist***, *ConceptScheme*, *DataStructureDefinition*, *Hierarchy*, *HierarchyAssociation*, *Metadataflow*, *MetadataProvisionAgreement*, *MetadataStructureDefinition*, *Process*, *RepresentationMap*, *VtlMappingScheme*
ConceptScheme | AgencyScheme, *Categorisation*, Codelist, *ConceptSchemeMap*, *DataStructureDefinition*, *HierarchyAssociation*, *Metadataflow*, *MetadataProvisionAgreement*, *MetadataStructureDefinition*, *Process*, *VtlMappingScheme*
ConceptSchemeMap | AgencyScheme, *Categorisation*, ConceptScheme, *HierarchyAssociation*, *Metadataflow*, *MetadataProvisionAgreement*, *Process*
CustomStructureDefinition | AgencyScheme, *Categorisation*, *Custom structure instances*, *HierarchyAssociation*, *Metadataflow*, *MetadataProvisionAgreement*, *Process*
CustomStructureInstance (e.g. `imf:pivottable`) | AgencyScheme, *Categorisation*, CustomStructureDefinition, *HierarchyAssociation*, *Metadataflow*, *MetadataProvisionAgreement*, *Process*, plus any artefact referenced by the instance's reference properties (e.g. Dataflow, Codelist), as declared in its custom structure definition
CustomTypeScheme | AgencyScheme, *Categorisation*, *HierarchyAssociation*, *Metadataflow*, *MetadataProvisionAgreement*, *Process*, *TransformationScheme*
DataConstraint | AgencyScheme, *Categorisation*, Dataflow, DataProviderScheme, DataStructureDefinition, *HierarchyAssociation*, *Metadataflow*, *MetadataProvisionAgreement*, *Process*, ProvisionAgreement
DataConsumerScheme | AgencyScheme, *Categorisation*, *HierarchyAssociation*, *Metadataflow*, *MetadataProvisionAgreement*, *OrganisationSchemeMap*, *Process*
Dataflow | AgencyScheme, *Categorisation*, *DataConstraint*, DataStructureDefinition, *HierarchyAssociation*, *Metadataflow*, *MetadataProvisionAgreement*, *Process*, *ProvisionAgreement*, *ReportingTaxonomy*, *StructureMap*, *VtlExecution*, *VtlMappingScheme*
DataProviderScheme | AgencyScheme, *Categorisation*, *DataConstraint*, *HierarchyAssociation*, *Metadataflow*, *MetadataProvisionAgreement*, *OrganisationSchemeMap*, *Process*, *ProvisionAgreement*
DataStructureDefinition | AgencyScheme, *Categorisation*, Codelist, ConceptScheme, *DataConstraint*, *Dataflow*, *HierarchyAssociation*, *Metadataflow*, *MetadataProvisionAgreement*, MetadataStructureDefinition, *Process*, *StructureMap*, ValueList, *VtlMappingScheme*
Hierarchy | AgencyScheme, *Categorisation*, Codelist, *HierarchyAssociation*, *Metadataflow*, *MetadataProvisionAgreement*, *Process*
HierarchyAssociation | All, *Categorisation*, *Metadataflow*, *MetadataProvisionAgreement*, *Process*
MetadataConstraint | AgencyScheme, *Categorisation*, *HierarchyAssociation*, ***Metadataflow***, MetadataProviderScheme, ***MetadataProvisionAgreement***, MetadataStructureDefinition, *Process*
Metadataflow | All, *Categorisation*, *HierarchyAssociation*, *MetadataConstraint*, *Metadataflow*, *MetadataProvisionAgreement*, *Process*, *ReportingTaxonomy*
MetadataProviderScheme | AgencyScheme, *Categorisation*, *HierarchyAssociation*, *MetadataConstraint*, *Metadataflow*, *MetadataProvisionAgreement*, *OrganisationSchemeMap*, *Process*
MetadataProvisionAgreement | All, *Categorisation*, *HierarchyAssociation*, *Metadataflow*, *MetadataProvisionAgreement*, *MetadataConstraint*, *Process*
MetadataStructureDefinition | AgencyScheme, *Categorisation*, Codelist, ConceptScheme, *DataStructureDefinition*, *HierarchyAssociation*, *MetadataConstraint*, *Metadataflow*, *MetadataProvisionAgreement*, *Process*, ValueList
NamePersonalisationScheme | AgencyScheme, *Categorisation*, *Metadataflow*, *MetadataProvisionAgreement*, *Process*, *TransformationScheme*
OrganisationSchemeMap | AgencyScheme, *Categorisation*, DataConsumerScheme, DataProviderScheme, *HierarchyAssociation*, *Metadataflow*, MetadataProviderScheme, *MetadataProvisionAgreement*, OrganisationUnitScheme, *Process*
OrganisationUnitScheme | AgencyScheme, *Categorisation*, *Metadataflow*, *MetadataProvisionAgreement*, *OrganisationSchemeMap*, *Process*
Process | All, *Categorisation*, *HierarchyAssociation*, *Metadataflow*, *MetadataProvisionAgreement*
ProvisionAgreement | AgencyScheme, *Categorisation*, *DataConstraint*, Dataflow, DataProviderScheme, *HierarchyAssociation*, *Metadataflow*, *MetadataProvisionAgreement*, *Process*, *VtlExecution*, *VtlMappingScheme*
ReportingTaxonomy | AgencyScheme, *Categorisation*, *CategorySchemeMap*, *HierarchyAssociation*, Dataflow, ***Metadataflow***, *MetadataProvisionAgreement*, *Process*, *ReportingTaxonomyMap*
ReportingTaxonomyMap | AgencyScheme, *Categorisation*, *HierarchyAssociation*, *Metadataflow*, *MetadataProvisionAgreement*, *Process*, ReportingTaxonomy
RepresentationMap | AgencyScheme, *Categorisation*, Codelist, *HierarchyAssociation*, *Metadataflow*, *MetadataProvisionAgreement*, *Process*, ValueList
RulesetScheme | AgencyScheme, *Categorisation*, *HierarchyAssociation*, *Metadataflow*, *MetadataProvisionAgreement*, *Process*, *TransformationScheme*, VtlMappingScheme
StructureMap | AgencyScheme, *Categorisation*, Dataflow, DataStructureDefinition, *HierarchyAssociation*, *Metadataflow*, *MetadataProvisionAgreement*, *Process*
TransformationScheme | AgencyScheme, *Categorisation*, CustomTypeScheme, *HierarchyAssociation*, *Metadataflow*, *MetadataProvisionAgreement*, NamePersonalisationScheme, *Process*, RulesetScheme, UserDefinedOperatorScheme, *VtlExecution*, VtlMappingScheme
UserDefinedOperatorScheme | AgencyScheme, *Categorisation*, *HierarchyAssociation*, *Metadataflow*, *MetadataProvisionAgreement*, *Process*, *TransformationScheme*, VtlMappingScheme
ValueList | AgencyScheme, *Categorisation*, *ConceptScheme*, *DataStructureDefinition*, *Metadataflow*, *MetadataProvisionAgreement*, *MetadataStructureDefinition*, *Process*, *RepresentationMap*
VtlExecution | AgencyScheme, *Categorisation*, Dataflow, *HierarchyAssociation*, *Metadataflow*, *MetadataProvisionAgreement*, *Process*, ProvisionAgreement, TransformationScheme, VtlMappingScheme
VtlMappingScheme | AgencyScheme, *Categorisation*, Codelist, ConceptScheme, Dataflow, DataStructureDefinition, *HierarchyAssociation*, *Metadataflow*, *MetadataProvisionAgreement*, *Process*, ProvisionAgreement, *RulesetScheme*, *TransformationScheme*, *UserDefinedOperatorScheme*, *VtlExecution*

The CustomTypeScheme and the NamePersonalisationScheme are deprecated in SDMX 3.2, and so are the references from the RulesetScheme and the UserDefinedOperatorScheme to the VtlMappingScheme, and from the VtlMappingScheme to the ConceptScheme. They are still listed above, as the definitions based on them remain valid.

Also, when returning only partial references (via `referencepartial`), the filtering applies to any dependency, regardless of its level. The table below describes the impact of using `referencepartial` on the referenced item schemes.

| Maintainable artefact | Meaning of detail=referencepartial |
| --------------------- | ---------------------------------- |
| AgencyScheme | Only the agencies maintaining the returned structures should be included in the returned agency scheme(s) |
| CategoryScheme | Only the categories referenced by the returned categorisations or structure sets should be included in the returned category scheme(s) |
| Codelist | Only the codes referenced by the returned categorisations, data/metadata constraints, hierarchies or structure sets should be included in the returned codelist(s) |
| ConceptScheme | Only the concepts referenced by the returned categorisations, data structure definitions, metadata structure definitions or structure sets should be included in the returned concept scheme(s) |
| DataConsumerScheme | Only the data consumers referenced by the returned categorisations, metadata structure definitions or structure sets should be included in the returned data consumer scheme(s) |
| DataProviderScheme | Only the data providers referenced by the returned categorisations, data constraints or provision agreements or structure sets should be included in the returned data provider scheme(s) |
| MetadataProviderScheme | Only the data providers referenced by the returned categorisations, metadata constraints, metadata provision agreements or structure sets should be included in the returned metadata provider scheme(s) |
| HierarchicalCodelist | Only the hierarchies referenced by the returned categorisations or structure sets should be included in the returned hierarchical codelist(s) |
| OrganisationUnitScheme | Only the organisation units referenced by the returned categorisations or structure sets in the returned organisation unit scheme(s) |
| ReportingTaxonomy | Only the reporting categories referenced by the returned categorisations or structure sets should be included in the reporting taxonomy |

For example, a dataflow only references a data structure definition and, in addition, it may be referenced by one or more data constraints. In case `references` is set to `all` and `detail` is set to `referencepartial`, the following should apply to the returned item schemes:

- The concept scheme(s) should only include the concepts referenced by the data structure referenced by target dataflow;
- The codelist(s) should only include the codes referenced by the data constraint(s) referencing the target dataflow;
- The data provider schemes(s) should only include the data provider(s) that are linked to the target dataflow via a provision agreement
- The agency scheme(s) should only include the agencies maintaining the structural metadata to be returned (dataflow, data constraints, data structures, etc.)

## Response types

The following media types can be used with *structure* queries:

- **application/vnd.sdmx.structure+json;version=2.2.0**
- application/vnd.sdmx.structure+xml;version=3.2.0
- application/vnd.sdmx.structure+json;version=2.1.0
- application/vnd.sdmx.structure+xml;version=3.1.0
- application/vnd.sdmx.structure+json;version=2.0.0
- application/vnd.sdmx.structure+xml;version=3.0.0

The default format is highlighted in **bold**. For media types of previous SDMX versions, please consult the documentation of the SDMX version you are interested in.

## Examples of queries

- To retrieve version 1.0.0 of the DSD with id ECB_EXR1 maintained by the ECB, as well as the code lists and the concepts used in the DSD:

        https://ws-entry-point/structure/datastructure/ECB/ECB_EXR1/1.0.0?references=children&detail=referencepartial

- To retrieve the latest stable version of the DSD with id ECB_EXR1 maintained by the ECB, without the code lists and concepts of the DSD:

        https://ws-entry-point/structure/datastructure/ECB/ECB_EXR1/+

- To retrieve the latest version of all DSDs maintained by the ECB, as well as the dataflows using these DSDs:

        https://ws-entry-point/structure/datastructure/ECB?references=dataflow

- To retrieve the latest version of all code lists maintained by all maintenance agencies, but without the codes:

        https://ws-entry-point/structure/codelist?detail=allstubs

- To retrieve, as stubs, the latest version of all maintainable artefacts maintained by the ECB:

        https://ws-entry-point/structure/all/ECB?detail=allstubs

- To retrieve the category PRICES of the DOMAINS category scheme maintained by the ECB, as well as the categorisations referencing that category:

        https://ws-entry-point/structure/categoryscheme/ECB/DOMAINS/+/PRICES?references=categorisation

- To retrieve the latest version of the CL_FREQ codelists maintained by the BIS or the ECB:

        https://ws-entry-point/structure/codelist/BIS,ECB/CL_FREQ

- To retrieve version 1.0.0 of the PivotTable custom structure instance with id POP_SEX_AGE maintained by the OECD (PivotTable being a class defined by the custom structure definition maintained by the IMF), together with the custom structure definition it conforms to and the dataflow it references:

        https://ws-entry-point/structure/imf:pivottable/OECD/POP_SEX_AGE/1.0.0?references=children

- To retrieve version 1.0.0 of the PIVOT_TABLE custom structure definition maintained by the IMF, together with the instances that conform to it:

        https://ws-entry-point/structure/customstructuredefinition/IMF/PIVOT_TABLE/1.0.0?references=parents

- To retrieve the term GDP_PC (a child of the term GDP) from the latest version of the STAT_GLOSSARY custom structure instance maintained by the ECB (Glossary being an item scheme based class defined by the custom structure definition maintained by the IMF):

        https://ws-entry-point/structure/imf:glossary/ECB/STAT_GLOSSARY/+/GDP.GDP_PC
