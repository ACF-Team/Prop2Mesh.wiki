If you don't want to rewrite your old e2m scripts, you can overload the functions in e2 to automatically use index 1

```
function void entity:p2mPushModel(MODEL:string,POS:vector,ANG:angle) {
    This:p2mPushModel(1,MODEL,POS,ANG)
}


function void entity:p2mPushModel(MODEL:string,POS:vector,ANG:angle,RENDERINSIDE,RENDERFLAT) {
    This:p2mPushModel(1,MODEL,POS,ANG,RENDERINSIDE,RENDERFLAT)
}


function void entity:p2mPushModel(MODEL:string,POS:vector,ANG:angle,RENDERINSIDE,RENDERFLAT,BODYGROUP) {
    This:p2mPushModel(1,MODEL,POS,ANG,RENDERINSIDE,RENDERFLAT,BODYGROUP)
}


function void entity:p2mPushModel(MODEL:string,POS:vector,ANG:angle,RENDERINSIDE,RENDERFLAT,BODYGROUP,CLIPS:array) {
    This:p2mPushModel(1,MODEL,POS,ANG,RENDERINSIDE,RENDERFLAT,BODYGROUP,CLIPS)
}


function void entity:p2mPushModel(MODEL:string,POS:vector,ANG:angle,RENDERINSIDE,RENDERFLAT,CLIPS:array) {
    This:p2mPushModel(1,MODEL,POS,ANG,RENDERINSIDE,RENDERFLAT,CLIPS)
}


function void entity:p2mPushModel(MODEL:string,POS:vector,ANG:angle,SCALE:vector) {
    This:p2mPushModel(1,MODEL,POS,ANG,SCALE)
}


function void entity:p2mPushModel(MODEL:string,POS:vector,ANG:angle,SCALE:vector,RENDERINSIDE,RENDERFLAT) {
    This:p2mPushModel(1,MODEL,POS,ANG,SCALE,RENDERINSIDE,RENDERFLAT)
}


function void entity:p2mPushModel(MODEL:string,POS:vector,ANG:angle,SCALE:vector,RENDERINSIDE,RENDERFLAT,BODYGROUP) {
    This:p2mPushModel(1,MODEL,POS,ANG,SCALE,RENDERINSIDE,RENDERFLAT,BODYGROUP)
}


function void entity:p2mPushModel(MODEL:string,POS:vector,ANG:angle,SCALE:vector,RENDERINSIDE,RENDERFLAT,BODYGROUP,CLIPS:array) {
    This:p2mPushModel(1,MODEL,POS,ANG,SCALE,RENDERINSIDE,RENDERFLAT,BODYGROUP,CLIPS)
}


function void entity:p2mPushModel(MODEL:string,POS:vector,ANG:angle,SCALE:vector,RENDERINSIDE,RENDERFLAT,CLIPS:array) {
    This:p2mPushModel(1,MODEL,POS,ANG,SCALE,RENDERINSIDE,RENDERFLAT,CLIPS)
}


function void entity:p2mPushModel(DATA:table) {
    This:p2mPushModel(1,DATA)
}
```