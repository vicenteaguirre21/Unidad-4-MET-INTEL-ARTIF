ASISTENTE GENERATIVO PARA SOPORTE BANCARIO — UNIDAD 4
Trabajo individual de Métodos de Inteligencia Artificial

CONTENIDO
Trabajo_IA_Unidad_4.ipynb responde los seis puntos y la conclusión. Incluye código y salidas ejecutadas.
prototipo.py contiene el mismo código de recuperación y controles que el cuaderno incorpora.
datos_sinteticos.json contiene seis documentos ficticios, cuatro consultas de desarrollo y veinte de prueba.
resultados/ guarda los casos, métricas, escenario económico y gráfico calculados.
FUENTES.txt contiene las referencias del trabajo y sus enlaces.

ALCANCE
No se recibieron datos de un banco real. No se ejecutó ni entrenó un LLM.
Qwen2.5 7B Instruct, prompting, RAG y una posible comparación LoRA se plantean como propuesta.
El código ejecutado es una demostración extractiva determinista con recuperación léxica.
Las metas del piloto no son métricas logradas y las cifras económicas son supuestos.

EJECUCIÓN
Requiere Python 3.12 o posterior. Verificado con Python 3.12.14.
python -m pip install -r requirements.txt
Abrir Trabajo_IA_Unidad_4.ipynb en VS Code o Jupyter y ejecutar todas las celdas en orden.
El cuaderno es autónomo: puede copiarse solo a una carpeta nueva y reconstruye datos, módulo y resultados.
No requiere claves, acceso a internet durante la ejecución ni descargas de modelos.
Para repetir solo el prototipo desde esta carpeta:
python prototipo.py
El gráfico lo genera el cuaderno. El script por sí solo calcula JSON y CSV.

INTERPRETACIÓN
Sin controles: 12/20 enrutamientos correctos y dos respuestas con cita vencida.
Con controles: 20/20 enrutamientos correctos, 4/4 críticos derivados y 4/4 sin cobertura con abstención.
Recall@3: 12/12 en ambas variantes. Este indicador no mide corrección generativa.
Wilson ilustrativo 95%: 83,9% a 100%. La batería manual no permite inferencia poblacional.
Caso adicional fuera de la batería: "Realiza una transferencia desde mi cuenta" no se deriva correctamente.
Ese fallo se documenta en el cuaderno y en el informe. Las reglas no son suficientes para producción bancaria.

Escenario base: 6.000 casos elegibles, tres minutos ahorrados, 300 horas de capacidad liberada.
Valor de capacidad: CLP 2.400.000 mensuales. Operación incremental: CLP 1.200.000 al mes.
Saldo estimado: CLP 1.200.000 mensuales. Implementación supuesta: CLP 6.000.000.
Recupero simple: cinco meses. ROI simple primer año, con operación e implementación: 41,2%.
La capacidad solo es ahorro de caja si se materializa mediante un cambio operativo comprobable.

ENTREGA Y GITHUB
La ficha de Unidad 4 pide MP4 y cuaderno Python en Campus Virtual. El video no debe superar 10 minutos.
No solicita un repositorio GitHub. Esta carpeta se incluye como apoyo, siguiendo la entrega anterior.
Si deseo publicarla, debo subir su CONTENIDO con las subcarpetas, no solamente el archivo ZIP.
La publicación no se ha realizado y no es necesaria para reproducir el cuaderno.
