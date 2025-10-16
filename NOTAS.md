# NOTAS

- La aplicación tiene muchas funcionalidades que utilizan los query params, esto:
    - Actua como un localstorage
    - Se puede compartir la url con las opciones seleccionadas
- Diferencia useSearchParams vs useAuthStore:
    - useSearchParams(); // query params opcionales
    - useAuthStore(); // segmenotos de ruta que son obligatorios
- useParams lee segmentos obligatorios que son parte de la estructura de la ruta, mientras que useSearchParams lee parámetros de consulta opcionales que se usan para filtrar o modificar el estado de la página.
- Se recomienda hacer un ecommerce con Next js, REACT es bueno para SPA
- useLocation es muy util para ver las rutas de nuestro proyecto que estan las url
- En TanStack Query, ¿por qué es fundamental incluir todos los parámetros que afectan a una consulta (como page, limit, gender) en el queryKey?

    RTA: Porque el queryKey actúa como un identificador único para la caché. Si los parámetros cambian, la clave cambia, y TanStack Query sabe que debe realizar una nueva petición en lugar de devolver datos cacheados.

- forma de manejar estado anterio + nuevo estado con useState:  setFiles((prev) => [...prev, ...Array.from(files)]);
- Si se manejan carga de arcivos en el backend, se deben renombrar para evitar choques con los nombres
- Al manejar archivos seleccionados por un usuario (ya sea por clic o por "drag and drop"), ¿por qué es necesario convertir el objeto FileList que devuelve el navegador a un arreglo (File[])?

    RTA: Para poder utilizar métodos de arreglo estándar de JavaScript como .map() y así poder manipular la lista de archivos de forma más flexible y sencilla.

- ¿Cuál es el propósito principal de usar URL.createObjectURL(file) al querer mostrar una vista previa de una imagen que el usuario ha seleccionado en su computadora?

    RTA: Crea una URL temporal en la memoria del navegador que apunta al archivo local, permitiendo que la etiqueta &lt;img&gt; muestre la imagen sin necesidad de haberla subido a un servidor.

- Para enviar un archivo (como una imagen) al backend, es necesario encapsularlo dentro de un objeto FormData. ¿Por qué se utiliza este objeto?

    RTA: Porque es el formato estándar que permite a los navegadores enviar datos binarios (como archivos) junto con otros datos de texto, construyendo una petición multipart/form-data.

- Al subir múltiples archivos, la estrategia usada en el curso fue utilizar Promise.all. ¿Qué ventaja principal ofrece este enfoque?

    RTA: Permite iniciar todas las subidas de archivos de forma simultánea (en paralelo) y esperar a que todas hayan finalizado antes de continuar, optimizando el tiempo total de subida.