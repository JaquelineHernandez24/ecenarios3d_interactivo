# 🎮 Proyecto WebGL: Dungeon Explorer con Three.js

Este proyecto es una simulación interactiva en 3D desarrollada con **Three.js**, que combina mecánicas de movimiento en primera persona, físicas de colisiones avanzadas y modelos de alta calidad de proveedores externos.

## 🎨 Origen de los Modelos 3D

Para este entorno, se han integrado recursos de las plataformas líderes en la industria:

* **Ambiente y Escenario:** Cargado desde **Sketchfab**. Se utilizó un modelo en formato GLTF/GLB (`dungeon_warkarma.glb`), optimizado para renderizado web, que sirve como el mundo estático donde se procesan las colisiones del Octree.
* **Personaje y Animaciones:** Los activos del NPC se obtuvieron de **Adobe Mixamo**. El archivo FBX (`Sitting Rubbing Arm.fbx`) incluye tanto la malla del personaje como el "rigging" y la animación de movimiento, procesados en tiempo real mediante un `AnimationMixer`.

## 🚀 Características Principales

- **Control FPS:** Cámara en primera persona con controles de movimiento (WASD + Espacio) y bloqueo de puntero.
- **Sistema de Físicas:** - **Octree Spacial:** Permite detectar colisiones precisas entre el jugador, las esferas y la geometría compleja del dungeon de Sketchfab.
    - **Cápsula de colisión:** El jugador es tratado como una cápsula física para evitar atravesar muros o el personaje de Mixamo.
- **Interacción:** Lanzamiento de proyectiles esféricos con materiales de agua (refracción IOR 1.33) y físicas de rebote.
- **Iluminación PBR:** Configuración de luces `Hemisphere`, `Directional` y `Ambient` con ajustes de exposición para resaltar las texturas de Sketchfab y Mixamo.

## 🛠️ Tecnologías

- **Three.js** (WebGL Framework)
- **FBXLoader & GLTFLoader** (Importación de activos)
- **Octree Engine** (Físicas de colisión dinámica)
- **JavaScript ES6+**

