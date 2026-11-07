<template>
  <div class="download-card" ref="cardRef">
    <div class="card-overlay">
      <h1>Antigravity</h1>
      <div class="download-btns">
        <a class="download-btn download-btn-primary" href="#" @click.prevent="emit('toggle-theme')">Download for Apple Silicon</a>
        <a class="download-btn download-btn-secondary" href="#" @click.prevent="emit('toggle-theme')">Download for Intel</a>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, watch, onMounted, onBeforeUnmount } from 'vue'
import * as THREE from 'three'
import { noiseGLSL } from '../composables/useNoiseGLSL.js'

const SIZE = 256
// antigravity.google renders two instances of the same swarm, and the card below swaps between
// them. The light one is the homepage hero: 0.006 / 0.107 / 0.62 / 230 / 0.59 in
// #2c64ed / #f84242 / #ffcf03 on white at z=3.1 — a wide field that reaches the card edges. The
// dark one is the lower section: 0.15 / 0.05 / 0.23 / 220 / 0.65 in blues on black, a compact bell.
const THEMES = {
  light: {
    // the pair that matters most is ringWidth2 — it is the sharp bright ring — and the
    // displacement, which is the pull toward the ring centre
    density: 230,
    // the reference's hero card is 1600x1000 and ours is 1600x960, close enough to keep its own z
    cameraZoom: 3.1,
    ringWidth: 0.006,
    ringWidth2: 0.107,
    ringDisplacement: 0.62,
    particlesScale: 0.59,
    // blue core -> red -> yellow, as the light instance ships
    colors: ['#2c64ed', '#f84242', '#ffcf03'],
    // 1: the reference dims each dot by its own velocity on white
    colorScheme: 1,
    background: 0xffffff,
    // the light field is uniform over the whole plane and reaches the card edges, so the gate sits
    // far enough out to keep it: fade only near the corners rather than cutting a disc
    cullInner: 2.8,
    cullOuter: 3.6,
  },
  dark: {
    density: 220,
    // a fixed fov makes a taller card render a bigger formation, so 3.7 restores the reference's
    // proportions on our 1600x960 card (its own dark card is 1350x724)
    cameraZoom: 3.7,
    ringWidth: 0.15,
    ringWidth2: 0.05,
    ringDisplacement: 0.23,
    particlesScale: 0.65,
    // the reference's third tone is black; ours is the second blue because black dots over a black
    // card read as holes punched in the bell
    colors: ['#7189ff', '#3074f9', '#3074f9'],
    // 0: the dark section keeps every dot at full brightness
    colorScheme: 0,
    background: 0x000000,
    // the dark field is uniform too; this keeps the dust that is not part of the formation off the
    // card
    cullInner: 1.3,
    cullOuter: 1.6,
  },
}
let CFG = THEMES.light
const PI = Math.PI

const props = defineProps({
  theme: { type: String, default: 'light' },
})
const emit = defineEmits(['toggle-theme'])

const cardRef = ref(null)

// Three.js objects
let renderer, camera, scene, clock
let raycastPlane, raycaster, mouseNDC, intersectionPoint
let isIntersecting = false, mouseIsOver = false
let count, pointsData
let posTex, rt1, rt2, everRendered = false
let mesh, simMaterial, renderMaterial, simScene, simCamera, simQuad
let animId = null, mountRaf = null, resizeObserver = null
// measured once after layout, then kept in sync by the ResizeObserver
let cardW = 0, cardH = 0
const smoothRingPos = new THREE.Vector2(0, 0)
const ringTarget = new THREE.Vector2(0, 0)

function linearMap(x, a, b, c, d) {
  return ((x - a) * (d - c)) / (b - a) + c
}

// Cheap 1D value noise — drives the ring's idle drift (the reference uses simplex noise)
function hash(n) {
  const s = Math.sin(n) * 43758.5453
  return s - Math.floor(s)
}
function vnoise(x) {
  const i = Math.floor(x), f = x - i
  const u = f * f * (3 - 2 * f)
  return hash(i) * (1 - u) + hash(i + 1) * u
}

function poissonDiskFixed(shape, minDist, maxDist, tries = 20) {
  const cellSize = minDist / Math.SQRT2
  const gridW = Math.ceil(shape[0] / cellSize)
  const gridH = Math.ceil(shape[1] / cellSize)
  const grid = new Int32Array(gridW * gridH).fill(-1)
  const points = []
  const active = []
  const rng = Math.random
  const gIdx = p => Math.floor(p[0] / cellSize) + Math.floor(p[1] / cellSize) * gridW
  const far = (p, minD2) => {
    const gx = Math.floor(p[0] / cellSize), gy = Math.floor(p[1] / cellSize)
    for (let dx = -2; dx <= 2; dx++) for (let dy = -2; dy <= 2; dy++) {
      const nx = gx + dx, ny = gy + dy
      if (nx < 0 || nx >= gridW || ny < 0 || ny >= gridH) continue
      const pi = grid[nx + ny * gridW]
      if (pi !== -1) {
        const q = points[pi]
        const dx2 = p[0] - q[0], dy2 = p[1] - q[1]
        if (dx2 * dx2 + dy2 * dy2 < minD2) return false
      }
    }
    return true
  }
  const p0 = [rng() * shape[0], rng() * shape[1]]
  points.push(p0); grid[gIdx(p0)] = 0; active.push(0)
  while (active.length) {
    const ri = active[Math.floor(rng() * active.length)]
    let found = false
    for (let t = 0; t < tries; t++) {
      const ang = rng() * PI * 2
      const rad = minDist + rng() * (maxDist - minDist)
      const np = [points[ri][0] + Math.cos(ang) * rad, points[ri][1] + Math.sin(ang) * rad]
      if (np[0] < 0 || np[0] >= shape[0] || np[1] < 0 || np[1] >= shape[1]) continue
      if (far(np, minDist * minDist)) {
        points.push(np); grid[gIdx(np)] = points.length - 1
        active.push(points.length - 1); found = true; break
      }
    }
    if (!found) active.splice(active.indexOf(ri), 1)
  }
  return points
}

function createDataTexture(data) {
  const arr = new Float32Array(SIZE * SIZE * 4)
  for (let r = 0; r < count; r++) {
    arr[r * 4] = data[r * 2] * (1 / 250)
    arr[r * 4 + 1] = data[r * 2 + 1] * (1 / 250)
    arr[r * 4 + 2] = 0
    arr[r * 4 + 3] = 0
  }
  const tex = new THREE.DataTexture(arr, SIZE, SIZE, THREE.RGBAFormat, THREE.FloatType)
  tex.minFilter = THREE.NearestFilter
  tex.magFilter = THREE.NearestFilter
  tex.needsUpdate = true
  return tex
}

function createRT() {
  return new THREE.WebGLRenderTarget(SIZE, SIZE, {
    minFilter: THREE.NearestFilter,
    magFilter: THREE.NearestFilter,
    format: THREE.RGBAFormat,
    type: THREE.FloatType,
    depthBuffer: false,
    stencilBuffer: false,
  })
}

const simFragShader = `
  precision highp float;
  uniform sampler2D uPosition, uPosRefs;
  uniform vec2 uRingPos;
  uniform float uTime, uDeltaTime;
  uniform float uRingRadius, uRingWidth, uRingWidth2, uRingDisplacement;
  ${noiseGLSL}
  void main() {
    vec2 simTexCoords = gl_FragCoord.xy / vec2(${SIZE.toFixed(1)});
    vec4 pFrame = texture2D(uPosition, simTexCoords);
    float scale = pFrame.z;
    float velocity = pFrame.w;
    vec2 refPos = texture2D(uPosRefs, simTexCoords).xy;

    float time = uTime * .5;
    vec2 curentPos = refPos;

    vec2 pos = pFrame.xy;
    pos *= .8;

    float dist = distance(curentPos.xy, uRingPos);
    float noise0 = snoise(vec3(curentPos.xy * .2 + vec2(18.4924, 72.9744), time * 0.5));
    float dist1 = distance(curentPos.xy + (noise0 * .005), uRingPos);

    // ring: hard inner edge at uRingRadius, soft halo outward
    float t = smoothstep(uRingRadius - (uRingWidth * 2.), uRingRadius, dist) - smoothstep(uRingRadius, uRingRadius + uRingWidth, dist1);
    // secondary thin ring on the same radius
    float t2 = smoothstep(uRingRadius - (uRingWidth2 * 2.), uRingRadius, dist) - smoothstep(uRingRadius, uRingRadius + uRingWidth2, dist1);
    // interior mask: 1 inside the bell, 0 outside
    float t3 = smoothstep(uRingRadius + uRingWidth2, uRingRadius, dist);

    t = pow(t, 2.);
    t2 = pow(t2, 3.);

    t += t2 * 3.;
    t += t3 * .4;
    t += snoise(vec3(curentPos.xy * 30. + vec2(11.4924, 12.9744), time * 0.5)) * t3 * .5;

    // broad cloud: large-scale noise keeps the interior from reading as a flat disc
    float nS = snoise(vec3(curentPos.xy * 2. + vec2(18.4924, 72.9744), time * 0.5));
    t += pow((nS + 1.5) * .5, 2.) * .6;

    float noise1 = snoise(vec3(curentPos.xy * 4. + vec2(88.494, 32.4397), time * 0.35));
    float noise2 = snoise(vec3(curentPos.xy * 4. + vec2(50.904, 120.947), time * 0.35));
    float noise3 = snoise(vec3(curentPos.xy * 20. + vec2(18.4924, 72.9744), time * 0.5));
    float noise4 = snoise(vec3(curentPos.xy * 20. + vec2(50.904, 120.947), time * 0.5));

    vec2 disp = vec2(noise1, noise2) * 0.03;
    disp += vec2(noise3, noise4) * 0.005;

    disp.x += sin((refPos.x * 20.) + (time * 4.)) * 0.02 * clamp(dist, 0., 1.);
    disp.y += cos((refPos.y * 20.) + (time * 3.)) * 0.02 * clamp(dist, 0., 1.);

    pos -= (uRingPos - (curentPos + disp)) * pow(t2, .75) * uRingDisplacement;

    float scaleDiff = t - scale;
    scaleDiff *= .2;
    scale += scaleDiff;

    vec2 finalPos = curentPos + disp + (pos * .25);

    velocity *= .5;
    velocity += scale * .25;

    gl_FragColor = vec4(finalPos, scale, velocity);
  }
`

const renderVertShader = `
  precision highp float;
  uniform sampler2D uPosition;
  uniform float uParticleScale, uPixelRatio, uBellRadius, uCullInner, uCullOuter;
  uniform vec2 uRingPos;
  varying float vVelocity, vScale, vGate;
  varying vec2 vLocalPos;
  void main() {
    vec4 pos = texture2D(uPosition, uv);
    vVelocity = pos.w;
    vScale = pos.z;
    vLocalPos = pos.xy;

    vec4 viewSpace = modelViewMatrix * vec4(vec3(pos.xy, 0.), 1.0);
    gl_Position = projectionMatrix * viewSpace;

    // keep the formation only: fade the uniform far field out around the bell
    float d = distance(pos.xy, uRingPos);
    vGate = 1. - smoothstep(uBellRadius * uCullInner, uBellRadius * uCullOuter, d);

    // point size comes from surface intensity alone — no floor, no per-edge boost
    gl_PointSize = (vScale * 7.) * (uPixelRatio * 0.5) * uParticleScale;
  }
`

const renderFragShader = `
  precision highp float;
  varying vec2 vLocalPos;
  varying float vScale, vVelocity, vGate;
  uniform vec3 uColor1, uColor2, uColor3;
  uniform vec2 uRingPos;
  uniform float uAlpha, uTime;
  uniform int uColorScheme;
  ${noiseGLSL}

  // rounded bar: fixed proportions, centred on the particle
  float sdRoundBox(vec2 p, vec2 b, float r) {
    vec2 q = abs(p) - b + r;
    return min(max(q.x, q.y), 0.0) + length(max(q, 0.0)) - r;
  }
  vec2 rotate(vec2 v, float a) {
    float s = sin(a), c = cos(a);
    return mat2(c, s, -s, c) * v;
  }

  void main() {
    float noiseAngle = snoise(vec3(vLocalPos * 10. + vec2(18.4924, 72.9744), uTime * .85));
    float noiseColor = snoise(vec3(vLocalPos * 2. + vec2(74.664, 91.556), uTime * .5));
    noiseColor = (noiseColor + 1.) * .5;

    // bar points outward, away from the bell centre
    float angle = atan(vLocalPos.y - uRingPos.y, vLocalPos.x - uRingPos.x);

    vec2 uv = gl_PointCoord.xy - .5;
    uv.y *= -1.;
    uv = rotate(uv, -angle + (noiseAngle * .5));

    // three-tone mix: ramp to tone 2 by .8, then into tone 3
    float h = .8;
    float progress = smoothstep(0., .75, pow(noiseColor, 2.));
    vec3 color = mix(mix(uColor1, uColor2, progress / h), mix(uColor2, uColor3, (progress - h) / (1.0 - h)), step(h, progress));

    float rounded = smoothstep(.1, 0., sdRoundBox(uv, vec2(.5, .2), .25));
    float a = uAlpha * rounded * smoothstep(.1, .2, vScale) * vGate;
    if (a < .01) discard;

    color = clamp(color, 0., 1.);
    color = mix(color, color * clamp(vVelocity, 0., 1.), float(uColorScheme));

    // three hands ShaderMaterial output straight to the framebuffer, so the linear -> sRGB encode
    // the reference gets from its SRGB_TRANSFER branch has to happen here, or every dot lands a
    // few stops too dark and too blue
    vec3 srgb = mix(pow(color, vec3(0.416666667)) * 1.055 - 0.055, color * 12.92, vec3(lessThanEqual(color, vec3(0.0031308))));

    gl_FragColor = vec4(srgb, clamp(a, 0., 1.));
  }
`

function initGPU() {
  const card = cardRef.value
  renderer = new THREE.WebGLRenderer({
    antialias: true, alpha: true, powerPreference: 'high-performance'
  })
  renderer.setPixelRatio(Math.min(devicePixelRatio, 2))
  // updateStyle=false keeps the canvas at the CSS 100% instead of baking a pixel size in
  renderer.setSize(cardW, cardH, false)
  renderer.setClearColor(0, 0)
  renderer.autoClear = false
  card.prepend(renderer.domElement)

  camera = new THREE.PerspectiveCamera(40, cardW / cardH, 0.1, 1000)
  camera.position.z = CFG.cameraZoom

  scene = new THREE.Scene()
  // the light instance draws on white, the dark one on black, exactly as the reference sets
  // scene.background from its theme
  scene.background = new THREE.Color(CFG.background)
  clock = new THREE.Clock()

  raycastPlane = new THREE.Mesh(
    new THREE.PlaneGeometry(12.5, 12.5),
    new THREE.MeshBasicMaterial({ visible: false, side: THREE.DoubleSide })
  )
  scene.add(raycastPlane)
  raycaster = new THREE.Raycaster()
  mouseNDC = new THREE.Vector2()
  intersectionPoint = new THREE.Vector3()

  posTex = createDataTexture(pointsData)
  rt1 = createRT(); rt2 = createRT()
  renderer.setRenderTarget(rt1); renderer.setClearColor(0, 0); renderer.clear()
  renderer.setRenderTarget(rt2); renderer.setClearColor(0, 0); renderer.clear()
  renderer.setRenderTarget(null)
  everRendered = false

  simScene = new THREE.Scene()
  simCamera = new THREE.OrthographicCamera(-1, 1, 1, -1, 0, 1)
  simMaterial = new THREE.ShaderMaterial({
    uniforms: {
      uPosition: { value: posTex },
      uPosRefs: { value: posTex },
      uRingPos: { value: new THREE.Vector2(0, 0) },
      uTime: { value: 0 },
      uDeltaTime: { value: 0 },
      uRingRadius: { value: 0.175 },
      uRingWidth: { value: CFG.ringWidth },
      uRingWidth2: { value: CFG.ringWidth2 },
      uRingDisplacement: { value: CFG.ringDisplacement },
    },
    vertexShader: `void main(){ gl_Position = vec4(position, 1.0); }`,
    fragmentShader: simFragShader,
    depthTest: false,
    depthWrite: false,
  })
  simQuad = new THREE.Mesh(new THREE.PlaneGeometry(2, 2), simMaterial)
  simScene.add(simQuad)

  const geom = new THREE.BufferGeometry()
  const positions = new Float32Array(count * 3)
  const uvs = new Float32Array(count * 2)
  for (let i = 0; i < count; i++) {
    const x = i % SIZE, y = Math.floor(i / SIZE)
    uvs[i * 2] = x / SIZE
    uvs[i * 2 + 1] = y / SIZE
  }
  geom.setAttribute('position', new THREE.BufferAttribute(positions, 3))
  geom.setAttribute('uv', new THREE.BufferAttribute(uvs, 2))
  geom.setDrawRange(0, count)

  renderMaterial = new THREE.ShaderMaterial({
    transparent: true,
    depthTest: false,
    depthWrite: false,
    uniforms: {
      uPosition: { value: posTex },
      uTime: { value: 0 },
      uColor1: { value: new THREE.Color(CFG.colors[0]) },
      uColor2: { value: new THREE.Color(CFG.colors[1]) },
      uColor3: { value: new THREE.Color(CFG.colors[2]) },
      uAlpha: { value: 1 },
      uRingPos: { value: new THREE.Vector2(0, 0) },
      uBellRadius: { value: 0.175 },
      // 1 for the light instance: the reference dims each dot by its own velocity on white,
      // 0 on the dark section where the dots stay at full brightness
      uColorScheme: { value: CFG.colorScheme },
      uCullInner: { value: CFG.cullInner },
      uCullOuter: { value: CFG.cullOuter },
      uParticleScale: { value: 1 },
      uPixelRatio: { value: renderer.getPixelRatio() },
    },
    vertexShader: renderVertShader,
    fragmentShader: renderFragShader,
  })

  mesh = new THREE.Points(geom, renderMaterial)
  mesh.position.set(0, 0, 0)
  mesh.scale.set(5, 5, 5)
  mesh.frustumCulled = false
  scene.add(mesh)

  resize()
  const loading = document.getElementById('loading')
  if (loading) loading.style.display = 'none'
}

function measureCard() {
  const card = cardRef.value
  if (!card) return false
  cardW = card.offsetWidth
  cardH = card.offsetHeight
  return cardW > 0 && cardH > 0
}

function resize(entry) {
  if (!renderer) return
  // ResizeObserver keeps us honest on window drags; measure once if it fires early
  if (entry) {
    cardW = entry.contentRect.width
    cardH = entry.contentRect.height
  } else if (!cardW || !cardH) {
    if (!measureCard()) return
  }
  if (!cardW || !cardH) return
  const dpr = Math.min(devicePixelRatio, 2)
  renderer.setPixelRatio(dpr)
  renderer.setSize(cardW, cardH, false)
  camera.aspect = cardW / cardH
  camera.updateProjectionMatrix()
  if (renderMaterial) {
    renderMaterial.uniforms.uPixelRatio.value = dpr
    // same formula as the reference: CSS width / 2000 * particlesScale
    renderMaterial.uniforms.uParticleScale.value = cardW / 2000 * CFG.particlesScale
  }
}

// moving the window to a different-DPI display (or browser zoom) changes devicePixelRatio
// without changing the CSS size, so the ResizeObserver alone would miss it
function dprChanged() {
  return renderMaterial.uniforms.uPixelRatio.value !== Math.min(devicePixelRatio, 2)
}

function buildParticles() {
  const minD = linearMap(CFG.density, 0, 300, 10, 2)
  const maxD = linearMap(CFG.density, 0, 300, 11, 3)
  const base = poissonDiskFixed([500, 500], minD, maxD, 20)
  pointsData = []
  // full square field: the bell silhouette comes from the brightness falloff, not from a crop
  for (const p of base) {
    pointsData.push(p[0] - 250, p[1] - 250)
  }
  count = pointsData.length / 2
  const loading = document.getElementById('loading')
  if (loading) loading.textContent = `生成中… ${count} 个粒子`
  initGPU()
}

function updateMouse(clientX, clientY) {
  if (!renderer) return
  const rect = renderer.domElement.getBoundingClientRect()
  mouseNDC.x = ((clientX - rect.left) / rect.width) * 2 - 1
  mouseNDC.y = -((clientY - rect.top) / rect.height) * 2 + 1
  mouseIsOver = mouseNDC.x >= -1 && mouseNDC.x <= 1 && mouseNDC.y >= -1 && mouseNDC.y <= 1
}

function checkHover() {
  if (!mouseIsOver) { isIntersecting = false; return }
  raycaster.setFromCamera(mouseNDC, camera)
  const hits = raycaster.intersectObject(raycastPlane)
  if (hits.length > 0) {
    intersectionPoint.copy(hits[0].point)
    isIntersecting = true
  } else isIntersecting = false
}

function animate() {
  animId = requestAnimationFrame(animate)
  if (!mesh || !renderer) return
  const time = clock.getElapsedTime()
  checkHover()
  if (dprChanged()) resize()

  // the bell wanders on its own; the cursor only nudges it
  const driftX = (vnoise(time * 0.66 + 94.234) - 0.5) * 2
  const driftY = (vnoise(time * 0.75 + 21.028) - 0.5) * 2
  if (isIntersecting) {
    ringTarget.set(intersectionPoint.x * 0.175 + driftX * 0.1, intersectionPoint.y * 0.175 + driftY * 0.1)
    smoothRingPos.lerp(ringTarget, 0.02)
  } else {
    ringTarget.set(driftX * 0.2, driftY * 0.1)
    smoothRingPos.lerp(ringTarget, 0.01)
  }

  // slow two-frequency breath of the bell radius — never a mechanical pulse
  const ringRadius = 0.175 + Math.sin(time * 1) * 0.03 + Math.cos(time * 3) * 0.02

  simMaterial.uniforms.uPosition.value = everRendered ? rt1.texture : posTex
  simMaterial.uniforms.uRingPos.value = smoothRingPos
  simMaterial.uniforms.uTime.value = time
  simMaterial.uniforms.uRingRadius.value = ringRadius

  renderer.setRenderTarget(rt2)
  renderer.render(simScene, simCamera)
  renderer.setRenderTarget(null)

  renderMaterial.uniforms.uPosition.value = everRendered ? rt2.texture : posTex
  renderMaterial.uniforms.uRingPos.value = smoothRingPos
  renderMaterial.uniforms.uBellRadius.value = ringRadius
  renderMaterial.uniforms.uTime.value = time

  renderer.clear()
  renderer.render(scene, camera)

  ;[rt1, rt2] = [rt2, rt1]
  everRendered = true
}

function onMouseMove(e) {
  updateMouse(e.clientX, e.clientY)
}
function onMouseLeave() {
  mouseIsOver = false
}

function teardownScene() {
  if (mesh) { mesh.geometry.dispose(); renderMaterial.dispose() }
  if (simQuad) simQuad.geometry.dispose()
  if (simMaterial) simMaterial.dispose()
  if (raycastPlane) {
    raycastPlane.geometry.dispose()
    raycastPlane.material.dispose()
  }
  if (posTex) posTex.dispose()
  if (rt1) rt1.dispose()
  if (rt2) rt2.dispose()
  if (renderer) {
    if (renderer.domElement.parentNode) renderer.domElement.parentNode.removeChild(renderer.domElement)
    renderer.dispose()
  }
  renderer = camera = scene = clock = null
  mesh = simQuad = simMaterial = renderMaterial = raycastPlane = null
  posTex = rt1 = rt2 = null
  everRendered = false
  smoothRingPos.set(0, 0)
  ringTarget.set(0, 0)
}

// the two instances differ in more than colour — density, ring params, zoom, sprite size all
// change — so a theme switch rebuilds the pipeline rather than just recolouring it
function applyTheme() {
  CFG = THEMES[props.theme] || THEMES.light
  if (!renderer) return
  teardownScene()
  buildParticles()
}

watch(() => props.theme, applyTheme)

function start() {
  // a cold load can still be mid-layout on the first frame — wait until the card has a size
  if (!measureCard()) {
    mountRaf = requestAnimationFrame(start)
    return
  }
  CFG = THEMES[props.theme] || THEMES.light
  buildParticles()
  animate()
  resizeObserver = new ResizeObserver(entries => resize(entries[0]))
  resizeObserver.observe(cardRef.value)
}

onMounted(() => {
  const card = cardRef.value
  mountRaf = requestAnimationFrame(start)
  if (card) {
    card.addEventListener('mousemove', onMouseMove)
    card.addEventListener('mouseleave', onMouseLeave)
  }
})

onBeforeUnmount(() => {
  if (animId) cancelAnimationFrame(animId)
  if (mountRaf) cancelAnimationFrame(mountRaf)
  if (resizeObserver) resizeObserver.disconnect()
  const card = cardRef.value
  if (card) {
    card.removeEventListener('mousemove', onMouseMove)
    card.removeEventListener('mouseleave', onMouseLeave)
  }
  teardownScene()
})
</script>
