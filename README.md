<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Simulasi Elektroplating 3D Interaktif</title>
<style>
  * { box-sizing: border-box; }
  body {
    margin: 0;
    font-family: system-ui, Arial, sans-serif;
    background: #0b1220;
    color: #e8eef7;
    overflow: hidden;
  }
  #scene {
    position: fixed;
    inset: 0;
  }
  .panel {
    position: fixed;
    top: 16px;
    left: 16px;
    width: 330px;
    max-height: calc(100vh - 32px);
    overflow: auto;
    background: rgba(15, 23, 42, .88);
    border: 1px solid rgba(148, 163, 184, .25);
    border-radius: 14px;
    padding: 16px;
    backdrop-filter: blur(8px);
    z-index: 10;
  }
  h1 { font-size: 18px; margin: 0 0 4px; }
  p.desc { font-size: 12px; color: #9fb0c8; margin: 0 0 14px; }
  label { display: block; font-size: 12px; margin: 10px 0 5px; color: #b9c7d8; }
  select, input[type="range"] {
    width: 100%;
    padding: 8px;
    border-radius: 8px;
    border: 1px solid #334155;
    background: #0f172a;
    color: #e8eef7;
  }
  .row { display: flex; gap: 8px; margin-top: 12px; }
  button {
    flex: 1;
    padding: 10px;
    border: 0;
    border-radius: 8px;
    font-weight: 700;
    cursor: pointer;
  }
  #startBtn { background: #22c55e; color: #052e16; }
  #pauseBtn { background: #f59e0b; color: #452c03; }
  #resetBtn { background: #ef4444; color: #450a0a; }
  .info {
    margin-top: 14px;
    font-size: 12px;
    line-height: 1.45;
    background: rgba(30, 41, 59, .7);
    border-radius: 10px;
    padding: 10px;
  }
  .legend {
    display: flex;
    align-items: center;
    gap: 7px;
    margin-top: 6px;
    font-size: 11px;
    color: #cbd5e1;
  }
  .dot { width: 11px; height: 11px; border-radius: 50%; }
  .progress {
    height: 8px;
    background: #1e293b;
    border-radius: 99px;
    overflow: hidden;
    margin-top: 8px;
  }
  .progress > div {
    height: 100%;
    width: 0%;
    background: linear-gradient(90deg, #38bdf8, #a78bfa);
  }
  .credit {
    margin-top: 12px;
    font-size: 10px;
    color: #64748b;
  }
</style>
</head>
<body>

<div id="scene"></div>

<div class="panel">
  <h1>Simulasi Elektroplating 3D</h1>
  <p class="desc">Pilih benda yang akan dilapisi, logam pelapis, dan interval waktu percobaan.</p>

  <label for="scenario">Skenario percobaan</label>
  <select id="scenario">
    <option value="gold_nail">Paku dilapisi emas</option>
    <option value="copper_spoon">Sendok dilapisi tembaga</option>
  </select>

  <label for="anode">Anoda (+)</label>
  <select id="anode">
    <option value="gold">Emas (Au)</option>
    <option value="copper">Tembaga (Cu)</option>
  </select>

  <label for="cathode">Katoda (-)</label>
  <select id="cathode">
    <option value="nail">Paku besi</option>
    <option value="spoon">Sendok logam</option>
  </select>

  <label for="interval">Interval waktu: <span id="intervalValue">2.0</span> detik</label>
  <input id="interval" type="range" min="0.2" max="5" step="0.1" value="2" />

  <label for="speed">Kecepatan simulasi: <span id="speedValue">1.0x</span></label>
  <input id="speed" type="range" min="0.2" max="3" step="0.1" value="1" />

  <div class="row">
    <button id="startBtn">Mulai</button>
    <button id="pauseBtn">Jeda</button>
    <button id="resetBtn">Reset</button>
  </div>

  <div class="info" id="info"></div>

  <div class="progress"><div id="progressBar"></div></div>

  <div class="legend">
    <span class="dot" style="background:#ffd54a"></span> Ion emas / tembaga
  </div>
  <div class="legend">
    <span class="dot" style="background:#60a5fa"></span> Arah arus listrik
  </div>

  <div class="credit">
    Catatan: animasi ini bersifat edukatif dan menyederhanakan reaksi elektrokimia.
  </div>
</div>

<script type="importmap">
{
  "imports": {
    "three": "https://cdn.jsdelivr.net/npm/three@0.187.0/build/three.module.js",
    "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.187.0/examples/jsm/"
  }
}
</script>

<script type="module">
import * as THREE from "three";
import { OrbitControls } from "three/addons/controls/OrbitControls.js";

const scene = new THREE.Scene();
scene.background = new THREE.Color(0x0b1220);
scene.fog = new THREE.Fog(0x0b1220, 16, 38);

const camera = new THREE.PerspectiveCamera(
  50,
  window.innerWidth / window.innerHeight,
  0.1,
  100
);
camera.position.set(7, 5.5, 10);

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
renderer.shadowMap.enabled = true;
document.getElementById("scene").appendChild(renderer.domElement);

const controls = new OrbitControls(camera, renderer.domElement);
controls.enableDamping = true;
controls.target.set(0, 1.4, 0);
controls.maxPolarAngle = Math.PI * 0.49;

scene.add(new THREE.AmbientLight(0xffffff, 0.55));

const keyLight = new THREE.DirectionalLight(0xffffff, 1.15);
keyLight.position.set(6, 9, 6);
keyLight.castShadow = true;
keyLight.shadow.mapSize.set(1024, 1024);
scene.add(keyLight);

const blueLight = new THREE.PointLight(0x38bdf8, 18, 20);
blueLight.position.set(-4, 4, 3);
scene.add(blueLight);

const purpleLight = new THREE.PointLight(0xa78bfa, 12, 18);
purpleLight.position.set(4, 3, -3);
scene.add(purpleLight);

const scenarios = {
  gold_nail: {
    name: "Paku Dilapisi Emas",
    anodeMetal: "Emas (Au)",
    cathodeObject: "Paku besi",
    electrolyte: "Larutan garam emas",
    coatingColor: 0xffd54a,
    ionColor: 0xffd54a,
    ionName: "Au³⁺",
    reaction:
      "Ion emas bergerak ke katoda dan menempel sebagai lapisan emas tipis pada paku."
  },
  copper_spoon: {
    name: "Sendok Dilapisi Tembaga",
    anodeMetal: "Tembaga (Cu)",
    cathodeObject: "Sendok logam",
    electrolyte: "Larutan tembaga sulfat (CuSO₄)",
    coatingColor: 0xb87333,
    ionColor: 0xd97706,
    ionName: "Cu²⁺",
    reaction:
      "Ion tembaga bergerak ke katoda dan menempel sebagai lapisan tembaga pada sendok."
  }
};

const group = new THREE.Group();
scene.add(group);

let bath, liquid, anode, cathode, wire, battery;
let ions = [];
let running = false;
let elapsed = 0;
let nextIonTime = 0;
let coatingProgress = 0;
let currentScenario = "gold_nail";
let intervalSeconds = 2;
let speed = 1;

function makeMaterial(color, metalness = 0.85, roughness = 0.25) {
  return new THREE.MeshStandardMaterial({
    color,
    metalness,
    roughness
  });
}

function createBath() {
  bath = new THREE.Mesh(
    new THREE.BoxGeometry(11, 6, 7),
    new THREE.MeshPhysicalMaterial({
      color: 0x0f2b45,
      transparent: true,
      opacity: 0.35,
      roughness: 0.08,
      metalness: 0.1,
      transmission: 0.85
    })
  );
  bath.position.set(0, 2.4, 0);
  bath.castShadow = true;
  bath.receiveShadow = true;
  group.add(bath);

  liquid = new THREE.Mesh(
    new THREE.BoxGeometry(10.6, 5.4, 6.6),
    new THREE.MeshPhysicalMaterial({
      color: 0x0e7490,
      transparent: true,
      opacity: 0.35,
      roughness: 0.15,
      metalness: 0.05
    })
  );
  liquid.position.copy(bath.position);
  group.add(liquid);
}

function createElectrodes() {
  const anodeMaterial = makeMaterial(0xffd54a, 1, 0.18);
  const cathodeMaterial = makeMaterial(0x94a3b8, 0.85, 0.35);

  anode = new THREE.Mesh(new THREE.BoxGeometry(0.45, 4.4, 2.4), anodeMaterial);
  anode.position.set(-3.4, 2.7, 0);
  anode.castShadow = true;
  group.add(anode);

  cathode = new THREE.Group();

  const nail = new THREE.Group();
  const nailBody = new THREE.Mesh(
    new THREE.CylinderGeometry(0.16, 0.16, 3.4, 24),
    cathodeMaterial
  );
  nailBody.rotation.z = Math.PI / 2;
  nailBody.castShadow = true;
  nail.add(nailBody);

  const nailHead = new THREE.Mesh(
    new THREE.CylinderGeometry(0.42, 0.42, 0.12, 32),
    cathodeMaterial
  );
  nailHead.rotation.z = Math.PI / 2;
  nailHead.position.x = -1.8;
  nail.add(nailHead);

  const spoon = new THREE.Group();
  const handle = new THREE.Mesh(
    new THREE.BoxGeometry(2.5, 0.18, 0.42),
    cathodeMaterial
  );
  handle.position.x = -0.8;
  handle.castShadow = true;
  spoon.add(handle);

  const bowl = new THREE.Mesh(
    new THREE.SphereGeometry(0.75, 32, 24, 0, Math.PI * 2, 0, Math.PI / 2),
    cathodeMaterial
  );
  bowl.rotation.x = Math.PI;
  bowl.position.x = 1.1;
  bowl.scale.set(1, 0.55, 1);
  bowl.castShadow = true;
  spoon.add(bowl);

  cathode.add(nail, spoon);
  cathode.position.set(3.4, 2.7, 0);
  group.add(cathode);

  wire = new THREE.Mesh(
    new THREE.TorusGeometry(4.6, 0.07, 12, 80, Math.PI),
    makeMaterial(0xef4444, 0.4, 0.5)
  );
  wire.rotation.z = Math.PI / 2;
  wire.position.set(0, 5.1, 0);
  group.add(wire);

  battery = new THREE.Mesh(
    new THREE.BoxGeometry(1.6, 1, 1),
    makeMaterial(0x1e293b, 0.35, 0.55)
  );
  battery.position.set(0, 5.9, 0);
  battery.castShadow = true;
  group.add(battery);

  const plus = new THREE.Mesh(
    new THREE.SphereGeometry(0.09, 16, 16),
    makeMaterial(0xef4444, 0.2, 0.5)
  );
  plus.position.set(-0.35, 6.45, 0);
  group.add(plus);

  const minus = new THREE.Mesh(
    new THREE.SphereGeometry(0.09, 16, 16),
    makeMaterial(0x3b82f6, 0.2, 0.5)
  );
  minus.position.set(0.35, 6.45, 0);
  group.add(minus);
}

function createIon() {
  const material = new THREE.MeshStandardMaterial({
    color: scenarios[currentScenario].ionColor,
    emissive: scenarios[currentScenario].ionColor,
    emissiveIntensity: 0.65,
    metalness: 0.4,
    roughness: 0.25
  });

  const ion = new THREE.Mesh(new THREE.SphereGeometry(0.11, 18, 18), material);
  ion.position.set(
    anode.position.x + 0.35,
    1 + Math.random() * 3.2,
    (Math.random() - 0.5) * 4.6
  );

  ion.userData = {
    targetX: cathode.position.x - 0.5,
    targetY: 1 + Math.random() * 3.2,
    targetZ: (Math.random() - 0.5) * 4.2,
    progress: 0,
    speed: 0.55 + Math.random() * 0.45
  };

  group.add(ion);
  ions.push(ion);
}

function updateScenario() {
  currentScenario = document.getElementById("scenario").value;
  const data = scenarios[currentScenario];

  document.getElementById("anode").value =
    currentScenario === "gold_nail" ? "gold" : "copper";
  document.getElementById("cathode").value =
    currentScenario === "gold_nail" ? "nail" : "spoon";

  anode.material.color.set(data.coatingColor);
  anode.material.emissive = new THREE.Color(data.coatingColor);
  anode.material.emissiveIntensity = 0.18;

  cathode.children[0].visible = currentScenario === "gold_nail";
  cathode.children[1].visible = currentScenario === "copper_spoon";

  document.getElementById("info").innerHTML = `
    <strong>${data.name}</strong><br>
    Anoda: ${data.anodeMetal}<br>
    Katoda: ${data.cathodeObject}<br>
    Elektrolit: ${data.electrolyte}<br><br>
    ${data.reaction}
  `;

  resetSimulation();
}

function updateInfo() {
  const data = scenarios[currentScenario];
  document.getElementById("info").innerHTML = `
    <strong>${data.name}</strong><br>
    Anoda: ${data.anodeMetal}<br>
    Katoda: ${data.cathodeObject}<br>
    Elektrolit: ${data.electrolyte}<br>
    Waktu berjalan: <strong>${elapsed.toFixed(1)} detik</strong><br>
    Progres pelapisan: <strong>${Math.round(coatingProgress * 100)}%</strong><br><br>
    ${data.reaction}
  `;
  document.getElementById("progressBar").style.width =
    (coatingProgress * 100).toFixed(1) + "%";
}

function resetSimulation() {
  running = false;
  elapsed = 0;
  nextIonTime = 0;
  coatingProgress = 0;

  ions.forEach((ion) => group.remove(ion));
  ions = [];

  anode.scale.set(1, 1, 1);
  cathode.scale.set(1, 1, 1);
  cathode.children.forEach((child) => {
    child.traverse((obj) => {
      if (obj.isMesh) obj.material = makeMaterial(0x94a3b8, 0.85, 0.35);
    });
  });

  updateInfo();
}

function applyCoating() {
  const coating = scenarios[currentScenario].coatingColor;
  cathode.children.forEach((child) => {
    if (!child.visible) return;
    child.traverse((obj) => {
      if (obj.isMesh) {
        obj.material = makeMaterial(coating, 1, 0.16);
        obj.material.emissive = new THREE.Color(coating);
        obj.material.emissiveIntensity = 0.12;
      }
    });
  });
}

function animate() {
  requestAnimationFrame(animate);
  const delta = clock.getDelta() * speed;

  if (running) {
    elapsed += delta;

    if (elapsed >= nextIonTime) {
      createIon();
      nextIonTime += intervalSeconds;
    }

    ions.forEach((ion) => {
      const data = ion.userData;
      data.progress += delta * data.speed * 0.55;

      const t = Math.min(data.progress, 1);
      const curveX = THREE.MathUtils.lerp(
        anode.position.x + 0.35,
        data.targetX,
        t
      );
      const curveY =
        THREE.MathUtils.lerp(ion.position.y, data.targetY, t) +
        Math.sin(t * Math.PI) * 0.65;
      const curveZ = THREE.MathUtils.lerp(
        ion.position.z,
        data.targetZ,
        t
      );

      ion.position.set(curveX, curveY, curveZ);
      ion.rotation.x += delta * 5;
      ion.rotation.y += delta * 4;

      if (t >= 1) {
        group.remove(ion);
        coatingProgress = Math.min(1, coatingProgress + 0.035);
        applyCoating();
      }
    });

    ions = ions.filter((ion) => ion.parent === group);

    const shrink = 1 - coatingProgress * 0.22;
    anode.scale.set(shrink, shrink, shrink);
    cathode.scale.setScalar(1 + coatingProgress * 0.035);

    updateInfo();
  }

  liquid.position.y = 2.4 + Math.sin(clock.elapsedTime * 1.5) * 0.04;
  controls.update();
  renderer.render(scene, camera);
}

const clock = new THREE.Clock();

document.getElementById("scenario").addEventListener("change", updateScenario);

document.getElementById("anode").addEventListener("change", () => {
  const value = document.getElementById("anode").value;
  currentScenario = value === "gold" ? "gold_nail" : "copper_spoon";
  document.getElementById("scenario").value = currentScenario;
  updateScenario();
});

document.getElementById("cathode").addEventListener("change", () => {
  const value = document.getElementById("cathode").value;
  currentScenario = value === "nail" ? "gold_nail" : "copper_spoon";
  document.getElementById("scenario").value = currentScenario;
  updateScenario();
});

document.getElementById("interval").addEventListener("input", (event) => {
  intervalSeconds = Number(event.target.value);
  document.getElementById("intervalValue").textContent =
    intervalSeconds.toFixed(1);
});

document.getElementById("speed").addEventListener("input", (event) => {
  speed = Number(event.target.value);
  document.getElementById("speedValue").textContent = speed.toFixed(1) + "x";
});

document.getElementById("startBtn").addEventListener("click", () => {
  running = true;
});

document.getElementById("pauseBtn").addEventListener("click", () => {
  running = false;
});

document.getElementById("resetBtn").addEventListener("click", resetSimulation);

window.addEventListener("resize", () => {
  camera.aspect = window.innerWidth / window.innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(window.innerWidth, window.innerHeight);
});

createBath();
createElectrodes();
updateScenario();
animate();
</script>

</body>
</html>
