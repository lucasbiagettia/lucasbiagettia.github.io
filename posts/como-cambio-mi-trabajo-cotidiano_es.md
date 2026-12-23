# Cómo cambió mi trabajo cotidiano desde que existen los LLMs

Hoy voy a intentar hablar de cómo me siento con el impacto que tuvo el desarrollo de LLMs en mi trabajo diario, y quizás insinuar algunas líneas de análisis. Voy a organizar un poco el texto entre cosas que dejé de hacer y cosas que ya no puedo evitar hacer.

En general, en esta web intento no asistirme de LLMs para escribir; en este caso voy a ser estricto con ello, pero si estás leyendo este post en inglés, se trata de una traducción.

Lo primero fue **dejar de escribir código**, como casi todos. Inicialmente empecé a pedirle que escriba métodos o funciones, o a utilizar la función de autocompletar; después se convirtieron en clases/archivos enteros, y finalmente en módulos con gran tamaño y complejidad.

Esto me gustó porque siempre sentí que lo mío era diseñar sistemas. Sin embargo, hoy en día es difícil ignorar las capacidades de un modelo para ello, y con eso tengo un punto de fricción.

Hasta ahora, en mi relato perdí(mos) dos cosas: **la algoritmia** y **el diseño de sistemas**, al menos en algún nivel.

Esto obviamente deviene en un "aplastamiento" o "compresión" de nuestras responsabilidades. Posiciones como la de *Forward Deployed Engineer* hablan de eso: alguien que tiene tanta velocidad codeando gracias a la IA que puede, además, hacerse cargo de la relación con el usuario final y del deploy del producto.

Estas dos cosas me gustan: me gusta entender para quién hago lo que hago y entender dónde vive lo que hago. Me gustan, además, las relaciones humanas y los problemas de bajo nivel. **Debuggear para mí se volvió debuggear infraestructura**: servidores que piden credenciales, IPs mal puestas, confusiones entre IP pública e IP privada, mal mapeo de puertos, etc.

Personalmente, siento que me hace bien meterme en esos problemitas, y que la recompensa emocional cuando algo que no funcionaba vuelve a funcionar es más grande porque se trata de sistemas más grandes.

Venía evitando trabajar en **frontend**. No me gusta mucho el diseño y creo que no soy muy bueno en eso, pero con las cosas como están es inevitable meterse un poco, y no me gusta no tener el background suficiente como para juzgar las decisiones de mi asistente de código. Lo bueno es que en los últimos años los contextos del frontend se fueron achicando a interfaces web, y eso achica un poco el problema. Lo malo es que en eso los asistentes de código son todavía muy evidentes y todas las webs son iguales.

Con respecto a la capa de interacción con el usuario, me gusta pensar que en el futuro van a crecer protocolos como MCP o A2A, que van a terminar funcionando como la interfaz entre el backend y el usuario final.

Otra cosa a la que le estoy encontrando placer es al trabajo de **QA**, que antes me resultaba terrible. Pasar un ratito probando los flujos, encontrando errores, pensando cómo reportarlos o viendo código me está gustando. Veo, además, que los QA tienen grandes oportunidades; me gustaría no haber subestimado el área durante tanto tiempo y hoy tener principios más sólidos.

En fin, con un poco de tonalidad de fin de año: en estos años el día a día de mi trabajo se fue transformando mucho. Algunas cosas las extraño mucho, como los problemas de algoritmia; muchas porciones de mi día se hicieron algo monótonas (*"Claude, hacé esto; Gemini, hacé lo otro"*), y me cuesta tener expectativas claras sobre los resultados. Pero con otras cosas sí estoy muy contento: la cercanía con el cliente y con la infraestructura me gustan, y, por último, me gusta probar bien todo lo que mando a producción.

Que tengan un buen 2027.
