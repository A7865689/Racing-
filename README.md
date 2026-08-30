<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport"
      content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">

<title>3D Road Racer</title>

<style>
*{
  box-sizing:border-box;
}

html,body{
  margin:0;
  width:100%;
  height:100%;
  overflow:hidden;
  background:#87ceeb;
  touch-action:none;
  font-family:Arial,sans-serif;
}

canvas{
  display:block;
}

#hud{
  position:fixed;
  top:12px;
  left:15px;
  right:15px;
  z-index:5;
  display:flex;
  justify-content:space-between;
  color:white;
  font-size:18px;
  font-weight:bold;
  text-shadow:2px 2px 4px #000;
  pointer-events:none;
}

#menu{
  position:fixed;
  inset:0;
  z-index:10;
  display:flex;
  flex-direction:column;
  justify-content:center;
  align-items:center;
  background:rgba(0,0,0,.72);
  color:white;
  text-align:center;
}

#menu h1{
  font-size:38px;
  margin:10px;
}

#play{
  padding:15px 45px;
  border:0;
  border-radius:14px;
  background:#16c765;
  color:white;
  font-size:22px;
  font-weight:bold;
}
</style>
</head>

<body>

<div id="hud">
  <span id="score">Score: 0</span>
  <span id="speed">Speed: 0</span>
  <span id="best">Best: 0</span>
</div>

<div id="menu">
  <h1>🏎️ 3D ROAD RACER</h1>
  <p>
    Swipe left/right to steer<br>
    Avoid traffic and collect coins
  </p>
  <button id="play">PLAY</button>
</div>

<script src="https://cdn.jsdelivr.net/npm/three@0.128.0/build/three.min.js"></script>

<script>

let scene;
let camera;
let renderer;

let player;

let traffic=[];
let coins=[];
let buildings=[];
let trees=[];

let running=false;
let score=0;
let best=
Number(localStorage.getItem("roadRacerBest")||0);

let speed=0.45;
let lane=0;

let roadX=0;

let touchStartX=0;


/* =========================
   SCENE
========================= */

scene=new THREE.Scene();

scene.background=
new THREE.Color(0x87ceeb);

scene.fog=
new THREE.Fog(
  0x87ceeb,
  35,
  180
);


/* CAMERA */

camera=
new THREE.PerspectiveCamera(
  65,
  innerWidth/innerHeight,
  .1,
  500
);

camera.position.set(
  0,
  5,
  11
);


/* RENDERER */

renderer=
new THREE.WebGLRenderer({
  antialias:true
});

renderer.setSize(
  innerWidth,
  innerHeight
);

renderer.setPixelRatio(
  Math.min(devicePixelRatio,2)
);

document.body.appendChild(
  renderer.domElement
);


/* LIGHT */

scene.add(
  new THREE.HemisphereLight(
    0xffffff,
    0x555555,
    1.8
  )
);

const sun=
new THREE.DirectionalLight(
  0xffffff,
  1.2
);

sun.position.set(
  10,20,10
);

scene.add(sun);


/* =========================
   ROAD
========================= */

const road=
new THREE.Mesh(
  new THREE.PlaneGeometry(
    14,
    400
  ),
  new THREE.MeshStandardMaterial({
    color:0x303030
  })
);

road.rotation.x=-Math.PI/2;

road.position.z=-170;

scene.add(road);


/* GRASS */

const grass=
new THREE.Mesh(
  new THREE.PlaneGeometry(
    100,
    400
  ),
  new THREE.MeshStandardMaterial({
    color:0x3c9b3c
  })
);

grass.rotation.x=-Math.PI/2;

grass.position.y=-.08;
grass.position.z=-170;

scene.add(grass);


/* ROAD LINES */

for(
  let z=10;
  z>-380;
  z-=8
){

  for(
    const x of [-2.3,2.3]
  ){

    const line=
    new THREE.Mesh(
      new THREE.BoxGeometry(
        .18,
        .03,
        4
      ),
      new THREE.MeshStandardMaterial({
        color:0xffffff
      })
    );

    line.position.set(
      x,
      .03,
      z
    );

    scene.add(line);
  }
}


/* =========================
   PLAYER CAR
========================= */

function createCar(){

  const car=
  new THREE.Group();


  const body=
  new THREE.Mesh(
    new THREE.BoxGeometry(
      1.8,
      .65,
      3.4
    ),
    new THREE.MeshStandardMaterial({
      color:0x1565c0
    })
  );

  body.position.y=.65;

  car.add(body);


  const cabin=
  new THREE.Mesh(
    new THREE.BoxGeometry(
      1.25,
      .65,
      1.5
    ),
    new THREE.MeshStandardMaterial({
      color:0x222222,
      metalness:.2
    })
  );

  cabin.position.set(
    0,
    1.12,
    -.25
  );

  car.add(cabin);


  const bumper=
  new THREE.Mesh(
    new THREE.BoxGeometry(
      1.65,
      .25,
      .2
    ),
    new THREE.MeshStandardMaterial({
      color:0xeeeeee
    })
  );

  bumper.position.set(
    0,
    .48,
    -1.72
  );

  car.add(bumper);


  /* WHEELS */

  for(
    const x of [-.95,.95]
  ){

    for(
      const z of [-1.05,1.05]
    ){

      const wheel=
      new THREE.Mesh(
        new THREE.CylinderGeometry(
          .38,
          .38,
          .22,
          16
        ),
        new THREE.MeshStandardMaterial({
          color:0x111111
        })
      );

      wheel.rotation.z=
        Math.PI/2;

      wheel.position.set(
        x,
        .38,
        z
      );

      car.add(wheel);
    }
  }

  return car;
}


player=createCar();

player.position.set(
  0,
  0,
  5
);

scene.add(player);


/* =========================
   BUILDINGS
========================= */

function createBuilding(x,z){

  const h=
    4+
    Math.random()*10;

  const building=
  new THREE.Mesh(
    new THREE.BoxGeometry(
      4,
      h,
      5
    ),
    new THREE.MeshStandardMaterial({
      color:
        0x555555+
        Math.floor(
          Math.random()*0x555555
        )
    })
  );

  building.position.set(
    x,
    h/2,
    z
  );

  scene.add(building);

  buildings.push(building);
}


for(
  let z=0;
  z>-350;
  z-=18
){

  createBuilding(
    -10-Math.random()*3,
    z
  );

  createBuilding(
    10+Math.random()*3,
    z
  );
}


/* =========================
   TREES
========================= */

function createTree(x,z){

  const tree=
  new THREE.Group();


  const trunk=
  new THREE.Mesh(
    new THREE.CylinderGeometry(
      .18,.25,2,8
    ),
    new THREE.MeshStandardMaterial({
      color:0x704214
    })
  );

  trunk.position.y=1;

  tree.add(trunk);


  const leaves=
  new THREE.Mesh(
    new THREE.SphereGeometry(
      1.15,12,12
    ),
    new THREE.MeshStandardMaterial({
      color:0x168b36
    })
  );

  leaves.position.y=2.2;

  tree.add(leaves);


  tree.position.set(
    x,
    0,
    z
  );

  scene.add(tree);

  trees.push(tree);
}


for(
  let z=5;
  z>-350;
  z-=12
){

  createTree(
    -7-Math.random()*2,
    z
  );

  createTree(
    7+Math.random()*2,
    z
  );
}


/* =========================
   TRAFFIC
========================= */

function createTraffic(){

  const car=
  createCar();

  car.scale.set(
    .85,.85,.85
  );

  const lanes=[
    -3,
    0,
    3
  ];

  car.position.set(
    lanes[
      Math.floor(
        Math.random()*3
      )
    ],
    0,
    -120
  );

  car.children[0]
    .material=
    new THREE.MeshStandardMaterial({
      color:
        Math.random()<
        .5
        ?0xdd2222
        :0xffaa00
    });

  scene.add(car);

  traffic.push(car);
}


/* =========================
   COINS
========================= */

function createCoin(){

  const coin=
  new THREE.Mesh(
    new THREE.TorusGeometry(
      .38,
      .12,
      12,
      24
    ),
    new THREE.MeshStandardMaterial({
      color:0xffd700,
      metalness:.8
    })
  );

  const lanes=[
    -3,
    0,
    3
  ];

  coin.position.set(
    lanes[
      Math.floor(
        Math.random()*3
      )
    ],
    1,
    -100
  );

  scene.add(coin);

  coins.push(coin);
}


/* =========================
   COLLISION
========================= */

function checkCollision(){

  const playerBox=
  new THREE.Box3()
  .setFromObject(player);


  for(
    const car of traffic
  ){

    const box=
    new THREE.Box3()
    .setFromObject(car);

    if(
      playerBox.intersectsBox(box)
    ){

      gameOver();
      return;
    }
  }


  for(
    let i=coins.length-1;
    i>=0;
    i--
  ){

    const coin=coins[i];

    const box=
    new THREE.Box3()
    .setFromObject(coin);

    if(
      playerBox.intersectsBox(box)
    ){

      score+=10;

      scene.remove(coin);

      coins.splice(i,1);
    }
  }
}


/* =========================
   GAME OVER
========================= */

function gameOver(){

  running=false;

  const finalScore=
    Math.floor(score);

  if(finalScore>best){

    best=finalScore;

    localStorage.setItem(
      "roadRacerBest",
      best
    );
  }


  document.getElementById(
    "menu"
  ).style.display="flex";

  document.querySelector(
    "#menu h1"
  ).innerText=
    "💥 GAME OVER";

  document.querySelector(
    "#menu p"
  ).innerHTML=
    "Score: "+
    finalScore+
    "<br>Best: "+
    best;

  document.getElementById(
    "play"
  ).innerText=
    "PLAY AGAIN";
}


/* =========================
   START
========================= */

function startGame(){

  running=true;

  score=0;

  speed=.45;

  lane=0;

  player.position.x=0;

  traffic.forEach(
    x=>scene.remove(x)
  );

  coins.forEach(
    x=>scene.remove(x)
  );

  traffic=[];
  coins=[];

  document.getElementById(
    "menu"
  ).style.display="none";
}


/* =========================
   SWIPE CONTROL
========================= */

renderer.domElement.addEventListener(
  "touchstart",
  e=>{

    touchStartX=
      e.touches[0].clientX;
  },
  {passive:true}
);


renderer.domElement.addEventListener(
  "touchend",
  e=>{

    const endX=
      e.changedTouches[0].clientX;

    const dx=
      endX-touchStartX;


    if(
      Math.abs(dx)<35
    )
      return;


    if(dx>0){

      lane=
        Math.min(
          1,
          lane+.5
        );

    }else{

      lane=
        Math.max(
          -1,
          lane-.5
        );
    }
  },
  {passive:true}
);


/* =========================
   KEYBOARD
========================= */

document.addEventListener(
  "keydown",
  e=>{

    if(e.key==="ArrowLeft")
      lane=
        Math.max(
          -1,
          lane-1
        );

    if(e.key==="ArrowRight")
      lane=
        Math.min(
          1,
          lane+1
        );
  }
);


/* =========================
   LOOP
========================= */

let last=
performance.now();

let trafficTimer=0;
let coinTimer=0;


function animate(time){

  requestAnimationFrame(
    animate
  );

  const dt=
    Math.min(
      (time-last)/1000,
      .05
    );

  last=time;


  if(running){

    score+=dt*5;

    speed+=dt*.01;


    trafficTimer+=dt;
    coinTimer+=dt;


    if(
      trafficTimer>1.4
    ){

      trafficTimer=0;

      createTraffic();
    }


    if(
      coinTimer>.8
    ){

      coinTimer=0;

      createCoin();
    }


    /* PLAYER */

    const targetX=
      lane*3;

    player.position.x +=
      (
        targetX-
        player.position.x
      )*.12;


    /* TRAFFIC */

    for(
      let i=traffic.length-1;
      i>=0;
      i--
    ){

      const car=
        traffic[i];

      car.position.z+=
        speed;

      if(
        car.position.z>20
      ){

        scene.remove(car);

        traffic.splice(i,1);
      }
    }


    /* COINS */

    for(
      let i=coins.length-1;
      i>=0;
      i--
    ){

      const coin=
        coins[i];

      coin.position.z+=
        speed;

      coin.rotation.y+=.08;

      if(
        coin.position.z>20
      ){

        scene.remove(coin);

        coins.splice(i,1);
      }
    }


    checkCollision();


    /* CAMERA */

    camera.position.x +=
      (
        player.position.x-
        camera.position.x
      )*.08;

    camera.lookAt(
      player.position.x,
      1,
      -20
    );


    document.getElementById(
      "score"
    ).innerText=
      "Score: "+
      Math.floor(score);

    document.getElementById(
      "speed"
    ).innerText=
      "Speed: "+
      Math.floor(speed*100);

    document.getElementById(
      "best"
    ).innerText=
      "Best: "+best;
  }


  renderer.render(
    scene,
    camera
  );
}


document.getElementById(
  "play"
).onclick=
startGame;


addEventListener(
  "resize",
  ()=>{

    camera.aspect=
      innerWidth/innerHeight;

    camera.updateProjectionMatrix();

    renderer.setSize(
      innerWidth,
      innerHeight
    );
  }
);


requestAnimationFrame(
  animate
);

</script>

</body>
</html>
