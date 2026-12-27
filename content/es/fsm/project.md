# Referencia de FSM - project

Máquinas de estados finitos declaradas por `project` en `infobim`.


<div class="fsm-reference-index" markdown="1">

| Nombre | Descripción |
| --- | --- |
| [`StandardInfoBIMFederatedColumns`](#fsm-standardinfobimfederatedcolumns) | Statechart for listing the property sets, and the properties of each, that a table of the federated elements of an IFC class can add as columns. |
| [`StandardFederationPlaceCreate`](#fsm-standardfederationplacecreate) | Create a site, a building or a storey in the federation of an InfoBIM project. |
| [`StandardInfoBIMIfcElementFederate`](#fsm-standardinfobimifcelementfederate) | Statechart for federating an IFC element of an InfoBIM project. |
| [`StandardInfoBIMIfcElementList`](#fsm-standardinfobimifcelementlist) | Statechart for listing the instances of IfcElement of a project, which no dataset keeps: they are read from the IFC models the project holds. |
| [`StandardInfoBIMIfcModelFederate`](#fsm-standardinfobimifcmodelfederate) | Statechart for federating every IfcElement of an IFC model of a project, one after the other. |
| [`StandardInfoBIMIfcNodeMerge`](#fsm-standardinfobimifcnodemerge) | Statechart for joining the federated elements of a part of the federation of an InfoBIM project in one IFC file: those under a node of its spatial hierarchy, those the node is the last place of, or those that are in no place, only of one IFC class when it is asked. |
| [`StandardInfoBIMProjectCreate`](#fsm-standardinfobimprojectcreate) | Statechart for InfoBIM project creation over an OntoBDC container. |
| [`StandardProjectFileMove`](#fsm-standardprojectfilemove) | Statechart for moving a file or folder of an InfoBIM Project into another folder of it. |
| [`StandardInfoBIMProjectRefresh`](#fsm-standardinfobimprojectrefresh) | Statechart for the InfoBIM-specific project refresh stage, which runs ONLY AFTER the standard OntoBDC container refresh state machine has already completed successfully. |
| [`StandardInfoBIMProjectRemote`](#fsm-standardinfobimprojectremote) | Statechart for connecting to a remote InfoBIM project over an OntoBDC container. |

</div>


<div class="fsm-reference-machine" markdown="1">

### `StandardInfoBIMFederatedColumns` { #fsm-standardinfobimfederatedcolumns }

<div class="fsm-reference-title" markdown="1">InfoBIM Federated Columns</div>

<div class="cli-reference-label">Descripción</div>

Statechart for listing the property sets, and the properties of each, that a table of the federated elements of an IFC class can add as columns.


<div class="cli-reference-label">Estados</div>

<div class="fsm-reference-states" markdown="1">


<div class="fsm-reference-state" markdown="1">

Undefined

<span class="fsm-reference-value">`__undefined__`</span>

<span class="fsm-reference-description">Initial state before the columns are listed.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Federated Columns Listed <span class="fsm-reference-final">final</span>

<span class="fsm-reference-value">`__federated_columns_listed__`</span>

<span class="fsm-reference-description">The property sets that apply to the class were read in its schema, each with its properties.</span>



</div>



</div>

</div>

<div class="fsm-reference-machine" markdown="1">

### `StandardFederationPlaceCreate` { #fsm-standardfederationplacecreate }

<div class="fsm-reference-title" markdown="1">InfoBIM Federation Place Creation</div>

<div class="cli-reference-label">Descripción</div>

Create a site, a building or a storey in the federation of an InfoBIM project.


<div class="cli-reference-label">Estados</div>

<div class="fsm-reference-states" markdown="1">


<div class="fsm-reference-state" markdown="1">

Undefined

<span class="fsm-reference-value">`__undefined__`</span>

<span class="fsm-reference-description">Initial state, before the place is created.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Place File Written

<span class="fsm-reference-value">`__place_file_written__`</span>

<span class="fsm-reference-description">The IFC file of the place is in the federation directory.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Place Indexed <span class="fsm-reference-final">final</span>

<span class="fsm-reference-value">`__place_indexed__`</span>

<span class="fsm-reference-description">The place is in the index of the federation and, when it is a storey, in the index of the storeys.</span>



</div>



</div>

</div>

<div class="fsm-reference-machine" markdown="1">

### `StandardInfoBIMIfcElementFederate` { #fsm-standardinfobimifcelementfederate }

<div class="fsm-reference-title" markdown="1">InfoBIM IFC Element Federation</div>

<div class="cli-reference-label">Descripción</div>

Statechart for federating an IFC element of an InfoBIM project.


<div class="cli-reference-label">Estados</div>

<div class="fsm-reference-states" markdown="1">


<div class="fsm-reference-state" markdown="1">

Undefined

<span class="fsm-reference-value">`__undefined__`</span>

<span class="fsm-reference-description">Initial state before the directory of the federation is looked for.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Federated Directory Ready

<span class="fsm-reference-value">`__federated_directory_ready__`</span>

<span class="fsm-reference-description">The reserved InfoBIM dataset has the directory payload/federated.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

IFC Element Found

<span class="fsm-reference-value">`__ifc_element_found__`</span>

<span class="fsm-reference-description">The IFC model holds an IfcElement with the GlobalId.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Units Declared

<span class="fsm-reference-value">`__units_declared__`</span>

<span class="fsm-reference-description">The IfcProject of the project declares a unit of every type the IFC model declares.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

IFC Element Copied

<span class="fsm-reference-value">`__ifc_element_copied__`</span>

<span class="fsm-reference-description">A new IFC file of the federation directory, named by the GlobalId, holds the IfcProject of the project and the element with its attributes.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

IFC Owner History Copied

<span class="fsm-reference-value">`__ifc_owner_history_copied__`</span>

<span class="fsm-reference-description">The IfcOwnerHistory of the element was copied to the new IFC file and is linked to the element there.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

IFC Object Placement Copied

<span class="fsm-reference-value">`__ifc_object_placement_copied__`</span>

<span class="fsm-reference-description">The IfcObjectPlacement of the element was copied to the new IFC file and is linked to the element there.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

IFC Representation Copied

<span class="fsm-reference-value">`__ifc_representation_copied__`</span>

<span class="fsm-reference-description">The representation of the element was copied to the new IFC file and is linked to the element there.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

IFC Representation Contexts Registered

<span class="fsm-reference-value">`__ifc_representation_contexts_registered__`</span>

<span class="fsm-reference-description">The representation contexts the representation brought are listed in the IfcProject of the new IFC file.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

IFC Property Sets Copied

<span class="fsm-reference-value">`__ifc_property_sets_copied__`</span>

<span class="fsm-reference-description">Each property set of the element was copied to an IFC file of its own, and the element points to it.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

IFC Original Referenced

<span class="fsm-reference-value">`__ifc_original_referenced__`</span>

<span class="fsm-reference-description">The copy of the element points to the original: its file, GlobalId, name, description and class.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

IFC Aggregates Referenced

<span class="fsm-reference-value">`__ifc_aggregates_referenced__`</span>

<span class="fsm-reference-description">The IfcRelAggregates relationships of the element were kept in its copy, with references to the elements they relate it to.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

IFC Nests Referenced

<span class="fsm-reference-value">`__ifc_nests_referenced__`</span>

<span class="fsm-reference-description">The IfcRelNests relationships of the element were kept in its copy, with references to the elements they relate it to.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

IFC Containment Referenced

<span class="fsm-reference-value">`__ifc_containment_referenced__`</span>

<span class="fsm-reference-description">The IfcRelContainedInSpatialStructure relationships of the element were kept in its copy, with references to the elements they relate it to.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

IFC Spatial References Referenced

<span class="fsm-reference-value">`__ifc_spatial_references_referenced__`</span>

<span class="fsm-reference-description">The IfcRelReferencedInSpatialStructure relationships of the element were kept in its copy, with references to the elements they relate it to.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

IFC Voids Referenced

<span class="fsm-reference-value">`__ifc_voids_referenced__`</span>

<span class="fsm-reference-description">The IfcRelVoidsElement relationships of the element were kept in its copy, with references to the elements they relate it to.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

IFC Fills Referenced

<span class="fsm-reference-value">`__ifc_fills_referenced__`</span>

<span class="fsm-reference-description">The IfcRelFillsElement relationships of the element were kept in its copy, with references to the elements they relate it to.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

IFC Connections Referenced

<span class="fsm-reference-value">`__ifc_connections_referenced__`</span>

<span class="fsm-reference-description">The IfcRelConnectsElements relationships of the element were kept in its copy, with references to the elements they relate it to.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

IFC Ports Referenced

<span class="fsm-reference-value">`__ifc_ports_referenced__`</span>

<span class="fsm-reference-description">The IfcRelConnectsPortToElement relationships of the element were kept in its copy, with references to the elements they relate it to.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

IFC Coverings Referenced

<span class="fsm-reference-value">`__ifc_coverings_referenced__`</span>

<span class="fsm-reference-description">The IfcRelCoversBldgElements relationships of the element were kept in its copy, with references to the elements they relate it to.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

IFC Space Boundaries Referenced

<span class="fsm-reference-value">`__ifc_space_boundaries_referenced__`</span>

<span class="fsm-reference-description">The IfcRelSpaceBoundary relationships of the element were kept in its copy, with references to the elements they relate it to.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

IFC Material Associated

<span class="fsm-reference-value">`__ifc_material_associated__`</span>

<span class="fsm-reference-description">The IfcRelAssociatesMaterial relationships of the element were kept in its copy, each with a copy of what the element is associated to.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

IFC Classification Associated

<span class="fsm-reference-value">`__ifc_classification_associated__`</span>

<span class="fsm-reference-description">The IfcRelAssociatesClassification relationships of the element were kept in its copy, each with a copy of what the element is associated to.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

IFC Document Associated

<span class="fsm-reference-value">`__ifc_document_associated__`</span>

<span class="fsm-reference-description">The IfcRelAssociatesDocument relationships of the element were kept in its copy, each with a copy of what the element is associated to.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

IFC Library Associated

<span class="fsm-reference-value">`__ifc_library_associated__`</span>

<span class="fsm-reference-description">The IfcRelAssociatesLibrary relationships of the element were kept in its copy, each with a copy of what the element is associated to.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

IFC Constraint Associated

<span class="fsm-reference-value">`__ifc_constraint_associated__`</span>

<span class="fsm-reference-description">The IfcRelAssociatesConstraint relationships of the element were kept in its copy, each with a copy of what the element is associated to.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

IFC Approval Associated

<span class="fsm-reference-value">`__ifc_approval_associated__`</span>

<span class="fsm-reference-description">The IfcRelAssociatesApproval relationships of the element were kept in its copy, each with a copy of what the element is associated to.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

IFC Declarations Referenced

<span class="fsm-reference-value">`__ifc_declarations_referenced__`</span>

<span class="fsm-reference-description">The IfcRelDeclares relationships of the element were kept in its copy, with references to the elements they relate it to.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

IFC Structural Members Referenced

<span class="fsm-reference-value">`__ifc_structural_members_referenced__`</span>

<span class="fsm-reference-description">The IfcRelAssignsToProduct relationships that assign the element to structural members were kept in its copy, with references to the elements they relate it to.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

IFC Flow Controls Referenced

<span class="fsm-reference-value">`__ifc_flow_controls_referenced__`</span>

<span class="fsm-reference-description">The IfcRelFlowControlElements relationships of the element were kept in its copy, with references to the elements they relate it to.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

IFC Storeys Normalized

<span class="fsm-reference-value">`__ifc_storeys_normalized__`</span>

<span class="fsm-reference-description">The storeys the new IFC file points to were made the ones of the federation: the one it has, a coincident one, or the one imported from the original.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

IFC Element Indexed

<span class="fsm-reference-value">`__ifc_element_indexed__`</span>

<span class="fsm-reference-description">The element was indexed in the triples of the project, with where it is in the spatial hierarchy.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

IFC Validated <span class="fsm-reference-final">final</span>

<span class="fsm-reference-value">`__ifc_validated__`</span>

<span class="fsm-reference-description">The new IFC file was validated against its schema and the EXPRESS rules of it, and has no issue.</span>



</div>



</div>

</div>

<div class="fsm-reference-machine" markdown="1">

### `StandardInfoBIMIfcElementList` { #fsm-standardinfobimifcelementlist }

<div class="fsm-reference-title" markdown="1">InfoBIM IFC Element List</div>

<div class="cli-reference-label">Descripción</div>

Statechart for listing the instances of IfcElement of a project, which no dataset keeps: they are read from the IFC models the project holds.


<div class="cli-reference-label">Estados</div>

<div class="fsm-reference-states" markdown="1">


<div class="fsm-reference-state" markdown="1">

Undefined

<span class="fsm-reference-value">`__undefined__`</span>

<span class="fsm-reference-description">Initial state before the IFC models of the project are looked for.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

IFC Models Found

<span class="fsm-reference-value">`__ifc_models_found__`</span>

<span class="fsm-reference-description">The IFC models the RO-Crate of the project declares are known.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

IFC Elements Read <span class="fsm-reference-final">final</span>

<span class="fsm-reference-value">`__ifc_elements_read__`</span>

<span class="fsm-reference-description">Every IfcElement of the models was read.</span>



</div>



</div>

</div>

<div class="fsm-reference-machine" markdown="1">

### `StandardInfoBIMIfcModelFederate` { #fsm-standardinfobimifcmodelfederate }

<div class="fsm-reference-title" markdown="1">InfoBIM IFC Model Federate</div>

<div class="cli-reference-label">Descripción</div>

Statechart for federating every IfcElement of an IFC model of a project, one after the other.


<div class="cli-reference-label">Estados</div>

<div class="fsm-reference-states" markdown="1">


<div class="fsm-reference-state" markdown="1">

Undefined

<span class="fsm-reference-value">`__undefined__`</span>

<span class="fsm-reference-description">Initial state before the elements of the model are looked for.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

IFC Model Elements Found

<span class="fsm-reference-value">`__ifc_model_elements_found__`</span>

<span class="fsm-reference-description">The IfcElement instances of the model are known.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

IFC Model Federated <span class="fsm-reference-final">final</span>

<span class="fsm-reference-value">`__ifc_model_federated__`</span>

<span class="fsm-reference-description">Every IfcElement of the model was federated.</span>



</div>



</div>

</div>

<div class="fsm-reference-machine" markdown="1">

### `StandardInfoBIMIfcNodeMerge` { #fsm-standardinfobimifcnodemerge }

<div class="fsm-reference-title" markdown="1">InfoBIM IFC Node Merge</div>

<div class="cli-reference-label">Descripción</div>

Statechart for joining the federated elements of a part of the federation of an InfoBIM project in one IFC file: those under a node of its spatial hierarchy, those the node is the last place of, or those that are in no place, only of one IFC class when it is asked.


<div class="cli-reference-label">Estados</div>

<div class="fsm-reference-states" markdown="1">


<div class="fsm-reference-state" markdown="1">

Undefined

<span class="fsm-reference-value">`__undefined__`</span>

<span class="fsm-reference-description">Initial state before the directory of the cache is looked for.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Cache Directory Ready

<span class="fsm-reference-value">`__cache_directory_ready__`</span>

<span class="fsm-reference-description">The reserved InfoBIM dataset has the directory cache.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Federated Node Found

<span class="fsm-reference-value">`__federated_node_found__`</span>

<span class="fsm-reference-description">The federation has federated elements of what is to be joined, each with its file.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

IFC Merge Signed

<span class="fsm-reference-value">`__ifc_merge_signed__`</span>

<span class="fsm-reference-description">The join was signed with the hashes of the files of the elements, and the cache says whether a file of that signature is already there.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

IFC Federated Merged

<span class="fsm-reference-value">`__ifc_federated_merged__`</span>

<span class="fsm-reference-description">The files of the elements found were joined in a new IFC file, unless the cache already had the join.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

IFC Merged Validated <span class="fsm-reference-final">final</span>

<span class="fsm-reference-value">`__ifc_merged_validated__`</span>

<span class="fsm-reference-description">The joined IFC file was validated against its schema and the EXPRESS rules of it, has no issue, and is in the cache under its signature.</span>



</div>



</div>

</div>

<div class="fsm-reference-machine" markdown="1">

### `StandardInfoBIMProjectCreate` { #fsm-standardinfobimprojectcreate }



<div class="cli-reference-label">Descripción</div>

Statechart for InfoBIM project creation over an OntoBDC container.


<div class="cli-reference-label">Estados</div>

<div class="fsm-reference-states" markdown="1">


<div class="fsm-reference-state" markdown="1">

Undefined

<span class="fsm-reference-value">`__undefined__`</span>

<span class="fsm-reference-description">Initial state before the target project directory exists.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Invalid Path <span class="fsm-reference-final">final</span>

<span class="fsm-reference-value">`__invalid_path__`</span>

<span class="fsm-reference-description">The target path points to an existing file and cannot be used as a project directory.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Directory Ready

<span class="fsm-reference-value">`__directory_ready__`</span>

<span class="fsm-reference-description">The target project directory exists and is ready for the next creation steps.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Container Metadata Ready

<span class="fsm-reference-value">`__container_metadata_ready__`</span>

<span class="fsm-reference-description">The container metadata file exists and describes the project container.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Container Storage Index Ready

<span class="fsm-reference-value">`__container_storage_index_ready__`</span>

<span class="fsm-reference-description">The storage index entry for the project container is synchronized.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Container Manifest Synced

<span class="fsm-reference-value">`__container_manifest_synced__`</span>

<span class="fsm-reference-description">The container manifest lists the project container files.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Project Dataset Ready

<span class="fsm-reference-value">`__project_dataset_ready__`</span>

<span class="fsm-reference-description">The container holds the reserved .\_\_infobim\_\_ dataset and indexes it.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

IfcProject Ready <span class="fsm-reference-final">final</span>

<span class="fsm-reference-value">`__ifc_project_ready__`</span>

<span class="fsm-reference-description">The reserved dataset declares the IfcProject the model hangs from.</span>



</div>



</div>

</div>

<div class="fsm-reference-machine" markdown="1">

### `StandardProjectFileMove` { #fsm-standardprojectfilemove }



<div class="cli-reference-label">Descripción</div>

Statechart for moving a file or folder of an InfoBIM Project into another folder of it.


<div class="cli-reference-label">Estados</div>

<div class="fsm-reference-states" markdown="1">


<div class="fsm-reference-state" markdown="1">

Undefined

<span class="fsm-reference-value">`__undefined__`</span>

<span class="fsm-reference-description">Initial state before the move is validated.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Move Validated

<span class="fsm-reference-value">`__move_validated__`</span>

<span class="fsm-reference-description">What is moved exists, the folder it goes into is a folder of the project, nothing of the same name is there, and neither is in a dataset.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

File Moved

<span class="fsm-reference-value">`__file_moved__`</span>

<span class="fsm-reference-description">The file or folder is in the folder it was moved into, and no longer where it was.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

File History Relocated

<span class="fsm-reference-value">`__file_history_relocated__`</span>

<span class="fsm-reference-description">The history the RO-Crate keeps of each file moved says where the file is now, found again by the hash of its content.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Document References Repointed

<span class="fsm-reference-value">`__document_references_repointed__`</span>

<span class="fsm-reference-description">What the datasets of the project say of the documents of the moved files refers to the documents they are now.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

IFC Originals Repointed

<span class="fsm-reference-value">`__ifc_originals_repointed__`</span>

<span class="fsm-reference-description">The elements of the federation that were copied from a moved IFC file refer to where the file is now.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Element Drawings Repointed

<span class="fsm-reference-value">`__element_drawings_repointed__`</span>

<span class="fsm-reference-description">The index of the federated elements says the moved drawings where they are now.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Spreadsheets Repointed

<span class="fsm-reference-value">`__spreadsheets_repointed__`</span>

<span class="fsm-reference-description">The registry of the federated workbooks says the moved workbooks where they are now.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Moved Project Refreshed <span class="fsm-reference-final">final</span>

<span class="fsm-reference-value">`__moved_project_refreshed__`</span>

<span class="fsm-reference-description">The project was refreshed from the files it holds now, by the container refresh and then by the project refresh.</span>



</div>



</div>

</div>

<div class="fsm-reference-machine" markdown="1">

### `StandardInfoBIMProjectRefresh` { #fsm-standardinfobimprojectrefresh }

<div class="fsm-reference-title" markdown="1">InfoBIM Project Refresh</div>

<div class="cli-reference-label">Descripción</div>

Statechart for the InfoBIM-specific project refresh stage, which runs ONLY AFTER the standard OntoBDC container refresh state machine has already completed successfully.


<div class="cli-reference-label">Estados</div>

<div class="fsm-reference-states" markdown="1">


<div class="fsm-reference-state" markdown="1">

Undefined

<span class="fsm-reference-value">`__undefined__`</span>

<span class="fsm-reference-description">Initial state before the refresh stages of the InfoBIM project layer are evaluated.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Project Dataset Refreshed

<span class="fsm-reference-value">`__project_dataset_refreshed__`</span>

<span class="fsm-reference-description">The reserved .\_\_infobim\_\_ dataset is re-validated, re-titled and re-indexed against the freshly-refreshed container metadata.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

IfcProject Refreshed

<span class="fsm-reference-value">`__ifc_project_refreshed__`</span>

<span class="fsm-reference-description">The IfcProject declaration and its schema-specific ifcOWL type are re-derived from the IFC files that currently live in the refreshed container.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Days Links Pruned

<span class="fsm-reference-value">`__days_links_pruned__`</span>

<span class="fsm-reference-description">No day relates a document that is no longer active: every related document of a day is a file the RO-Crate of the project still records.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Days Cataloged

<span class="fsm-reference-value">`__days_cataloged__`</span>

<span class="fsm-reference-description">Each date of the timestamps the RO-Crate records for the files of the project has its day, and each file is a related document of the day of its date.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Federated Phases Indexed

<span class="fsm-reference-value">`__federated_phases_indexed__`</span>

<span class="fsm-reference-description">The phase of each federated element (the Status of its common property set) is in the index of the federation as the files of the federation say it, so the Phasing group shows what the elements have now.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Project Ready To Render <span class="fsm-reference-final">final</span>

<span class="fsm-reference-value">`__project_ready_to_render__`</span>

<span class="fsm-reference-description">Every DXF/DWG project linkset currently declared under the project's payload/linkset directory is re-validated against the five is\_drawing\_linked\_to\_project integrity conditions (source-DWG backlink, ifcOWL IfcDocumentInformation type, globalId\_IfcRoot and name\_IfcRoot per document).</span>



</div>



</div>

</div>

<div class="fsm-reference-machine" markdown="1">

### `StandardInfoBIMProjectRemote` { #fsm-standardinfobimprojectremote }



<div class="cli-reference-label">Descripción</div>

Statechart for connecting to a remote InfoBIM project over an OntoBDC container.


<div class="cli-reference-label">Estados</div>

<div class="fsm-reference-states" markdown="1">


<div class="fsm-reference-state" markdown="1">

Undefined

<span class="fsm-reference-value">`__undefined__`</span>

<span class="fsm-reference-description">Initial state before the remote container file is downloaded.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Remote File Available

<span class="fsm-reference-value">`__remote_file_available__`</span>

<span class="fsm-reference-description">The remote container file was downloaded and is available on disk.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Remote Container Reachable

<span class="fsm-reference-value">`__remote_container_reachable__`</span>

<span class="fsm-reference-description">The downloaded file was read and the information of the remote container is available.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Storage Root Recovered

<span class="fsm-reference-value">`__storage_root_recovered__`</span>

<span class="fsm-reference-description">The storage root the execution runs under was recovered.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Container Created

<span class="fsm-reference-value">`__container_created__`</span>

<span class="fsm-reference-description">The local container that holds the downloaded remote file was created.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Container Files Downloaded

<span class="fsm-reference-value">`__container_files_downloaded__`</span>

<span class="fsm-reference-description">Every file of the remote container was downloaded into the local container.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Container Refreshed

<span class="fsm-reference-value">`__container_refreshed__`</span>

<span class="fsm-reference-description">The local container was cleaned, and its Data Package and RO-Crate metadata were updated.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Project Set

<span class="fsm-reference-value">`__project_set__`</span>

<span class="fsm-reference-description">The reserved InfoBIM dataset is in place and its IfcProject is the one the remote publishes.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Project Refreshed <span class="fsm-reference-final">final</span>

<span class="fsm-reference-value">`__project_refreshed__`</span>

<span class="fsm-reference-description">The InfoBIM-specific parts of the project were refreshed on top of the refreshed container.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Temp Storage Root Initialized

<span class="fsm-reference-value">`__temp_storage_root_initialized__`</span>

<span class="fsm-reference-description">No storage root was found, so a temporary one was initialized instead.</span>



</div>



</div>

</div>
