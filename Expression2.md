# Enabling E2 Support
It should be enabled by default, but if not, to enable or disable the extension you must enter either of these commands into the server's console:

**`wire_expression2_extension_enable prop2mesh`**

**`wire_expression2_extension_disable prop2mesh`**

# Creation Functions
| <!-- --> | <!-- --> |
------------ | -------------
**function** | `p2mCreate(nva)`
**return** | `e`
**args** |
&nbsp; | `count`
&nbsp; | `pos`
&nbsp; | `ang`
**example** | `MyP2M = p2mCreate(5, entity():pos(), entity():angles())`


| <!-- --> | <!-- --> |
------------ | -------------
**function** | `p2mBuild(e:)`
**return** | `n`
**args** |
&nbsp; | `this`
**description** | `Call after creating and pushing data`
**example** | `MyP2M:p2mBuild()`


---
# Entity Functions
| <!-- --> | <!-- --> |
------------ | -------------
**function** | `p2mSetModel(e:s)`
**return** | `void`
**args** |
&nbsp; | `model`


| <!-- --> | <!-- --> |
------------ | -------------
**function** | `p2mSetNodraw(e:n)`
**return** | `void`
**args** |
&nbsp; | `bool`


| <!-- --> | <!-- --> |
------------ | -------------
**function** | `p2mSetParent(e:e)`
**return** | `void`
**args** |
&nbsp; | `parent`


| <!-- --> | <!-- --> |
------------ | -------------
**function** | `p2mSetPos(e:v)`
**return** | `void`
**args** |
&nbsp; | `pos`


| <!-- --> | <!-- --> |
------------ | -------------
**function** | `p2mSetAng(e:a)`
**return** | `void`
**args** |
&nbsp; | `ang`

---
# Controller Functions
| <!-- --> | <!-- --> |
------------ | -------------
**function** | `p2mSetColor(e:nv)`
**return** | `void`
**args** |
&nbsp; | `index`
&nbsp; | `color`


| <!-- --> | <!-- --> |
------------ | -------------
**function** | `p2mSetColor(e:nxv4)`
**return** | `void`
**args** |
&nbsp; | `index`
&nbsp; | `color`


| <!-- --> | <!-- --> |
------------ | -------------
**function** | `p2mSetMaterial(e:ns)`
**return** | `void`
**args** |
&nbsp; | `index`
&nbsp; | `material`


| <!-- --> | <!-- --> |
------------ | -------------
**function** | `p2mSetScale(e:nv)`
**return** | `void`
**args** |
&nbsp; | `index`
&nbsp; | `scale`


| <!-- --> | <!-- --> |
------------ | -------------
**function** | `p2mSetUV(e:nn)`
**return** | `void`
**args** |
&nbsp; | `index`
&nbsp; | `uvs`


---
# Data Functions
| <!-- --> | <!-- --> |
------------ | -------------
**function** | `p2mPushModel(e:nsrvannn)`
**return** | `void`
**args** |
&nbsp; | `index`
&nbsp; | `model`
&nbsp; | `hidesubmodels`
&nbsp; | `pos`
&nbsp; | `ang`
&nbsp; | `renderinside`
&nbsp; | `renderflat`
&nbsp; | `bodygroup`


| <!-- --> | <!-- --> |
------------ | -------------
**function** | `p2mPushModel(e:nsrvannnr)`
**return** | `void`
**args** |
&nbsp; | `index`
&nbsp; | `model`
&nbsp; | `hidesubmodels`
&nbsp; | `pos`
&nbsp; | `ang`
&nbsp; | `renderinside`
&nbsp; | `renderflat`
&nbsp; | `bodygroup`
&nbsp; | `clips`


| <!-- --> | <!-- --> |
------------ | -------------
**function** | `p2mPushModel(e:nsrvavnnn)`
**return** | `void`
**args** |
&nbsp; | `index`
&nbsp; | `model`
&nbsp; | `hidesubmodels`
&nbsp; | `pos`
&nbsp; | `ang`
&nbsp; | `scale`
&nbsp; | `renderinside`
&nbsp; | `renderflat`
&nbsp; | `bodygroup`


| <!-- --> | <!-- --> |
------------ | -------------
**function** | `p2mPushModel(e:nsrvavnnnr)`
**return** | `void`
**args** |
&nbsp; | `index`
&nbsp; | `model`
&nbsp; | `hidesubmodels`
&nbsp; | `pos`
&nbsp; | `ang`
&nbsp; | `scale`
&nbsp; | `renderinside`
&nbsp; | `renderflat`
&nbsp; | `bodygroup`
&nbsp; | `clips`


| <!-- --> | <!-- --> |
------------ | -------------
**function** | `p2mPushModel(e:nsva)`
**return** | `void`
**args** |
&nbsp; | `index`
&nbsp; | `model`
&nbsp; | `pos`
&nbsp; | `ang`


| <!-- --> | <!-- --> |
------------ | -------------
**function** | `p2mPushModel(e:nsvann)`
**return** | `void`
**args** |
&nbsp; | `index`
&nbsp; | `model`
&nbsp; | `pos`
&nbsp; | `ang`
&nbsp; | `renderinside`
&nbsp; | `renderflat`


| <!-- --> | <!-- --> |
------------ | -------------
**function** | `p2mPushModel(e:nsvannn)`
**return** | `void`
**args** |
&nbsp; | `index`
&nbsp; | `model`
&nbsp; | `pos`
&nbsp; | `ang`
&nbsp; | `renderinside`
&nbsp; | `renderflat`
&nbsp; | `bodygroup`


| <!-- --> | <!-- --> |
------------ | -------------
**function** | `p2mPushModel(e:nsvannnr)`
**return** | `void`
**args** |
&nbsp; | `index`
&nbsp; | `model`
&nbsp; | `pos`
&nbsp; | `ang`
&nbsp; | `renderinside`
&nbsp; | `renderflat`
&nbsp; | `bodygroup`
&nbsp; | `clips`


| <!-- --> | <!-- --> |
------------ | -------------
**function** | `p2mPushModel(e:nsvannr)`
**return** | `void`
**args** |
&nbsp; | `index`
&nbsp; | `model`
&nbsp; | `pos`
&nbsp; | `ang`
&nbsp; | `renderinside`
&nbsp; | `renderflat`
&nbsp; | `clips`


| <!-- --> | <!-- --> |
------------ | -------------
**function** | `p2mPushModel(e:nsvav)`
**return** | `void`
**args** |
&nbsp; | `index`
&nbsp; | `model`
&nbsp; | `pos`
&nbsp; | `ang`
&nbsp; | `scale`


| <!-- --> | <!-- --> |
------------ | -------------
**function** | `p2mPushModel(e:nsvavnn)`
**return** | `void`
**args** |
&nbsp; | `index`
&nbsp; | `model`
&nbsp; | `pos`
&nbsp; | `ang`
&nbsp; | `scale`
&nbsp; | `renderinside`
&nbsp; | `renderflat`


| <!-- --> | <!-- --> |
------------ | -------------
**function** | `p2mPushModel(e:nsvavnnn)`
**return** | `void`
**args** |
&nbsp; | `index`
&nbsp; | `model`
&nbsp; | `pos`
&nbsp; | `ang`
&nbsp; | `scale`
&nbsp; | `renderinside`
&nbsp; | `renderflat`
&nbsp; | `bodygroup`


| <!-- --> | <!-- --> |
------------ | -------------
**function** | `p2mPushModel(e:nsvavnnnr)`
**return** | `void`
**args** |
&nbsp; | `index`
&nbsp; | `model`
&nbsp; | `pos`
&nbsp; | `ang`
&nbsp; | `scale`
&nbsp; | `renderinside`
&nbsp; | `renderflat`
&nbsp; | `bodygroup`
&nbsp; | `clips`


| <!-- --> | <!-- --> |
------------ | -------------
**function** | `p2mPushModel(e:nsvavnnr)`
**return** | `void`
**args** |
&nbsp; | `index`
&nbsp; | `model`
&nbsp; | `pos`
&nbsp; | `ang`
&nbsp; | `scale`
&nbsp; | `renderinside`
&nbsp; | `renderflat`
&nbsp; | `clips`


| <!-- --> | <!-- --> |
------------ | -------------
**function** | `p2mPushModel(e:nt)`
**return** | `void`
**args** |
&nbsp; | `index`
&nbsp; | `data`
