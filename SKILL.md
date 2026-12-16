---
name: maquette-3d-explainer
description: Membuat video edukasi rekayasa dan arsitektur 3D bergaya Architectural Maquette Diorama (9:16, 75-85 detik, kualitas 9/10) menggunakan Three.js cel-shaded dengan karakter Mini-Arsitek, multi-shot close-up camera, cross-section cutaway, dan Blueprint Telemetry HUD.
---

# Instruksi Produksi Video 3D Maquette Explainer (ATM Style — 9/10 Quality)

Saat skill ini aktif, bangun video berformat vertikal **9:16 (1080x1920, 30fps)** berdurasi **75–85 detik** menggunakan **Three.js (WebGL 3D)** dengan mematuhi standar produksi tinggi berikut agar setiap adegan kaya detail, tidak kaku, dan sinkron 100% dengan narasi.

## 1. Standar Visual, Rendering & Material (Wajib)
1. **Engine 3D Murni dengan Garis Tepi Tegas:** Wajib gunakan `THREE.Scene`, `THREE.WebGLRenderer`, dan `THREE.PerspectiveCamera`. Semua objek 3D WAJIB memakai `THREE.MeshToonMaterial` dengan `gradientMap` 3-tingkat serta **garis tepi hitam tipis (*inverted hull black ink outline*)** agar bentuknya tajam dan tidak terlihat seperti balok polos.
2. **Pencahayaan Matahari & Bayangan Nyata:** Aktifkan `THREE.DirectionalLight` dengan `castShadow = true` dan `receiveShadow = true` (`PCFSoftShadowMap`, `shadow.mapSize` 2048x2048) agar setiap bangunan, tanaman, dan karakter memiliki bayangan jatuh yang kontras di permukaan tanah/lantai.
3. **Alas Diorama Maket Berlapis:** Tampilkan seluruh bangunan di atas blok potongan melintang tanah berlapis (rumput hijau, lapisan tanah cokelat bertekstur batu kecil, batuan dasar) yang dibingkai list kayu tipis di keempat sisinya.
4. **Proporsi Objek Organik & Detail:** Hindari bentuk balok kaku berlebihan. Beri *bevel* atau silinder/kapsul pada tepi struktur, serta tambahkan detail lingkungan pendukung (awan 3D berlapis, pepohonan bulat bertingkat, kendaraan/elemen skala pembanding).

## 2. Sinkronisasi Visual 1:1 & Aturan Anti-Glitch (Kunci Skor 9/10)
1. **Zero Missing Visuals (Semua yang Disebut Harus Tampil):** Setiap komponen teknis atau bencana yang diucapkan narator **WAJIB** dimodelkan secara fisik dan dianimasikan di layar. Dilarang menyebut komponen yang tidak ada di *scene* (contoh: jika narasi menyebut *"balok penyangga"*, *"lapisan membran & drainase"*, *"pot terbang"*, *"rel pengunci"*, atau *"troli panen"*, objek tersebut wajib tampil dan bergerak nyata).
2. **True Cross-Section & Interior Cutaway:**
   - Saat menjelaskan lapisan bawah tanah/atap (seperti pondasi, drainase, atau balok struktur), belah sisi depan struktur (*cross-section*) sehingga lapisan material di dalamnya terlihat jelas dengan warna berbeda.
   - Saat masalah terjadi di dalam ruangan (bocor, retak, jamur, pengap), buka dinding depan secara penuh dan tampilkan **detail kerusakan** (bercak jamur hitam/hijau di dinding, genangan air mengilap) beserta **karakter penghuni/Mini-Arsitek** yang bereaksi kaget/protes.
3. **Progressive Build Ketat:** Pada 10 detik pertama, hanya tampilkan kondisi awal yang masih polos/bermasalah. Semua alat solusi **hanya boleh muncul** (*pop-in* dengan animasi skala pegas) tepat pada detik saat narator menyebutkannya.
4. **Walkway & Zero Mesh Clipping:** Sediakan jalur pijakan khusus (*walkway*) bagi karakter. Kaki karakter **dilarang keras** berdiri tenggelam di dalam tanah bedengan, menembus lantai, atau tertabrak pagar/panah grafis.

## 3. Desain & Akting Karakter Maskot ("Mini-Arsitek")
- **Desain Orisinal:** Kepala bulat-kotak warna krem dengan dua mata titik hitam ekspresif dan alis tipis, kaos abu-abu, rompi kerja kuning-hitam, sarung tangan kerja, serta helm proyek kuning dengan kacamata *goggles* biru di dahi.
- **Akting Dinamis & Ekspresif:** Karakter tidak boleh hanya berdiri diam. Animasi wajib menyesuaikan situasi:
  - *Mengamati & mengukur* pada adegan awal.
  - *Panik mengangkat kedua tangan / badan miring menahan angin / menggigil kedinginan* saat bencana terjadi.
  - *Mendorong troli, menarik tali katrol, atau mengacungkan kedua jempol* saat solusi berhasil.

## 4. Sistem Kamera Multi-Shot Close-Up & Blueprint HUD
1. **Potongan Kamera Dinamis (12–16 Shot):** Dilarang bertahan di sudut pandang jauh (*wide shot*) terus-menerus. Lakukan transisi kamera (`cubic ease-in-out`) setiap **4–5 detik**:
   - **Wide / Orbit Shot** untuk memperlihatkan skala bangunan dan ancaman umum.
   - **Extreme Close-Up Shot** (jarak dekat 1.5–3 unit dari objek) setiap kali menjelaskan mekanisme teknis (seperti pipa irigasi tetes, membran drainase, engsel pengunci, atau roda katrol).
2. **Blueprint Telemetry HUD:** Tampilkan panel indikator status bergaya cetak biru (kotak biru tua semi-transparan di pojok kiri atas dengan teks putih/kuning) berisi angka metrik dinamis yang berubah dari lencana merah **`BAHAYA`** menjadi hijau **`AMAN 100%`** saat solusi terpasang. Tambahkan panah aliran 3D bercahaya (aliran air, tekanan beban, hembusan angin) yang menunjuk langsung ke komponen terkait.

## 5. Struktur Naskah & Audio (Bahasa Indonesia Natural)
- **Transisi Bercerita Mengalir (Tanpa Nomor Urut):** **DILARANG** memakai label kaku seperti *"Masalah 1... Masalah 2... Solusinya..."*. Gunakan transisi bercerita yang hidup seperti:
  - *Hook (0–3 detik):* Pancing impian dalam satu tarikan napas lalu banting ke ancaman (*"Punya kebun di atap gedung 30 lantai? Impian hijau—tapi sekali salah hitung, atapmu justru bisa ambruk!"*).
  - *Transisi Antarbabak:* Gunakan frasa alami seperti *"Masalahnya..."*, *"Aman? Belum tentu..."*, *"Mau enggak mau..."*, *"Urusan struktur beres, tapi ancaman baru muncul..."*, dan *"Tinggal satu jebakan terakhir..."*.
- **Audio & Subtitle:** Gunakan *voiceover* Bahasa Indonesia sudut pandang orang kedua (*"kamu"*) bertempo cepat dan energik, efek suara (SFX) mekanis/cuaca yang sinkron di setiap gerakan objek, serta *subtitle* bawah kata-per-kata dengan *highlight* warna oranye/kuning (beri padding kiri-kanan 10% agar tidak terpotong).

## 6. Kerangka Kode Template Three.js (Base Engine 9/10)
Gunakan struktur kode di bawah ini sebagai fondasi utama render agar *toon gradient*, garis tepi hitam (*ink outline*), bayangan matahari, kamera *multi-shot*, dan karakter selalu konsisten:

```javascript
import * as THREE from 'three';

// 1. INISIALISASI ENGINE 3D, TOON GRADIENT & SHADOW
export function initMaquetteEngine(canvas) {
  const scene = new THREE.Scene();
  scene.background = new THREE.Color('#87CEEB');
  scene.fog = new THREE.FogExp2('#87CEEB', 0.012);

  const camera = new THREE.PerspectiveCamera(38, 1080 / 1920, 0.1, 120);
  camera.position.set(8, 7, 10);
  camera.lookAt(0, 1.5, 0);

  const renderer = new THREE.WebGLRenderer({
    canvas,
    antialias: true,
    preserveDrawingBuffer: true,
    powerPreference: 'high-performance'
  });
  renderer.setSize(1080, 1920);
  renderer.shadowMap.enabled = true;
  renderer.shadowMap.type = THREE.PCFSoftShadowMap;
  renderer.toneMapping = THREE.ACESFilmicToneMapping;
  renderer.toneMappingExposure = 1.05;

  // Pencahayaan Matahari Hangat + Hemisphere Fill
  const hemiLight = new THREE.HemisphereLight('#ffffff', '#7f5539', 0.8);
  scene.add(hemiLight);

  const dirLight = new THREE.DirectionalLight('#fff8e7', 1.25);
  dirLight.position.set(9, 16, 8);
  dirLight.castShadow = true;
  dirLight.shadow.mapSize.set(2048, 2048);
  dirLight.shadow.camera.near = 1;
  dirLight.shadow.camera.far = 45;
  const d = 12;
  dirLight.shadow.camera.left = -d;
  dirLight.shadow.camera.right = d;
  dirLight.shadow.camera.top = d;
  dirLight.shadow.camera.bottom = -d;
  dirLight.shadow.bias = -0.0004;
  scene.add(dirLight);

  return { scene, camera, renderer };
}

// 2. GENERATOR TEXTURE 3-STEP CEL SHADING + BLACK INK OUTLINE
function createThreeStepGradient() {
  const colors = new Uint8Array([95, 175, 255]);
  const tex = new THREE.DataTexture(colors, 3, 1, THREE.RedFormat);
  tex.minFilter = THREE.NearestFilter;
  tex.magFilter = THREE.NearestFilter;
  tex.needsUpdate = true;
  return tex;
}
const sharedToonGradient = createThreeStepGradient();

export function createToonMesh(geometry, colorHex, outlineThickness = 0.032) {
  const group = new THREE.Group();

  const toonMat = new THREE.MeshToonMaterial({
    color: colorHex,
    gradientMap: sharedToonGradient
  });
  const mainMesh = new THREE.Mesh(geometry, toonMat);
  mainMesh.castShadow = true;
  mainMesh.receiveShadow = true;
  group.add(mainMesh);

  // Inverted Hull Black Ink Outline
  if (outlineThickness > 0) {
    const outlineMat = new THREE.MeshBasicMaterial({
      color: '#181818',
      side: THREE.BackSide
    });
    const outlineMesh = new THREE.Mesh(geometry, outlineMat);
    outlineMesh.scale.multiplyScalar(1 + outlineThickness);
    group.add(outlineMesh);
  }

  return group;
}

// 3. ALAS DIORAMA MAKET POTONGAN TANAH BERBINGKAI KAYU
export function buildMaquetteBase(width = 7, depth = 7) {
  const baseGroup = new THREE.Group();

  const grass = createToonMesh(new THREE.BoxGeometry(width, 0.35, depth), '#5cb85c', 0.012);
  grass.position.y = -0.175;

  const soil = createToonMesh(new THREE.BoxGeometry(width, 1.1, depth), '#8d5524', 0.012);
  soil.position.y = -0.9;

  const bedrock = createToonMesh(new THREE.BoxGeometry(width, 0.65, depth), '#595959', 0.012);
  bedrock.position.y = -1.775;

  // Bingkai Kayu Tipis di Keempat Sisi Alas
  const frameMat = '#c68642';
  const railZ = new THREE.BoxGeometry(width + 0.24, 2.2, 0.14);
  const frontFrame = createToonMesh(railZ, frameMat, 0.01);
  frontFrame.position.set(0, -1.05, depth / 2 + 0.05);

  const backFrame = createToonMesh(railZ, frameMat, 0.01);
  backFrame.position.set(0, -1.05, -depth / 2 - 0.05);

  const railX = new THREE.BoxGeometry(0.14, 2.2, depth + 0.24);
  const leftFrame = createToonMesh(railX, frameMat, 0.01);
  leftFrame.position.set(-width / 2 - 0.05, -1.05, 0);

  const rightFrame = createToonMesh(railX, frameMat, 0.01);
  rightFrame.position.set(width / 2 + 0.05, -1.05, 0);

  baseGroup.add(grass, soil, bedrock, frontFrame, backFrame, leftFrame, rightFrame);
  return baseGroup;
}

// 4. MASKOT KARAKTER "MINI-ARSITEK" BERARTIKULASI PENUH
export function createMiniArchitect() {
  const char = new THREE.Group();

  const torso = createToonMesh(new THREE.CapsuleGeometry(0.24, 0.35, 8, 16), '#6c757d', 0.035);
  torso.position.y = 0.65;

  const vest = createToonMesh(new THREE.CylinderGeometry(0.255, 0.265, 0.38, 16), '#ffd100', 0.03);
  vest.position.y = 0.65;

  const head = createToonMesh(new THREE.SphereGeometry(0.28, 20, 20), '#ffdbac', 0.035);
  head.scale.set(1.06, 0.94, 1.0);
  head.position.y = 1.15;

  const eyeGeo = new THREE.SphereGeometry(0.032, 8, 8);
  const eyeMat = new THREE.MeshBasicMaterial({ color: '#111111' });
  const leftEye = new THREE.Mesh(eyeGeo, eyeMat);
  leftEye.position.set(-0.09, 1.16, 0.26);
  const rightEye = new THREE.Mesh(eyeGeo, eyeMat);
  rightEye.position.set(0.09, 1.16, 0.26);

  const helmet = createToonMesh(
    new THREE.SphereGeometry(0.3, 20, 12, 0, Math.PI * 2, 0, Math.PI / 2),
    '#ffb703',
    0.035
  );
  helmet.position.y = 1.22;

  const goggles = createToonMesh(new THREE.BoxGeometry(0.28, 0.09, 0.08), '#219ebc', 0.035);
  goggles.position.set(0, 1.32, 0.25);

  // Pivot Lengan & Kaki di Sendi Bahu/Pinggul agar Rotasi Alami (Tidak Lepas)
  const leftArmPivot = new THREE.Group();
  leftArmPivot.position.set(-0.31, 0.82, 0);
  const leftArm = createToonMesh(new THREE.CapsuleGeometry(0.055, 0.3, 4, 8), '#495057', 0.04);
  leftArm.position.y = -0.15;
  leftArmPivot.add(leftArm);

  const rightArmPivot = new THREE.Group();
  rightArmPivot.position.set(0.31, 0.82, 0);
  const rightArm = createToonMesh(new THREE.CapsuleGeometry(0.055, 0.3, 4, 8), '#495057', 0.04);
  rightArm.position.y = -0.15;
  rightArmPivot.add(rightArm);

  const leftLegPivot = new THREE.Group();
  leftLegPivot.position.set(-0.12, 0.42, 0);
  const leftLeg = createToonMesh(new THREE.CapsuleGeometry(0.065, 0.28, 4, 8), '#2b2d42', 0.04);
  leftLeg.position.y = -0.14;
  leftLegPivot.add(leftLeg);

  const rightLegPivot = new THREE.Group();
  rightLegPivot.position.set(0.12, 0.42, 0);
  const rightLeg = createToonMesh(new THREE.CapsuleGeometry(0.065, 0.28, 4, 8), '#2b2d42', 0.04);
  rightLeg.position.y = -0.14;
  rightLegPivot.add(rightLeg);

  char.add(torso, vest, head, leftEye, rightEye, helmet, goggles, leftArmPivot, rightArmPivot, leftLegPivot, rightLegPivot);
  char.userData = { leftArmPivot, rightArmPivot, leftLegPivot, rightLegPivot, head };
  return char;
}

// 5. HELPER KAMERA MULTI-SHOT & POP-IN ANIMATION
export function easeInOutCubic(t) {
  return t < 0.5 ? 4 * t * t * t : 1 - Math.pow(-2 * t + 2, 3) / 2;
}

export function easeOutBack(t) {
  const c1 = 1.70158;
  const c3 = c1 + 1;
  return 1 + c3 * Math.pow(t - 1, 3) + c1 * Math.pow(t - 1, 2);
}

export function updateCameraShot(camera, shots, currentTime, currentLookAt) {
  for (let i = 0; i < shots.length; i++) {
    const s = shots[i];
    if (currentTime >= s.start && currentTime <= s.end) {
      const progress = easeInOutCubic((currentTime - s.start) / (s.end - s.start));
      camera.position.lerpVectors(s.fromPos, s.toPos, progress);
      currentLookAt.lerpVectors(s.fromTarget, s.toTarget, progress);
      camera.lookAt(currentLookAt);
      break;
    }
  }
}
```