# ✈️ Aviónica y Sistemas de Ayuda a la Navegación

> **🌐 Portal Web Interactivo (GitHub Pages):**  
> 👉 **[https://miguek67.github.io/avionica/](https://miguek67.github.io/avionica/)**

Repositorio de apuntes interactivos, simuladores y ejercicios resueltos de examen para **Aviónica y Sistemas de Ayuda a la Navegación** (4º Grado en Ingeniería Aeroespacial · ETSI Universidad de Sevilla).

Todos los módulos son páginas HTML autocontenidas pensadas para visualizarse directamente desde el navegador en el enlace del portal.

---

## 📚 Módulos publicados

### 1. Árboles de Fallos (FTA) y Fiabilidad
- [Resolución Paso a Paso: 8 Ejercicios de Árbol de Fallos (PDF)](https://miguek67.github.io/avionica/web/fta/resolucion_paso_a_paso_boletin_fta.html) — Correspondencia sistema-elemento, construcción progresiva, árboles SVG IEC 61025 interactivos y simulador de fallos.
- [De Esquemas Funcionales a Árboles de Fallos](https://miguek67.github.io/avionica/web/fta/de_esquemas_a_arboles_de_fallos.html) — Método en 4 pasos (serie/paralelo, SPOF, puertas OR/AND y CS-25.1309).
- [Problemas de Árbol de Fallos (Ejemplos de Examen)](https://miguek67.github.io/avionica/web/fta/problemas_arbol_de_fallos_examen.html) — Álgebra booleana, simulador eléctrico con RAT y arquitecturas ADIRU/FCC/APU.
- [Visor y Calculadora FTA (ETSI Sevilla)](https://miguek67.github.io/avionica/web/fta/visor_y_calculadora_fta.html) — Cortes mínimos dominantes (MCS) y aproximación probabilística.

### 2. Arquitecturas Funcionales de Aviónica
- [Esquema Interactivo FCS / Fly-by-Wire (B777 y Eurofighter)](https://miguek67.github.io/avionica/web/arquitecturas/analisis_esquema_fcs_fbw.html) — Guía de examen con los 6 ejes obligatorios y ficha ARINC 629.
- [Buses de Datos Avanzados: ARINC 629 y AFDX (ARINC 664)](https://miguek67.github.io/avionica/web/arquitecturas/buses_arinc_629_y_afdx.html) — CSMA/CA, BAG, Virtual Links y codificación Manchester II.
- [Simulador SRG y Bus Aeronáutico 270 VDC](https://miguek67.github.io/avionica/web/arquitecturas/simulador_srg_y_bus_270vdc.html) — Generación por reluctancia conmutada y regulación activa de bus CC.

### 3. Radionavegación y Antenas
- [Guía y Visualizador del Sistema de Aterrizaje Instrumental (ILS)](https://miguek67.github.io/avionica/web/radionavegacion/sistema_aterrizaje_instrumental_ils.html) — Simulador CDI, modulación 90/150 Hz (DDM), radiobalizas y senda GP.
- [Comparativa VOR Convencional vs. VOR Doppler (D-VOR)](https://miguek67.github.io/avionica/web/radionavegacion/comparativa_vor_convencional_vs_doppler.html) — Cardioide a 30 rps frente a corona conmutada y espectro.
- [Visualizador de Antenas, Teoría de Imágenes y Arrays](https://miguek67.github.io/avionica/web/radionavegacion/visualizador_antenas_imagenes_y_arrays.html) — Plano conductor, cardioide ADF y arrays de dipolos λ/2.
- [Orientación, Acoplamiento y Casos Límite en Antenas TX/RX](https://miguek67.github.io/avionica/web/radionavegacion/orientacion_acoplamiento_antenas.html) — Circuito equivalente TX/RX, diagramas polares/cardioide, Friis, polarización, arrays y plano de tierra.

---

## 🗂️ Estructura del repositorio

```text
avionica/
├── index.html          # Página principal del portal web
├── README.md           # Documentación del repositorio y enlace al portal
├── gemini.md           # Reglas de organización y publicación
├── web/                # Módulos HTML publicados en GitHub Pages
│   ├── fta/
│   ├── arquitecturas/
│   └── radionavegacion/
└── material/           # Material fuente de estudio (PDFs, enunciados, etc.)
    └── pdfs/
```
