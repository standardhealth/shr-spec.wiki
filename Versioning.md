# Overview and Requirements

In order to ensure consistency and stability across SHR definitions and implementations, SHR must adopt a versioning strategy.

**The SHR versioning strategy _must_ support the following features:**
* Versioning of SHR data element definitions, terminology definitions, and mapping definitions
* Identification/understanding of versions for referenced base elements, values, and fields
* Easy serialization of versioning information for persistence and exchange

**The SHR versioning strategy _should_ support the following features:**
* Understanding of backwards-compatibility between versions
* Independently versioned mappings (to allow mappings to evolve separately from definitions)
 
**The SHR versioning strategy _may_ support the following features:**
* Independently versioned terminologies (to allow terminologies to evolve separately from data element definitions)

## Out of Scope: Maturity Levels

Maturity levels are closely related to versioning, in that they indicate the degree of change that can be expected for a given definition.  Very mature definitions are not expected to change in significant ways, where as less mature definitions may be subject to significant change.

While identification of a maturity model for SHR definitions is important, it will be addressed separately.  Given the compositional nature of SHR, there are complications to consider -- for example, can a definition with a high maturity level contain a field with a lower maturity level?  If so, what does maturity really indicate?

For now, we are tabling these questions and proposing only how versioning should work, independent of any maturity model.

# Versioning Approaches

While there may be many possible approaches to versioning, a significant factor is the granularity at which you version.  Consider these two extremes:

## Approach 1: Version Everything Together

In this approach, the entire set of SHR data elements shares a single version number.  If any element is changed, the version number for the entire set is incremented.  This is the approach followed by HL7 FHIR.

**Advantages**:
* **Simplicity**: There is only a single version to manage at a time.
* **Consistency**: References between elements are always consistent since they never cross versions.

**Disadvantages**:
* **Coordinated Development**: Since everything is versioned together, releases must be coordinated between all authors, and cannot be finalized until _every_ element is ready.
* **What Changed?**: Since the version is incremented for _everything_, it can be difficult to determine which elements changed and which did not.  Even a single minor bug fix requires the entire set to be re-versioned.

## Approach 2: Version Everything Separately

In this approach, every single data element is versioned on its own.  A data element only changes versions if its own definition has changed.  This, however, also requires it to declare the versions of every element it references.

**Advantages**:
* **Independence**: Authors can edit and release data elements on their own schedule with no need to coordinate development.
* **Specificity**: It's easy to determine if an element has changed from one version to another, because its version only changes when it has been changed.

**Disadvantages**:
* **Tedious at Scale**: Managing a large set of independently versioned elements at scale is very tedious.
* **Ripple Effect**: When an element updates its version, any other elements that reference it may need to update their definitions to reference the new version.  When they do this, they must increment their own version, which then affects any elements that reference them.  This may produce a significant ripple effect.
* **Mismatched Versions**: It's easy to run into situations where a single record may require multiple versions of the same element due to chained references (e.g., `A.1 requires B.1 and C.1`, but `B.1 requires D.1` while `C.1 requires D.2`).
* **Combinatorial Possibilities**: There may be thousands of different possible combinations of data element versions.  In order to be feasible for implementation, higher level version packages would still need to be defined (identifying every version of every element in the set) -- thereby having the disadvantages of both the "version together" and "version separately" approaches without most of the advantages.

## Hybrid

It's also possible to determine a strategy that involves elements of both approaches.  For example, instead of versioning _everything_ together, certain "packages" could be versioned together (e.g., SHR Core, or specific IGs).

This is somewhat analogous to FHIR IGs / profiles in that they can declare a dependency on a specific version of FHIR and other IGs, but increment their own version independently.

**Advantages**:
* **Simplicity**: Managing at high levels (such as SHR core or IGs) is still practical, especially if their definitions are already managed in separate repositories.
* **Improved Independence**: SHR Core releases can happen on their own schedule, even if independent IGs are not yet ready.  IGs can also increment as they see fit.  This may be a more workable collaborative model -- and if SHR wishes to allow unmanaged (de-centralized) extension, may be the _only_ viable model.

**Disadvantages**:
* **Reference Management**: To have referential integrity, references between independently versioned packages must still be carefully managed and coordinated.  For example, if the Oncology IG depends on the Radiology IG, then it must ensure that it and the Radiology IG version it uses point to the same shared dependencies (e.g., SHR Core).
* **Combinatorial Possibilities**: Although not nearly as bad as in approach 2, implementing systems would still need to declare the specific versions of SHR Core and each IG they support.

# Semantic Versioning

Regardless of the approach used (version together, version separately, or hybrid), semantic versioning is recommended.  This will allow insight into the impact/significance of a release.  According to [semantic versioning 2.0](http://semver.org/):

> Given a version number MAJOR.MINOR.PATCH, increment the:
>
> * MAJOR version when you make incompatible API changes,
> * MINOR version when you add functionality in a backwards-compatible manner, and
> * PATCH version when you make backwards-compatible bug fixes.
>
> Additional labels for pre-release and build metadata are available as extensions to the MAJOR.MINOR.PATCH format.

While semantic versioning is usually applied to software releases, it is abstract enough to apply to versioning of SHR definitions as well.  What constitutes MAJOR, MINOR, or PATCH changes must be defined in terms of the item that is being modified.

For a given system built on SHR version `sMAJOR.sMINOR.sPATCH` and data instances based on SHR version `dMAJOR.dMINOR.dPATCH`:
* If `sMAJOR != dMAJOR` or `sMINOR < dMINOR`, they are incompatible
* If `sMAJOR == dMAJOR` and `sMINOR >= dMINOR`, the system can process the data _losslessly_
* PATCH versions are insignificant

## SEMVER for Data Element Definitions

Given a version number MAJOR.MINOR.PATCH, increment the:

* MAJOR version when data element changes render existing instances invalid.
  * renaming or removing an element
  * changing an element's inheritance tree
  * adding a new required or modifier field
  * renaming or removing a field
  * adding a new constraint to a field
  * narrowing cardinality of a field
  * narrowing existing constraints on a field
* MINOR version when data element changes do not render existing instances invalid, but rather, loosen or expand their definition.
  * adding a new element
  * adding a new optional field
  * widening the cardinality of a field
  * widening existing constraints on a field
  * removing existing constraints on a field
* PATCH version when data element changes do not change the structure or meaning of the element.
  * changing the text "Description"
  * updating the "Concept" (as long as semantic meaning is not changed)
  * changing comments in the source code

## SEMVER for Value Set Definitions

Given a version number MAJOR.MINOR.PATCH, increment the:
* MAJOR version when value set changes might exclude a code that was previously included in the value set.
* MINOR version when value set changes might include a code that was previously excluded from the value set.
* PATCH version when value set changes do not change actual code membership.

## SEMVER for Mapping Definitions

TODO: Is this too strict?  Should mapping versioning be a little looser?

Given a version number MAJOR.MINOR.PATCH, increment the:
* MAJOR version when mapping changes produce output that is incompatible with previous versions of the output.
  * changing the target spec or target spec version
  * removing an existing mapping
  * changing the target element in an existing mapping
  * changing a target field in an existing mapping
  * changing a target constraint in an existing mapping
* MINOR version when mapping changes produce output that is still compatible with previous versions of the output.  
  * adding new mappings
  * adding new field mappings to existing mappings
  * loosening constraints in existing mappings
* PATCH version when mapping changes fix a bug that does not cause the output to be incompatible with previous versions of the output.

# Other Considerations

## Versioning of Value Sets and Code Systems

Some value sets enumerate a set of possible values, with each one having an intentionally very different semantic meaning (e.g., a _status_ value set with values such as _not\_started_ and _completed_).  Changes to these value sets are always significant.

In this case, the value set should probably never be re-versioned without a corresponding re-versioning of the data elements that use it (since it is core to those elements' definitions).

Other value sets may capture a set of synonyms or closely related values (e.g., an _aspirin_ value set with values indicating different brands).  Changes to these value sets may be less significant, especially when the changes are only additive.

In this case, values may change frequently (e.g., as new medications come to market), so re-versioning the SHR every time new values are added would be disruptive.

There are likely three possible approaches here:
1. Always version value sets according to the same strategy as elements (likely, "version together").
2. Allow value sets to be versioned independently, but encourage "coordinated versioning" when a value set is core to an element's definition.
3. Always version value sets according to the same strategy as elements, and encourage authors to use [VSAC](https://vsac.nlm.nih.gov/) for value sets that may require frequent, but insignificant, changes.

Regardless of approach, since value sets are referenced via URIs, it should be possible to embed versioning requirements into the URI if a data element author needs to be specific about the version of the value set used.

## Versioning of Mappings

Mappings to other representations, such as FHIR, do not necessarily need to be developed in tandem with data element definitions (although sometimes target representations may help to inform the development of a data element itself).

This being the case, mappings could potentially identify the version of SHR data elements they are mapped against, and also indicate an independent version number for the mapping itself.  This would allow mappings to evolve over time independent of the data elements (or perhaps on the schedule of the target representation).