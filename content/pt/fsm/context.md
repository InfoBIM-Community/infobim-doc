# Referência de FSM - context

Máquinas de estado finito declaradas por `context` em `infobim`.


<div class="fsm-reference-index" markdown="1">

| Nome | Descrição |
| --- | --- |
| [`InfoBIMEntityInspection`](#fsm-infobimentityinspection) | Find the information published for an entity, resolving IFC class names. |

</div>


<div class="fsm-reference-machine" markdown="1">

### `InfoBIMEntityInspection` { #fsm-infobimentityinspection }



<div class="cli-reference-label">Descrição</div>

Find the information published for an entity, resolving IFC class names.


<div class="cli-reference-label">Estados</div>

<div class="fsm-reference-states" markdown="1">


<div class="fsm-reference-state" markdown="1">

Indefinido

<span class="fsm-reference-value">`__undefined__`</span>

<span class="fsm-reference-description">-</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

URI da Entidade Resolvida

<span class="fsm-reference-value">`__entity_uri_resolved__`</span>

<span class="fsm-reference-description">-</span>



</div>

<span class="fsm-reference-arrow">↓</span>



<div class="fsm-reference-state" markdown="1">

Informações da Entidade Encontradas <span class="fsm-reference-final">final</span>

<span class="fsm-reference-value">`__entity_information_found__`</span>

<span class="fsm-reference-description">-</span>



</div>



</div>

</div>
