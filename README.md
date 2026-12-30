<!doctype html>
<html lang="ja">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>白い迷路</title>
<meta name="claude:search" content="白い部屋を扉で進む3D迷路。扉をクリックして次の部屋へ移動し、ドラッグで視点回転、ホイールやピンチでズームする。三つの扉のうち一つは最初の扉に戻る。全30分岐。">
<style>
:root{box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
html,body{margin:0;height:100%;overflow:hidden;background:#dcdddf}
canvas{display:block;touch-action:none}
#veil{position:fixed;inset:0;background:#fff;opacity:0;pointer-events:none;transition:opacity .28s}
#goal{position:fixed;inset:0;display:none;place-content:center;justify-items:center;gap:24px;background:#fff;color:#333;font:28px system-ui,sans-serif}
#goal button{font:16px system-ui,sans-serif;padding:10px 20px;background:#fff;border:1px solid #999;color:#333;cursor:pointer}
</style>
</head>
<body>
<div id="veil"></div>
<div id="goal">ゴール<button id="again">最初から</button></div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
const N=30;
const renderer=new THREE.WebGLRenderer({antialias:true});
renderer.setPixelRatio(Math.min(devicePixelRatio,2));
document.body.prepend(renderer.domElement);
const scene=new THREE.Scene();
const camera=new THREE.PerspectiveCamera(70,1,.1,50);
camera.rotation.order='YXZ';
camera.position.set(0,1.6,2.6);

const mat=c=>new THREE.MeshBasicMaterial({color:c});
function box(w,h,d,c,x,y,z,parent){
  const g=new THREE.BoxGeometry(w,h,d);
  const m=new THREE.Mesh(g,mat(c));
  m.position.set(x,y,z);
  (parent||scene).add(m);
  return m;
}
function plane(w,h,c,x,y,z,rx,ry){
  const m=new THREE.Mesh(new THREE.PlaneGeometry(w,h),mat(c));
  m.position.set(x,y,z);m.rotation.set(rx,ry,0);scene.add(m);
}
const P=Math.PI;
plane(7,7,0xd4d5d8,0,0,0,-P/2,0);      // 床
plane(7,7,0xfbfbfc,0,3.6,0,P/2,0);     // 天井
plane(7,3.6,0xeeeff1,0,1.8,-3.5,0,0);  // 正面
plane(7,3.6,0xe6e7ea,-3.5,1.8,0,0,P/2);
plane(7,3.6,0xe2e3e6,3.5,1.8,0,0,-P/2);
plane(7,3.6,0xeaebed,0,1.8,3.5,0,P);
// 角の稜線
const edges=new THREE.LineSegments(new THREE.EdgesGeometry(new THREE.BoxGeometry(7,3.6,7)),new THREE.LineBasicMaterial({color:0xbfc1c5}));
edges.position.y=1.8;scene.add(edges);

const doors=[];
function makeDoor(x){
  const group=new THREE.Group();group.position.set(x,0,-3.49);scene.add(group);
  box(1.3,2.4,.02,0xa9abb0,0,1.2,0,group);            // 開口の奥
  box(.09,2.49,.14,0xf7f7f8,-.695,1.245,.06,group);   // 枠
  box(.09,2.49,.14,0xd9dadd,.695,1.245,.06,group);
  box(1.3,.09,.14,0xfdfdfd,0,2.445,.06,group);
  const hinge=new THREE.Group();hinge.position.set(-.64,0,.05);group.add(hinge);
  const leaf=box(1.28,2.38,.06,0xf4f4f6,.64,1.19,0,hinge);
  box(1.28,.025,.005,0xcfd0d4,.64,.012,.033,hinge);
  box(.02,2.38,.005,0xd3d4d8,1.27,1.19,.033,hinge);
  box(.05,.16,.05,0xb4b6bb,1.12,1.1,.055,hinge);      // 取っ手
  const d={group,hinge,leaf,type:null};
  leaf.userData.door=d;doors.push(d);return d;
}
[-2,0,2].forEach(makeDoor);

// 有名な順(目安)。英語版ウィキペディアの記事の代表画像を使う
const ART=['Mona Lisa','The Starry Night','The Last Supper (Leonardo)','The Scream','Girl with a Pearl Earring',
'The Great Wave off Kanagawa','The Birth of Venus','The Night Watch','The Kiss (Klimt)','Liberty Leading the People',
'Las Meninas','Impression, Sunrise','A Sunday Afternoon on the Island of La Grande Jatte','Fine Wind, Clear Morning','Napoleon Crossing the Alps',
'The Milkmaid (Vermeer)','Wanderer above the Sea of Fog','Primavera (Botticelli)','Café Terrace at Night','The Gleaners',
'Arnolfini Portrait','Bal du moulin de la Galette','The Raft of the Medusa','Ophelia (painting)','The Tower of Babel (Bruegel)',
'Woman with a Parasol – Madame Monet and Her Son','The Fighting Temeraire','The Hunters in the Snow','The Swing (Fragonard)','The Sleeping Gypsy'];
const loader=new THREE.TextureLoader(),cache=[];
loader.setCrossOrigin('anonymous');
function load(i){
  return cache[i]||(cache[i]=fetch('https://en.wikipedia.org/w/api.php?action=query&format=json&origin=*&redirects=1&prop=pageimages&piprop=thumbnail&pithumbsize=960&titles='+encodeURIComponent(ART[i]))
    .then(r=>r.json())
    .then(j=>new Promise((ok,ng)=>loader.load(Object.values(j.query.pages)[0].thumbnail.source,ok,undefined,ng)))
    .catch(e=>{cache[i]=null;throw e}));
}
// 左右の壁の額
const frames=[-1,1].map(s=>{
  const g=new THREE.Group();g.position.set(s*3.46,1.8,0);g.rotation.y=-s*Math.PI/2;g.visible=false;scene.add(g);
  const rim=box(1,1,.05,0xc9cacd,0,0,0,g);
  const pic=new THREE.Mesh(new THREE.PlaneGeometry(1,1),mat(0xffffff));
  pic.position.z=.03;g.add(pic);
  return {g,rim,pic};
});
function hang(n){
  frames.forEach(f=>f.g.visible=false);
  if(n<1)return;
  if(n<N)load(n).catch(()=>{});
  load(n-1).then(t=>{
    if(level!==n)return;
    const r=t.image.width/t.image.height,w=Math.min(3.4,2.2*r),h=w/r;
    frames.forEach(f=>{
      f.pic.material.map=t;f.pic.material.needsUpdate=true;
      f.pic.scale.set(w,h,1);f.rim.scale.set(w+.12,h+.12,1);f.g.visible=true;
    });
  }).catch(()=>{});
}

// level 0 = 最初の部屋(扉1つ)。level 1〜30 = 三扉の部屋
let maze,level,busy=false;
function newMaze(){
  maze=Array.from({length:N},()=>{
    const back=Math.random()*3|0;
    return [0,1,2].map(i=>i===back?'back':'next');
  });
}
// 足跡: trail[部屋][扉]=選んだ回数。クリアするまで残る
let trail=[],last=[];
const prints=new THREE.Group();scene.add(prints);
const sole=new THREE.CircleGeometry(1,20);
const shades=[0x9a9da3,0x7f8288,0x666970,0x3f4248].map(mat);
function step(x,z,a,m){
  const g=new THREE.Group();g.position.set(x,.006,z);g.rotation.y=a;prints.add(g);
  [[0,-.05,.065,.1],[0,.11,.048,.055]].forEach(([px,pz,w,h])=>{
    const c=new THREE.Mesh(sole,m);c.rotation.x=-Math.PI/2;c.position.set(px,0,pz);c.scale.set(w,h,1);g.add(c);
  });
}
function footprints(){
  prints.clear();
  (trail[level]||[]).forEach((n,i)=>{
    if(!n)return;
    const m=shades[last[level]===i?3:Math.min(n-1,2)];
    const x1=(i-1)*2,z1=-3.1,z0=2.2,dx=x1,dz=z1-z0,len=Math.hypot(dx,dz);
    const a=Math.atan2(-dx,-dz),count=Math.floor(len/.42);
    for(let k=0;k<=count;k++){
      const t=k/count,side=k%2?.11:-.11;
      step(dx*t-dz/len*side,z0+dz*t+dx/len*side,a,m);
    }
  });
}
function show(){
  doors.forEach((d,i)=>{
    d.hinge.rotation.y=0;
    d.leaf.material.color.set(0xf4f4f6);
    d.group.visible=level>0||i===1;
    d.type=level===0?'next':maze[level-1][i];
  });
  hang(level);
  footprints();
  camera.position.set(0,1.6,2.6);
  yaw=0;pitch=0;camera.fov=baseFov();resize(false);
}
let yaw=0,pitch=0;
const baseFov=()=>innerWidth<innerHeight?92:68;
function resize(reset=true){
  const h=document.body.clientHeight;
  renderer.setSize(innerWidth,h);
  camera.aspect=innerWidth/h;
  if(reset)camera.fov=baseFov();
  camera.updateProjectionMatrix();
}
addEventListener('resize',()=>resize());
const zoom=f=>{camera.fov=Math.max(25,Math.min(100,camera.fov*f));camera.updateProjectionMatrix()};

const ray=new THREE.Raycaster(),pts=new Map();
let moved=0,hover=null;
function pick(e){
  const r=renderer.domElement.getBoundingClientRect();
  ray.setFromCamera({x:(e.clientX-r.left)/r.width*2-1,y:-(e.clientY-r.top)/r.height*2+1},camera);
  const hit=ray.intersectObjects(doors.filter(d=>d.group.visible).map(d=>d.leaf))[0];
  return hit?hit.object.userData.door:null;
}
const cv=renderer.domElement;
cv.addEventListener('pointerdown',e=>{
  cv.setPointerCapture(e.pointerId);
  if(!pts.size)moved=0;else moved=99;
  pts.set(e.pointerId,{x:e.clientX,y:e.clientY});
});
cv.addEventListener('pointermove',e=>{
  const p=pts.get(e.pointerId);
  if(!p){
    const d=busy?null:pick(e);
    if(hover&&hover!==d)hover.leaf.material.color.set(0xf4f4f6);
    hover=d;if(d)d.leaf.material.color.set(0xffffff);
    cv.style.cursor=d?'pointer':'grab';return;
  }
  const dx=e.clientX-p.x,dy=e.clientY-p.y;
  if(pts.size===2){
    const o=[...pts].find(([id])=>id!==e.pointerId)[1];
    const a=Math.hypot(p.x-o.x,p.y-o.y),b=Math.hypot(e.clientX-o.x,e.clientY-o.y);
    if(b>0)zoom(a/b);
  }else if(!busy){
    moved+=Math.abs(dx)+Math.abs(dy);
    const s=camera.fov/600;
    yaw+=dx*s*P/180*2.2;
    pitch=Math.max(-1.2,Math.min(1.2,pitch+dy*s*P/180*2.2));
  }
  p.x=e.clientX;p.y=e.clientY;
});
cv.addEventListener('pointerup',e=>{
  pts.delete(e.pointerId);
  if(!pts.size&&moved<8&&!busy){const d=pick(e);if(d)enter(d)}
});
cv.addEventListener('pointercancel',e=>pts.delete(e.pointerId));
cv.addEventListener('wheel',e=>{e.preventDefault();zoom(Math.exp(e.deltaY*.001))},{passive:false});
addEventListener('keydown',e=>{
  if(busy)return;
  if(e.key==='ArrowLeft')yaw+=.12;
  if(e.key==='ArrowRight')yaw-=.12;
  if(e.key==='+')zoom(.9);
  if(e.key==='-')zoom(1.1);
  const i=['1','2','3'].indexOf(e.key);
  if(i>=0&&doors[i].group.visible)enter(doors[i]);
});

const veil=document.getElementById('veil'),goal=document.getElementById('goal');
let anim=null;
function enter(d){
  busy=true;
  const i=doors.indexOf(d);
  (trail[level]||(trail[level]=[0,0,0]))[i]++;last[level]=i;
  anim={d,t:performance.now(),from:camera.position.clone(),yaw:Math.atan2(Math.sin(yaw),Math.cos(yaw)),pitch,done:false};
}
function arrive(d){
  if(d.type==='back'){level=0;newMaze()}
  else level++;
  if(level>N)goal.style.display='grid';
  else{show();busy=false}
  veil.style.opacity=0;
}
document.getElementById('again').onclick=()=>{goal.style.display='none';trail=[];last=[];newMaze();level=0;show();busy=false};

renderer.setAnimationLoop(now=>{
  if(anim){
    const k=Math.min(1,(now-anim.t)/900),s=k*k*(3-2*k);
    anim.d.hinge.rotation.y=Math.min(1,k*1.8)*1.7;
    camera.position.lerpVectors(anim.from,new THREE.Vector3(anim.d.group.position.x,1.5,-2.3),s);
    yaw=anim.yaw*(1-s);pitch=anim.pitch*(1-s);
    if(k>.65)veil.style.opacity=1;
    if(k===1){const d=anim.d;anim=null;setTimeout(()=>arrive(d),80)}
  }
  camera.rotation.set(pitch,yaw,0);
  renderer.render(scene,camera);
});
newMaze();level=0;resize();show();
</script>
</body>
</html>
