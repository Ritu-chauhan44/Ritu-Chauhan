<!doctype html><html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>Ritu Chauhan</title>
<link href="https://fonts.googleapis.com/css2?family=Baloo+2:wght@500;800&display=swap" rel="stylesheet">
<style>
body{margin:0;font-family:'Baloo 2',sans-serif;background:#eaf7e4;color:#1f3d2b}
#hero{height:100vh;position:relative;background:linear-gradient(#8fd3ff,#ffe3ec)}
canvas{display:block;touch-action:pan-y;cursor:grab}
p.hint{position:absolute;bottom:10px;width:100%;text-align:center;margin:0;color:#fff;text-shadow:0 1px 4px #000}
main{max-width:640px;margin:auto;padding:40px 20px;line-height:1.6}a{color:#c2386b;font-weight:800}
</style></head><body>
<div id="hero"><p class="hint">Ghumane ke liye drag karo, pandas ko uchhalne ke liye tap karo</p></div>
<main><h2>Hi, I’m Ritu 👋</h2><p>B.Sc. (3rd year) student and aspiring Data Analyst, learning Python, SQL and Power BI.</p>
<h2>Projects</h2><p><b>Cloud Adoption Analysis</b>: an Excel dashboard comparing cloud adoption across countries.</p><p><b>Employee Analysis</b>: employee data turned into KPIs, charts and insights.</p>
<p><a href="https://github.com/Ritu-chauhan44">See my GitHub</a></p></main>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
const T=THREE,hero=document.getElementById('hero'),scene=new T.Scene(),cam=new T.PerspectiveCamera(45,1,.1,100);
const R=new T.WebGLRenderer({antialias:true,alpha:true});R.setPixelRatio(Math.min(devicePixelRatio,2));R.shadowMap.enabled=true;hero.prepend(R.domElement);
scene.fog=new T.Fog(0xdff0ff,18,40);
scene.add(new T.HemisphereLight(0xffffff,0x6a9a50,.8));
const sun=new T.DirectionalLight(0xfff1d0,.7);sun.position.set(5,9,6);sun.castShadow=true;Object.assign(sun.shadow.camera,{left:-8,right:8,top:8,bottom:-8});sun.shadow.mapSize.set(1024,1024);scene.add(sun);
const M=c=>new T.MeshLambertMaterial({color:c});
const W=M(0xffffff),K=M(0x222228),P=M(0xff9db5),G=new T.SphereGeometry(1,24,18);
function ball(p,m,x,y,z,sx,sy=sx,sz=sx){const o=new T.Mesh(G,m);o.position.set(x,y,z);o.scale.set(sx,sy,sz);o.castShadow=true;p.add(o);return o}
const ground=new T.Mesh(new T.CircleGeometry(30,48),M(0x6cbf4b));ground.rotation.x=-Math.PI/2;ground.receiveShadow=true;scene.add(ground);
// grass
const bg=new T.ConeGeometry(.035,.4,3);bg.translate(0,.2,0);
const grass=new T.InstancedMesh(bg,M(0xffffff),5000),d=new T.Object3D(),col=new T.Color();
for(let i=0;i<5000;i++){const a=Math.random()*6.283,r=Math.sqrt(Math.random())*13;d.position.set(Math.cos(a)*r,0,Math.sin(a)*r);d.rotation.set(Math.random()*.4-.2,a,Math.random()*.4-.2);d.scale.setScalar(.5+Math.random()*.8);d.updateMatrix();grass.setMatrixAt(i,d.matrix);grass.setColorAt(i,col.setHSL(.26+Math.random()*.07,.6,.34+Math.random()*.2))}
scene.add(grass);
// flowers
for(let i=0;i<70;i++){const x=Math.random()*16-8,z=Math.random()*10-4;ball(scene,[W,P,M(0xffd93d)][i%3],x,.25,z,.09,.05,.09)}
// bamboo
for(let i=0;i<14;i++){const x=(i%2?1:-1)*(4+Math.random()*3),z=-2-Math.random()*4,h=3+Math.random()*3;
const s=new T.Mesh(new T.CylinderGeometry(.11,.13,h,8),M(0x7fae3a));s.position.set(x,h/2,z);scene.add(s);
for(let y=.8;y<h;y+=.8)ball(scene,M(0x55802a),x,y,z,.15,.04,.15);
for(let j=0;j<5;j++){const l=ball(scene,M(0x4e9b3b),x+Math.random()-.5,h-j*.3,z,.42,.04,.11);l.rotation.z=Math.random()-.5}}
function panda(x,bow){const g=new T.Group(),head=new T.Group(),arms=[];
ball(g,W,0,.85,0,.72,.78,.65);ball(g,K,0,1.2,0,.67,.28,.61);
for(const s of[-1,1]){ball(g,K,s*.45,.25,.3,.28,.26,.42);ball(g,P,s*.45,.25,.71,.13,.13,.04);
const a=new T.Group();a.position.set(s*.6,1.25,.1);ball(a,K,s*.12,-.28,.12,.2,.45,.2);g.add(a);arms.push(a);
ball(head,K,s*.52,.54,0,.26,.26,.16);ball(head,P,s*.52,.54,.13,.12,.12,.06);
const e=ball(head,K,s*.27,.05,.6,.19,.24,.1);e.rotation.z=s*.6;
ball(head,W,s*.25,.08,.7,.075);ball(head,K,s*.24,.08,.765,.045);ball(head,W,s*.22,.11,.805,.016);
ball(head,P,s*.43,-.2,.57,.12,.07,.05)}
ball(head,W,0,0,0,.72,.66,.65);ball(head,W,0,-.2,.55,.27,.18,.17);ball(head,K,0,-.13,.72,.09,.06,.05);ball(head,P,0,-.29,.7,.07,.045,.04);
if(bow){for(const s of[-1,1])ball(head,M(0xff4f8b),.35+s*.16,.66,.3,.18,.12,.08);ball(head,M(0xd92d6a),.35,.66,.34,.08)}
head.position.y=2;g.add(head);g.position.x=x;g.rotation.y=-x*.22;scene.add(g);return{g,head,arms,jump:0}}
const pandas=[panda(-1.9,true),panda(1.9,false)];
const toy=ball(scene,M(0xff5a5f),0,2,.6,.32);ball(toy,M(0xffd93d),0,0,0,1.02,.25,1.02);
// 3D name: stacked layers give depth
const name=new T.Group();scene.add(name);
function makeName(){const c=document.createElement('canvas');c.width=1400;c.height=260;const x=c.getContext('2d');x.font="800 170px 'Baloo 2',sans-serif";x.textAlign='center';x.textBaseline='middle';
const tex=f=>{x.clearRect(0,0,1400,260);x.fillStyle=f;x.fillText('Ritu Chauhan',700,135);const k=document.createElement('canvas');k.width=1400;k.height=260;k.getContext('2d').drawImage(c,0,0);return new T.CanvasTexture(k)};
const side=tex('#a8275a'),front=tex('#ffffff'),pl=new T.PlaneGeometry(7,1.3);
for(let i=0;i<16;i++){const m=new T.Mesh(pl,new T.MeshBasicMaterial({map:i<15?side:front,transparent:true,alphaTest:.5,fog:false}));m.position.z=i*.018;name.add(m)}}
document.fonts.load("800 170px 'Baloo 2'").then(makeName,makeName);
// butterflies and clouds
const flies=[0xffb703,0xc77dff,0xff6fa5].map((c,i)=>{const g=new T.Group(),w=[-1,1].map(s=>{const p=new T.Group();ball(p,M(c),s*.14,0,0,.14,.015,.11);g.add(p);return p});scene.add(g);return{g,w,i}});
for(const[x,y]of[[-8,6],[7,7],[1,8]])for(let i=0;i<4;i++)ball(scene,W,x+i*.8,y+(i%2)*.3,-9,.8,.55,.5).castShadow=false;
let yaw=0,px=null,moved=0,dist=10;
const el=R.domElement;
el.onpointerdown=e=>{px=e.clientX;moved=0};
addEventListener('pointermove',e=>{if(px===null)return;const dx=e.clientX-px;px=e.clientX;moved+=Math.abs(dx);yaw=Math.max(-1,Math.min(1,yaw-dx*.005))});
addEventListener('pointerup',()=>{if(px!==null&&moved<6)pandas.forEach(p=>p.jump=1);px=null});
addEventListener('pointercancel',()=>px=null);
function size(){const w=hero.clientWidth,h=hero.clientHeight;R.setSize(w,h);cam.aspect=w/h;cam.updateProjectionMatrix();dist=Math.max(10,10.5/cam.aspect)}
addEventListener('resize',size);size();
const still=matchMedia('(prefers-reduced-motion: reduce)').matches;
R.setAnimationLoop(ms=>{const t=still?0:ms/1000;
const u=(t*.55)%2,k=u<1?u:2-u;toy.position.set(-1.15+2.3*k,1.5+Math.sin(k*Math.PI)*1.3,.6);toy.rotation.z=t*3;
pandas.forEach((p,i)=>{const near=i?k:1-k;p.jump=Math.max(0,p.jump-.02);p.g.position.y=Math.sin(p.jump*Math.PI)*1.1;p.head.rotation.z=Math.sin(t*2+i*3)*.12;p.arms[0].rotation.z=-.3-near*1.6*(i?1:.2);p.arms[1].rotation.z=.3+near*1.6*(i?.2:1)});
name.position.set(0,4.2+Math.sin(t*1.5)*.1,0);name.rotation.y=Math.sin(t*.8)*.15;
flies.forEach(f=>{const a=t*.5+f.i*2.1;f.g.position.set(Math.sin(a)*4,2.6+Math.sin(a*3)*.4,Math.cos(a)*2);f.g.rotation.y=a+1.57;f.w.forEach((w,j)=>w.rotation.z=(j?1:-1)*Math.sin(t*14)*.8)});
cam.position.set(Math.sin(yaw)*dist,3.6,Math.cos(yaw)*dist);cam.lookAt(0,2.2,0);R.render(scene,cam)});
</script></body></html>
