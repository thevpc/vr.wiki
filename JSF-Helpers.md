

## Common xmlns imports

```html
<html xmlns="http://www.w3.org/1999/xhtml"
      xmlns:h="http://java.sun.com/jsf/html"
      xmlns:ui="http://java.sun.com/jsf/facelets"
      xmlns:p="http://primefaces.org/ui"
      xmlns:f="http://java.sun.com/jsf/core"
      xmlns:c="http://java.sun.com/jsp/jstl/core"

>
...
</html>
```

## Widget selectOneMenu
Here is an example of building a selectOneMenu for the entity AppCompany. Note that the value 
should simply be bound to a reference of type AppCompany (here teacherProfileSettingsCtrl.model.item.company).

```html
<p:selectOneMenu class="form-control vr-form-control" id="company"
      value="#{teacherProfileSettingsCtrl.model.item.company}" 
      converter="#{vr.entityObjConverter('AppCompany')}"
      filter="true" filterMatchMode="contains"
>
<f:selectItems value="#{vr.entitySelectItems('AppCompany',true,false)}"/>
<p:ajax listener="#{teacherProfileSettingsCtrl.onValueChangeChange}" update=":formToUpdate"/>

</p:selectOneMenu>
```