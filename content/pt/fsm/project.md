# Referência de FSM - project

Máquinas de estado finito declaradas por `project` em `infobim`.


<div class="fsm-reference-index" markdown="1">

| Nome | Descrição |
| --- | --- |
| [`StandardInfoBIMFederatedColumns`](#fsm-standardinfobimfederatedcolumns) | Statechart para listar os property sets, e as propriedades de cada um, que uma tabela dos elementos federados de uma classe IFC pode adicionar como colunas. |
| [`StandardFederationPlaceCreate`](#fsm-standardfederationplacecreate) | Cria um terreno, um edifício ou um pavimento na federação de um projeto InfoBIM. |
| [`StandardInfoBIMIfcElementFederate`](#fsm-standardinfobimifcelementfederate) | Statechart para federalizar um elemento IFC de um projeto do InfoBIM. |
| [`StandardInfoBIMIfcElementList`](#fsm-standardinfobimifcelementlist) | Statechart para listar as instâncias de IfcElement de um projeto, que nenhum dataset guarda: elas são lidas dos modelos IFC que o projeto contém. |
| [`StandardInfoBIMIfcModelFederate`](#fsm-standardinfobimifcmodelfederate) | Statechart para federar todo IfcElement de um modelo IFC de um projeto, um depois do outro. |
| [`StandardInfoBIMIfcNodeMerge`](#fsm-standardinfobimifcnodemerge) | Statechart para juntar em um arquivo IFC os elementos federalizados de uma parte da federação de um projeto do InfoBIM: os abaixo de um nó da hierarquia espacial, os que o nó é o último lugar, ou os que não estão em nenhum lugar, só de uma classe IFC quando ela é pedida. |
| [`StandardInfoBIMProjectCreate`](#fsm-standardinfobimprojectcreate) | Statechart for InfoBIM project creation over an OntoBDC container. |
| [`StandardProjectFileMove`](#fsm-standardprojectfilemove) | Statechart for moving a file or folder of an InfoBIM Project into another folder of it. |
| [`StandardInfoBIMProjectRefresh`](#fsm-standardinfobimprojectrefresh) | Statechart para a etapa de atualização específica InfoBIM do projeto. Roda SOMENTE APÓS a state machine padrão de atualização de container do OntoBDC já ter terminado com sucesso. |
| [`StandardInfoBIMProjectRemote`](#fsm-standardinfobimprojectremote) | Statechart for connecting to a remote InfoBIM project over an OntoBDC container. |

</div>


<div class="fsm-reference-machine" markdown="1">

### `StandardInfoBIMFederatedColumns` { #fsm-standardinfobimfederatedcolumns }

<div class="fsm-reference-title" markdown="1">Colunas Federadas do InfoBIM</div>

<div class="cli-reference-label">Descrição</div>

Statechart para listar os property sets, e as propriedades de cada um, que uma tabela dos elementos federados de uma classe IFC pode adicionar como colunas.


<div class="cli-reference-label">Estados</div>

<div class="fsm-reference-states" markdown="1">


<div class="fsm-reference-state" markdown="1">

Indefinido

<span class="fsm-reference-value">`__undefined__`</span>

<span class="fsm-reference-description">Estado inicial antes de as colunas serem listadas.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Colunas Federadas Listadas <span class="fsm-reference-final">final</span>

<span class="fsm-reference-value">`__federated_columns_listed__`</span>

<span class="fsm-reference-description">Os property sets que se aplicam à classe foram lidos no seu schema, cada um com suas propriedades.</span>



</div>



</div>

</div>

<div class="fsm-reference-machine" markdown="1">

### `StandardFederationPlaceCreate` { #fsm-standardfederationplacecreate }

<div class="fsm-reference-title" markdown="1">Criação de Lugar na Federação InfoBIM</div>

<div class="cli-reference-label">Descrição</div>

Cria um terreno, um edifício ou um pavimento na federação de um projeto InfoBIM.


<div class="cli-reference-label">Estados</div>

<div class="fsm-reference-states" markdown="1">


<div class="fsm-reference-state" markdown="1">

Indefinido

<span class="fsm-reference-value">`__undefined__`</span>

<span class="fsm-reference-description">Estado inicial, antes de o lugar ser criado.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Arquivo do Lugar Gravado

<span class="fsm-reference-value">`__place_file_written__`</span>

<span class="fsm-reference-description">O arquivo IFC do lugar está no diretório da federação.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Lugar Indexado <span class="fsm-reference-final">final</span>

<span class="fsm-reference-value">`__place_indexed__`</span>

<span class="fsm-reference-description">O lugar está no índice da federação e, sendo pavimento, no índice de pavimentos.</span>



</div>



</div>

</div>

<div class="fsm-reference-machine" markdown="1">

### `StandardInfoBIMIfcElementFederate` { #fsm-standardinfobimifcelementfederate }

<div class="fsm-reference-title" markdown="1">Federalização de Elemento IFC do InfoBIM</div>

<div class="cli-reference-label">Descrição</div>

Statechart para federalizar um elemento IFC de um projeto do InfoBIM.


<div class="cli-reference-label">Estados</div>

<div class="fsm-reference-states" markdown="1">


<div class="fsm-reference-state" markdown="1">

Indefinido

<span class="fsm-reference-value">`__undefined__`</span>

<span class="fsm-reference-description">Estado inicial antes de o diretório da federalização ser procurado.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Diretório de Federalização Pronto

<span class="fsm-reference-value">`__federated_directory_ready__`</span>

<span class="fsm-reference-description">O dataset reservado do InfoBIM tem o diretório payload/federated.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Elemento IFC Encontrado

<span class="fsm-reference-value">`__ifc_element_found__`</span>

<span class="fsm-reference-description">O modelo IFC contém um IfcElement com o GlobalId.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Unidades Declaradas

<span class="fsm-reference-value">`__units_declared__`</span>

<span class="fsm-reference-description">O IfcProject do projeto declara uma unidade de cada tipo que o modelo IFC declara.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Elemento IFC Copiado

<span class="fsm-reference-value">`__ifc_element_copied__`</span>

<span class="fsm-reference-description">Um novo arquivo IFC do diretório de federalização, com o GlobalId como nome, contém o IfcProject do projeto e o elemento com os seus atributos.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Histórico de Propriedade IFC Copiado

<span class="fsm-reference-value">`__ifc_owner_history_copied__`</span>

<span class="fsm-reference-description">O IfcOwnerHistory do elemento foi copiado para o novo arquivo IFC e está ligado ao elemento nele.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Posicionamento de Objeto IFC Copiado

<span class="fsm-reference-value">`__ifc_object_placement_copied__`</span>

<span class="fsm-reference-description">O IfcObjectPlacement do elemento foi copiado para o novo arquivo IFC e está ligado ao elemento nele.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Representação IFC Copiada

<span class="fsm-reference-value">`__ifc_representation_copied__`</span>

<span class="fsm-reference-description">A representação do elemento foi copiada para o novo arquivo IFC e está ligada ao elemento nele.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Contextos de Representação IFC Registrados

<span class="fsm-reference-value">`__ifc_representation_contexts_registered__`</span>

<span class="fsm-reference-description">Os contextos de representação que a representação trouxe estão listados no IfcProject do novo arquivo IFC.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Property Sets IFC Copiados

<span class="fsm-reference-value">`__ifc_property_sets_copied__`</span>

<span class="fsm-reference-description">Cada property set do elemento foi copiado para um arquivo IFC próprio, e o elemento aponta para ele.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Original IFC Referenciado

<span class="fsm-reference-value">`__ifc_original_referenced__`</span>

<span class="fsm-reference-description">A cópia do elemento aponta para o original: o arquivo, o GlobalId, o nome, a descrição e a classe.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Agregações IFC Referenciadas

<span class="fsm-reference-value">`__ifc_aggregates_referenced__`</span>

<span class="fsm-reference-description">Os relacionamentos IfcRelAggregates do elemento foram mantidos na cópia, com referências aos elementos a que o relacionam.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Aninhamentos IFC Referenciados

<span class="fsm-reference-value">`__ifc_nests_referenced__`</span>

<span class="fsm-reference-description">Os relacionamentos IfcRelNests do elemento foram mantidos na cópia, com referências aos elementos a que o relacionam.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Contenção IFC Referenciada

<span class="fsm-reference-value">`__ifc_containment_referenced__`</span>

<span class="fsm-reference-description">Os relacionamentos IfcRelContainedInSpatialStructure do elemento foram mantidos na cópia, com referências aos elementos a que o relacionam.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Referências Espaciais IFC Referenciadas

<span class="fsm-reference-value">`__ifc_spatial_references_referenced__`</span>

<span class="fsm-reference-description">Os relacionamentos IfcRelReferencedInSpatialStructure do elemento foram mantidos na cópia, com referências aos elementos a que o relacionam.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Vazios IFC Referenciados

<span class="fsm-reference-value">`__ifc_voids_referenced__`</span>

<span class="fsm-reference-description">Os relacionamentos IfcRelVoidsElement do elemento foram mantidos na cópia, com referências aos elementos a que o relacionam.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Preenchimentos IFC Referenciados

<span class="fsm-reference-value">`__ifc_fills_referenced__`</span>

<span class="fsm-reference-description">Os relacionamentos IfcRelFillsElement do elemento foram mantidos na cópia, com referências aos elementos a que o relacionam.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Conexões IFC Referenciadas

<span class="fsm-reference-value">`__ifc_connections_referenced__`</span>

<span class="fsm-reference-description">Os relacionamentos IfcRelConnectsElements do elemento foram mantidos na cópia, com referências aos elementos a que o relacionam.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Portas IFC Referenciadas

<span class="fsm-reference-value">`__ifc_ports_referenced__`</span>

<span class="fsm-reference-description">Os relacionamentos IfcRelConnectsPortToElement do elemento foram mantidos na cópia, com referências aos elementos a que o relacionam.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Revestimentos IFC Referenciados

<span class="fsm-reference-value">`__ifc_coverings_referenced__`</span>

<span class="fsm-reference-description">Os relacionamentos IfcRelCoversBldgElements do elemento foram mantidos na cópia, com referências aos elementos a que o relacionam.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Limites de Espaço IFC Referenciados

<span class="fsm-reference-value">`__ifc_space_boundaries_referenced__`</span>

<span class="fsm-reference-description">Os relacionamentos IfcRelSpaceBoundary do elemento foram mantidos na cópia, com referências aos elementos a que o relacionam.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Material IFC Associado

<span class="fsm-reference-value">`__ifc_material_associated__`</span>

<span class="fsm-reference-description">Os relacionamentos IfcRelAssociatesMaterial do elemento foram mantidas na cópia, cada uma com uma cópia daquilo a que o elemento está associado.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Classificação IFC Associada

<span class="fsm-reference-value">`__ifc_classification_associated__`</span>

<span class="fsm-reference-description">Os relacionamentos IfcRelAssociatesClassification do elemento foram mantidas na cópia, cada uma com uma cópia daquilo a que o elemento está associado.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Documento IFC Associado

<span class="fsm-reference-value">`__ifc_document_associated__`</span>

<span class="fsm-reference-description">Os relacionamentos IfcRelAssociatesDocument do elemento foram mantidas na cópia, cada uma com uma cópia daquilo a que o elemento está associado.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Biblioteca IFC Associada

<span class="fsm-reference-value">`__ifc_library_associated__`</span>

<span class="fsm-reference-description">Os relacionamentos IfcRelAssociatesLibrary do elemento foram mantidas na cópia, cada uma com uma cópia daquilo a que o elemento está associado.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Restrição IFC Associada

<span class="fsm-reference-value">`__ifc_constraint_associated__`</span>

<span class="fsm-reference-description">Os relacionamentos IfcRelAssociatesConstraint do elemento foram mantidas na cópia, cada uma com uma cópia daquilo a que o elemento está associado.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Aprovação IFC Associada

<span class="fsm-reference-value">`__ifc_approval_associated__`</span>

<span class="fsm-reference-description">Os relacionamentos IfcRelAssociatesApproval do elemento foram mantidas na cópia, cada uma com uma cópia daquilo a que o elemento está associado.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Declarações IFC Referenciadas

<span class="fsm-reference-value">`__ifc_declarations_referenced__`</span>

<span class="fsm-reference-description">Os relacionamentos IfcRelDeclares do elemento foram mantidos na cópia, com referências aos elementos a que o relacionam.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Membros Estruturais IFC Referenciados

<span class="fsm-reference-value">`__ifc_structural_members_referenced__`</span>

<span class="fsm-reference-description">Os relacionamentos IfcRelAssignsToProduct que atribuem o elemento a membros estruturais foram mantidos na cópia, com referências aos elementos a que o relacionam.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Controles de Fluxo IFC Referenciados

<span class="fsm-reference-value">`__ifc_flow_controls_referenced__`</span>

<span class="fsm-reference-description">Os relacionamentos IfcRelFlowControlElements do elemento foram mantidos na cópia, com referências aos elementos a que o relacionam.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Pavimentos IFC Normalizados

<span class="fsm-reference-value">`__ifc_storeys_normalized__`</span>

<span class="fsm-reference-description">Os pavimentos para os quais o novo arquivo IFC aponta passaram a ser os da federação: o que ela já tem, um coincidente, ou o importado do original.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Elemento IFC Indexado

<span class="fsm-reference-value">`__ifc_element_indexed__`</span>

<span class="fsm-reference-description">O elemento foi indexado nas triplas do projeto, com o lugar dele na hierarquia espacial.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

IFC Validado <span class="fsm-reference-final">final</span>

<span class="fsm-reference-value">`__ifc_validated__`</span>

<span class="fsm-reference-description">O novo arquivo IFC foi validado contra o seu schema e as regras EXPRESS dele, e não tem nenhum problema.</span>



</div>



</div>

</div>

<div class="fsm-reference-machine" markdown="1">

### `StandardInfoBIMIfcElementList` { #fsm-standardinfobimifcelementlist }

<div class="fsm-reference-title" markdown="1">Listagem de Elementos IFC do InfoBIM</div>

<div class="cli-reference-label">Descrição</div>

Statechart para listar as instâncias de IfcElement de um projeto, que nenhum dataset guarda: elas são lidas dos modelos IFC que o projeto contém.


<div class="cli-reference-label">Estados</div>

<div class="fsm-reference-states" markdown="1">


<div class="fsm-reference-state" markdown="1">

Indefinido

<span class="fsm-reference-value">`__undefined__`</span>

<span class="fsm-reference-description">Estado inicial antes de os modelos IFC do projeto serem procurados.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Modelos IFC Encontrados

<span class="fsm-reference-value">`__ifc_models_found__`</span>

<span class="fsm-reference-description">Os modelos IFC que o RO-Crate do projeto declara são conhecidos.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Elementos IFC Lidos <span class="fsm-reference-final">final</span>

<span class="fsm-reference-value">`__ifc_elements_read__`</span>

<span class="fsm-reference-description">Todo IfcElement dos modelos foi lido.</span>



</div>



</div>

</div>

<div class="fsm-reference-machine" markdown="1">

### `StandardInfoBIMIfcModelFederate` { #fsm-standardinfobimifcmodelfederate }

<div class="fsm-reference-title" markdown="1">Federação de Modelo IFC do InfoBIM</div>

<div class="cli-reference-label">Descrição</div>

Statechart para federar todo IfcElement de um modelo IFC de um projeto, um depois do outro.


<div class="cli-reference-label">Estados</div>

<div class="fsm-reference-states" markdown="1">


<div class="fsm-reference-state" markdown="1">

Indefinido

<span class="fsm-reference-value">`__undefined__`</span>

<span class="fsm-reference-description">Estado inicial antes de os elementos do modelo serem procurados.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Elementos do Modelo IFC Encontrados

<span class="fsm-reference-value">`__ifc_model_elements_found__`</span>

<span class="fsm-reference-description">As instâncias de IfcElement do modelo são conhecidas.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Modelo IFC Federado <span class="fsm-reference-final">final</span>

<span class="fsm-reference-value">`__ifc_model_federated__`</span>

<span class="fsm-reference-description">Todo IfcElement do modelo foi federado.</span>



</div>



</div>

</div>

<div class="fsm-reference-machine" markdown="1">

### `StandardInfoBIMIfcNodeMerge` { #fsm-standardinfobimifcnodemerge }

<div class="fsm-reference-title" markdown="1">Junção de Nó IFC do InfoBIM</div>

<div class="cli-reference-label">Descrição</div>

Statechart para juntar em um arquivo IFC os elementos federalizados de uma parte da federação de um projeto do InfoBIM: os abaixo de um nó da hierarquia espacial, os que o nó é o último lugar, ou os que não estão em nenhum lugar, só de uma classe IFC quando ela é pedida.


<div class="cli-reference-label">Estados</div>

<div class="fsm-reference-states" markdown="1">


<div class="fsm-reference-state" markdown="1">

Indefinido

<span class="fsm-reference-value">`__undefined__`</span>

<span class="fsm-reference-description">Estado inicial antes de o diretório do cache ser procurado.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Diretório de Cache Pronto

<span class="fsm-reference-value">`__cache_directory_ready__`</span>

<span class="fsm-reference-description">O dataset reservado do InfoBIM tem o diretório cache.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Nó Federado Encontrado

<span class="fsm-reference-value">`__federated_node_found__`</span>

<span class="fsm-reference-description">A federação tem elementos federalizados do que deve ser juntado, cada um com o seu arquivo.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Junção IFC Assinada

<span class="fsm-reference-value">`__ifc_merge_signed__`</span>

<span class="fsm-reference-description">A junção foi assinada com os hashes dos arquivos dos elementos, e o cache diz se já existe um arquivo com essa assinatura.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

IFC Federado Juntado

<span class="fsm-reference-value">`__ifc_federated_merged__`</span>

<span class="fsm-reference-description">Os arquivos dos elementos encontrados foram juntados em um novo arquivo IFC, a não ser que o cache já tivesse a junção.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

IFC Juntado Validado <span class="fsm-reference-final">final</span>

<span class="fsm-reference-value">`__ifc_merged_validated__`</span>

<span class="fsm-reference-description">O arquivo IFC juntado foi validado contra o seu schema e as regras EXPRESS dele, não tem nenhum problema, e está no cache com a sua assinatura.</span>



</div>



</div>

</div>

<div class="fsm-reference-machine" markdown="1">

### `StandardInfoBIMProjectCreate` { #fsm-standardinfobimprojectcreate }



<div class="cli-reference-label">Descrição</div>

Statechart for InfoBIM project creation over an OntoBDC container.


<div class="cli-reference-label">Estados</div>

<div class="fsm-reference-states" markdown="1">


<div class="fsm-reference-state" markdown="1">

Indefinido

<span class="fsm-reference-value">`__undefined__`</span>

<span class="fsm-reference-description">Estado inicial antes da existencia do diretorio alvo do projeto.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Caminho Invalido <span class="fsm-reference-final">final</span>

<span class="fsm-reference-value">`__invalid_path__`</span>

<span class="fsm-reference-description">O caminho alvo aponta para um arquivo existente e nao pode ser usado como diretorio de projeto.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Diretorio Pronto

<span class="fsm-reference-value">`__directory_ready__`</span>

<span class="fsm-reference-description">O diretorio alvo do projeto existe e esta pronto para as proximas etapas da criacao.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Metadados do Container Prontos

<span class="fsm-reference-value">`__container_metadata_ready__`</span>

<span class="fsm-reference-description">O arquivo de metadados do container existe e descreve o container do projeto.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Indice de Storage do Container Pronto

<span class="fsm-reference-value">`__container_storage_index_ready__`</span>

<span class="fsm-reference-description">A entrada do container do projeto no indice de storage esta sincronizada.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Manifesto do Container Sincronizado

<span class="fsm-reference-value">`__container_manifest_synced__`</span>

<span class="fsm-reference-description">O manifesto do container lista os arquivos do container do projeto.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Dataset de Projeto Pronto

<span class="fsm-reference-value">`__project_dataset_ready__`</span>

<span class="fsm-reference-description">O container contem o dataset reservado .\_\_infobim\_\_ e o indexa.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

IfcProject Pronto <span class="fsm-reference-final">final</span>

<span class="fsm-reference-value">`__ifc_project_ready__`</span>

<span class="fsm-reference-description">O dataset reservado declara o IfcProject do qual o modelo depende.</span>



</div>



</div>

</div>

<div class="fsm-reference-machine" markdown="1">

### `StandardProjectFileMove` { #fsm-standardprojectfilemove }



<div class="cli-reference-label">Descrição</div>

Statechart for moving a file or folder of an InfoBIM Project into another folder of it.


<div class="cli-reference-label">Estados</div>

<div class="fsm-reference-states" markdown="1">


<div class="fsm-reference-state" markdown="1">

Indefinido

<span class="fsm-reference-value">`__undefined__`</span>

<span class="fsm-reference-description">Estado inicial antes de o movimento ser validado.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Movimento Validado

<span class="fsm-reference-value">`__move_validated__`</span>

<span class="fsm-reference-description">O que é movido existe, a pasta de destino é uma pasta do projeto, nada com o mesmo nome está lá, e nenhum dos dois está em um dataset.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Arquivo Movido

<span class="fsm-reference-value">`__file_moved__`</span>

<span class="fsm-reference-description">O arquivo ou a pasta está na pasta de destino, e não mais onde estava.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Histórico do Arquivo Relocalizado

<span class="fsm-reference-value">`__file_history_relocated__`</span>

<span class="fsm-reference-description">O histórico que o RO-Crate guarda de cada arquivo movido diz onde o arquivo está agora, achado de novo pelo hash do seu conteúdo.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Referências aos Documentos Reapontadas

<span class="fsm-reference-value">`__document_references_repointed__`</span>

<span class="fsm-reference-description">O que os datasets do projeto dizem dos documentos dos arquivos movidos refere-se aos documentos que eles são agora.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Originais IFC Reapontados

<span class="fsm-reference-value">`__ifc_originals_repointed__`</span>

<span class="fsm-reference-description">Os elementos da federação copiados de um arquivo IFC movido referem-se a onde o arquivo está agora.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Desenhos dos Elementos Reapontados

<span class="fsm-reference-value">`__element_drawings_repointed__`</span>

<span class="fsm-reference-description">O índice dos elementos federados diz os desenhos movidos onde eles estão agora.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Planilhas Reapontadas

<span class="fsm-reference-value">`__spreadsheets_repointed__`</span>

<span class="fsm-reference-description">O registro das planilhas federadas diz as planilhas movidas onde elas estão agora.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Projeto Atualizado após o Movimento <span class="fsm-reference-final">final</span>

<span class="fsm-reference-value">`__moved_project_refreshed__`</span>

<span class="fsm-reference-description">O projeto foi atualizado a partir dos arquivos que ele guarda agora, pelo refresh do container e depois pelo do projeto.</span>



</div>



</div>

</div>

<div class="fsm-reference-machine" markdown="1">

### `StandardInfoBIMProjectRefresh` { #fsm-standardinfobimprojectrefresh }

<div class="fsm-reference-title" markdown="1">Atualização de Projeto InfoBIM</div>

<div class="cli-reference-label">Descrição</div>

Statechart para a etapa de atualização específica InfoBIM do projeto. Roda SOMENTE APÓS a state machine padrão de atualização de container do OntoBDC já ter terminado com sucesso.


<div class="cli-reference-label">Estados</div>

<div class="fsm-reference-states" markdown="1">


<div class="fsm-reference-state" markdown="1">

Indefinido

<span class="fsm-reference-value">`__undefined__`</span>

<span class="fsm-reference-description">Estado inicial antes das etapas de atualização da camada InfoBIM do projeto serem avaliadas.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Dataset de Projeto Atualizado

<span class="fsm-reference-value">`__project_dataset_refreshed__`</span>

<span class="fsm-reference-description">O dataset reservado .\_\_infobim\_\_ é re-validado, re-titulado e re-indexado contra os metadados do container recém-refrescado.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

IfcProject Atualizado

<span class="fsm-reference-value">`__ifc_project_refreshed__`</span>

<span class="fsm-reference-description">A declaração de IfcProject e seu tipo ifcOWL específico de schema são re-derivados a partir dos arquivos IFC que atualmente vivem no container refrescado.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Links dos Dias Podados

<span class="fsm-reference-value">`__days_links_pruned__`</span>

<span class="fsm-reference-description">Nenhum dia relaciona um documento que deixou de estar ativo: cada documento relacionado de um dia é um arquivo que o RO-Crate do projeto ainda registra.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Dias Catalogados

<span class="fsm-reference-value">`__days_cataloged__`</span>

<span class="fsm-reference-description">Cada data dos timestamps que o RO-Crate registra para os arquivos do projeto tem o seu dia, e cada arquivo é documento relacionado do dia de sua data.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Fases dos Federados Indexadas

<span class="fsm-reference-value">`__federated_phases_indexed__`</span>

<span class="fsm-reference-description">A fase de cada elemento federado (o Status do seu property set comum) está no índice da federação como os arquivos da federação a dizem, de modo que o grupo Phasing mostra o que os elementos têm agora.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Projeto Pronto para Renderização <span class="fsm-reference-final">final</span>

<span class="fsm-reference-value">`__project_ready_to_render__`</span>

<span class="fsm-reference-description">Cada linkset de projeto DXF/DWG atualmente declarado sob o diretório payload/linkset do projeto é re-validado contra as cinco condições de integridade is\_drawing\_linked\_to\_project (backlink para o DWG de origem, tipo ifcOWL IfcDocumentInformation, globalId\_IfcRoot e name\_IfcRoot por documento).</span>



</div>



</div>

</div>

<div class="fsm-reference-machine" markdown="1">

### `StandardInfoBIMProjectRemote` { #fsm-standardinfobimprojectremote }



<div class="cli-reference-label">Descrição</div>

Statechart for connecting to a remote InfoBIM project over an OntoBDC container.


<div class="cli-reference-label">Estados</div>

<div class="fsm-reference-states" markdown="1">


<div class="fsm-reference-state" markdown="1">

Indefinido

<span class="fsm-reference-value">`__undefined__`</span>

<span class="fsm-reference-description">Estado inicial antes de o arquivo do container remoto ser baixado.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Arquivo Remoto Disponível

<span class="fsm-reference-value">`__remote_file_available__`</span>

<span class="fsm-reference-description">O arquivo do container remoto foi baixado e está disponível em disco.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Container Remoto Alcançável

<span class="fsm-reference-value">`__remote_container_reachable__`</span>

<span class="fsm-reference-description">O arquivo baixado foi lido e as informações do container remoto estão disponíveis.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Raiz de Storage Recuperada

<span class="fsm-reference-value">`__storage_root_recovered__`</span>

<span class="fsm-reference-description">A raiz de storage sob a qual a execução roda foi recuperada.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Container Criado

<span class="fsm-reference-value">`__container_created__`</span>

<span class="fsm-reference-description">O container local que guarda o arquivo remoto baixado foi criado.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Arquivos do Container Baixados

<span class="fsm-reference-value">`__container_files_downloaded__`</span>

<span class="fsm-reference-description">Todos os arquivos do container remoto foram baixados para o container local.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Container Atualizado

<span class="fsm-reference-value">`__container_refreshed__`</span>

<span class="fsm-reference-description">O container local foi limpo, e seus metadados Data Package e RO-Crate foram atualizados.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Projeto Definido

<span class="fsm-reference-value">`__project_set__`</span>

<span class="fsm-reference-description">O dataset reservado do InfoBIM está em vigor e seu IfcProject é o que o remoto publica.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Projeto Atualizado <span class="fsm-reference-final">final</span>

<span class="fsm-reference-value">`__project_refreshed__`</span>

<span class="fsm-reference-description">As partes especificas do InfoBIM no projeto foram atualizadas sobre o container atualizado.</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Raiz de Storage Temporária Inicializada

<span class="fsm-reference-value">`__temp_storage_root_initialized__`</span>

<span class="fsm-reference-description">Nenhuma raiz de storage foi encontrada, então uma temporária foi inicializada.</span>



</div>



</div>

</div>
