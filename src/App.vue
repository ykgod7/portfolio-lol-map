<script setup>
import { onMounted, onUnmounted, ref } from 'vue'
import * as THREE from 'three'
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js'
import { OrbitControls } from 'three/addons/controls/OrbitControls.js'

const canvasRef = ref(null)
let renderer, animationId

onMounted(() => {
  const canvas = canvasRef.value
  const width = canvas.clientWidth
  const height = canvas.clientHeight

  // Scene
  const scene = new THREE.Scene()

  // 푸른 하늘 그라디언트 배경
  const skyCanvas = document.createElement('canvas')
  skyCanvas.width = 2
  skyCanvas.height = 512
  const ctx = skyCanvas.getContext('2d')
  const gradient = ctx.createLinearGradient(0, 0, 0, 512)
  gradient.addColorStop(0, '#1565c0')   // 위쪽 진한 파랑
  gradient.addColorStop(0.6, '#42a5f5') // 중간 하늘색
  gradient.addColorStop(1, '#b3e5fc')   // 지평선 연한 파랑
  ctx.fillStyle = gradient
  ctx.fillRect(0, 0, 2, 512)
  scene.background = new THREE.CanvasTexture(skyCanvas)

  // Camera
  const camera = new THREE.PerspectiveCamera(45, width / height, 0.1, 1000)
  camera.position.set(0, 2, 5)

  // Renderer
  renderer = new THREE.WebGLRenderer({ canvas, antialias: true })
  renderer.setSize(width, height)
  renderer.setPixelRatio(window.devicePixelRatio)
  renderer.shadowMap.enabled = true
  renderer.toneMapping = THREE.ACESFilmicToneMapping
  renderer.toneMappingExposure = 1.2

  // Lights
  const ambient = new THREE.AmbientLight(0xffffff, 1.5)
  scene.add(ambient)

  const dirLight = new THREE.DirectionalLight(0xffffff, 2)
  dirLight.position.set(5, 10, 7)
  dirLight.castShadow = true
  scene.add(dirLight)

  // OrbitControls
  const controls = new OrbitControls(camera, renderer.domElement)
  controls.enableDamping = true
  controls.dampingFactor = 0.05

  // emissive 메시(수정들) 목록 — 위아래 애니메이션용
  const crystals = []

  // Load GLB
  const loader = new GLTFLoader()
  loader.load(
    '/LOL.glb',
    (gltf) => {
      const model = gltf.scene

      // 모델을 씬 중심에 맞추기
      const box = new THREE.Box3().setFromObject(model)
      const center = box.getCenter(new THREE.Vector3())
      const size = box.getSize(new THREE.Vector3())
      const maxDim = Math.max(size.x, size.y, size.z)

      model.position.sub(center)
      scene.add(model)

      // emissive 머티리얼을 가진 메시 찾기
      model.traverse((child) => {
        if (!child.isMesh) return
        const mats = Array.isArray(child.material) ? child.material : [child.material]
        const isEmissive = mats.some(
          (m) => m.emissive && (m.emissive.r + m.emissive.g + m.emissive.b) > 0
        )
        if (isEmissive) {
          // 밝기 강화
          mats.forEach((m) => {
            m.emissiveIntensity = 5
            m.toneMapped = false // tone mapping 영향 없이 항상 밝게
          })

          // Monster_blue1, Monster_blue2에 속한 메시는 애니메이션 제외
          let inBlueMonster = false
          let node = child
          while (node) {
            if (node.name && /Monster_(blue|red)[12]/i.test(node.name)) {
              inBlueMonster = true
              break
            }
            node = node.parent
          }

          if (!inBlueMonster) {
            crystals.push({
              mesh: child,
              baseY: child.position.y,
              phase: Math.random() * Math.PI * 2,
            })
          }
        }
      })

      camera.position.set(0, maxDim * 0.5, maxDim * 2)
      camera.lookAt(0, 0, 0)
      controls.target.set(0, 0, 0)
      controls.update()
    },
    () => {},
    () => {}
  )

  // Resize handler
  const onResize = () => {
    const w = canvas.clientWidth
    const h = canvas.clientHeight
    camera.aspect = w / h
    camera.updateProjectionMatrix()
    renderer.setSize(w, h)
  }
  window.addEventListener('resize', onResize)

  // Animate
  const startTime = performance.now()
  const animate = () => {
    animationId = requestAnimationFrame(animate)
    const t = (performance.now() - startTime) / 1000

    // 수정 위아래 부유 애니메이션
    crystals.forEach(({ mesh, baseY, phase }) => {
      mesh.position.y = baseY + Math.sin(t * 2.5 + phase) * 0.2
    })

    controls.update()
    renderer.render(scene, camera)
  }
  animate()

  onUnmounted(() => {
    cancelAnimationFrame(animationId)
    renderer.dispose()
    window.removeEventListener('resize', onResize)
  })
})
</script>

<template>
  <div class="viewer">
    <canvas ref="canvasRef" class="canvas" />
    <div class="hint">마우스로 회전 · 스크롤로 줌</div>
  </div>
</template>

<style scoped>
.viewer {
  width: 100vw;
  height: 100vh;
  position: relative;
  overflow: hidden;
}
.canvas {
  width: 100%;
  height: 100%;
  display: block;
}
.hint {
  position: absolute;
  bottom: 16px;
  left: 50%;
  transform: translateX(-50%);
  color: rgba(255, 255, 255, 0.7);
  font-size: 13px;
  pointer-events: none;
}
</style>
