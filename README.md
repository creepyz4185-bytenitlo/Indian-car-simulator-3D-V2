
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>Indian Car Simulator 3D</title>
<style>
*{box-sizing:border-box}
body{margin:0;overflow:hidden;background:#87ceeb;font-family:Arial;color:white}
canvas{display:block}
#gameTitle{position:absolute;top:10px;left:12px;font-size:19px;font-weight:bold;text-shadow:2px 2px 4px #000}
#speed{position:absolute;top:42px;left:12px;background:#0009;padding:10px;border-radius:8px}
.controls{position:absolute;bottom:15px;width:100%;display:flex;justify-content:space-between;align-items:end;padding:0 15px;pointer-events:none}
.group{display:flex;gap:10px;align-items:end;pointer-events:auto}
button{border:2px solid #ffffff88;background:#111b;color:white;border-radius:50%;width:65px;height:65px;font-size:15px;font-weight:bold;touch-action:none}
button:active{background:#e65b18}
.small{width:48px;height:48px}
#gear{position:absolute;right:15px;top:15px;background:#000a;padding:8px;border-radius:8px}
#gear button{width:38px;height:38px}
#camera{position:absolute;right:15px;bottom:100px;border-radius:8px;width:75px;height:42px}
#hint{position:absolute;top:10px;right:110px;font-size:11px;text-shadow:1px 1px 3px black}
@media(orientation:portrait){
#rotate{display:flex}
}
#rotate{display:none;position:absolute;inset:0;background:#111;z-index:10;align-items:center;justify-content:center;text-align:center;font-size:22px}
</style>
</head>
<body>
<div id="rotate">📱 Phone ko Landscape mode mein ghumao</div>
<div id="gameTitle">INDIAN CAR SIMULATOR 3D</div>
<div id="speed">Speed: <span id="speedValue">0</span> km/h</div>
<div id="hint">Indian Highway • Free Drive</div>
<div id="gear">
<button id="up">+</button>
<span id="gearText">D</span>
<button id="down">−</button>
</div>
<button id="camera">CAMERA</button>

<div class="controls">
 <div class="group">
  <button id="left">◀</button>
  <button id="right">▶</button>
 </div>
 <div class="group">
  <button id="brake">BRAKE</button>
  <button id="accelerator">GO</button>
 </div>
</div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
const scene=new THREE.Scene();
scene.background=new THREE.Color(0x87ceeb);
scene.fog=new THREE.Fog(0x87ceeb,70,260);

const camera=new THREE.PerspectiveCamera(65,innerWidth/innerHeight,.1,500);
const renderer=new THREE.WebGLRenderer({antialias:true});
renderer.setSize(innerWidth,innerHeight);
renderer.setPixelRatio(Math.min(devicePixelRatio,2));
renderer.shadowMap.enabled=true;
document.body.appendChild(renderer.domElement);

scene.add(new THREE.HemisphereLight(0xffffff,0x557744,2));
const sun=new THREE.DirectionalLight(0xffffff,2);
sun.position.set(-30,60,30);
sun.castShadow=true;
scene.add(sun);

function material(color){return new THREE.MeshStandardMaterial({color,roughness:.8})}
const green=material(0x438b39);
const roadMat=material(0x303238);
const white=material(0xffffff);
const yellow=material(0xffcc22);

const ground=new THREE.Mesh(new THREE.PlaneGeometry(500,500),green);
ground.rotation.x=-Math.PI/2;
ground.position.y=-.12;
scene.add(ground);

const road=new THREE.Mesh(new THREE.PlaneGeometry(14,500),roadMat);
road.rotation.x=-Math.PI/2;
road.position.y=0;
scene.add(road);

// Road edges and lane markings
for(let x of [-6.8,6.8]){
 const edge=new THREE.Mesh(new THREE.BoxGeometry(.15,.04,500),white);
 edge.position.set(x,.04,0);scene.add(edge);
}
const lines=[];
for(let z=-240;z<250;z+=12){
 const line=new THREE.Mesh(new THREE.BoxGeometry(.16,.04,5),yellow);
 line.position.set(0,.05,z);scene.add(line);lines.push(line);
}

// Trees
function tree(x,z){
 const trunk=new THREE.Mesh(new THREE.CylinderGeometry(.2,.3,2,7),material(0x704323));
 trunk.position.set(x,1,z);scene.add(trunk);
 const leaves=new THREE.Mesh(new THREE.ConeGeometry(1.5,3,8),material(0x17652b));
 leaves.position.set(x,3,z);scene.add(leaves);
}
for(let z=-240;z<250;z+=12){
 tree(-11-Math.random()*5,z);
 tree(11+Math.random()*5,z-5);
}

// Buildings
function building(x,z){
 const h=5+Math.random()*12;
 const b=new THREE.Mesh(new THREE.BoxGeometry(5,h,6),
 material([0xd4a77a,0xc8c8c8,0xe0c28c][Math.floor(Math.random()*3)]));
 b.position.set(x,h/2,z);scene.add(b);
}
for(let z=-220;z<230;z+=25){
 building(-22,z);building(22,z+10);
}

// Car body
const car=new THREE.Group();
scene.add(car);

const body=new THREE.Mesh(new THREE.BoxGeometry(2.2,.7,4.3),material(0xd52a18));
body.position.y=.85;car.add(body);

const cabin=new THREE.Mesh(new THREE.BoxGeometry(1.8,.85,2.1),
new THREE.MeshStandardMaterial({color:0x222f3d,metalness:.3,roughness:.2}));
cabin.position.set(0,1.55,-.2);car.add(cabin);

const roof=new THREE.Mesh(new THREE.BoxGeometry(1.85,.12,2.1),material(0xb51c12));
roof.position.set(0,2,-.2);car.add(roof);

const wheels=[];
for(let x of [-1.12,1.12]){
 for(let z of [-1.35,1.35]){
  const w=new THREE.Mesh(new THREE.CylinderGeometry(.42,.42,.25,16),material(0x151515));
  w.rotation.z=Math.PI/2;w.position.set(x,.45,z);car.add(w);wheels.push(w);
 }
}
for(let x of [-.7,.7]){
 const lamp=new THREE.Mesh(new THREE.BoxGeometry(.4,.2,.08),material(0xffffbb));
 lamp.position.set(x,.95,2.18);car.add(lamp);
}
car.position.set(0,0,0);

// Traffic cars
const traffic=[];
function makeTraffic(z,lane,color){
 const group=new THREE.Group();
 const b=new THREE.Mesh(new THREE.BoxGeometry(1.8,.7,3.5),material(color));
 b.position.y=.8;group.add(b);
 const top=new THREE.Mesh(new THREE.BoxGeometry(1.5,.6,1.5),material(0x263746));
 top.position.y=1.4;group.add(top);
 group.position.set(lane,0,z);scene.add(group);
 traffic.push(group);
}
makeTraffic(-35,-3,0xeeeeee);
makeTraffic(-75,3,0x2255aa);
makeTraffic(-120,-3,0xffcc00);
makeTraffic(-165,3,0x228833);

let speed=0,steer=0,gear=1,cameraMode=0;
let gas=false,braking=false,left=false,right=false;
const gearNames=["R","N","D"];
function updateGear(){document.getElementById("gearText").textContent=gearNames[gear]}
document.getElementById("up").onclick=()=>{gear=Math.min(2,gear+1);updateGear()};
document.getElementById("down").onclick=()=>{gear=Math.max(0,gear-1);updateGear()};

function hold(id,onStart,onEnd){
 const el=document.getElementById(id);
 el.addEventListener("pointerdown",e=>{e.preventDefault();onStart()});
 ["pointerup","pointerleave","pointercancel"].forEach(ev=>el.addEventListener(ev,e=>{onEnd()}));
}
hold("accelerator",()=>gas=true,()=>gas=false);
hold("brake",()=>braking=true,()=>braking=false);
hold("left",()=>left=true,()=>left=false);
hold("right",()=>right=true,()=>right=false);

document.getElementById("camera").onclick=()=>cameraMode=(cameraMode+1)%3;

let last=performance.now();
function animate(now){
 requestAnimationFrame(animate);
 const dt=Math.min((now-last)/1000,.05);last=now;

 if(gas&&gear===2)speed+=12*dt;
 if(gas&&gear===0)speed-=8*dt;
 if(braking)speed*=Math.pow(.02,dt);
 if(!gas&&!braking)speed*=Math.pow(.65,dt);
 speed=Math.max(-25,Math.min(140,speed));

 if(left)steer=Math.max(-1,steer-2*dt);
 else if(right)steer=Math.min(1,steer+2*dt);
 else steer*=Math.pow(.05,dt);

 car.position.x+=steer*speed*.012;
 car.position.x=Math.max(-5,Math.min(5,car.position.x));
 car.rotation.y=-steer*.22;
 car.position.z-=speed*dt*.12;

 wheels.forEach(w=>w.rotation.x+=speed*dt*.1);

 // Move road markings to create endless highway
 lines.forEach(line=>{
  line.position.z+=speed*dt*.12;
  if(line.position.z>20)line.position.z-=492;
 });

 traffic.forEach(t=>{
  t.position.z+=speed*dt*.12+dt*3;
  if(t.position.z>15)t.position.z=-200-Math.random()*40;
 });

 // Camera views
 if(cameraMode===0){
  camera.position.lerp(new THREE.Vector3(car.position.x,6,car.position.z+11),.08);
  camera.lookAt(car.position.x,1,car.position.z-5);
 }else if(cameraMode===1){
  camera.position.set(car.position.x,2.4,car.position.z+0.2);
  camera.lookAt(car.position.x,1.5,car.position.z-12);
 }else{
  camera.position.lerp(new THREE.Vector3(car.position.x+8,5,car.position.z+9),.08);
  camera.lookAt(car.position);
 }

 document.getElementById("speedValue").textContent=Math.round(Math.abs(speed));
 renderer.render(scene,camera);
}
requestAnimationFrame(animate);

function resize(){
 camera.aspect=innerWidth/innerHeight;
 camera.updateProjectionMatrix();
 renderer.setSize(innerWidth,innerHeight);
}
addEventListener("resize",resize);
</script>
</body>
</html>
