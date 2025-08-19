# Mapa Mental de Computación en la Nube

## Descripción
Este proyecto es un mapa mental interactivo basado en web que visualiza los conceptos, tipos, modelos de servicio, ejemplos y aspectos de administración de la **Computación en la Nube**. Ofrece una representación clara e interactiva de los conceptos clave, con nodos y enlaces para ilustrar relaciones y tooltips detallados con información adicional.

## Tecnologías Utilizadas
- **HTML5**: Estructura la página web y proporciona la base para la visualización.
- **CSS3 con Tailwind CSS**: Estiliza el mapa mental, incluyendo la apariencia de nodos y enlaces, y asegura un diseño responsivo. Tailwind CSS se usa para un enfoque utilitario.
- **JavaScript**: Habilita la interactividad del mapa mental, como la funcionalidad de arrastrar y soltar y la visualización de tooltips.
- **D3.js (v7)**: Librería de JavaScript utilizada para crear un gráfico dirigido por fuerzas dinámico e interactivo para el mapa mental.
- **XLSX.js**: Incluido para el procesamiento potencial de archivos Excel, aunque no se utiliza activamente en la implementación actual (preparado para futura importación de datos).
- **SVG**: Renderiza los elementos gráficos del mapa mental, como nodos y enlaces, para un escalado suave e interacción.

## Características
- **Visualización Interactiva**: Los nodos representan conceptos de computación en la nube (tipos de nubes, modelos de servicio, ejemplos) con grupos codificados por colores para mayor claridad.
- **Diseño Dirigido por Fuerzas**: Usa D3.js para posicionar dinámicamente nodos y enlaces, creando una estructura visual intuitiva.
- **Tooltips**: Al pasar el ratón sobre los nodos, se muestran descripciones detalladas de cada concepto.
- **Arrastrar y Soltar**: Los usuarios pueden arrastrar nodos para reorganizar el mapa mental de forma interactiva.
- **Diseño Responsivo**: Se adapta a diferentes tamaños de pantalla usando Tailwind CSS y dimensiones basadas en el viewport.

## Estructura del Proyecto
- `index.html`: Archivo principal que contiene la estructura HTML, estilos CSS y lógica JavaScript para el mapa mental.
- `gk_fileData` y `loadFileData`: Funciones JavaScript de marcador para el procesamiento potencial de archivos Excel (no utilizadas actualmente).
- Los datos están codificados en la sección de JavaScript como arreglos `nodes` y `links`, definiendo la estructura y relaciones del mapa mental.

## Configuración y Uso
1. Clona el repositorio:
   ```bash
   gh repo clone LillianaU/COmputacionEnLanube
## navegación
1. ver
   ```bash
      https://lillianau.github.io/COmputacionEnLanube/
