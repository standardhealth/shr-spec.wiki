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

# Approaches

While there may be many possible approaches, the main approaches break down according to granularity of how much data is captured in a given version.

## Approach 1: Version at the Global Level

## Approach 2: Version at the Namespace or Package Level

## Approach 3: Version at the Element Level
