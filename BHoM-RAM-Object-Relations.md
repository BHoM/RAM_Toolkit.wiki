The following outlines what BHoM type that corresponds to each of the RAM types supported

## Elements

|BHoM type | RAM type | Notes | Implementation |
|:-----------|:----------|:---------|:---|
| Bar  | Bar | | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| Node | Node | | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| FeMesh | _Not Supported_ |  | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| RigidLink | _Not Supported_ |  | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| PanelPlanar | Panel | | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 

## Properties

|BHoM type | RAM type | Notes | Implementation |
|:-----------|:----------|:---------|:---|
| Material | Material | Material is limited to differentiating between default concrete and steel |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| SteelSection | Standard or Parametric Section | see [Section Properties](#Section-Properties) for more details | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| ConcreteSection | Parametric Section  | see [Section Properties](#Section-Properties) for more details |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| ExplicitSection | _NotImplemented_ | |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| CableSection | _NotSupported_ |  |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| CompositeSection | _NotImplemented_ | |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| ConstantThickness | Thickness - Homogeneous | | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| LoadingPanelProperty | _NotSupported_ |  |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| Waffle | _NotSupported_ |  |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| Ribbed  | _NotSupported_ |  |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| LinkConstraint | _NotSupported_ |  |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 

### Section Properties

RAM handles section properties by section name for all steel sections. Therefore, creating sections is done by creating a bar with a section name that matches a section from one of RAM's steel section tables (IE W12x22). For concrete sections, RAM can create / read the section name and that it is a concrete section, but will not read custom profiles, material properties, etc.

#### Steel profiles

If a matching section name can't be found in any design table the member will be created without a section profile applied. RAM only supports custom sections through the creation of a custom design table based off of the default design tables shipped with RAM. If custom design tables exist, RAM can create members with those custom sections based off of section name as well.

## Loading

|BHoM Type | RAM  Type | Notes | Implementation |
|:-----------|:----------|:---------|:---|
| Loadcase | Load Case | Loadcase can not have the same number as any other load case or load combination | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| LoadCombination | Load Case Combination | Load combination can not have the same number as any other load case or load combination | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| GravityLoad | Self-weight | | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| PointForce | _NotImplemented_ | | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| PointDisplacement | _NotImplemented_ |  | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul> | 
| PointAcceleration | _NotImplemented_ | | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| PointVelocity | _NotImplemented_ || <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| BarUniformlyDistributedLoad | _NotImplemented_ | | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| BarVaryingDistributedLoad | _NotImplemented_ | | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| BarPointLoad | _NotImplemented_ |  | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| BarPrestressLoad | _NotSupported_ |  | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| BarTemperatureLoad | _NotSupported_ |   | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| AreaUniformalyDistributedLoad | Planar load |   | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| AreaTemperatureLoad | _NotSupported_ | | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 

## Results
Results handling is currently done on each object as CustomData attached to the object.
|BHoM Type | RAM  Type | Default Axis |Notes | Implementation |
|:-----------|:----------|:---------|:---|:---|
| NodeReaction | _NotImplemented_ | Global | | <ul><li>[x] Read </li></ul>  | 
| NodeDisplacement | _NotImplemented_ | Global | |  <ul><li>[x] Read </li></ul>  | 
| BarForce | BarCustomData | Local | |  <ul><li>[x] Read </li></ul>  | 
| BarDeformation | _NotImplemented_ | Local | |  <ul><li>[ ] Read </li></ul>  | 
| BarStress | BarCustomData | Local | |  <ul><li>[ ] Read </li></ul>  | 
| BarStrain | BarCustomData | Local | |  <ul><li>[ ] Read </li></ul>  | 
| MeshResults | _NotImplemented_ | Local |  |  <ul><li>[x] Read </li></ul>  | 
| GlobalReactions |   | Global |   |  <ul><li>[ ] Read </li></ul>  | 
| ModalDynamics | _NotSupported_ | - | |  <ul><li>[ ] Read </li></ul>  | 
