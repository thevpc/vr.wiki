

## selectOneMenu
Here is an example of building a selectOneMenu for the entity AppCompany. Note that the value 
should simply be bound to a reference of type AppCompany (here teacherProfileSettingsCtrl.model.item.company).

```html
<p:selectOneMenu class="form-control vr-form-control" id="company"
      value="#{teacherProfileSettingsCtrl.model.item.company}" 
      converter="#{vr.entityObjConverter('AppCompany')}">
<f:selectItems value="#{vr.entitySelectItems('AppCompany',true,false)}"/>
</p:selectOneMenu>
```