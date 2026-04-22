Sistema de análisis de CV y perfil profesional
Propuesta de definición del producto, alcance por fases y criterios de diseño
Enfoque. Convertir un CV y una vacante en un informe profesional, explicable y útil para reclutadores no
técnicos, minimizando falsos positivos y separando lo declarado, lo verificado y lo inferido.
Versión. Documento de definición de alcance para MVP.
Supuesto central. El sistema no debe acusar ni concluir sin evidencia suficiente; debe reducir incertidumbre y
mostrar el grado de confianza de cada hallazgo.

Objetivo del documento. Ordenar la idea, delimitar fases realistas de desarrollo y dejar claro qué información se

necesita en cada etapa.
1. Resumen ejecutivo
El producto propuesto es un sistema de apoyo para reclutamiento que analiza un CV en formato PDF, lo
contrasta con la descripción de un puesto y produce un informe profundo sobre ajuste profesional,
consistencia y nivel de evidencia.
La propuesta no busca afirmar capacidades que no puedan sostenerse con evidencia suficiente. Su objetivo
es reducir incertidumbre en procesos de selección, especialmente cuando intervienen reclutadores no técnicos
que necesitan una lectura objetiva del perfil.
El valor principal no está en detectar mentiras de forma acusatoria, sino en estructurar la información para
distinguir con claridad entre lo que el candidato declara, lo que puede verificarse y lo que solo puede inferirse
con bajo o mediano grado de confianza.
2. Problema que resuelve
En procesos de selección, el CV suele presentar información heterogénea, incompleta o difícil de evaluar para
perfiles no técnicos. Esto genera sobreestimación del candidato, subestimación de talento válido y dificultad
para justificar por qué un perfil sí o no encaja con el puesto.
El problema no es solo de formato; es un problema de interpretación y de confianza. El reclutador necesita
saber qué tan alineado está el candidato con el puesto y con qué nivel de evidencia puede sostenerse esa
conclusión.
3. Definición del producto
El sistema debe recibir como mínimo un CV en PDF y una descripción del puesto. A partir de eso debe
generar un informe que contenga, como mínimo: resumen del perfil, correspondencia con los requisitos del
puesto, fortalezas, brechas, nivel de confianza y observaciones de riesgo.
4. Alcance por fases

Fase Objetivo Incluye No incluye

Fase 1 Validar ajuste básico entre
CV y puesto usando solo
información explícita.

Extracción de texto del PDF;
estructuración de experiencia, skills,
educación y fechas; parsing de la
descripción del puesto; mapeo de
requisitos; cálculo de ajuste semántico;
reporte inicial.

Búsqueda externa, scraping, inferencias
fuertes sobre seniority o veracidad, y
cualquier afirmación que no provenga del
material aportado.

Fase 2 Agregar evidencia externa
solamente cuando exista un
enlace explícito o un recurso
proporcionado por el
candidato.

Procesamiento de GitHub, portafolio o
enlaces presentes en el CV; normalización
de señales observables; comparación
entre declaración y evidencia visible;
actualización del nivel de confianza.

Búsqueda abierta de huella digital sin
indicio explícito, recolección agresiva de
datos y conclusiones categóricas sobre
habilidades no observables.

Fase 3 Generar un informe
profesional profundo y más
útil para reclutamiento.

Síntesis estructurada; evaluación de
ajuste por área funcional; redacción de
hallazgos; clasificación de riesgos;
estimación de confianza por dimensión;
conclusión ejecutiva.

Afirmar con certeza capacidades no
demostradas; acusar fraude; ocultar
incertidumbre; producir un informe opaco
o no trazable.

Fase 4 Ampliar el sistema hacia una
búsqueda de huella digital
más robusta y una resolución
de identidad más precisa.

Emparejamiento de perfiles, heurísticas
de identidad y ampliación de fuentes,
siempre con control explícito de
consentimiento y trazabilidad.

Formar parte del MVP. Esta fase debe
considerarse futura por costo, riesgo legal
y complejidad técnica.

5. Principios de diseño no negociables

    No generar falsos positivos. Si no hay evidencia suficiente, el sistema debe decirlo explícitamente.
    Separar declaración, evidencia e inferencia en todas las salidas.
    Mantener explicabilidad: cada conclusión debe poder rastrearse a una o más señales concretas.

    Degradar con gracia cuando faltan enlaces, datos o señales externas; el sistema debe seguir funcionando,

pero con menor confianza.

    Evitar un lenguaje acusatorio. La salida debe hablar de evidencia disponible, no de presuntas faltas del

candidato.
6. Fuentes de información necesarias

Fuente Uso principal Condición

CV en PDF Base del análisis: experiencia, skills, educación, fechas y enlaces declarados. Siempre disponible en el
MVP.

Descripción del
puesto

Define requisitos, prioridades y expectativas para medir ajuste. Siempre disponible en el
MVP.

Enlaces explícitos GitHub, portafolio, blogs o perfiles mencionados por el candidato. Opcional; mejora el nivel
de evidencia.

Contenido público
vinculado

Solo cuando exista un enlace directo y un motivo claro de análisis. Requiere control de
alcance.

Fuentes
adicionales
abiertas

Reservadas para una fase posterior por complejidad y riesgo. No forman parte del MVP.

7. Estructura del informe de salida
El informe debe ser legible para un reclutador no técnico y, al mismo tiempo, suficientemente preciso para
sostener una decisión interna.
La salida recomendada es la siguiente: resumen ejecutivo, ajuste general al puesto, desglose por requisitos,
evidencia encontrada, brechas o ausencias de evidencia, nivel de confianza y observaciones finales.
Formato recomendado del informe.

    Resumen ejecutivo de una página.
    Sección de coincidencia con el puesto, separada por requisito o competencia.
    Sección de evidencia, con indicación clara de qué proviene del CV y qué proviene de fuentes externas.
    Conclusión final con nivel de confianza.

8. Riesgos principales y mitigación

Riesgo Impacto Mitigación

Falsos positivos Muy alto Diseñar la salida para privilegiar evidencia observable y lenguaje
probabilístico.

Datos incompletos Alto Permitir degradación controlada; el sistema debe indicar límites de certeza.

Interpretación errónea por
parte del reclutador

Alto Usar un formato de informe estable, con etiquetas explícitas y conclusiones
justificadas.

Complejidad excesiva por
ampliar demasiado el
alcance

Alto Mantener el MVP limitado a CV, puesto y enlaces explícitos.

9. Preguntas que todavía deben definirse
Estas preguntas no cambian el alcance inmediato, pero sí determinan cómo se construirá la primera versión
útil del producto.

    ¿El sistema se usará antes de la entrevista, después de la entrevista, o en ambas etapas?

    ¿El informe debe servir como filtro inicial, como soporte de decisión, o como validación posterior?
    ¿Qué tan detallado debe ser el nivel de explicación para que el reclutador confíe en la salida?
    ¿La evaluación debe centrarse solo en ajuste al puesto, o también en señales de riesgo y consistencia?
    ¿Se permitirá al usuario cargar enlaces manualmente cuando no estén en el CV?
    ¿Qué umbral de certeza mínima será aceptable para emitir una conclusión fuerte?

10. Conclusión
La idea es sólida si se formula como un sistema de apoyo a la decisión para reclutamiento, no como un
mecanismo de acusación.
El diseño correcto debe priorizar evidencia verificable, trazabilidad y manejo explícito de incertidumbre.
Para un MVP, el alcance más sensato es claro: CV PDF + descripción del puesto + enlaces explícitos
proporcionados por el candidato. Todo lo demás debe dejarse para una fase futura.