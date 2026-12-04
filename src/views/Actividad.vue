<template lang="pug">
  .curso-main-container.pb-3
    BannerInterno(icono="far fa-question-circle" titulo="Actividad didáctica")
    .container.tarjeta.tarjeta--blanca.p-4.p-md-5
      // Para cuestionario usar: ActividadController(:cuestionario="cuestionario") 
      // Para parrafo usar: ActividadController(:parrafo="parrafo")
      ActividadController(:cuestionario="cuestionario")
  </template>

<script>
import ActividadController from '@ecored-sena/base-kit/plugin/components/actividad/ActividadController.vue'

export default {
  name: 'ActividadDidactica',
  components: {
    ActividadController,
  },
  data: () => ({
    cuestionario: {
      tema: 'Nombre del CF',
      titulo: 'Cuestionario',
      introduccion:
        '<b> Objetivo:</b> verificar la comprensión de la creatividad, las técnicas creativas y los elementos de la estrategia para desarrollar el concepto creativo de una campaña.',
      barajarPreguntas: true,
      titulo_aprobado: '¡BUEN TRABAJO!',
      titulo_reprobado: 'VUELVA A INTENTARLO',
      preguntas: [
        {
          id: 1,
          texto:
            '¿Cómo se puede fortalecer la creatividad de un equipo publicitario?',
          imagen: require('@/assets/actividad/imagen1.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Mediante la repetición exclusiva de soluciones anteriores.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Mediante la selección de ideas sin realizar pruebas.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto:
                'Mediante la práctica, la estimulación y el ensayo de alternativas.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'Mediante la asignación de ideas a una sola persona.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los elementos de la estrategia creativa.',
          mensaje_incorrecto:
            'Revise los contenidos sobre creatividad y estrategia creativa para fortalecer su comprensión.',
        },
        {
          id: 2,
          texto:
            'Un equipo genera numerosas propuestas en pocos minutos. ¿Qué aspecto del proceso creativo aplica?',
          imagen: require('@/assets/actividad/imagen2.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Fluidez.', esCorrecta: true },
            { id: 'b', texto: 'Flexibilidad.', esCorrecta: false },
            { id: 'c', texto: 'Originalidad.', esCorrecta: false },
            { id: 'd', texto: 'Ejecución.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los elementos de la estrategia creativa.',
          mensaje_incorrecto:
            'Revise los contenidos sobre creatividad y estrategia creativa para fortalecer su comprensión.',
        },
        {
          id: 3,
          texto:
            'Una agencia adapta una idea inicial a un cambio en las condiciones de la campaña. ¿Qué capacidad demuestra?',
          imagen: require('@/assets/actividad/imagen3.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Fluidez.', esCorrecta: false },
            { id: 'b', texto: 'Originalidad.', esCorrecta: false },
            { id: 'c', texto: 'Ejecución.', esCorrecta: false },
            { id: 'd', texto: 'Flexibilidad.', esCorrecta: true },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los elementos de la estrategia creativa.',
          mensaje_incorrecto:
            'Revise los contenidos sobre creatividad y estrategia creativa para fortalecer su comprensión.',
        },
        {
          id: 4,
          texto:
            '¿Qué aspecto del proceso creativo permite materializar una idea con los recursos disponibles?',
          imagen: require('@/assets/actividad/imagen4.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Fluidez.', esCorrecta: false },
            { id: 'b', texto: 'Ejecución.', esCorrecta: true },
            { id: 'c', texto: 'Originalidad.', esCorrecta: false },
            { id: 'd', texto: 'Flexibilidad.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los elementos de la estrategia creativa.',
          mensaje_incorrecto:
            'Revise los contenidos sobre creatividad y estrategia creativa para fortalecer su comprensión.',
        },
        {
          id: 5,
          texto:
            'Antes de generar propuestas para una campaña, ¿qué documento orienta el diagnóstico del problema?',
          imagen: require('@/assets/actividad/imagen5.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'El racional creativo definitivo.',
              esCorrecta: false,
            },
            { id: 'b', texto: 'El *brief*.', esCorrecta: true },
            {
              id: 'c',
              texto: 'La pieza publicitaria final.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'El informe de evaluación de la campaña.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los elementos de la estrategia creativa.',
          mensaje_incorrecto:
            'Revise los contenidos sobre creatividad y estrategia creativa para fortalecer su comprensión.',
        },
        {
          id: 6,
          texto:
            'Durante la generación de ideas en una lluvia de ideas, ¿qué regla debe aplicar el equipo?',
          imagen: require('@/assets/actividad/imagen6.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Seleccionar inmediatamente la primera propuesta.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Descartar las ideas poco habituales al formularlas.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Evaluar la rentabilidad antes de registrar cada idea.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Aceptar las propuestas sin criticarlas en esa etapa.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los elementos de la estrategia creativa.',
          mensaje_incorrecto:
            'Revise los contenidos sobre creatividad y estrategia creativa para fortalecer su comprensión.',
        },
        {
          id: 7,
          texto:
            'Después de generar ideas mediante una lluvia de ideas, ¿qué acción corresponde a la evaluación?',
          imagen: require('@/assets/actividad/imagen7.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Aplicar criterios de factibilidad y rentabilidad.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Realizar el calentamiento inicial del grupo.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Establecer el tiempo de generación de propuestas.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Registrar ideas sin aplicar criterios de selección.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los elementos de la estrategia creativa.',
          mensaje_incorrecto:
            'Revise los contenidos sobre creatividad y estrategia creativa para fortalecer su comprensión.',
        },
        {
          id: 8,
          texto:
            'Una agencia combina distintas técnicas, medios y mensajes en una matriz. ¿Qué técnica utiliza?',
          imagen: require('@/assets/actividad/imagen8.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Mapas mentales.', esCorrecta: false },
            { id: 'b', texto: 'El arte de preguntar.', esCorrecta: false },
            { id: 'c', texto: 'Análisis morfológico.', esCorrecta: true },
            { id: 'd', texto: 'Analogías.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los elementos de la estrategia creativa.',
          mensaje_incorrecto:
            'Revise los contenidos sobre creatividad y estrategia creativa para fortalecer su comprensión.',
        },
        {
          id: 9,
          texto:
            '¿Qué acción caracteriza la técnica creativa de las analogías?',
          imagen: require('@/assets/actividad/imagen9.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Ordenar las propuestas según su costo.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Registrar las ideas sin establecer relaciones.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Clasificar al público por edad exclusivamente.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Relacionar el problema con situaciones de otros campos.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los elementos de la estrategia creativa.',
          mensaje_incorrecto:
            'Revise los contenidos sobre creatividad y estrategia creativa para fortalecer su comprensión.',
        },
        {
          id: 10,
          texto:
            'Un equipo cruza al azar aspectos de varios bloques para obtener ideas inusuales. ¿Qué técnica aplica?',
          imagen: require('@/assets/actividad/imagen10.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'El arte de preguntar.', esCorrecta: false },
            {
              id: 'b',
              texto: 'Conexiones morfológicas forzadas.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Lluvia de ideas en su etapa de calentamiento.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Descripción del público objetivo.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los elementos de la estrategia creativa.',
          mensaje_incorrecto:
            'Revise los contenidos sobre creatividad y estrategia creativa para fortalecer su comprensión.',
        },
        {
          id: 11,
          texto:
            '¿Cuál es la finalidad de la técnica denominada el arte de preguntar?',
          imagen: require('@/assets/actividad/imagen1.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Reducir la exploración a una solución previamente elegida.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Establecer el costo final de las piezas publicitarias.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto:
                'Ampliar las perspectivas desde las cuales se aborda un problema.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'Seleccionar un medio antes de conocer el problema.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los elementos de la estrategia creativa.',
          mensaje_incorrecto:
            'Revise los contenidos sobre creatividad y estrategia creativa para fortalecer su comprensión.',
        },
        {
          id: 12,
          texto:
            'Un equipo combina elementos de un producto con verbos mediante números seleccionados al azar. ¿Qué técnica aplica?',
          imagen: require('@/assets/actividad/imagen2.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Listas cruzadas.', esCorrecta: false },
            { id: 'b', texto: 'Analogías.', esCorrecta: true },
            { id: 'c', texto: 'Mapas mentales.', esCorrecta: false },
            { id: 'd', texto: 'Lluvia de ideas.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los elementos de la estrategia creativa.',
          mensaje_incorrecto:
            'Revise los contenidos sobre creatividad y estrategia creativa para fortalecer su comprensión.',
        },
        {
          id: 13,
          texto:
            '¿Para qué se emplean los mapas mentales en el proceso creativo?',
          imagen: require('@/assets/actividad/imagen3.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Medir los contactos efectivos de una campaña.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Explorar el problema y generar ideas relacionadas.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Determinar la frecuencia de una pauta.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Definir el presupuesto final de producción.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los elementos de la estrategia creativa.',
          mensaje_incorrecto:
            'Revise los contenidos sobre creatividad y estrategia creativa para fortalecer su comprensión.',
        },
        {
          id: 14,
          texto:
            'Una activación busca acercarse directamente a personas específicas. ¿A qué tipo de objetivos corresponde?',
          imagen: require('@/assets/actividad/imagen4.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Objetivos de cobertura masiva.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Objetivos de frecuencia de pauta masiva.',
              esCorrecta: false,
            },
            { id: 'c', texto: 'Objetivos BTL.', esCorrecta: true },
            {
              id: 'd',
              texto: 'Objetivos de puntos brutos de rating.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los elementos de la estrategia creativa.',
          mensaje_incorrecto:
            'Revise los contenidos sobre creatividad y estrategia creativa para fortalecer su comprensión.',
        },
        {
          id: 15,
          texto:
            '¿Qué distingue al *target* comunicacional de una segmentación básica del mercado?',
          imagen: require('@/assets/actividad/imagen5.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Profundiza en comportamientos, gustos, intereses y deseos.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Clasifica exclusivamente por edad y ubicación.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Agrupa consumidores según la inversión publicitaria.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Describe únicamente las características del producto.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los elementos de la estrategia creativa.',
          mensaje_incorrecto:
            'Revise los contenidos sobre creatividad y estrategia creativa para fortalecer su comprensión.',
        },
        {
          id: 16,
          texto:
            'Al redactar el *target* comunicacional, ¿qué información permite comprender mejor al consumidor?',
          imagen: require('@/assets/actividad/imagen6.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Costos de producción y márgenes de ganancia.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Cronograma de diseño y presupuesto de pauta.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Cantidad de piezas y formatos de impresión.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Rutinas, hábitos de consumo, proyectos e intereses.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los elementos de la estrategia creativa.',
          mensaje_incorrecto:
            'Revise los contenidos sobre creatividad y estrategia creativa para fortalecer su comprensión.',
        },
        {
          id: 17,
          texto:
            'Una propuesta creativa resulta llamativa, pero el público no comprende su relación con la marca. ¿Qué característica debe fortalecerse?',
          imagen: require('@/assets/actividad/imagen7.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Claridad.', esCorrecta: true },
            { id: 'b', texto: 'Fluidez.', esCorrecta: false },
            { id: 'c', texto: 'Frecuencia.', esCorrecta: false },
            { id: 'd', texto: 'Cobertura.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los elementos de la estrategia creativa.',
          mensaje_incorrecto:
            'Revise los contenidos sobre creatividad y estrategia creativa para fortalecer su comprensión.',
        },
        {
          id: 18,
          texto:
            'Un producto consolidado necesita mantenerse presente en la memoria del consumidor. ¿Qué comunicación corresponde a su etapa de madurez?',
          imagen: require('@/assets/actividad/imagen8.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Lanzamiento.', esCorrecta: false },
            { id: 'b', texto: 'Relanzamiento.', esCorrecta: false },
            { id: 'c', texto: 'Prueba de mercado.', esCorrecta: false },
            { id: 'd', texto: 'Recordación.', esCorrecta: true },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los elementos de la estrategia creativa.',
          mensaje_incorrecto:
            'Revise los contenidos sobre creatividad y estrategia creativa para fortalecer su comprensión.',
        },
        {
          id: 19,
          texto:
            'Una campaña busca despertar ternura y compasión mediante su mensaje. ¿Qué tono corresponde a esta intención?',
          imagen: require('@/assets/actividad/imagen9.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Racional.', esCorrecta: false },
            { id: 'b', texto: 'Emotivo.', esCorrecta: true },
            { id: 'c', texto: 'Comunicacional.', esCorrecta: false },
            { id: 'd', texto: 'Humorístico.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los elementos de la estrategia creativa.',
          mensaje_incorrecto:
            'Revise los contenidos sobre creatividad y estrategia creativa para fortalecer su comprensión.',
        },
        {
          id: 20,
          texto:
            '¿Qué función cumple el racional creativo en el desarrollo de la estrategia?',
          imagen: require('@/assets/actividad/imagen10.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Sustituir el concepto creativo por una lista de medios.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Registrar exclusivamente los costos de producción.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto:
                'Integrar la información de la estrategia en una idea concreta y estructurada.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'Definir el público sin considerar la investigación.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los elementos de la estrategia creativa.',
          mensaje_incorrecto:
            'Revise los contenidos sobre creatividad y estrategia creativa para fortalecer su comprensión.',
        },
      ],
      mensaje_final_aprobado:
        'Ha alcanzado al menos el 70 % de respuestas correctas. Continúe aplicando los conocimientos sobre estrategia creativa en el desarrollo de campañas publicitarias.',
      mensaje_final_reprobado:
        'Aún no ha alcanzado el 70 % de respuestas correctas. Repase los contenidos sobre creatividad, técnicas creativas y concepto creativo; luego, realice nuevamente el cuestionario.',
    },
  }),
}
</script>
