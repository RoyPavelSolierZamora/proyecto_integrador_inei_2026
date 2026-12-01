# BETO V2 para la clasificación EPEN

BETO V2 es el modelo seleccionado por el equipo para la etapa R2. El adaptador
`motores/r2/beto/servicio_r2.py` lo conecta al sistema mediante el contrato R2 1.0.
Los archivos del modelo y los datos de entrenamiento no están incluidos en Git.

## Funcionamiento

El servicio prepara siete campos: actividad `C309`/`P309`, sector primario
`C309_1`, ocupación `C308`/`P308`, tareas `C308A`/`P308A`, categoría `C310`,
entidad `C311` y educación `C366`. Los campos adicionales son opcionales; si
faltan, el servicio usa los valores de ausencia definidos en su preparación.
La etiqueta `C309_COD` es el resultado de referencia, no una entrada del modelo.

Para cada registro apto, BETO devuelve hasta tres candidatos del catálogo CIIU y
su puntuación. Una respuesta con calidad de entrada baja se deriva a revisión.
El sistema cierra automáticamente con el primer candidato cuando su puntuación
alcanza el umbral elegido para ese trabajo. Si no lo alcanza, el caso sigue el
flujo de asistencia o revisión configurado. Las sugerencias de Qwen requieren
confirmación humana, incluso cuando coinciden con el primer candidato de BETO.

**La puntuación de BETO es softmax y no está calibrada**: un valor de 0,95 no
garantiza un 95 % de probabilidad de acierto. El identificador técnico del servicio
todavía contiene `experimental-no-calibrado`; esto identifica el modelo y no
impide su uso. El cierre automático debe evaluarse con datos independientes,
medir los errores por clase y mantenerse bajo supervisión humana.

## Configuración

En Windows, copia la carpeta confiable `modelo_beto_multivariado_final_v2` en
`modelos\` dentro del proyecto y ejecuta `instalar.bat` e `iniciar-dashboard.bat`.
También se reconoce la carpeta directamente en la raíz del proyecto. Al detectar
BETO, el instalador configura `R2_MODE=beto`. El iniciador respeta el `R2_MODE`
explícito que encuentre en `.env`. De ser
necesario, selecciona `R2_MODE=beto` y configura `R2_BETO_MODEL_PATH` con la ruta
de la carpeta; reinicia el sistema para aplicar el cambio.

El modelo, su tokenizador y `clases_ciiu.npy` deben proceder de una fuente
confiable: la carga del archivo de clases requiere pickle. El instalador instala
las dependencias necesarias cuando detecta BETO. Para configuración manual se
requieren las dependencias de `motores/r2/avanzado/requirements.txt`, además de
`torch`, `transformers>=4.48,<5` y `safetensors`.

Los CSV nuevos admiten `C309_1`; las bases importadas previamente no recuperan
ese campo por sí solas. La regla `C310=6` no se aplica automáticamente. No cambies
el motor durante un trabajo en curso.

## Evaluación

En una prueba comunicada por el equipo sobre 2 172 registros de septiembre de
2026, BETO obtuvo 92,17 % Top-1 y 97,24 % Top-3. Con umbral 0,95 se aceptaron
1 828 casos, de los cuales 36 no coincidieron con el código de referencia:
98,03 % de coincidencia entre aceptados y 84,16 % de cobertura. Estos resultados
describen esa prueba y no garantizan el desempeño en otras bases o periodos.
Antes de utilizarlos como evidencia de generalización, verifica el corte temporal,
la independencia de los datos y la calidad de los códigos de referencia.
