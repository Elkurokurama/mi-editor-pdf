# Mirai PDF 🐱

Su logo es Mirai, una gata calicó.

Editor de PDF que funciona en el navegador (un solo archivo `index.html`). El PDF nunca sale de tu computador.

## Qué hace
- **📂 Varios PDF a la vez**: elige o arrastra muchos PDF juntos y la app pregunta cómo trabajarlos:
  - **🗂 Cada uno en su pestaña**: se cambia de uno a otro con un clic. Lo que editaste en cada uno se conserva. Un punto azul ● marca las pestañas sin guardar.
  - **📚 Unidos en un solo documento**: se ven seguidos, con un rótulo donde empieza cada archivo. Al guardar eliges **todo en un solo PDF** o **cada uno por separado**.
  - **➕ Agregarlos al final** del documento que tienes abierto.
  - Las pestañas se reordenan arrastrándolas. Doble clic cambia el nombre y la × (o el clic con la rueda) la cierra.
  - **🗂 Documentos** muestra la lista de todo lo abierto, con buscador. Marca los que quieras y elige:
    - **Unir**, o **✂️ Separar** un documento unido.
    - **Guardar cada uno**: pide la carpeta una sola vez y nunca sobrescribe archivos.
    - **Guardar en un PDF** o **Cerrar**.
  - Aguanta muchos documentos: solo se dibuja el que estás viendo. Los formularios siguen rellenables aunque los unas o los separes.
- **✏️ Editar texto**: clic sobre cualquier texto del PDF para cambiarlo o borrarlo (mantiene tamaño, negrita y color).
- **➕ Agregar texto**: clic donde quieras escribir. Letra, tamaño, negrita, cursiva y color en la barra de arriba.
- **🧽 Borrar zona**: arrastra un rectángulo para tapar cualquier cosa (texto, logos, sellos).
- **✍️ Firmas**: lee tus firmas de una carpeta tuya (por ejemplo `Documentos\firmas`). Clic en la firma y clic donde va.
  - «Quitar fondo blanco» deja la firma escaneada o fotografiada transparente y recortada.
  - «Copiar en todas las páginas» sirve para rubricar cada hoja.
  - «Dibujar firma» la guarda como PNG en tu carpeta.
- **📊 Tablas de Excel**: copia las celdas en Excel (Ctrl+C) y pulsa Ctrl+V en la app. Conserva las negritas, los colores de fondo y las celdas combinadas.
  - También se puede elegir o arrastrar un archivo .xlsx, .xls, .ods o .csv.
  - El círculo azul agranda o achica la tabla.
  - «↔ Ancho de la página» ensancha las columnas sin cambiar la letra.
- **🖼️ Imágenes**: con el botón (una o varias a la vez), arrastrándolas sobre el PDF o con Ctrl+V.
  - Se mueven arrastrando y se agrandan con el círculo azul, sin deformarse (con Shift sí se deforman).
  - «↔ Ancho de la página» las ajusta al ancho de la hoja.
  - Las fotos grandes del celular se achican solas para que el PDF no quede pesado.
- **⚙️ Avanzado (páginas)**: muestra todas las páginas en miniatura.
  - **Cambiar el orden**: arrastra las miniaturas a su nuevo lugar, o usa ◀ ▶ en cada página. «Mover a…» la lleva a un lugar exacto (útil en PDF largos).
    - Si marcas varias páginas, se mueven juntas: arrastrando una de ellas o con «↔ Mover las marcadas a…».
    - Lo que agregaste (textos, firmas, tablas) y los campos de formulario viajan con su página.
  - Cada página tiene «🗑 Borrar esta página», «📄 En blanco después» y «📑 Otro PDF después».
  - Marca varias páginas y pulsa «Borrar las marcadas» para quitarlas de una vez.
  - «Página en blanco al final» y «Agregar otro PDF al final». Puedes elegir qué páginas del otro PDF: `1-3, 5` o `todas`.
  - Todo se puede deshacer. Lo que agregaste (textos, firmas, tablas, imágenes) se mueve junto con su página.
- **Formularios rellenables**: los campos se ven en azul en modo Editar texto. Clic para escribir o marcar.
- **A− / A+**: agranda la letra de los botones y menús sin cambiar el PDF. El zoom (+/−) agranda el PDF en pantalla sin cambiar el archivo. Los dos se recuerdan.
- Deshacer/rehacer (Ctrl+Z / Ctrl+Y), zoom (Ctrl+rueda), guardar con Ctrl+S.

## La carpeta de firmas
- La primera vez pulsa **«📁 Elegir carpeta de firmas»** y elige tu carpeta. Por ejemplo, crea `Documentos\firmas` y pon ahí imágenes PNG o JPG de tus firmas.
- La app la recuerda. Las siguientes veces carga las firmas sola, o con un clic en **«🔓 Cargar mis firmas»**.
- Si Chrome ofrece **«Permitir en cada visita»**, elígelo y ya no volverá a preguntar.
- Si agregas imágenes a la carpeta con la app abierta, aparecen al volver a la pestaña.
- Esto funciona en **Chrome y Edge**. En Firefox o Safari se puede cargar la carpeta, pero no recordarla: las firmas quedan guardadas en ese navegador.

## Usarla en tu PC
Doble clic en `iniciar.bat`; se abre en http://localhost:8191.

## Publicarla en GitHub Pages
1. Crea un repositorio nuevo en GitHub (por ejemplo `mi-editor-pdf`), público.
2. «Add file → Upload files» y arrastra `index.html`.
3. Settings → Pages → Branch `main`, carpeta `/ (root)` → Save.
4. En un par de minutos queda en `https://<tu-usuario>.github.io/mi-editor-pdf/`.
