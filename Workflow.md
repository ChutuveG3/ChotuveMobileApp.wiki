# Chotuve workflow
## GitFlow

El trabajo se organiza en dos env principales:

* Rama **master**: código testeado y deployado en producción.
* Rama **develop**: código que formará la siguiente versión del proyecto. Proximo a deployar a producción al finalizar el release.

Además de esas dos ramas, se proponen:
* Feature
* Hotfix

### <a id="feature"></a>Feature branching
* Se originan a partir de la rama develop.
* Se incorporan siempre a la rama develop, generando un **Pull request** desde la rama creada hacia develop, con al menos 1 approval.
* Nombre: cualquiera que no sea master, descriptivo; asociarlo al issue correspondiente dentro de ZenHub.

### Hotfix
* Se originan a partir de la rama master.
* Se incorporan siempre a la rama master.
* Nombre: cualquiera que no sea master, del estilo: hotfix-*.

## Desarrollo de una Feature
1. Dentro del [Board](https://app.zenhub.com/workspaces/chotuve---grupo-3-5ea5f06b270a794f8ced01b5/board?filterLogic=any&repos=259126165,259125919,259123756,259124699,259124248) general del proyecto, pasar la tarea a realizar de *To Do* -> *Doing*.
2. Auto-asignarse la tarea. En el caso de realizar pair/mob programming, asignar a los miembros presentes.
3. Ver [**Feature branching**](#feature).
4. Una vez concretado el approval por un miembro del equipo, pasar la tarea a **Close**.



