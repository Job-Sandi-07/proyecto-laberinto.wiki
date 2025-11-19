Fase 1 – Modelo del mapa (matriz + casillas) (LISTA)

Objetivo: cumplir con todo lo del mapa y terrenos.

Tareas:

Definir representación del mapa

Decidir dimensiones (ej. 20x20).

Representar el mapa como list[list[int]] (matriz numérica).

Definir códigos de terreno, por ejemplo:

0 = camino

1 = muro

2 = túnel

3 = liana

Clases de terreno

Crear una clase base Casilla (opcional pero recomendable).

Crear clases:

Camino

Muro

Tunel

Liana

Cada una define:

Si el jugador puede entrar.

Si el enemigo puede entrar.

(Opcional) efectos extra.

Generador de mapas aleatorios

Crear un módulo map_generator que:

Genere una matriz aleatoria con esos códigos.

Coloque posición inicial del jugador y una salida.

Garantice al menos un camino válido del inicio a la salida (ej. usando BFS/DFS para verificar).

Capa de modelo del mapa

Crear clase Mapa que:

Guarde la matriz.

Exponga métodos como es_transitable_para_jugador(x, y) y es_transitable_para_enemigo(x, y).

Convierta los códigos numéricos en objetos de las clases de terreno.




Fase 2 – Jugador (movimiento + energía)(LISTO)

Objetivo: cumplir con movimiento y barra de energía.

Tareas:

Clase Jugador

Atributos:

x, y (posición en la matriz).

energia_actual, energia_maxima.

velocidad_base, velocidad_corriendo (dependiendo del framework).

Métodos:

mover_arriba/abajo/izquierda/derecha(mapa)

correr() / flag de “está corriendo”.

Validar con Mapa si puede entrar en la casilla.

Gestión de energía

Definir:

Cuánto consume por “correr”.

Cómo se recupera (por tiempo, al detenerse, etc.).

Implementar actualización de energía en cada frame/tick.

HUD / indicador de energía

Mostrar en pantalla (barra, texto o ambos) el nivel de energía siempre visible.

Commit

Mensaje tipo: Implementar clase Jugador con movimiento y energía.




Fase 3 – Enemigos (clase Enemigo)

Objetivo: comportamiento general de cazadores en ambos modos.

Tareas:

Clase Enemigo

Atributos:

x, y

estado (vivo / muerto / respawn pendiente).

Velocidad (según dificultad).

Métodos:

mover(mapa, jugador, modo)

En Escapa: moverse hacia el jugador.

En Cazador: moverse alejándose del jugador.

Respetar restricciones de casilla igual que el jugador.

Sistema de múltiples enemigos

Lista enemigos en una clase Juego o similar.

Spawns iniciales en posiciones válidas del mapa.

Lógica de respawn (para modo Escapa + trampas)

Si un enemigo muere, marcar tiempo de muerte.

Después de 10 segundos, reaparecer en una nueva posición válida.

Commit

Agregar clase Enemigo y movimiento básico.




Fase 4 – Lógica de los modos de juego
4.1 Modo Escapa

Objetivo: que se cumplan todas las reglas de este modo.

Tareas:

Implementar clase/módulo ModoEscapa que:

Controle:

Condición de derrota: enemigo alcanza al jugador.

Condición de victoria: jugador llega a la salida.

Calcule el puntaje con base en:

Tiempo que tarda en escapar (menos tiempo = más puntos).

Nivel de dificultad (número de cazadores, velocidad).

Integrar con sistema de trampas (ver Fase 5).

4.2 Modo Cazador

Objetivo: jugador cazador, respawn de enemigos y pérdida/ganancia de puntos.

Tareas:

Implementar clase/módulo ModoCazador que:

Condición de puntaje:

Cada vez que el jugador atrapa un cazador:

Sumar puntos (definidos por el grupo).

Generar un nuevo cazador en otra posición.

Dificultad:

Aumentar velocidad de los enemigos según dificultad.

Pérdida/ganancia especial:

Si un cazador llega a una salida → el jugador pierde X puntos.

Si el jugador lo atrapa antes de que escape → gana el doble de lo que habría perdido. (Definir fórmula exacta.)




Fase 5 – Trampas (modo Escapa)

Objetivo: implementar todas las condiciones de uso de trampas.

Tareas:

Modelo de trampa

Clase Trampa con:

Posición.

Estado (activa/inactiva).

Tiempo de colocación.

Restricciones

Máximo 3 trampas activas simultáneamente.

Tiempo de reutilización (cooldown) de 5 segundos entre colocaciones.

Si un enemigo pasa por la trampa:

Enemigo muere inmediatamente.

Trampa se elimina del mapa.

Sumar bono pequeño de puntos.

Respawn de enemigos

Integrar con la lógica de Fase 3:

Enemigos muertos reaparecen tras 10 segundos.

Sincronización

Asegurarse de que:

No haya bugs de colisión (enemigo + trampa + jugador).

No haya respawns en casillas imposibles.




Fase 6 – Interfaz, registro de jugadores y HUD

Objetivo: pantallas mínimas + registro obligatorio.

Tareas:

Pantalla de inicio

Opciones:

“Jugar Modo Escapa”

“Jugar Modo Cazador”

“Ver puntajes”

(Opcional) “Salir”.

Pantalla de registro de jugador

Campo para escribir nombre.

Botón “Continuar”.

No permitir entrar al juego sin nombre.

Guardar el nombre para:

Puntaje.

Listas de ranking.

Historial básico (archivo o base de datos simple).

HUD in-game

Mostrar:

Nombre del jugador.

Modo de juego.

Puntaje actual.

Tiempo (al menos en Modo Escapa).

Barra de energía.




Fase 7 – Sistema de puntajes y Top 5

Objetivo: rankings separados por modo, actualizados automáticamente.

Tareas:

Diseño del sistema de almacenamiento

Archivo puntajes.json o similar.

Estructura:

{"escapa": [...], "cazador": [...]} con lista de {nombre, puntaje}.

Lógica de actualización

Al terminar una partida:

Insertar el nuevo puntaje en la lista correcta.

Ordenar de mayor a menor.

Cortar a máximo 5 elementos (Top 5).

Guardar de nuevo en el archivo.

Pantalla de “Puntajes”

Mostrar Top 5 – Modo Escapa.

Mostrar Top 5 – Modo Cazador.

Incluir nombre + puntaje.




Fase 8 – Dificultad y balance

Objetivo: ajustar la sensación de juego y que cuadre con la rúbrica (dificultad y balance).

Tareas:

Definir niveles de dificultad (ej. Fácil / Medio / Difícil) que afecten:

Número de enemigos.

Velocidad de enemigos.

Tal vez regeneración de energía.

Ajustar fórmulas de puntaje para que:

Dificultad alta dé más puntos.

No sea imposible ganar pero tampoco trivial.

Probar:

¿Cuánto tarda en promedio una partida?

¿Se siente justa la penalización/recompensa?




Fase 9 – Documentación y diagrama de clases

Objetivo: cumplir la parte de documento (máx 2 páginas) y diagrama.

Tareas:

Documento (2 secciones):

Análisis de problema (problema complejo, contexto, sostenibilidad, plan de solución, pros y contras).

Herramientas de ingeniería:

Técnicas usadas (POO, diagramas, control de versiones…).

Diagrama de clases del modelo de objetos.

Cómo adaptaste el plan durante el desarrollo.

Diagrama de clases

Incluir al menos:

Mapa, Casilla + clases hijas.

Jugador.

Enemigo.

Trampa.

Clases de modo (ModoEscapa, ModoCazador) y quizá Juego.

Mostrar relaciones (asociaciones, agregaciones, etc.).

Repositorios y entrega

Verificar que el repo:

Sea público.

Contenga código + documentación.

Tenga commits frecuentes con mensajes claros.